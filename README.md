# Chat UI App

A modern, cross-platform chat application built with Flutter, featuring an elegant user interface and real-time messaging capabilities.

## Features

- **Modern UI/UX Design**

  - Clean and intuitive chat interface
  - Responsive layout for all screen sizes
  - Custom animations and transitions
  - Dark/Light theme support

- **Cross-Platform Support**

  - iOS and Android mobile apps
  - Desktop support (Windows, macOS, Linux)
  - Web browser compatibility

- **Rich Messaging Features**
  - Real-time message delivery
  - Read receipts
  - Online status indicators
  - Message timestamps
  - User avatars

## Screenshots

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/ae24e9dc-f480-4c1a-afda-c5bcfd7bd364" alt="Chat Interface" width="400"/></td>
    <td><img src="https://github.com/user-attachments/assets/7754454d-0034-48c0-8239-1366532194fc" alt="Message View" width="400"/></td>
  </tr>
</table>

## Getting Started

### Prerequisites

- Flutter SDK (2.0 or higher)
- Dart SDK (2.12 or higher)
- IDE with Flutter support (VS Code or Android Studio)
- Git for version control

### Installation

1. Clone the repository

```bash
git clone https://github.com/yourusername/chat_ui_app.git
cd chat_ui_app
```

2. Install dependencies

```bash
flutter pub get
```

3. Run the application

```bash
flutter run
```

## Project Structure

```
lib/
├── models/         # Data models
├── screens/        # App screens
├── widgets/        # Reusable UI components
├── utils/          # Helper functions
├── services/       # Business logic
└── main.dart       # Entry point
```

## Development Setup

1. Enable desktop support (optional):

```bash
flutter config --enable-windows-desktop
flutter config --enable-macos-desktop
flutter config --enable-linux-desktop
```

2. Select your target platform:

```bash
flutter devices
flutter run -d <device-id>
```

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request
