<div align="center">

<!-- Header Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:21384A,55:396685,100:79ADAD&height=220&section=header&text=Chat%20UI%20App&fontSize=52&fontColor=F0F6FC&fontAlignY=38&desc=Flutter%20Dark-Theme%20Chat%20Interface%20Prototype&descAlignY=58&descSize=18&descColor=D8ECEC&animation=fadeIn" width="100%" alt="Chat UI App Header Banner" />

<br />

<!-- Tech Stack Badges -->
<p>
  <img src="https://img.shields.io/badge/Flutter-SDK-396685?style=for-the-badge&logo=flutter&logoColor=79ADAD&labelColor=21384A" alt="Flutter SDK" />
  <img src="https://img.shields.io/badge/Dart-%5E3.5.4-396685?style=for-the-badge&logo=dart&logoColor=79ADAD&labelColor=21384A" alt="Dart ^3.5.4" />
  <img src="https://img.shields.io/badge/Material_3-Dark_Theme-396685?style=for-the-badge&logo=materialdesign&logoColor=79ADAD&labelColor=21384A" alt="Material 3 Dark Theme" />
  <img src="https://img.shields.io/badge/animated__splash__screen-%5E1.3.0-396685?style=for-the-badge&logo=flutter&logoColor=79ADAD&labelColor=21384A" alt="animated_splash_screen ^1.3.0" />
  <img src="https://img.shields.io/badge/cupertino__icons-%5E1.0.8-396685?style=for-the-badge&logo=apple&logoColor=79ADAD&labelColor=21384A" alt="cupertino_icons ^1.0.8" />
</p>

<!-- Quick Navigation -->
<p>
  <a href="#overview">Overview</a> •
  <a href="#features">Features</a> •
  <a href="#screenshots">Screenshots</a> •
  <a href="#tech-stack">Tech Stack</a> •
  <a href="#project-structure">Project Structure</a> •
  <a href="#getting-started">Getting Started</a> •
  <a href="#author">Author</a>
</p>

</div>

---

## Overview

**Chat UI App** (`chate_ui_app` in `pubspec.yaml`) is a dark-themed Flutter UI prototype focused on a messaging inbox layout. It pairs a fade-transition animated splash screen with a scrollable chats home screen featuring a custom app bar, search bar layout, horizontal story avatar strip, and a conversation preview list populated from static sample data.

> [!NOTE]
> This repository is a **UI prototype** backed by static sample data (`lib/constants/`) and remote avatar URLs loaded via `NetworkImage`. Backend messaging, real-time sync, live search filtering, and individual chat detail screens are not implemented.

---

## Features

Implemented directly in `lib/`:

- **Animated Splash Screen (`SplashScreen` + `AnimatedSplashScreen`)**
  - Displays a centered messenger icon (`Icons.messenger_outline_rounded`), `"Welcome Chat UI App"` heading, `CircularProgressIndicator`, and `"Loading..."` label.
  - Transitions automatically to `ChatScreen` after `3000` ms using `SplashTransition.fadeTransition`.
- **Material 3 Dark Theme (`MyApp`)**
  - Configured with `Brightness.dark`, `Colors.blueGrey` primary color, `Colors.teal` secondary accent, and `useMaterial3: true` (`debugShowCheckedModeBanner: false`).
- **Custom Chats App Bar (`ChatScreen`)**
  - Renders a bordered circular profile avatar (`NetworkImage`), bold `"Chats"` title, and `Icons.call` / `Icons.more_vert` action icon buttons (UI placeholders).
- **Sliver-Based Scroll Layout (`CustomScrollView`)**
  - Combines the search bar, horizontal avatar strip, and chat list inside a single `CustomScrollView` with `BouncingScrollPhysics`.
- **Search Bar UI (`SearchBox`)**
  - Rounded visual search bar container with `Icons.search` and `"Search"` label (static UI placeholder).
- **Horizontal Avatar / Story Strip (`StroyBox`)**
  - Horizontally scrollable `ListView.builder` with `BouncingScrollPhysics` showing 10 circular bordered network avatars.
- **Conversation Preview List (`ChatList` & `ChatModel`)**
  - Displays 10 `ListTile` entries built from `ChatModel.getChatModels()`, each showing a bordered circular avatar, contact name, message preview with timestamp, and a trailing `Icons.check_circle_outline` icon.
- **Multi-Platform Flutter Scaffolding**
  - Includes standard Flutter runner directories for Android, iOS, Web, Windows, macOS, and Linux.

---

## Screenshots

<div align="center">
  <table>
    <tr>
      <td align="center">
        <img src="https://github.com/user-attachments/assets/ae24e9dc-f480-4c1a-afda-c5bcfd7bd364" alt="Chat UI App Preview 1" width="360" />
      </td>
      <td align="center">
        <img src="https://github.com/user-attachments/assets/7754454d-0034-48c0-8239-1366532194fc" alt="Chat UI App Preview 2" width="360" />
      </td>
    </tr>
  </table>
</div>

---

## Tech Stack

| Category | Technology / Package | Version / Constraint | Purpose |
| :--- | :--- | :--- | :--- |
| **Framework** | Flutter | SDK | Cross-platform UI rendering |
| **Language** | Dart | `^3.5.4` | Application source code |
| **Design System** | Material 3 | `useMaterial3: true` | Dark theme (`blueGrey` primary, `teal` secondary) |
| **Splash Transition** | [`animated_splash_screen`](https://pub.dev/packages/animated_splash_screen) | `^1.3.0` | Timed fade transition from `SplashScreen` to `ChatScreen` |
| **Icons** | [`cupertino_icons`](https://pub.dev/packages/cupertino_icons) & Material Icons | `^1.0.8` | UI iconography (`uses-material-design: true`) |
| **Linting** | [`flutter_lints`](https://pub.dev/packages/flutter_lints) | `^4.0.0` | Static analysis rules (`analysis_options.yaml`) |
| **Testing** | `flutter_test` | SDK | Flutter widget testing framework |

---

## Project Structure

```text
chat_ui_app/
├── lib/
│   ├── constants/
│   │   ├── images.dart                 # 10 remote avatar image URLs (RandomImages)
│   │   ├── massages.dart               # 10 sample chat preview messages (RandomMassages)
│   │   ├── names.dart                  # 10 sample contact names (RandomNames)
│   │   └── times.dart                  # 10 sample timestamps (RandomTimes)
│   ├── models/
│   │   └── chat_model.dart             # ChatModel data class & static getChatModels() factory
│   ├── presentation/
│   │   ├── screens/
│   │   │   ├── chat_screen.dart        # Main Chats screen with AppBar and CustomScrollView
│   │   │   └── splash_screen.dart      # Welcome splash layout with loading indicator
│   │   └── widgets/
│   │       ├── chat_list.dart          # Vertical ListTile conversation preview list
│   │       ├── search_box.dart         # Rounded search bar UI placeholder
│   │       └── stroy_box.dart          # Horizontal circular avatar strip
│   └── main.dart                       # App entry point, Material 3 dark theme, AnimatedSplashScreen
├── test/
│   └── widget_test.dart                # Default Flutter template test file
├── android/                            # Android runner configuration
├── ios/                                # iOS runner configuration
├── web/                                # Web runner configuration
├── windows/                            # Windows desktop runner configuration
├── macos/                              # macOS desktop runner configuration
├── linux/                              # Linux desktop runner configuration
├── analysis_options.yaml               # flutter_lints static analysis configuration
├── pubspec.yaml                        # Package metadata (name: chate_ui_app) & dependencies
└── pubspec.lock                        # Locked dependency versions
```

---

## Getting Started

### Prerequisites

- **Flutter SDK** compatible with **Dart SDK `^3.5.4`** (e.g., Flutter 3.24+)
- **Git**
- Target platform tooling (Android Studio / Xcode / Chrome / platform desktop toolchain)
- **Internet connection** at runtime to load remote avatar images via `NetworkImage`

### Installation & Run

1. **Clone the repository**

   ```bash
   git clone https://github.com/omarek386/chat_ui_app.git
   cd chat_ui_app
   ```

2. **Install dependencies**

   ```bash
   flutter pub get
   ```

3. **Verify connected devices & run the app**

   ```bash
   flutter devices
   flutter run
   ```

   To target a specific device or platform:

   ```bash
   flutter run -d <device-id>
   ```

4. **Run static analysis (optional)**

   ```bash
   flutter analyze
   ```

---

## Author

<div align="center">

### **Omar Khalifa**
**Mobile & Full-Stack Developer** · Alexandria, Egypt

<p>
  <a href="https://omarkhalifa.me">
    <img src="https://img.shields.io/badge/Portfolio-omarkhalifa.me-396685?style=for-the-badge&logo=googlechrome&logoColor=79ADAD&labelColor=21384A" alt="Portfolio" />
  </a>
  <a href="https://linkedin.omarkhalifa.me">
    <img src="https://img.shields.io/badge/LinkedIn-Omar_Khalifa-396685?style=for-the-badge&logo=linkedin&logoColor=79ADAD&labelColor=21384A" alt="LinkedIn" />
  </a>
  <a href="mailto:omar@omarkhalifa.me">
    <img src="https://img.shields.io/badge/Email-omar%40omarkhalifa.me-396685?style=for-the-badge&logo=gmail&logoColor=79ADAD&labelColor=21384A" alt="Email" />
  </a>
</p>

</div>

---

<div align="center">

<!-- Footer Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:79ADAD,45:396685,100:21384A&height=120&section=footer" width="100%" alt="Chat UI App Footer Banner" />

</div>
