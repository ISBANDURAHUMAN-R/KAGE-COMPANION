## About the Project

<p align="center">

<img src="https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-ff1a2b.svg" alt="Platform">   <img src="https://img.shields.io/badge/Electron-33.2-black.svg" alt="Electron">   <img src="https://img.shields.io/badge/Database-Embedded%20SQLite-red.svg" alt="Database">   <img src="https://img.shields.io/badge/Privacy-Offline-success.svg" alt="Privacy">   <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-white.svg" alt="License: MIT"></a>

**Download / Release**

[Windows Installer](dist/KAGE-COMPANION-Setup-1.0.0.exe) | [Windows Installer](dist/KAGE-COMPANION-Setup-x64.exe) | [Windows Installer](dist/win-unpacked/KAGE COMPANION.exe) | [Windows Installer](dist/win-unpacked/resources/elevate.exe) | [Portable ZIP](dist/KAGE COMPANION-1.0.0-win.zip) | [Portable ZIP](dist/KAGE-COMPANION-Portable-x64.zip)

✴︎ About

*Provide a concise project description.*

▣ Project Structure

```text
*No explicit structure section.*
```

❖ Key Features

*List features here.*

➵ Quick Start

*Fast start instructions.*

⬢ Technologies Used

*List tech.*

➴ System Architecture

```mermaid
flowchart TD
    A["User\nInput<br/>Mouse\nInter\nactions\nand<br/>Deskt\nop\nControls"]

    subgraph Main ["Electron\nMain\nProcess"]
        B["Application<br/>Contr\n\noller"]
        C["Window<br/>Manager"]
        D["IPC<br/>Communication\n\n"]
        B --> C
        B --> D
    end

    subgraph Companions ["Companion Engine"]
        E["KAGE<br/>Character"]
        F["KAGE-CHAN<br/>Charact\n\ner"]
        G["Personality\nand<br/>\nMood Engine"]
        H["Autonomous<br/>Behavi\n\nor Engine"]
        I["Relationship\nand<br/\n>Dialogue\nEngine"]

        E --> G
        F --> G
        G --> H
        G --> I
    end

    subgraph Interface ["User Interface"]
        J["Transparent<br/>Compa\n\nnion Windows"]
        K["Settings<br/>Dashboar\n\nd"]
        L["System\nTray\nand<br/>Quick\nActions"]
    end

    subgraph Audio ["Audio Engine"]
        M["Web Audio API"]
        N["Procedural<br/>Sound\\nnSynthesis"]
        M --> N
    end

    subgraph Storage ["Local Persistence"]
        O["SQLite Database"]
        P["Saved\nPositions<br/>\nand\nSettings"]
        Q["Character\nStates<br/\n>and\nPreferences"]
        O --> P
        O --> Q
    end

    R["Desktop\nOutput<br/>A\nnimated\nCompanions,<b\nr/>States\nand\nActions"]

    A --> B
    C --> J
    D --> E
    D --> F
    D --> K
    D --> L
    H --> J
    I --> J
    G --> O
    K --> O
    J --> M
    J --> R
    N --> R
    P --> R
    Q --> R
```

```mermaid
flowchart LR
    Boot["Launch\nElectron<br/>\nMain\nProcess"] --> DB["Load\nSQLite\nState<br/>and\\nnPreferences"]
    DB --> Win["Spawn\nCompanion\nand<br/>Tra\ny Windows"]
    Win --> Loop["Run\nAutonomous\nIdle<br/>B\nehavior\nLoop"]
    Loop --> Event["Handle\nClick,\nDrag,<br/>or\nRadial\nMenu"]
    Event --> Synth["Trigger\nExpression<b\nr/>and\nWeb Audio"]
    Synth --> Save["Persist\nPosition\nand<br/>Mood\nto\nSQLite"]
```

```mermaid
flowchart TD
    A["User Input<br/>Mouse\nInteractions\nand<br/>Desktop\nControls"]

    subgraph Main ["Electron Main\nProcess"]
        B["Application<br/>Contr\noller"]
        C["Window<br/>Manager"]
        D["IPC<br/>Communication\n"]
        B --> C
        B --> D
    end

    subgraph Companions ["Companion Engine"]
        E["KAGE<br/>Character"]
        F["KAGE-CHAN<br/>Charact\ner"]
        G["Personality\nand<br/>Mood Engine"]
        H["Autonomous<br/>Behavi\nor Engine"]
        I["Relationship\nand<br/>Dialogue\nEngine"]

        E --> G
        F --> G
        G --> H
        G --> I
    end

    subgraph Interface ["User Interface"]
        J["Transparent<br/>Compa\nnion Windows"]
        K["Settings<br/>Dashboar\nd"]
        L["System Tray\nand<br/>Quick Actions"]
    end

    subgraph Audio ["Audio Engine"]
        M["Web Audio API"]
        N["Procedural<br/>Sound\nSynthesis"]
        M --> N
    end

    subgraph Storage ["Local Persistence"]
        O["SQLite Database"]
        P["Saved\nPositions<br/>and\nSettings"]
        Q["Character\nStates<br/>and\nPreferences"]
        O --> P
        O --> Q
    end

    R["Desktop\nOutput<br/>Animated\nCompanions,<br/>States\nand Actions"]

    A --> B
    C --> J
    D --> E
    D --> F
    D --> K
    D --> L
    H --> J
    I --> J
    G --> O
    K --> O
    J --> M
    J --> R
    N --> R
    P --> R
    Q --> R
```

```mermaid
flowchart LR
    Boot["Launch\nElectron<br/>Main\nProcess"] --> DB["Load SQLite\nState<br/>and\nPreferences"]
    DB --> Win["Spawn Companion\nand<br/>Tray Windows"]
    Win --> Loop["Run Autonomous\nIdle<br/>Behavior\nLoop"]
    Loop --> Event["Handle Click,\nDrag,<br/>or Radial\nMenu"]
    Event --> Synth["Trigger\nExpression<br/>and\nWeb Audio"]
    Synth --> Save["Persist Position\nand<br/>Mood to\nSQLite"]
```

⟡ Requirements

*Specify requirements.*

▲ Installation

*Installation steps.*

※ Developer

**Isbandu Rahuman R.**

## About The Project

**KAGE COMPANION** is an independently developed Windows desktop application that brings two interactive chibi companions—**KAGE (The Shadow Pet)** and **KAGE-CHAN (The Chibi Companion)**—directly onto your desktop. Built with Electron, JavaScript, and embedded SQLite, it features transparent always-on-top windows, expressive character states, autonomous idle behaviors, procedural Web Audio synthesis, and persistent local positioning without telemetry or internet requirements.

## System Architecture

```mermaid
flowchart TD
    A["User Input<br/>Mouse Interactions and<br/>Desktop Controls"]

    subgraph Main ["Electron Main Process"]
        B["Application<br/>Controller"]
        C["Window<br/>Manager"]
        D["IPC<br/>Communication"]
        B --> C
        B --> D
    end

    subgraph Companions ["Companion Engine"]
        E["KAGE<br/>Character"]
        F["KAGE-CHAN<br/>Character"]
        G["Personality and<br/>Mood Engine"]
        H["Autonomous<br/>Behavior Engine"]
        I["Relationship and<br/>Dialogue Engine"]

        E --> G
        F --> G
        G --> H
        G --> I
    end

    subgraph Interface ["User Interface"]
        J["Transparent<br/>Companion Windows"]
        K["Settings<br/>Dashboard"]
        L["System Tray and<br/>Quick Actions"]
    end

    subgraph Audio ["Audio Engine"]
        M["Web Audio API"]
        N["Procedural<br/>Sound Synthesis"]
        M --> N
    end

    subgraph Storage ["Local Persistence"]
        O["SQLite Database"]
        P["Saved Positions<br/>and Settings"]
        Q["Character States<br/>and Preferences"]
        O --> P
        O --> Q
    end

    R["Desktop Output<br/>Animated Companions,<br/>States and Actions"]

    A --> B
    C --> J
    D --> E
    D --> F
    D --> K
    D --> L
    H --> J
    I --> J
    G --> O
    K --> O
    J --> M
    J --> R
    N --> R
    P --> R
    Q --> R
```

## Workflow / Execution Flow

```mermaid
flowchart LR
    Boot["Launch Electron<br/>Main Process"] --> DB["Load SQLite State<br/>and Preferences"]
    DB --> Win["Spawn Companion and<br/>Tray Windows"]
    Win --> Loop["Run Autonomous Idle<br/>Behavior Loop"]
    Loop --> Event["Handle Click, Drag,<br/>or Radial Menu"]
    Event --> Synth["Trigger Expression<br/>and Web Audio"]
    Synth --> Save["Persist Position and<br/>Mood to SQLite"]
```

## End-User Release

Download either the [**Windows Installer (.exe)**](https://github.com/ISBANDURAHUMAN-R/KAGE-COMPANION/releases/download/v1.0.0/KAGE-COMPANION-Setup-1.0.0.exe) or [**Portable Archive (.zip)**](https://github.com/ISBANDURAHUMAN-R/KAGE-COMPANION/releases/download/v1.0.0/KAGE-COMPANION-Portable-x64.zip) from the [v1.0.0 Release](https://github.com/ISBANDURAHUMAN-R/KAGE-COMPANION/releases/tag/v1.0.0).

## Developer Setup

```bash
git clone https://github.com/ISBANDURAHUMAN-R/KAGE-COMPANION.git
cd "KAGE COMPANION"
npm install
```

## Usage

Run the application in development mode:
```bash
npm start
```
Or launch via `run.bat` / `run-debug.bat` on Windows.

**Desktop Controls:**
- **Left-click**: Cycle character expression
- **Click & drag**: Reposition companion
- **Right-click / Double-click tray**: Open Settings Dashboard

## Testing

Run the automated test suite:
```bash
npm test
```

## Future Improvements

- Additional seasonal outfits, expressions, and interactive mini-games.
- Custom sprite pack import support from the Settings Dashboard.
- Multi-monitor workspace snapping and edge-perching animations.

## Contribution

Contributions are welcome. Please fork the repository, create a feature branch, ensure `npm test` passes, and submit a pull request.

## License

This project is licensed under the [MIT License](LICENSE).

## Developer / Credits

Developer: Isbandu Rahuman R.  
GitHub: [ISBANDURAHUMAN-R](https://github.com/ISBANDURAHUMAN-R)

