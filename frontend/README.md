<div align="center">

# Flutter Shelf Auth Module · Client

**Flutter client of the auth module: welcome screen, sign-in by password or e-mail code, three-step registration, account screen.**

[![Flutter](https://img.shields.io/badge/Flutter-Cubit%20·%20auto__route-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.11-0175C2?logo=dart&logoColor=white)](https://dart.dev)
[![Dio](https://img.shields.io/badge/Network-Dio-0175C2)](https://pub.dev/packages/dio)

Tested on Android

<img src="https://raw.githubusercontent.com/TrusTa01/TrusTa01/main/assets/lang/seg-en-on.svg" alt="English"><a href="README.ru.md"><img src="https://raw.githubusercontent.com/TrusTa01/TrusTa01/main/assets/lang/seg-ru-off.svg" alt="Русский"></a>

</div>

The backend is in [`../backend`](../backend/README.md); the overview, screenshots and demo video are in the [root README](../README.md).

## Run

The backend must be running (`docker compose up` in `../docker`).

```bash
flutter pub get
flutter run                                                   # Android emulator
```

| Device | Command |
|---|---|
| Android emulator | `flutter run` (default `http://10.0.2.2:8082`) |
| Phone over USB | `adb reverse tcp:8082 tcp:8082`, then `flutter run --dart-define=API_BASE_URL=http://127.0.0.1:8082` |
| Other host | `flutter run --dart-define=API_BASE_URL=http://<host>:8082` |

## Code generation

Generated files are committed. After changing models, DI annotations or routes:

```bash
dart run build_runner build --delete-conflicting-outputs
```

Localizations are generated from `lib/core/l10n/*.arb` by `flutter gen-l10n` (configured in `l10n.yaml`).

## Structure

```
lib/
├── main.dart
├── app/                 # root widget, providers
├── router/              # auto_route, AuthGuard
├── core/
│   ├── auth/            # session expiry handling
│   ├── di/              # get_it + injectable
│   ├── network/         # Dio, interceptors, API_BASE_URL
│   ├── storage/         # secure storage (token), shared preferences
│   ├── theme/           # light/dark themes, palettes
│   ├── l10n/            # ARB files, generated localizations
│   └── layouts/         # shared auth layout
└── features/
    ├── auth/            # welcome, login, register, session
    └── account/         # account screen
```
