# roblox-arm64-ci-test

> **STATUS: DISPROVEN — see [VERDICT.md](VERDICT.md).** No GitHub-hosted runner
> available to this account can run this client. The arm64 client faults inside
> `libndk_translation`'s JIT trampoline at the same guest offset on Android 11
> and Android 14, and hosted device farms cannot restore a session (they are
> non-rooted). This repo is kept as the measurement record; `roblox-test.yml` is
> **not runnable**.

Automated **arm64-v8a** Roblox + executor testing on GitHub Actions, so a device
session is a log away instead of a manual chore.

The executor APK itself lives in the private repo
[`oprty131/androidcore`](https://github.com/oprty131/androidcore) as release
`executor-v965` (`dist/TBO-2.748.1527.apk`). Nothing from that repo is copied
here — the workflow downloads it with a token secret.

## Routes tried, and why each failed

| route | result |
| --- | --- |
| `ubuntu-24.04-arm` (aarch64) + emulator | `KVM_READABLE=0`, no host qemu, and the SDK ships **no `emulator` package for linux-aarch64** |
| `macos-15` (Apple Silicon) + `darwin_aarch64` emulator | provisions arm64, but `HV_UNSUPPORTED` — no nested virtualization |
| `ubuntu-latest` x86_64 Google **Play** image + ARM→x86 `libndk_translation` | boots, installs the arm64 APK (`primaryCpuAbi=arm64-v8a`), starts the activity, then `SIGSEGV SEGV_ACCERR` with `fault_addr == pc` inside `DoJavaVMTrampoline_GetEnv+53` — identical guest offset `+0x613739c` on API 30 and API 34 |
| `ubuntu-latest` x86_64 API 33 image | no ARM bridge → `INSTALL_FAILED_NO_MATCHING_ABIS` |
| Firebase Test Lab / BrowserStack / Device Farm | non-rooted, so `/data/data/com.roblox.client` cannot be restored → stops at the login screen |

`VERDICT.md` carries the run ids, exit reasons and backtraces.

## Trigger a run

```bash
gh workflow run roblox-test.yml -R oprty131/roblox-arm64-ci-test \
  -f place_id=155615604 -f duration_sec=240
gh run watch -R oprty131/roblox-arm64-ci-test
```

Inputs:

| input | default | meaning |
| --- | --- | --- |
| `place_id` | `155615604` | Prison Life — a lightweight place to smoke-test |
| `duration_sec` | `240` | how long the session stays up while screenshotting |
| `login_mode` | `false` | first-run/CAPTCHA mode: opens a tunnel so you can log in by hand, then exports the session |

## Required secrets

| secret | what it is |
| --- | --- |
| `RELEASE_TOKEN` | token with `contents:read` on `oprty131/androidcore` (and `contents:write` if you want the session asset auto-stored) |
| `ROBLOX_PLACE_ID` | optional; the same place id, kept as a secret if you prefer |
| `ROBLOX_SESSION_B64` | optional; a **small** base64 session payload (see the 48 KB note) |
| `ROBLOX_SESSION_ASSET_URL` | optional; a direct private asset URL for a full session tarball |
| `ROBLOX_USERNAME` / `ROBLOX_PASSWORD` | stored for reference; not typed into the app automatically (see below) |

Set them without echoing anything:

```bash
gh secret set RELEASE_TOKEN -R oprty131/roblox-arm64-ci-test        # paste, or pipe
gh secret set ROBLOX_PLACE_ID -R oprty131/roblox-arm64-ci-test --body 155615604
```

### The 48 KB problem with `ROBLOX_SESSION_B64`

A GitHub Actions secret is capped at **48 KB**. `/data/data/com.roblox.client`
is hundreds of megabytes, so the *full* data dir cannot live in a secret, and
base64 inflates whatever you do store. There are two supported shapes:

1. **Small payload (fits a secret).** The session-critical files only
   (`shared_prefs/`, `databases/`, `app_webview/Cookies`) xz-compressed. Often
   still too big because of `app_webview`; check the export step's
   `base64 size:` line.
2. **Private release asset (recommended, unlimited).** A `login_mode` run
   writes `roblox_session.tar.gz` to the private release
   `oprty131/androidcore@roblox-session`, and every later run downloads it
   automatically. Nothing becomes public.

## Logging in once (CAPTCHA-safe)

1. Dispatch with `login_mode=true`. The run boots the emulator, installs the
   client, launches it, prints a tunnel address in the job summary, and holds the
   session for 25 minutes.
2. On your own machine:

   ```bash
   adb connect bore.pub:<port>      # the address from the summary
   scrcpy -s bore.pub:<port>        # live screen + input
   ```

   Log in normally (including a CAPTCHA if Roblox asks for one).
3. The run then tars the session subset, uploads it as an artifact **and** stores
   it as the private `roblox-session` release asset. From then on every
   `login_mode=false` run restores it and joins the place unattended.

`ROBLOX_USERNAME` / `ROBLOX_PASSWORD` are deliberately **not** typed into the
login form by script: Roblox's Android login is a WebView with a moving
layout and a CAPTCHA, so blind `adb shell input` would be unreliable and would
put credentials into unreadable keystrokes. Use the session asset above — one
manual login, then unattended runs forever.

## What every run collects

`roblox-arm64-test-<run_id>` artifact:

```
artifacts/screens/t+10s.png …        # what the screen looked like, every 10 s
artifacts/stage/*_robloxmod_crash.log  # the executor's own stage log, pulled from the device
artifacts/stage/logcat.txt            # full logcat
artifacts/stage/media_listing.txt     # the drop dirs the mod uses
artifacts/session/roblox_session.tar.gz[.b64]   # login_mode only
emulator.log, bore.log
```

The stage log is the important one: it is the file the executor writes
(`vXXX` tagged lines) and the one this project debugs from.

## Notes

- `google_apis` image, **not** `google_apis_playstore`, so `adb root` works and
  the app data dir is readable.
- The emulator runs headless: `-no-window -no-audio -gpu swiftshader_indirect`.
- `adb root` is re-issued before any `/data/data` access.
- The `login_mode` tunnel exposes adb on a random public `bore.pub` port for the
  duration of that run. Use it only for the login run; it is cancelled by
  `concurrency` and dies with the runner.
