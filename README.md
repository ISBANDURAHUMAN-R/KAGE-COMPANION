# ◈ KAGE COMPANION — Mobile Edition

<p align="center">
  <img width="2172" alt="KAGE COMPANION Mobile Banner" src="YOUR_MOBILE_BANNER_URL" />
</p>

<p align="center">
  <strong>KAGE & KAGE-CHAN</strong><br>
  Interactive Mobile Companions for Android
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Android-3DDC84.svg" alt="Platform">
  <img src="https://img.shields.io/badge/Database-Local%20Storage-red.svg" alt="Database">
  <img src="https://img.shields.io/badge/Privacy-Offline-success.svg" alt="Privacy">
  <img src="https://img.shields.io/badge/Status-In%20Development-ff1a2b.svg" alt="Status">
</p>

---

## ✴︎ About

KAGE COMPANION Mobile is an independently developed Android application that brings two interactive characters to your smartphone.

Designed as a dedicated mobile application, it transforms the original desktop companion experience into a touch-friendly mobile environment with expressive character animations, interactive activities, autonomous behaviours, and persistent companion data.

The mobile edition shares the existing KAGE and KAGE-CHAN character assets and core companion concepts while introducing a completely redesigned interface and mobile-specific functionality.

### Meet the Companions

- **KAGE — The Shadow Pet:** A mischievous shadow creature with glowing blood-red eyes, small horns, and a swishing tail. Curious, playful, lazy, and expressive.
- **KAGE-CHAN — The Chibi Companion:** An anime-inspired companion with long dark hair, crimson highlights, and gothic attire. Caring, supportive, teasing, and slightly tsundere.

Both companions provide interactive experiences through animations, touch interactions, character reactions, and personalized behaviours.

## ➴ System Architecture

```mermaid
flowchart TB
    A["KAGE COMPANION Mobile"]

    A --> B["Mobile Interface"]
    A --> C["Companion Engine"]
    A --> D["Local Data Layer"]
    A --> E["Audio Engine"]

    B --> F["KAGE Companion"]
    B --> G["KAGE-CHAN Companion"]
    B --> H["Settings Dashboard"]

    C --> I["Character Renderer"]
    C --> J["Personality Engine"]
    C --> K["Mood & Relationship Engine"]
    C --> L["Autonomous Behaviour"]
    C --> M["Dialogue System"]

    I --> N["Character Assets & Animations"]

    H --> O["User Preferences"]
    O --> D

    C --> D
    D --> P["Local Database"]
    E --> Q["Procedural Audio"]
```

## ❖ Key Features

### Interactive Mobile Companions

- Dedicated mobile companion interface.
- Touch-based character interactions.
- Smooth character animations.
- Independent companion selection.
- Responsive mobile layouts.
- Adjustable character scaling.
- Persistent companion preferences.
- Support for different screen sizes.

### Character System

- Existing KAGE and KAGE-CHAN character assets.
- Multiple character poses and expressions.
- Happy, Sad, Curious, Angry, Sleepy, Surprised, Excited, Walking, Sleeping, Gaming, Coding, Coffee, Music, and Love states.
- Character-specific personalities.
- Autonomous idle animations.
- Interactive character reactions.

### Companion Activities

- Pet and play interactions.
- Character-specific activities.
- Interactive companion menus.
- Mood progression.
- Relationship progression.
- Contextual character reactions.
- Interactive dialogue system.
- Sleep and wake interactions.

### Mobile Settings Dashboard

The application includes dedicated settings sections:

| Section | Description |
|---|---|
| Companions | Character selection, previews, and visibility |
| Behavior | Animation intervals and autonomous behaviour |
| Audio | Master volume and procedural audio controls |
| Appearance | Character scaling and interface preferences |
| Data & Privacy | Local storage and data management |
| About | Application information, version, and credits |

### Procedural Audio

- Real-time sound generation.
- Gentle blips, warm purrs, cheerful chimes, and lullabies.
- Character interaction sound effects.
- Adjustable master volume.
- Independent audio preferences.
- Procedural sounds without requiring external audio files.

### Local-First Privacy

- Local application data storage.
- Persistent companion preferences.
- Designed for offline operation.
- No mandatory account registration.
- No telemetry or tracking.
- User-controlled data management.

### Android Integration

- Android-native interaction experience.
- Touch-friendly navigation.
- Adaptive layouts.
- Android lifecycle support.
- Optional background functionality where supported.
- Device-compatible rendering and animations.

## Mobile Controls

| Action | Control | Result |
|---|---|---|
| Interact | Tap companion | Triggers character response |
| Pet | Pet interaction | Character reacts |
| Open Menu | Tap menu control | Displays companion actions |
| Play | Select Play | Starts companion activities |
| Sleep | Select Sleep | Activates sleeping state |
| Wake Up | Tap sleeping companion | Restores active state |
| Switch Companion | Character selection | Changes active companion |
| Open Settings | Settings icon | Opens settings dashboard |

## ⬢ Technologies Used

- Android SDK
- Mobile application framework
- JavaScript / TypeScript (where applicable)
- Local database
- Native Android APIs
- Animation and rendering systems
- Audio processing APIs

## ⟡ Requirements

**For End Users**

- Android smartphone.
- Compatible Android OS version.
- Available storage for installation and application data.

**For Developers**

- Android development environment.
- Android SDK and build tools.
- Required project dependencies.
- Access to existing KAGE COMPANION character assets.

## ▲ Installation

### Android APK

1. Download the latest APK from the Releases section.
2. Open the downloaded APK.
3. Allow installation from the relevant source if requested.
4. Complete the installation.
5. Launch KAGE COMPANION.
6. Select your companion and start interacting.

*Installation packages will be available after the first stable release.*

## ◉ Privacy & Data Storage

KAGE COMPANION Mobile uses local application storage to maintain supported companion information and user preferences.

**Locally stored information may include:**

- Character settings.
- Companion preferences.
- Mood and relationship progress.
- Audio preferences.
- Application configuration.

The application is designed to operate without requiring a permanent internet connection.

## ※ Desktop & Mobile Editions

| Edition | Platform | Experience |
|---|---|---|
| Desktop Edition | Windows 10 / 11 | Interactive desktop companions |
| Mobile Edition | Android | Interactive mobile companions |

Both editions share the same character identities and companion concepts while providing platform-specific experiences.

## ※ Developer

**Created, Developed & Owned by Isbandu Rahuman R**

GitHub: [ISBANDURAHUMAN-R](https://github.com/ISBANDURAHUMAN-R)

KAGE COMPANION is an independently developed personal companion application.
