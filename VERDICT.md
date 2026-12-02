# Verdict: the hosted-runner route cannot run this client

Measured on GitHub-hosted runners, 2026-12-02. Every claim below is from a run
log in this repo's Actions history.

## The requirement, restated

1. boot Android (headless),
2. install the executor APK — **arm64-v8a only** (`lib/arm64-v8a/libroblox.so`,
   `lib/arm64-v8a/libandroidcore.so`),
3. launch Roblox **with a restored session**,
4. screenshot + pull the executor's stage log.

Step 3 is what makes this hard twice over: the client is ARM64, and a session
means writing `/data/data/com.roblox.client` (root).

## Route A — arm64 Linux runner, emulator

Workflow `arm64-runner-probe.yml`, run `46911189116`:

```
Linux runnervmu7lcj 7.0.0-1020-azure … aarch64 aarch64 aarch64 GNU/Linux
KVM_READABLE=0
--- qemu on host
no host qemu
--- android sdk present?
no sdk
```

And `sdkmanager --list` on linux-aarch64 offers `platform-tools` and arm64
system images but **no `emulator` package**. Google ships the emulator for
`linux_x64`, `darwin_x64`, `darwin_aarch64`, `windows_x64` only.

**Dead:** no KVM, no qemu, no emulator binary. (`linux-arm-tcg-boot.yml`,
`qemu-tcg-probe.yml` confirm the TCG detours refuse too.)

## Route B — macOS arm64 (native arm64 virtualization)

`macos-15` provisions Apple Silicon, but `hvf-probe.yml` reports
`HV_UNSUPPORTED`: the runners do not expose nested virtualization, so
Hypervisor.framework cannot start a guest. `macos-14` is not available on this
account. Intel macOS runners are retired and would face the same rule.

**Dead:** the host is arm64 and free, but nothing is allowed to virtualize on it.

## Route C — x86_64 Play image + ARM→x86 translation (`libndk_translation`)

This one gets furthest, and it is the route that proves the limit.

`x86-arm-translation-probe.yml`: the image boots in ~35 s, installs the
arm64-only APK, and the package reports exactly what we want:

```
primaryCpuAbi=arm64-v8a
ro.dalvik.vm.native_bridge=libndk_translation.so
I ndk_translation: Initialized NDK translation (aarch64), version 0.2.3
```

`x86-arm-launch2.yml` then launches `com.roblox.client/.startup.LauncherAliasMain`
and the activity genuinely starts (`wm_create_activity`, `am_proc_start`,
`wm_set_resumed_activity`), then dies:

```
dumpsys activity exit-info:
  process=com.roblox.client reason=5 (APP CRASH(NATIVE)) status=11
logcat -b crash:
  F libc: Fatal signal 11 (SIGSEGV), code 2 (SEGV_ACCERR),
          fault addr 0x768b2ac1b39c in tid 4522 (Main)
  #00 pc 000000000613739c  …/lib/arm64/libroblox.so
  #01 pc 00000000000ec9e5  /system/lib64/libndk_translation.so
      (ndk_translation::DoJavaVMTrampoline_GetEnv(void const*, …)+53)
```

Run `46912209234` on **Android 14** reproduces it to the byte:

```
  F libc: Fatal signal 11 (SIGSEGV), code 2 (SEGV_ACCERR),
          fault addr 0x7d1064f5839c in tid 4948 (Main)
  #00 pc 000000000613739c  …/lib/arm64/libroblox.so        LINE FOR LINE
  #01 pc 00000000001950b5  /system/lib64/libndk_translation.so
      (… DoJavaVMTrampoline_GetEnv+53)
```

Two different Android versions, **the same guest offset `+0x613739c`, the same
`+53` frame into the translator, and `fault_addr == pc` in both.** That
signature is a guest indirect jump into code the translator never converted —
Roblox builds its own native closures at runtime, so translated *mapped file*
code is not enough. It is a property of binary translation, not a tunable, and
not a defect in the mod (the crash is inside the ARM client's own code, reached
through the translator).

API 33 (`46912189508`) does not even install: that image ships no ARM
translation bridge —
`INSTALL_FAILED_NO_MATCHING_ABIS: … res=-113`.

**Dead:** the client executes, then faults in the translator.

Also noted: Roblox publishes `com.roblox.client-config.x86_64-22294.apk`, but the
mod is arm64-only, so an x86_64 client cannot carry the executor — irrelevant
even if the client would run.

## Route D — hosted real-device farms (Firebase Test Lab, BrowserStack, Device Farm)

Not usable here, for a reason that is independent of price: **they are
non-rooted.** A restored session means writing `/data/data/com.roblox.client`,
which needs root (or a debug build, which Roblox is not — `run-as` is refused).
Every run would stop at the login screen, and the login screen is the one thing
we ruled out automating (moving WebView layout, CAPTCHA).

**Dead:** cannot satisfy step 3.

## Conclusion

There is no GitHub-hosted, or affordable rented, Android runtime that is *both*
native arm64 *and* rootable. The pipeline as specified cannot be built.

What is still achievable is the actual goal behind it — **the log leaving the
phone by itself** — without any CI at all. Two candidate shapes:

1. **Push from the mod.** The executor already owns a working HTTP client (the
   platform's own `HttpURLConnection`, used by `httpget` / `http_request` through
   the captured `JavaVM`) and a logger that fsyncs to a file. An opt-in
   `robloxmod_logpush` flag with a collector URL would let the phone POST
   `robloxmod_crash.log` (full or appended tail) on a timer and at stop.
   Needs: a collector endpoint the user is willing to hold a token for.
2. **Make the log reachable without root.** It is already written to the first
   of five candidate dirs that exists (`/sdcard/Android/media/…`, `/sdcard`,
   `/sdcard/Download`, `/data/local/tmp`); the stage log's own `path:` header
   names where it went. If it lands under `/sdcard/Download`, a file manager (or
   MTP) is enough — no adb, no tarball.

Both are mod-side changes in `androidcore`, not CI work. The CI repo stays as
the record of a disproven route; `roblox-test.yml` (macOS) is not runnable and is
kept only as reference.
