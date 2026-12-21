# ◈ KAGE COMPANION — Desktop Companions

<p align="center">
  <img width="2172" height="724" alt="KAGE COMPANION Banner" src="https://github.com/user-attachments/assets/ca54ed4e-4a36-483d-aa2f-6e7ae0150ffd" />
</p>

<p align="center">
  <strong>KAGE & KAGE-CHAN</strong><br>
  Interactive Desktop Companions for Windows 10 and Windows 11
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-blue.svg" alt="Platform">
  <img src="https://img.shields.io/badge/License-MIT-white.svg" alt="License">
  <img src="https://img.shields.io/badge/Electron-33.2-black.svg" alt="Electron">
  <img src="https://img.shields.io/badge/Database-Embedded%20SQLite-red.svg" alt="Database">
  <img src="https://img.shields.io/badge/Privacy-Offline-success.svg" alt="Privacy">
</p>

<p align="center">
  <a href="https://github.com/ISBANDURAHUMAN-R/KAGE-COMPANION/releases/download/v1.0.0/KAGE-COMPANION-Setup-1.0.0.exe">
    <img src="https://img.shields.io/badge/Download-Installer-blue?style=for-the-badge" alt="Download Installer">
  </a>
  <a href="https://github.com/ISBANDURAHUMAN-R/KAGE-COMPANION/releases/download/v1.0.0/KAGE-COMPANION-Portable-x64.zip">
    <img src="https://img.shields.io/badge/Download-Portable-green?style=for-the-badge" alt="Download Portable">
  </a>
  <a href="https://github.com/ISBANDURAHUMAN-R/KAGE-COMPANION/releases/tag/v1.0.0">
    <img src="https://img.shields.io/badge/Release-v1.0.0-red?style=for-the-badge" alt="Release">
  </a>
</p>

---

## ✴︎ About

KAGE COMPANION is an independently developed desktop application that brings two interactive characters directly onto your Windows desktop.

Built using Electron, JavaScript, and embedded SQLite, it provides transparent companion windows, expressive character states, autonomous animations, interactive controls, and persistent desktop positioning.

### Meet the Companions

- **KAGE — The Shadow Pet:** A mischievous shadow creature with glowing blood-red eyes, small horns, and a swishing tail. Curious, playful, lazy, and expressive.
- **KAGE-CHAN — The Chibi Companion:** An anime-inspired companion with long dark hair, crimson highlights, and gothic attire. Caring, supportive, teasing, and slightly tsundere.

## ➴ System Architecture

```mermaid
flowchart TB
    A["KAGE COMPANION Application"]

    A --> B["Electron Main Process"]
    A --> C["Companion Engine"]
    A --> D["Local Database"]

    B --> E["Window Manager"]
    B --> F["IPC Communication"]
    B --> G["Local Database"]

    E --> H["KAGE Companion Window"]
    E --> I["KAGE-CHAN Companion Window"]
    E --> J["Settings Dashboard"]

    F --> C

    C --> K["Personality Engine"]
    C --> L["Mood & Relationship Engine"]
    C --> M["Autonomous Behaviour"]
    C --> N["Dialogue System"]

    H --> O["Character Renderer"]
    I --> O

    J --> P["Settings & Preferences"]
    P --> D

    C --> D
    D --> Q["SQLite Storage"]
    Q --> R["Positions"]
    Q --> S["Settings"]
    Q --> T["Character States"]

    C --> U["Audio Engine"]
    U --> V["Web Audio API"]
```

## ❖ Key Features

### Interactive Desktop Companions

- Transparent, frameless companion windows.
- Always-on-top desktop presence.
- Drag-and-drop positioning.
- Independent companion visibility.
- Persistent window positions.
- Adjustable character scaling from 60% to 180%.

### Character System

- 15+ character poses and expressions.
- Multiple states:
  - Happy
  - Sad
  - Curious
  - Angry
  - Sleepy
  - Surprised
  - Excited
  - Walking
  - Sleeping
  - Gaming
  - Coding
  - Coffee
  - Music
  - Love
- Interactive radial menus.
- Autonomous idle animations.
- Silent mode.

### Companion Interactions

- Pet
- Play
- Sleep
- Settings
- Close

### Settings Dashboard

The application includes five dedicated settings sections:

| Section | Description |
|---|---|
| Companions | Character previews, visibility controls, scaling, and position reset |
| Behavior | Animation intervals, responsiveness, and silent mode |
| Audio | Master volume, procedural audio, and pitch controls |
| Startup & Privacy | Windows startup, database information, data folder, and memory reset |
| About | Application version, companion information, hotkeys, and license |

### Procedural Audio

- Real-time sound synthesis using Web Audio API.
- Gentle blips, warm purrs, cheerful chimes, and lullabies.
- Adjustable volume and pitch.
- No external audio files required.

### Local-First Privacy

- Embedded SQLite database.
- Local application data storage.
- Designed for offline operation.
- No telemetry or tracking.
- Persistent companion preferences and states.

### Windows Integration

- Optional automatic startup.
- Background execution.
- Restores saved companion positions.
- Windows system tray integration.

## Desktop Controls

| Action | Control | Result |
|---|---|---|
| Move Companion | Click and drag | Repositions companion |
| Change Expression | Left-click | Cycles character expression |
| Companion Interaction | Right-click | Opens companion menu |
| Open Settings | Double-click tray icon | Opens settings dashboard |
| Reset Positions | Tray menu | Restores default positions |

## ⬢ Technologies Used

- Electron 33.2
- JavaScript
- Node.js
- HTML5
- CSS3
- SQLite / SQLite WebAssembly
- Web Audio API
- Electron IPC
- npm

## ⟡ Requirements

**For End Users**

- Windows 10 or Windows 11 (64-bit).
- No Node.js or development tools required for packaged releases.

**For Developers**

- Node.js 18+
- npm 9+
- Windows 10/11 (64-bit).

## ▲ Installation

### Option A: Portable Version

1. Download the portable ZIP.
2. Extract the downloaded archive.
3. Open the extracted directory.
4. Run `KAGE COMPANION.exe`.
5. The companions will appear on your desktop.

### Option B: Installer Version

1. Download the Windows installer.
2. Run the downloaded `.exe` file.
3. Follow the installation instructions.
4. Select **Launch KAGE COMPANION**.
5. Start interacting with your companions.

## ◉ Privacy & Data Storage

KAGE COMPANION stores application data locally using an embedded SQLite database.

**Database Location:**

```text
%APPDATA%\kage-companion\kage.sqlite
```

Settings, desktop positions, and character states are stored locally.

The application is designed to operate offline without requiring an online account.

## ※ Developer

**Created, Developed & Owned by Isbandu Rahuman R**

GitHub: [ISBANDURAHUMAN-R](https://github.com/ISBANDURAHUMAN-R)

Repository: [KAGE COMPANION](https://github.com/ISBANDURAHUMAN-R/KAGE-COMPANION)

KAGE COMPANION is an independently developed personal desktop companion application.
