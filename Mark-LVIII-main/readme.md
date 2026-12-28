# DOOM — Mark LVIII Desktop AI Assistant

A cross-platform, real-time voice AI assistant for **Windows, macOS, and Linux** — customized from **Mark LVIII** to run with a fixed **DOOM** identity, maximized command-center HUD, and **`"Hey Doom"`** wake-word configuration.

> **Attribution & License:** Based on [Mark LVIII by FatihMakes](https://github.com/FatihMakes/Mark-LVIII) (with previous modifications by Darshh Gupta), licensed under **[CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)** (personal / non-commercial use only). See `LICENSE` for full terms.

---

## ✨ Key Features

- **Real-Time Voice (Hybrid Engine)**
  - **Gemini Live (Cloud):** Bidirectional native audio streaming (16 kHz in / 24 kHz out) with tool calling and a model fallback ladder.
  - **100% Local Pipeline (Offline / Private):** Swap cleanly to `faster-whisper` (STT), Ollama / LM Studio / any OpenAI `/v1`-compatible LLM, and Piper neural voices or OS TTS (`SAPI` / `say` / `espeak-ng`).
- **Command-Center PyQt6 HUD**
  - Opens **maximized** on launch with header `DOOM / MARK LVIII`.
  - Live **SYSTEMS** ring gauges (CPU, RAM, GPU, system disk), **NETWORK** sparkline, **WINDOWS** switcher (Windows), **STATUS**, **TASKS / ROUTINES**, **COMMUNICATIONS** log, and **COMMAND** input with drag-and-drop files.
  - Switchable centrepiece (**Arc Core**, **3D Gyro Reactor Core**, or **Face**) and live **Appearance** panel (colours, backdrop patterns, motion, glow, panel glass, parallax, scanlines).
- **System & Window Automation (`24` bundled action modules)**
  - Target windows **by app name** (minimise, maximise, restore, snap left/right, move across monitors, per-app volume, focus) — verified back from the OS and guarded against closing DOOM or its own terminal.
  - Smart app launcher matching installed programs across languages, polite `WM_CLOSE` shutdown, browser automation (Playwright), screen/webcam vision, file processing, real weather (MET Norway + OpenStreetMap), web search, HUD video player, and live coding assistant (`dev_agent`).
- **Background Tasks & Deep Research**
  - Checkpointed multi-step task engine that survives restarts, driven by Markdown agent definitions in `agents/` (`general.md`, `researcher.md`).
  - Deep research reads full pages, verifies quotes in code, and writes cited Markdown reports to `reports/`.
  - Pause, resume, re-steer, finish early, or cancel tasks by voice or from the HUD.
- **Routines, Memory, Remote Dashboard & Plugins**
  - Unified **routines** engine (startup briefing, check-ins, news watch, reminders, recurring rules) with **quiet hours**.
  - Local **persistent memory** with instant `recall_memory` lookup.
  - Built-in **TLS phone dashboard** (`dashboard/`) with token authentication and QR pairing.
  - Drop-in **plugin loader** (`plugins/`) supporting camera-based extensions (Face Lock with salted PBKDF2 PIN, Gesture Control, Holo Desk) using ONNX models in `models/`.

---

## 🛠️ Modifications in This Build

Compared to the upstream Mark LVIII base:
- Locked assistant identity to **`DOOM`** across config, system prompts, HUD, logs, widgets, and remote sync (name field is read-only in the Customize overlay while user name, voice, and theme remain customizable).
- Updated wake-word module ([core/wake_word.py](core/wake_word.py)) to target **`"Hey Doom"`** (`hey_doom`) and load a custom local model from `models/wake/hey_doom.onnx` (or `.tflite`) without failing on missing pretrained downloads.
- Changed startup display in [ui.py](ui.py) from `show()` to `showMaximized()`.
- Simplified the app header subtitle in [gui/window.py](gui/window.py) to `MARK LVIII`.
- Cleared the hardcoded creator fallback URL in [core/weather_met.py](core/weather_met.py) and replaced example names in prompts/comments.
- Fixed inline comments in `.gitignore` so secret files (`config/api_keys.json`, TLS certs, tokens, WhatsApp sessions) and runtime state (`memory/routines.json`) are properly ignored by Git.

---

## ⚡ Quick Start

```bash
cd Mark-LVIII-main
python setup.py
python main.py
```

1. On first launch, the **`INITIALISATION REQUIRED`** overlay appears.
2. Paste your **Gemini API key** (or click **`NO KEY — USE A LOCAL MODEL`** to configure a local pipeline).
3. Confirm your OS and click **`▸ INITIALISE SYSTEMS`**.

Your settings are saved locally to `config/api_keys.json` (git-ignored).

### Optional: `"Hey Doom"` Wake Word
`openwakeword` does not ship a pretrained `hey_doom` model. To enable offline **`"Hey Doom"`** detection:
1. Train or obtain a compatible `hey_doom.onnx` (or `.tflite`) wake-word model.
2. Place it at `models/wake/hey_doom.onnx`.
3. Enable **WAKE WORD** from **Controls** in the dock.

Until a model file is present, DOOM notifies you cleanly and listens normally / responds to **WAKE NOW**.

---

## 🗂️ Project Structure

```text
Mark-LVIII-main/          # 128 Python modules total
├── main.py               # Asyncio voice loop, Gemini Live session, audio I/O, tool dispatch
├── ui.py                 # JarvisUI entry point & window launch (maximized)
├── setup.py              # OS-aware dependency installer
├── AGENTS.md             # Contributor & coding-agent rules
├── actions/              # 24 bundled skills (window_control, open_app, web_search, dev_agent, ...)
├── core/                 # 68 core modules (tasks, routines, wake_word, gemini, cloud, avatar, ...)
├── gui/                  # 12 PyQt6 HUD modules (window, hud, look, reactor, overlays, widgets, ...)
├── providers/            # 12 optional local/hosted provider modules (Whisper, Ollama, Piper, ...)
├── dashboard/            # 2 modules + static assets for the local TLS phone dashboard
├── memory/               # 3 modules for config & persistent local memory
├── agents/               # Markdown agent specs (general.md, researcher.md)
├── plugins/              # Drop-in plugin folder & _template.py
├── models/               # Bundled ONNX models (YuNet, SFace, MediaPipe Palm & Handpose)
├── locales/              # Localization strings
└── config/               # App icon & local api_keys.json (git-ignored)
```

---

## 📋 Requirements

- **OS:** Windows 10/11, macOS, or Linux (`X11` required for window/input automation on Linux)
- **Python:** 3.11, 3.12, or 3.13
- **Hardware:** Microphone & speakers (GPU is **not** required; webcam optional for camera plugins)
- **API Key:** Free [Gemini API key](https://aistudio.google.com/app/apikey) (optional if using a fully local pipeline)

---

## 🔒 Privacy & Secrets

All credentials, TLS certificates, OAuth tokens, and personal memory files are stored locally and ignored by `.gitignore`:
- `config/api_keys.json` — API keys and app settings
- `config/certs/` — dashboard TLS private key & cert
- `config/whatsapp_web/` — linked WhatsApp session
- `memory/long_term.json`, `memory/routines.json`, `memory/*.db` — local memory & runtime state

---

## ⚠️ License & Attribution

This project is shared for **personal and non-commercial use only** under **[Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/)**.

- Original project: [Mark LVIII by FatihMakes](https://github.com/FatihMakes/Mark-LVIII)
- Prior modifications: Darshh Gupta
- Changes in this fork are documented in **Modifications in This Build** above.
