# Starling Legacy — Android 7.1 / ARMv7

Base: upstream v0.9.0 (`ff303502a4f7982551a0e0d3622d9268efe9e829`).

## Experiment 1
- API 25 for APK manifest, D8 and NDK target; SDK 36 and NDK r28c remain pinned.
- ARMv7 only in Android CI; isolated Dev package, no release publishing.
- Rust audio disabled via `--no-default-features`; phone and controller vibration are no-ops.
- Pointer capture guarded on API < 26; touch controls unchanged.
- GLES and Vulkan backend code unchanged; ARMv7 manifest does not require Vulkan.

## Validation (pending)
- CI compile/link, APK packaging/signature, API 25 and ARMv7 inspection.
- Physical SM-J500M boot / logcat, launcher, GLES initialization, prepared resources, world loading.
- Java 25 runtime compatibility not established; local import of legally prepared resources is the fallback.
- No performance, audio, vibration or physical compatibility claim until tested.
