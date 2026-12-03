# BIT-01 — Desktop Pet & Windows Laptop Agent

An interactive, voice-enabled Windows desktop companion and laptop assistant built with Python and Tkinter, featuring the **BIT-01 Cyber-AI Robot** design, text-to-speech voice-over, proactive context-aware suggestions, and full laptop automation.

**Creator:** Abu Bakar Rakib

---

## Features

- **BIT-01 Cyber-AI Robot Companion** (default) + 14 other unlockable/selectable species, 12 color themes, and 8 wearable accessories.
- **Voice-Over-Text (TTS):** Non-blocking offline speech using `pyttsx3`, with adjustable speed, mute/unmute toggle, and **Read Clipboard Aloud**.
- **Proactive Suggestions:** Monitors active window title, CPU/RAM/battery, time of day, and typing activity to offer timely tips.
- **Active Chrome Profile Routing:** Automatically detects your currently/last-used Chrome profile from Chrome's `Local State` so commands like `open gmail`, `open claude`, or `open chatgpt` open in the right logged-in Chrome profile.
- **Full Laptop Agent Controls (Works Offline):**
  - **Open Anything:** `open chrome`, `open folder`, `open downloads`, `open vscode`, `open gmail`, `open claude`, `open chatgpt`, `open <site> in <profile>`, or any local path / Start Menu app.
  - **Write & Type:** `write: <text>`, `open notepad and write <text>`, `write to todo.txt: <text>`, `type <text>`.
  - **System & Diagnostics:** `system status`, `disk`, `network`, `processes`, `screenshot`, `find <filename>`, `close <app>`.
  - **Audio, Media & Power:** `volume up`, `volume down`, `mute`, `play`, `pause`, `next track`, `previous track`, `minimize all`, `lock laptop`, and confirmation-guarded `sleep laptop` / `restart laptop` / `shutdown laptop`.
- **Optional AI Brain:** Connect an OpenAI-compatible API key or local **Ollama** (`http://localhost:11434/v1`) via **⚙️ Setup** for natural-language Q&A, AI writing, and automated action execution.
- **Pet Modes & Mini-Games:** Drag-and-fling physics, Free Roam / Follow Cursor / Taskbar modes, Focus Timer, Laser Chase, Rock-Paper-Scissors, 8-Ball Fortune, Backflip, Dance Party, and System Tray integration.

---

## Project Structure

```text
pet agent/
├── pet.py             # Main desktop pet & laptop agent application
├── Start Pet.vbs      # Windowless Windows launcher
├── requirements.txt   # Python dependencies
├── README.md          # Project documentation
└── data/              # Local SQLite database (pet.db), manifest, and drafts
```

---

## Installation & Running

1. **Install dependencies:**
   ```powershell
   pip install -r requirements.txt
   ```

2. **Run the agent:**
   ```powershell
   python pet.py
   ```
   Or double-click **`Start Pet.vbs`** to launch silently in the background.

---

## Quick Controls

- **Click:** Pat / interact with BIT-01
- **Double-Click:** Open the **Desktop Assistant** chat & command window
- **Right-Click:** Open the full menu (Assistant, Snack Cafe, Games, Wardrobe, Movement, Species, Color Themes, Profile, System Tray, Autostart)
- **Kill Switch:** Type `sit boy` anywhere to pause chaos mode if triggered
