# MyRune 0.4.0

**First public Android preview**

MyRune brings local chat, reasoning, vision and practical offline tools to ARM64 Android phones. This is the first build signed with the MyRune production certificate.

## Highlights

- Refined Moss & Obsidian theme, custom animated landscape, redesigned chat, model library, history, settings and memory screens.
- Think control in the composer with bounded reasoning for compatible models.
- Attachment menu for photos, documents and reusable skills, plus optional on-device dictation.
- Streaming Markdown, code and JSON export, searchable chat history, temporary chats and local tool approval.
- Up to 32K context with memory-aware model loading and CPU-optimized llama.cpp inference.

## Install and start chatting

Download `MyRune-0.4.0-arm64.apk` from the assets, install it on an ARM64 phone running Android 10 or newer, and import a compatible GGUF in **Manage models**. The APK contains the runtime; model weights are separate. See the [model library and setup instructions](https://github.com/mynkz3/myrune#model-library).

If you installed an earlier development-signed MyRune build, export your chats and retain copies of the models before removing that build. Android requires a fresh installation when the signing identity changes. Future public builds can update this installation using the same release key.

## Build verification

| Check | Result |
| --- | --- |
| Rust harness automated tests | 19 passed |
| Android unit tests | 18 passed |
| ARM64 release build with R8 | Passed |
| Native ELF 16 KB load-segment alignment | Passed |
| APK 16 KB alignment | Passed |
| Production signing certificate | Verified |
| Android INTERNET permission | Absent |
| Physical-device verification of this release | Pending |

## Artifact integrity

| Property | Value |
| --- | --- |
| Package | `com.myrune.app` |
| Version | 0.4.0 (6) |
| APK size | 18,569,423 bytes |
| SHA-256 | `63394131e3de9045ab0ffb90f38141b3a46cdc94403f8af36c3cbae241fdee78` |
| APK certificate SHA-256 | `0157930a12e416d3e670fbcff764e101f52aa8e55f43c19173799df67d3c8f3d` |

The release also includes a downloadable checksum file and the collected third-party notices. Please report reproducible compatibility issues through [GitHub Issues](https://github.com/mynkz3/myrune/issues).
