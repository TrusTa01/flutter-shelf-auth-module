<div align="center">

# Flutter Shelf Auth Module · Client

**Flutter-клиент модуля авторизации: приветственный экран, вход по паролю или коду из письма, регистрация в три шага, экран аккаунта.**

[![Flutter](https://img.shields.io/badge/Flutter-Cubit%20·%20auto__route-02569B?logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-3.11-0175C2?logo=dart&logoColor=white)](https://dart.dev)
[![Dio](https://img.shields.io/badge/Network-Dio-0175C2)](https://pub.dev/packages/dio)

Проверено на Android

<a href="README.md"><img src="https://raw.githubusercontent.com/TrusTa01/TrusTa01/main/assets/lang/seg-en-off.svg" alt="English"></a><img src="https://raw.githubusercontent.com/TrusTa01/TrusTa01/main/assets/lang/seg-ru-on.svg" alt="Русский">

</div>

Бэкенд лежит в [`../backend`](../backend/README.ru.md); обзор, скриншоты и демо-видео — в [основном README](../README.ru.md).

## Запуск

Бэкенд должен быть запущен (`docker compose up` в `../docker`).

```bash
flutter pub get
flutter run                                                   # эмулятор Android
```

| Устройство | Команда |
|---|---|
| Эмулятор Android | `flutter run` (по умолчанию `http://10.0.2.2:8082`) |
| Телефон по USB | `adb reverse tcp:8082 tcp:8082`, затем `flutter run --dart-define=API_BASE_URL=http://127.0.0.1:8082` |
| Другой хост | `flutter run --dart-define=API_BASE_URL=http://<host>:8082` |

## Кодогенерация

Сгенерированные файлы лежат в репозитории. После изменения моделей, DI-аннотаций или маршрутов:

```bash
dart run build_runner build --delete-conflicting-outputs
```

Локализации генерируются из `lib/core/l10n/*.arb` командой `flutter gen-l10n` (настройки в `l10n.yaml`).

## Структура

```
lib/
├── main.dart
├── app/                 # корневой виджет, провайдеры
├── router/              # auto_route, AuthGuard
├── core/
│   ├── auth/            # обработка истёкшей сессии
│   ├── di/              # get_it + injectable
│   ├── network/         # Dio, интерсепторы, API_BASE_URL
│   ├── storage/         # защищённое хранилище (токен), shared preferences
│   ├── theme/           # светлая и тёмная темы, палитры
│   ├── l10n/            # ARB-файлы, сгенерированные локализации
│   └── layouts/         # общий макет экранов авторизации
└── features/
    ├── auth/            # приветствие, вход, регистрация, сессия
    └── account/         # экран аккаунта
```
