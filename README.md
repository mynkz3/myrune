<p align="center">
  <img src="assets/myrune.svg" width="104" alt="MyRune mark">
</p>

<h1 align="center">MyRune</h1>

<p align="center"><strong>My device. My intelligence.</strong></p>

<p align="center">
  A private, on-device AI assistant for Android.<br>
  Chat, think, work with documents and photos, and use practical offline tools.
</p>

<p align="center">
  <a href="https://myrune.pages.dev/">Website</a> &nbsp;·&nbsp;
  <a href="https://github.com/mynkz3/myrune/releases/tag/v0.5.1">Download for Android</a> &nbsp;·&nbsp;
  <a href="https://github.com/mynkz3/myrune/issues">Feedback</a>
</p>

---

## Get MyRune

MyRune runs compatible GGUF language models directly on your Android device. Once you have installed the app and a model, chat works without an internet connection or an account.

**[Download MyRune 0.5.1 for Android](https://github.com/mynkz3/myrune/releases/download/v0.5.1/MyRune-0.5.1-arm64.apk)** · Build 8 · 18.7 MB · Public preview · [Release notes](https://github.com/mynkz3/myrune/releases/tag/v0.5.1)

This preview passed desktop automated tests and packaging checks. Physical-device testing of this version is pending. Install over the public 0.4.0 or 0.5.0 build to keep your chats and models. If you're upgrading from a development-signed build, export chats and preserve your model downloads first. Android cannot update a development-signed build with the public signing key.

| Requirement | Details |
| --- | --- |
| Android | Android 10 (API 29) or later |
| Processor | ARM64 (`arm64-v8a`) |
| Memory | Depends on the model, context and available device RAM. An 8 GB phone is a useful starting point. |
| Storage | App is approximately 19 MB. Models and optional vision projectors require additional storage. |
| Context | Up to 32,768 tokens, subject to model support and available RAM. |
| Network | Chat runs offline. Optional in-app downloads use Hugging Face over HTTPS. Local import works offline. |

### Install in three steps

1. Open [Releases](https://github.com/mynkz3/myrune/releases), download the signed ARM64 APK and open it using Android's package installer. Android may ask you to allow installation from your browser or file manager.
2. Tap **Add a model** or open **Select model → Manage models**. Tap **Download** beside **MARVIN-1** (1.32 GB). You can pause and resume the download. The app checks each file’s SHA-256 before installing it.
3. Tap **Use model** to start chatting. For photos, also download the matching vision projector and select **Use model** again.

Downloads wait for an unmetered network by default. To use mobile data, disable **Unmetered downloads only** in Settings before starting. For queued downloads, pause and resume after changing the setting.

For offline setup, transfer a compatible GGUF by USB or use the links below. Choose **Import GGUF from device** in the model library. Allow space for both the original file and the copy in MyRune’s private storage.

## Designed for everyday use

| | What you can do |
| --- | --- |
| **Chat** | Write messages, get explanations, brainstorm and continue previous conversations. |
| **Think** | Give compatible models additional reasoning time, within a configurable token budget. |
| **Photos and documents** | Ask about photos with a matching vision projector. Attach supported text, JSON and CSV files. |
| **Offline tools** | Calculate, convert units and time zones, analyze CSV data, and work with local notes. Approve sensitive note changes. |
| **Personal memory** | Save useful facts locally, revisit searchable chat history, branch conversations and switch models. |
| **Export and privacy** | Export chats as Markdown, save structured JSON, and use temporary chats without persistent history. |
| **Voice and skills** | Use offline dictation and read-aloud where your device supports them. Apply or import reusable prompt skills. |

## Model library

Choose a model that fits your phone and your task. Models are distributed separately from the APK.

| Model | Approximate size | Suggested use |
| --- | ---: | --- |
| [MARVIN-1 · Q4_K_M](https://huggingface.co/mynkz3/marvin-1/resolve/daf669c0b394f17b416acede78829f6b18afd736/MARVIN-1-Q4_K_M.gguf?download=true) | 1.32 GB | Our fine-tuned everyday assistant. |
| [Qwen3.5-0.8B · Q8_0](https://huggingface.co/ggml-org/Qwen3.5-0.8B-GGUF/blob/1c0b5292de5ccd62235595d1557c0d70d46c3d9d/Qwen3.5-0.8B-Q8_0.gguf) | 834 MB | A compact starting point for chat and simple tasks. |
| [MiniCPM5-2B · Q4_K_M](https://huggingface.co/openbmb/MiniCPM5-2B-GGUF/blob/8ad02b786ab81e33d465e1c80562640c55ab2877/MiniCPM5-2B-Q4_K_M.gguf) | 1.56 GB | A larger local chat model to try for writing and explanations. |
| Custom GGUF | Varies | Bring compatible decoder-only models from sources you trust. |

For photo questions with MARVIN-1, import its [matching 671 MB vision projector](https://huggingface.co/mynkz3/marvin-1/resolve/daf669c0b394f17b416acede78829f6b18afd736/mmproj-MARVIN-1-Q4_K_M.gguf?download=true). Keep the filenames `MARVIN-1-Q4_K_M.gguf` and `mmproj-MARVIN-1-Q4_K_M.gguf` unchanged. Find the [MARVIN-1 model card, license and checksums](https://huggingface.co/mynkz3/marvin-1) on Hugging Face.

For photo questions with Qwen3.5-0.8B, also import its [matching 116 MB vision projector](https://huggingface.co/ggml-org/Qwen3.5-0.8B-GGUF/blob/1c0b5292de5ccd62235595d1557c0d70d46c3d9d/mmproj-Qwen3.5-0.8B-Q8_0.gguf). Keep the matching names `Qwen3.5-0.8B-Q8_0.gguf` and `mmproj-Qwen3.5-0.8B-Q8_0.gguf`.

Model support, speed and quality depend on the architecture, quantization and device. Review each model's license and verify important information from AI responses.

## Built for the phone

MyRune uses a native Android interface, a Rust agent harness and a Rust inference engine powered by llama.cpp and GGML.

```mermaid
flowchart LR
    A["Android · Compose"] <--> B["Rust agent harness"]
    B <--> C["Rust inference engine"]
    C <--> D["llama.cpp · GGML"]
    D <--> E["Local GGUF weights"]
    B <--> F["Local SQLite"]
```

The runtime uses separate prefill and decode threadpools, memory-aware context limits, quantized KV caches and CPU-optimized ARM64 kernels. The harness manages chat templates, tool permissions, context compaction and durable conversation history. The public build uses the CPU backend.

## Your data

The app runs inference entirely on the phone. If you start a model download, Hugging Face and its delivery network receive the file request and your IP address. Download requests contain no chat content. Chat history and imported model files are stored on your device. Temporary chats use an in-memory session and disable persistent tools. Optional share and export actions are initiated by you.

Read our [privacy information and setup guides](https://myrune.pages.dev/).

## Releases and feedback

Download APKs only from [this official repository](https://github.com/mynkz3/myrune/releases). Published releases include a SHA-256 checksum and APK signing certificate fingerprint. Verify the checksum against the downloaded file if you are checking its integrity.

For example, in PowerShell, run the following.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\MyRune-0.5.1-arm64.apk
```

Compare the result with [the published checksum](releases/v0.5.1/SHA256SUMS.txt). Android also verifies the signing certificate when installing updates. The [production certificate fingerprint](RELEASE_SIGNER_SHA256.txt) is available for independent signature verification using Android SDK Build Tools.

For bug reports, include your Android version, phone model, MyRune version and build number from **Settings**, and the GGUF filename. Please avoid sharing private conversations, documents or photos in public issues.

This repository is the public distribution home for MyRune. The application, engine and harness development repositories are maintained privately. See [third-party notices](THIRD_PARTY_NOTICES.md) for credits and license information.
