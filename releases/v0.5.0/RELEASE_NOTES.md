# MyRune 0.5.0

**Android public preview · In-app model downloads**

Install `MyRune-0.5.0-arm64.apk` on Android 10 or newer with a 64-bit ARM operating system. This release uses the same signing key as the public 0.4.0 preview. Install it as an update to keep your local data.

## Start chatting

1. Open **Add a model** or **Manage models** and tap **Download** beside MARVIN-1 (1.32 GB).
2. Tap **Use model** when verification finishes. Chat runs offline.
3. For photos, download the matching 671 MB vision projector and tap **Use model** again.

The library also offers Qwen3.5 0.8B, its vision projector and MiniCPM5 2B. You can still import a compatible GGUF from your device.

## Network and storage

This version adds Android’s Internet permission for optional model downloads from Hugging Face. The host receives your IP address and the file request. Your chat stays on the device. Downloads wait for an unmetered connection by default. You can pause and resume them. Each file is checked against a pinned size and SHA-256 before installation.

## Verification

The release passed 19 Android unit tests, the R8 release build, signing checks and 16 KB alignment checks for the APK and eight native libraries. Physical-device download and upgrade tests are pending.

- Package `com.myrune.app` · version code 7 · 18,716,879 bytes
- APK SHA-256 `c70a0e2e0256a6a15e57df1c61601e212f9d1a41e36bdbcd68abb1d31940bd74`
- Signing certificate SHA-256 `0157930a12e416d3e670fbcff764e101f52aa8e55f43c19173799df67d3c8f3d`

[Setup and model library](https://github.com/mynkz3/myrune#model-library) · [Report an issue](https://github.com/mynkz3/myrune/issues)
