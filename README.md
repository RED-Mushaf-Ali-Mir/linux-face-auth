# Linux Face Login

Face verification for Linux `sudo`: a YuNet + SFace pipeline in Python, connected to the operating system through a PAM module written from scratch in C.

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-PAM_module-555555?logo=c&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-YuNet_%2B_SFace-5C3EE8?logo=opencv&logoColor=white)
![Status](https://img.shields.io/badge/status-experimental-orange)

> [!WARNING]
> **This is a learning project, not production security.** It recognises a face but does not check that a live person is present, so a photo or a screen could probably pass. Keep the module `optional`, so the password still decides.

## How it works

```mermaid
flowchart TD
    A["sudo asks libpam"] --> B["pam_faceauth.so<br/>small C module"]
    B -- "fork + execve, 8 s limit" --> C["face_auth.py<br/>separate root-owned helper"]
    C --> D["YuNet finds one face"]
    D --> E["SFace makes 128 numbers"]
    E --> F["Compare with 5 enrolled samples"]
    F -- "exit code" --> G{"Exit code 0?"}
    G -- yes --> H[PAM_SUCCESS]
    G -- anything else --> I[Fall back to password]
```

The ML code never runs inside `sudo`. The C module stays small, starts a separate helper, and only reads its exit code.

| Exit code | Meaning | What PAM gets |
|---|---|---|
| 0 | Face matched | `PAM_SUCCESS` |
| 1 | Face seen, no match | `PAM_AUTH_ERR` |
| 2 | No single face, or timeout | `PAM_AUTHINFO_UNAVAIL` |
| 3 | Setup or camera error | `PAM_AUTHINFO_UNAVAIL` |
| Crash, signal, 8 s timeout | Helper cannot be trusted | `PAM_AUTHINFO_UNAVAIL` |

## Security choices

- **Default deny.** Only a clean exit with code 0 counts as success.
- **Strict options.** An unknown or missing module option is an error.
- **Clean child process.** Full root identity, its own process group, `/dev/null` for all standard streams, and a minimal environment.
- **No hanging `sudo`.** An 8 second `pidfd` timeout kills the whole process group and always reaps the child.
- **Private biometrics.** Embeddings are saved with mode `600` and are git-ignored. Logs hold scores only, never images or embeddings.

## Measurements

Measured on my laptop CPU:

| Measurement | Result |
|---|---|
| Passing checks, run directly | about 1.3 to 3.1 s |
| Best-frame scores on those checks | 0.49 to 0.78 (threshold 0.363) |
| One match through `sudo` | 1.42 s, score 0.667 |

The 0.363 threshold is the OpenCV Zoo default. It is **not calibrated** yet, and there are no FAR/FRR numbers.

## Project layout

```
src/
  camera_test.py     check that the webcam works
  detect_face.py     live face detection with YuNet
  enroll.py          capture 5 samples and save the embeddings
  verify.py          live demo with a smoothed score; can log genuine/impostor scores
  face_auth.py       one-shot check with exit codes, used by the PAM module
pam/
  pam_faceauth.c     the PAM module
  pam_hello.c        first minimal module, only writes to syslog
  helper_test.c      test program for the fork/execve/timeout code
data/                embeddings and logs (created at run time, git-ignored)
models/              ONNX models (you download these, git-ignored)
```

## Setup

You need Linux, a webcam at `/dev/video0`, and Python 3.

```bash
git clone https://github.com/RED-Mushaf-Ali-Mir/linux-face-auth.git
cd linux-face-auth
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Download the two models from the [OpenCV Zoo](https://github.com/opencv/opencv_zoo) and save them under these names:

| Model | Source folder | Save as |
|---|---|---|
| YuNet (detection) | [`face_detection_yunet`](https://github.com/opencv/opencv_zoo/tree/main/models/face_detection_yunet) | `models/yunet.onnx` |
| SFace (recognition) | [`face_recognition_sface`](https://github.com/opencv/opencv_zoo/tree/main/models/face_recognition_sface) | `models/sface.onnx` |

## Usage

```bash
python src/camera_test.py      # 1. does the camera work?
python src/detect_face.py      # 2. is my face found?
python src/enroll.py           # 3. press C five times to enroll
python src/verify.py           # 4. live match demo
python src/face_auth.py        # 5. one-shot check; see the exit code with: echo $?
```

`face_auth.py` options: `--threshold`, `--timeout`, `--frames`, `--camera`, `--show`, `--quiet`.

## Build the PAM module

Needs glibc 2.36 or newer (for `pidfd_open`) and the PAM headers:

```bash
sudo apt install build-essential libpam0g-dev
gcc -Wall -Wextra -fPIC -shared -o pam_faceauth.so pam/pam_faceauth.c -lpam
```

| Option | Required | Meaning |
|---|---|---|
| `user=` | yes | The only user this module checks |
| `service=` | yes | The only service it runs for, such as `sudo` |
| `helper=` | no | Absolute path to the helper. Default: `/opt/face-auth/face_auth` |
| `verbose=` | no | `1` always shows messages, `0` follows the calling program |

> [!CAUTION]
> A mistake in `/etc/pam.d/sudo` can lock you out of `sudo`. Back up the file first, keep a root shell open in another terminal, write down the rollback command, and use the `optional` control flag.

## Roadmap

- [ ] Liveness detection against photos and replays
- [ ] Threshold chosen from measured FAR and FRR
- [ ] Check that the helper and its folder are root-owned and not writable by others
- [ ] Full evaluation before considering `sufficient` instead of `optional`

## Read more

- [Teaching sudo to recognise my face: writing a PAM module in C](https://red-mushaf-ali-mir.github.io/posts/pam-face-login.html)
- [Fail closed: security rules I learned building an auth module](https://red-mushaf-ali-mir.github.io/posts/fail-closed.html)

## Author

**Mushaf Ali Mir** · [GitHub](https://github.com/RED-Mushaf-Ali-Mir) · [Portfolio](https://red-mushaf-ali-mir.github.io)
