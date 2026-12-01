# Contributing to Bangla Habit Tracker

Contributions and bug reports are welcome!

## Local Setup

```bash
git clone https://github.com/nurunnobejisan/bangla-habit-tracker.git
cd bangla-habit-tracker
flutter pub get
dart format --output=none --set-exit-if-changed .
flutter analyze
```

## PR Guidelines

1. Keep commits focused and use Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`).
2. Ensure `dart format` and `flutter analyze` pass without new warnings.
3. Never commit keystore files, `.env` files, or API credentials.
