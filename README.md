# Student Info App

A cross-platform Flutter application that demonstrates the MVVM architecture using `Provider`. The app displays student information and lets users cycle through subjects and adjust a mark.

## Features

- Displays a student name, current subject, and grade
- Cycles through available subjects
- Highlights the selected subject
- Increases or decreases the student's grade
- Uses `ChangeNotifier` and `Provider` for state management

## Built With

- Flutter
- Dart
- Provider

## Getting Started

### Prerequisites

- [Flutter SDK](https://docs.flutter.dev/get-started/install)
- A supported editor such as [Android Studio](https://developer.android.com/studio) or [Visual Studio Code](https://code.visualstudio.com/) with the Flutter and Dart extensions
- For mobile development: Android Studio and an Android emulator, or Xcode for iOS

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/Truce-hash/Student-Info-App-TPG.git
   cd Student-Info-App-TPG
   ```

2. Install dependencies:

   ```bash
   flutter pub get
   ```

3. Run the app:

   ```bash
   flutter run
   ```

## Project Structure

```text
lib/
├── main.dart                         # Application entry point and Provider setup
├── models/
│   └── student_model.dart            # Student data model
├── viewmodels/
│   └── student_viewmodel.dart        # State and business logic
└── views/
    └── student_view.dart             # Student information UI
```

The app follows a simplified MVVM pattern:

- **Model:** stores the student data
- **ViewModel:** manages subject and grade changes using `ChangeNotifier`
- **View:** listens to ViewModel updates and renders the interface

## Testing

Run the automated widget tests with:

```bash
flutter test
```

You can also analyze the project for lint and formatting issues:

```bash
flutter analyze
```

## Supported Platforms

The project contains configuration for Android, iOS, web, Windows, macOS, and Linux.
