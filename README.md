<div align="center">

# 🤖 DeskBot AI

### Your interactive AI desktop companion for Windows

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Windows](https://img.shields.io/badge/Platform-Windows-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://www.microsoft.com/windows)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](#license)
[![Tkinter](https://img.shields.io/badge/GUI-Tkinter-FF6F00?style=for-the-badge)](https://docs.python.org/3/library/tkinter.html)

**A customizable desktop pet that chats, speaks, watches context, and helps manage your Windows workflow.**

[Features](#-features) • [Installation](#-installation) • [Usage](#-usage) • [AI Setup](#-optional-ai-setup) • [Controls](#-controls)

</div>

---

## ✨ Meet BIT-01

> **BIT-01 is more than a desktop pet—it is a playful, context-aware Windows assistant.**

DeskBot AI combines an animated Tkinter companion with desktop automation, offline voice, system monitoring, and optional AI-powered conversations. Choose from multiple species, themes, accessories, movement modes, and interactive activities.

<div align="center">

```text
       .-~~~~~~~~-.      
     /  BIT-01 AI  \
    |  ●         ●  |
    |       ◡       |
     \  11:45 AM  /
       `~~~~~~~~~`
```

</div>

---

## 🚀 Features

<table>
<tr>
<td width="50%" valign="top">

### 🐾 Interactive Companion

- 14 selectable companion species
- 12 visual color themes
- 8 wearable accessories
- Animated reactions, hunger, XP, levels, and personalities
- Drag, flinging, roaming, taskbar, and cursor-follow movement

</td>
<td width="50%" valign="top">

### 🧠 Desktop Intelligence

- Context-aware suggestions
- Active window and application detection
- CPU, RAM, battery, and process monitoring
- Typing activity tracking
- Work, browser, and coding-session notifications

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🗣️ Voice & Audio

- Offline text-to-speech with `pyttsx3`
- Adjustable speaking speed
- Voice-on-demand controls
- Read clipboard text aloud
- Optional mute mode

</td>
<td width="50%" valign="top">

### 🤖 AI Assistant

- OpenAI-compatible API support
- Local Ollama integration
- Offline command assistant fallback
- Desktop action tags
- Persistent chat history

</td>
</tr>
</table>

### 🖥️ What it can control

- Open applications, folders, files, and websites
- Launch and switch Chrome profiles
- Write text and open content in Notepad
- Search files and Windows shortcuts
- Check system, network, disk, and process status
- Take screenshots and type text
- Adjust volume or control media playback
- Lock, sleep, restart, or shut down the PC—with confirmation

### 🎮 Built-in activities

| Activity | Description |
|---|---|
| Laser Chase | Chase a moving laser around the screen |
| Rock-Paper-Scissors | Play against your desktop companion |
| 8-Ball Fortune | Receive playful randomized predictions |
| Focus Timer | Start 15- or 25-minute focus sessions |
| Backflip | Trigger a celebratory animation |
| Dance Party | Activate a short dance mode |
| Play Dead | Trigger a dramatic reaction |

---

## 🧱 Project Structure

```text
deskbot-ai/
├── pet.py             # Main application, UI, AI brain, automation, and companion logic
├── Start Pet.vbs      # Silent Windows launcher
├── requirements.txt   # Python dependencies
├── .gitignore         # Local database and cache exclusions
└── README.md          # Project documentation
```

The application stores settings, memories, and usage data locally in a generated `data/` directory.

---

## ⚙️ Installation

### 1. Clone the repository

```powershell
git clone https://github.com/Abu-Bakar-Rakib/deskbot-ai.git
cd deskbot-ai
```

### 2. Install dependencies

```powershell
pip install -r requirements.txt
```

### 3. Launch DeskBot

```powershell
python pet.py
```

Or double-click:

```text
Start Pet.vbs
```

The VBS launcher starts `pet.py` using `pythonw.exe` with no visible console window.

> [!IMPORTANT]
> DeskBot AI is designed for Windows. Some features rely on Windows APIs and desktop applications.

---

## 🎮 Controls

| Action | Control |
|---|---|
| Pet / interact | Left-click |
| Open Assistant | Double-left-click |
| Open menu | Right-click |
| Drag companion | Hold left-click and move |
| Stop chaos mode | Type `sit boy` anywhere |

### 🖱️ Menu options

The right-click menu provides access to:

- Voice and proactive suggestions
- Snacks, games, and focus timers
- Accessories and visual themes
- Pet species and movement modes
- AI and voice setup
- Profile, stats, and file recovery
- Startup and tray settings
- Quit options

---

## 🤖 Optional AI Setup

DeskBot can operate in offline mode, or connect to:

- An OpenAI-compatible API
- A local Ollama server

Right-click the companion and open:

```text
Desktop Assistant → AI & Voice Setup
```

### Ollama

Run Ollama locally with an OpenAI-compatible endpoint:

```text
http://localhost:11434/v1
```

Provider values supported by the assistant configuration include:

| Provider | Behavior |
|---|---|
| `openai` | Uses an API key and OpenAI-compatible endpoint |
| `ollama` | Uses the local Ollama endpoint |
| `offline` | Disables AI requests and uses local commands |

Settings are stored locally in the app's SQLite database.

---

## 💬 Example commands

```text
open chrome
open downloads
open gmail in chrome
open claude in profile work
open visual studio code

write hello world
write to todo.txt: Buy groceries
open notepad and write meeting notes

type your message here
system status
battery
network
processes
screenshot

volume up
volume down
mute
play
pause
next track

focus 25
find report.pdf
close chrome
lock laptop
read clipboard

suggest
chrome profiles
use chrome work
```

Desktop automation is also available through natural-language responses from the optional AI provider.

---

## 🔐 Safety Notes

Some commands can affect your system or files, including power actions, app closure, file changes, and desktop movement.

- Power actions require confirmation
- Protected Windows processes are excluded from force-close actions
- Chaos mode avoids moving files outside the desktop in safe mode
- File recovery tools and a local SQLite manifest help track moved items

Please review automation commands before enabling AI actions.

---
## 🛠️ Tech Stack

- **Language:** Python 3
- **GUI:** Tkinter
- **Speech:** `pyttsx3`
- **Input & system monitoring:** `pynput`, `psutil`, `pywin32`
- **AI:** OpenAI-compatible API or Ollama
- **Storage:** SQLite
- **System tray:** `pystray`
- **Images:** Pillow
- **Windows launcher:** VBScript

---

## 👤 Author

Created by **Abu-Bakar-Rakib**

- GitHub: [@Abu-Bakar-Rakib](https://github.com/Abu-Bakar-Rakib)
- Project: [deskbot-ai](https://github.com/Abu-Bakar-Rakib/deskbot-ai)

---

## 📄 License

No license file is currently included in this repository.

If you plan to distribute or reuse this project, add an appropriate `LICENSE` file or update this section with the chosen license.

---

<div align="center">

**Built for the Windows desktop. Designed to be a little more alive.**

⭐ If you enjoy DeskBot AI, consider starring the repository!

</div>
