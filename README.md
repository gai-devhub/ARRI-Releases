<p align="center">
  <img src="assets/arri-logo.png" alt="ARRI Logo" width="128" />
</p>

<h1 align="center">ARRI</h1>

<p align="center">
  <strong>Autonomous Responsive Reasoning Intelligence</strong><br />
  Private, local-first voice &amp; desktop AI assistant for macOS, Windows, and Linux.
</p>

<p align="center">
  <a href="https://github.com/gai-devhub/ARRI-Releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/gai-devhub/ARRI-Releases?style=for-the-badge&color=1f6feb&label=Latest%20Release" alt="Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/macOS-Apple%20Silicon-0f172a?style=for-the-badge&logo=apple&logoColor=white" alt="macOS Apple Silicon" />
  <img src="https://img.shields.io/badge/Windows-64--bit-0f172a?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 64-bit" />
  <img src="https://img.shields.io/badge/Linux-x86__64-0f172a?style=for-the-badge&logo=linux&logoColor=white" alt="Linux x86_64" />
  <img src="https://img.shields.io/badge/Privacy-100%25%20Local-16a34a?style=for-the-badge" alt="100% Local" />
</p>

---

## Download

Choose the installer for your operating system (or browse all versions on the [**Releases page**](https://github.com/gai-devhub/ARRI-Releases/releases)):

| Platform | Direct Download | How to Install |
| :--- | :--- | :--- |
| **macOS** *(Apple Silicon)* | [**Download `.dmg`**](https://github.com/gai-devhub/ARRI-Releases/releases/latest/download/ARRI-0.1.0-macos-arm64.dmg) | Open the `.dmg` and drag **ARRI.app** into **Applications**. |
| **Windows** *(64-bit)* | [**Download `.exe`**](https://github.com/gai-devhub/ARRI-Releases/releases/latest/download/ARRI_0.1.0_x64-setup.exe) · [**`.msi`**](https://github.com/gai-devhub/ARRI-Releases/releases/latest/download/ARRI_0.1.0_x64_en-US.msi) | Run the installer and launch **ARRI** from the Start Menu. |
| **Linux** *(x86_64)* | [**Download `.AppImage`**](https://github.com/gai-devhub/ARRI-Releases/releases/latest/download/ARRI_0.1.0_amd64.AppImage) · [**`.deb`**](https://github.com/gai-devhub/ARRI-Releases/releases/latest/download/ARRI_0.1.0_amd64.deb) | `chmod +x ARRI*.AppImage && ./ARRI*.AppImage` or `sudo dpkg -i ARRI*.deb`. |

> **First-launch note:**
> - **macOS**: If macOS mentions an unidentified developer, right-click **ARRI.app** in Applications and choose **Open** once.
> - **Windows**: If SmartScreen appears, click **More info → Run anyway**.

---

## Highlights

- **Voice-First Floating Dock** — Always-ready minimal floating pill with live voice waveform, wake-word detection (*"ARRI"*), hands-free mode, and customizable dock themes (*Classic*, *Blue*, *Silver*).
- **100% Local & Private** — Runs speech recognition (`whisper.cpp`), local LLM reasoning (`Ollama`), speech synthesis (`Piper TTS`), and persistent memory (`SQLite`) directly on your machine.
- **Real Desktop Automation** — Open, switch, or silently quit apps, control Spotify playback & playlists, pick between multiple Chrome/Brave browser profiles, create folders & files, and open chats.
- **Natural Web Research** — Search online when connected while keeping all reasoning local, with clean human-style spoken summaries.
- **Granular Permission Controls** — Configure per-tool `Auto`, `Ask`, or `Deny` policies and an instant Emergency Stop right inside ARRI Control Center.

---

## Quick Setup

1. **Install [Ollama](https://ollama.com/download)** and pull the recommended local reasoning model:
   ```bash
   ollama pull qwen2.5:7b
   ```
   *(On 8 GB RAM machines, you can use `ollama pull qwen2.5:3b` for lighter memory usage.)*
2. **Launch ARRI** — On first launch, ARRI automatically downloads its local speech recognition and voice synthesis models into your private per-user folder:
   - **macOS**: `~/Library/Application Support/ARRI`
   - **Windows**: `%LOCALAPPDATA%\ARRI`
   - **Linux**: `~/.local/share/arri`
3. Once initial setup finishes, ARRI works **100% offline** and starts automatically when you log in (toggleable anytime in Settings).

---

## System Requirements

| Requirement | Minimum | Recommended |
| :--- | :--- | :--- |
| **Operating System** | macOS 14+ (Apple Silicon), Windows 10/11 (64-bit), Ubuntu 22.04+ | Latest OS release |
| **Memory (RAM)** | 8 GB *(with `qwen2.5:3b`)* | 16 GB+ *(with `qwen2.5:7b`)* |
| **Storage** | 4 GB free | 8 GB+ free |

---

## Privacy & Data Isolation

- Every installation keeps its own settings, conversation history, memory, and SQLite database strictly on the user's computer.
- No telemetry, no account sign-in, and no conversation data sent to external servers.

## Support & Feedback

Found a bug or have a feature request? Please open an issue in the [**Issues**](https://github.com/gai-devhub/ARRI-Releases/issues) tab.
