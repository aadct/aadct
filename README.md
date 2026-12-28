# aadct

Building small, verifiable systems tools, reproducible benchmarks, and VelaOS watchface tooling.

## Selected Projects

| Project | Stack | What it does |
|---|---|---|
| [vela-band-facekit](https://github.com/aadct/vela-band-facekit) | Python, LVGL/Lua | Unofficial clean-room `5A A5 34 12` watchface compiler, format specification, and Aero HP watchface for Xiaomi Smart Band 9/10/11 (VelaOS). |
| [comp-guard](https://github.com/aadct/comp-guard) | Python | Offline, zero-LLM-API differential verifier and silent-error-loss fuzzer for CLI output compressors (e.g. `rtk`). |
| [syscallseal](https://github.com/aadct/syscallseal) | C, Python, Linux | Rootless Landlock + `seccomp-unotify` capability manifests, `v1 -> v2` diffs, and pause-on-escalation wrapper for npm/PyPI install scripts. |
| [switchyard](https://github.com/aadct/switchyard) | Blood 0.0.25, HTML | Loopback TCP/HTTP chaos proxy with a live railway-interlocking web panel ([demo](https://aadct.github.io/switchyard/)). Pre-alpha, local-dev only, no TLS. |
| [qr2953](https://github.com/aadct/qr2953) | Blood 0.0.25, Rust, Zig, WASM | Reproducible freestanding WebAssembly size & speed benchmark targeting the 2,953-byte QR v40-L limit ([demo](https://aadct.github.io/qr2953/)). |
| [android_transcribe_app](https://github.com/aadct/android_transcribe_app) | Rust, Java, `transcribe.cpp` | Offline Android voice keyboard, live subtitles & synced word-seek recorder with `GigaAM-v4 E2E` (RU/EN), ~10 MB APK, zero `INTERNET` permission (`MIT`). |
| [pdf-scan-cleaner](https://github.com/aadct/pdf-scan-cleaner) | Python, OpenCV | MIT-licensed CLI to whiten scanned PDFs and remove colored pen/pencil marks. |
| [cicada3301-lp2-exclusions](https://github.com/aadct/cicada3301-lp2-exclusions) | Python | Reproducible LP2 exclusion sweeps and negative/exploratory results submitted to community research ledgers. |

## Open-Source Contributions & Research

- **[Comfy-Org/comfy-cli#1388](https://github.com/Comfy-Org/comfy-cli/pull/1388)** — `fix(workflow): reject path key on target-bearing apply specs (#1358)`
- **[rtk-ai/rtk#5631](https://github.com/rtk-ai/rtk/issues/5631)** — `rtk jest drops suite-level setup errors` (found with `comp-guard`)
- **[Dukotah/cicada3301](https://github.com/Dukotah/cicada3301)** — LP2 exclusion & replication runs recorded in `CROSS-LEDGER.md` ([#74](https://github.com/Dukotah/cicada3301/issues/74), [#75](https://github.com/Dukotah/cicada3301/issues/75), [#76](https://github.com/Dukotah/cicada3301/issues/76), [PR #80](https://github.com/Dukotah/cicada3301/pull/80))

## Writing

- [SyscallSeal on dev.to](https://dev.to/aadct/rootless-landlock-seccomp-unotify-capability-diffs-for-npmpip-install-scripts-syscallseal-4fnl)
