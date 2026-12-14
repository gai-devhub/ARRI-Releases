# ARRI — Autonomous Responsive Reasoning Intelligence

**Local-first, voice-controlled personal AI assistant for macOS, Windows, and Linux.**

ARRI runs 100% locally on your computer — your conversations, memory, and files stay private on your device.

---

## Download

Get the latest installer from the [**Releases page**](https://github.com/gai-devhub/ARRI-Releases/releases/latest):

| Platform | Installer | Install Instructions |
|---|---|---|
| **macOS** (Apple Silicon) | `ARRI-*-macos-arm64.dmg` | Open the `.dmg` and drag **ARRI.app** into **Applications**. |
| **Windows** (64-bit) | `ARRI_*_x64-setup.exe` or `.msi` | Run the installer and launch **ARRI** from the Start Menu. |
| **Linux** (x86_64) | `ARRI_*_amd64.AppImage` or `.deb` | `chmod +x ARRI*.AppImage && ./ARRI*.AppImage` (or `sudo dpkg -i ARRI*.deb`). |

---

## First-Launch Setup

1. **Local LLM Runtime**: Install [Ollama](https://ollama.com/download) and pull the default local model:
   ```bash
   ollama pull qwen2.5:1.5b
   ```
2. **Launch ARRI**: On first launch, ARRI automatically downloads the lightweight local speech recognition and voice synthesis models into your private user data folder:
   - **macOS**: `~/Library/Application Support/ARRI`
   - **Windows**: `%LOCALAPPDATA%\ARRI`
   - **Linux**: `~/.local/share/arri`
3. After first-launch model download completes, ARRI works **100% offline**.

> **macOS first-launch note (if ad-hoc signed):** If macOS says ARRI is from an unidentified developer, right-click `ARRI.app` in Applications and choose **Open** once.

---

## Privacy & Data Isolation

- Every installation stores its own settings, memory, and SQLite database strictly on your computer.
- No conversation data is sent to external servers.

## Issues & Feedback

Found a bug or have a feature request? Open an issue in the **Issues** tab above.
