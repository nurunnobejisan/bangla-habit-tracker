# Bangla Habit Tracker

[![CI](https://github.com/nurunnobejisan/bangla-habit-tracker/actions/workflows/ci.yml/badge.svg)](https://github.com/nurunnobejisan/bangla-habit-tracker/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-22c55e)](LICENSE)
[![Flutter](https://img.shields.io/badge/Flutter-Dart%202.16%2B-02569B?logo=flutter&logoColor=white)](https://flutter.dev)

A habit tracking mobile app built with Flutter and local SQLite storage, tailored for Bangla-language users. Helps users build daily routines, track completion streaks across calendar views, and switch themes based on time of day—with zero backend dependencies.

## Screenshot

![Calendar and habit list](screenshots/home.png)

## Key Features

- **Habit Management:** Create, edit, and delete habits with start periods, custom emojis (`emoji_picker_flutter`), and recurring schedules (`lib/habit2.0/`).
- **Local SQLite Persistence:** Day-by-day completion logs stored on-device via `sqflite` (`habits` and `days` tables) and `shared_preferences`.
- **Calendar & Details Views:** Full-year and period calendar views with slidable row actions (`flutter_slidable`).
- **Adaptive Theming:** Time-of-day light/dark theme service (`theme_service.dart`) that refreshes on app resume.
- **Clean Dependency Injection:** Service resolution via `get_it` and state management via `provider`.

## Quickstart

Requires Flutter SDK (3.x recommended; Dart `>=2.16.0 <3.0.0`). Data stays strictly on-device.

```bash
git clone https://github.com/nurunnobejisan/bangla-habit-tracker.git
cd bangla-habit-tracker
flutter pub get
flutter run
```

Run static analysis and formatting checks:

```bash
dart format --output=none --set-exit-if-changed .
flutter analyze
```

## Project Structure

```text
bangla-habit-tracker/
├── lib/
│   ├── main.dart              # Application entrypoint
│   ├── habit2.0/              # Core v2 implementation (db, models, pages, dialogs, services, themes, widgets)
│   ├── habit1.0/              # Initial v1 UI modules and presets
│   └── popmore/               # Onboarding, about, privacy, and terms screens
├── assets/                    # Fonts (Kodchasan) & SVG/image assets
├── screenshots/               # App preview screenshots (home.png)
├── test/                      # Flutter widget tests
├── analysis_options.yaml      # flutter_lints static analysis configuration
├── pubspec.yaml               # Package metadata & dependencies
└── .github/workflows/ci.yml   # Automated format & analyze workflow
```

## Ecosystem

Part of the [`nurunnobejisan`](https://github.com/nurunnobejisan/nurunnobejisan) Flutter & Search/AI portfolio:

- [`flutter-math-toolkit`](https://github.com/nurunnobejisan/flutter-math-toolkit) — Quizzes, games, BMI & age calculators, and unit/currency converters
- [`bangla-recipe-app`](https://github.com/nurunnobejisan/bangla-recipe-app) — Offline-first Bangla recipe browsing app backed by structured JSON

## Contributing & License

Contributions are welcome! See [CONTRIBUTING.md](CONTRIBUTING.md) or open an [issue](https://github.com/nurunnobejisan/bangla-habit-tracker/issues).

Licensed under the [MIT License](LICENSE) — Copyright (c) 2026 Nurunnobe Jisan.
