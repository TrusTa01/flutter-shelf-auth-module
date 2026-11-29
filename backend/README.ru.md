<div align="center">

# Flutter Shelf Auth Module · Backend

**Бэкенд модуля авторизации: регистрация с подтверждением e-mail, вход по паролю или одноразовому коду, серверные сессии.**

[![Dart](https://img.shields.io/badge/Dart-3.11-0175C2?logo=dart&logoColor=white)](https://dart.dev)
[![shelf](https://img.shields.io/badge/Backend-shelf-0175C2?logo=dart&logoColor=white)](https://pub.dev/packages/shelf)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](../docker/docker-compose.yml)
[![Tests](https://img.shields.io/badge/tests-59%20passing-success)](#тесты)

<a href="README.md"><img src="https://raw.githubusercontent.com/TrusTa01/TrusTa01/main/assets/lang/seg-en-off.svg" alt="English"></a><img src="https://raw.githubusercontent.com/TrusTa01/TrusTa01/main/assets/lang/seg-ru-on.svg" alt="Русский">

</div>

Клиент лежит в [`../frontend`](../frontend/README.ru.md); обзор и ключевые решения — в [основном README](../README.ru.md).

## Запуск

**Через Docker (рекомендуется).** Из корня репозитория:

```bash
cd docker
cp .env.example .env
docker compose up --build
```

Поднимаются PostgreSQL и бэкенд на `http://localhost:8082`. Миграции применяются автоматически при первом запуске с пустым томом. Следующие миграции применяются вручную (см. [Миграции](#миграции)).

**Без Docker.** Нужен запущенный PostgreSQL с применёнными миграциями.

```bash
cp .env.example .env          # DB_USER, DB_PASSWORD, DB_NAME
dart pub get
dart run bin/server.dev.dart
```

| Точка входа | Назначение |
|---|---|
| `bin/server.dart` | Продакшен. Читает настройки из переменных окружения; `Dockerfile` компилирует его в нативный бинарник |
| `bin/server.dev.dart` | Локальная разработка. Читает `.env` |

| Переменная | По умолчанию | |
|---|---|---|
| `DB_HOST` | `localhost` | |
| `DB_PORT` | `5432` | |
| `DB_USER`, `DB_PASSWORD`, `DB_NAME` | — | обязательные |
| `PORT` | `8082` | HTTP-порт |

Коды из писем `DevEmailSender` пишет в лог сервера. Чтобы отправлять настоящие письма, реализуйте `EmailCodeSenderService` (`lib/src/features/auth/shared/verify-email/domain/services/`) и зарегистрируйте его вместо `DevEmailSender`.

## Миграции

| Файл | Что создаёт |
|---|---|
| `0001_init_auth_users.sql` | схему `auth`, таблицу `auth.users` |
| `0002_init_auth_sessions.sql` | `auth.sessions` |
| `0003_auth_email_codes.sql` | `auth.pending_registrations`, `auth.login_email_codes` |

Применённые файлы не редактируются: изменение схемы идёт в новый `0004_*.sql`. Применить вручную:

```bash
psql "postgres://<user>:<password>@localhost:5432/<db>" -f migrations/0004_*.sql
```

## API

Базовый адрес `http://localhost:8082`. Тела запросов и ответов в JSON.

### Ошибки

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "Some fields are invalid",
    "details": [
      { "field": "password", "code": "INVALID_PASSWORD", "message": "..." }
    ]
  }
}
```

`details` есть только у `VALIDATION_FAILED`. Ошибки, общие для всех эндпоинтов:

| Статус | Код | Когда |
|---|---|---|
| 400 | `INVALID_JSON` | Тело — не валидный JSON |
| 400 | `INVALID_BODY` | Корень JSON — не объект |
| 400 | `INVALID_REQUEST_FIELDS` | Поле отсутствует или имеет неверный тип |
| 400 | `VALIDATION_FAILED` | Поля не прошли правила; все ошибочные поля перечислены в `details` |
| 401 | `UNAUTHORIZED` | Защищённый эндпоинт без действующего токена |

Коды полей в `details`: `INVALID_LOGIN`, `INVALID_EMAIL`, `INVALID_PASSWORD`, `INVALID_USERNAME`, `INVALID_DISPLAY_NAME`.

### Авторизация

Защищённым эндпоинтам (`/auth/me`, `/auth/logout`, `/auth/logout/all`) нужен заголовок:

```http
Authorization: Bearer <access_token>
```

Токен — 32 случайных байта; в базе хранится только его SHA-256-хеш (`auth.sessions.token_hash`). Сессия живёт 30 дней.

### Регистрация

#### `POST /auth/register/start`

```json
{ "login": "john_doe", "email": "john@example.com", "password": "Password123" }
```

**201** `{ "registration_id": "uuid" }`. На e-mail уходит 4-значный код, он действует 15 минут.

| Статус | Код | Когда |
|---|---|---|
| 409 | `CONFLICT` | Незавершённая регистрация с этим e-mail уже есть, в том числе просроченная; удалите её через `register/cancel` |

На этом шаге e-mail не сверяется с существующими пользователями; занятый e-mail вернёт `complete-profile` с кодом `EMAIL_TAKEN`.

#### `POST /auth/register/verify-email`

```json
{ "registration_id": "uuid", "code": "1234" }
```

**200** `{ "verified": true }`

| Статус | Код | Когда |
|---|---|---|
| 400 | `INVALID_REGISTRATION` | Неизвестный `registration_id` |
| 400 | `INVALID_EMAIL_CODE` | Неверный код |
| 400 | `EMAIL_CODE_EXPIRED` | Коду больше 15 минут |
| 400 | `EMAIL_CODE_ATTEMPTS_EXCEEDED` | 5 неверных попыток |

#### `POST /auth/register/complete-profile`

```json
{ "registration_id": "uuid", "username": "john_doe", "display_name": "John Doe" }
```

**201**

```json
{
  "id": "uuid",
  "email": "john@example.com",
  "username": "john_doe",
  "display_name": "John Doe",
  "created_at": "2026-05-19T00:00:00.000Z"
}
```

| Статус | Код | Когда |
|---|---|---|
| 400 | `INVALID_REGISTRATION` | Неизвестный `registration_id` |
| 400 | `EMAIL_NOT_VERIFIED` | Шаг `verify-email` не пройден |
| 409 | `EMAIL_TAKEN` | E-mail принадлежит существующему пользователю |
| 409 | `USERNAME_TAKEN` | Имя пользователя занято |

#### `POST /auth/register/cancel`

```json
{ "registration_id": "uuid" }
```

**200** `{ "cancelled": true }`

### Вход

#### `POST /auth/login/password`

```json
{ "identifier": "john@example.com", "password": "Password123" }
```

`identifier` — логин или e-mail.

**200**

```json
{
  "access_token": "opaque-token",
  "user": {
    "id": "uuid",
    "email": "john@example.com",
    "username": "john_doe",
    "display_name": "John Doe",
    "created_at": "2026-05-19T00:00:00.000Z"
  },
  "expires_in": 2592000
}
```

`expires_in` в секундах (30 дней).

| Статус | Код | Когда |
|---|---|---|
| 401 | `INVALID_CREDENTIALS` | Неизвестный идентификатор или неверный пароль |

#### `POST /auth/login/code/request`

```json
{ "identifier": "john@example.com" }
```

**200** `{ "sent": true }`, в том числе для неизвестного идентификатора.

| Статус | Код | Когда |
|---|---|---|
| 429 | `EMAIL_CODE_RESEND_TOO_SOON` | С прошлого кода для этого аккаунта прошло меньше 60 секунд |

#### `POST /auth/login/code/verify`

```json
{ "identifier": "john@example.com", "code": "1234" }
```

**200**, тело такое же, как у `login/password`.

| Статус | Код | Когда |
|---|---|---|
| 400 | `INVALID_CREDENTIALS` | Неизвестный идентификатор |
| 400 | `INVALID_EMAIL_CODE` | Неверный код или нет активного кода |
| 400 | `EMAIL_CODE_EXPIRED` | Коду больше 15 минут |
| 400 | `EMAIL_CODE_ATTEMPTS_EXCEEDED` | 5 неверных попыток |

### Сессия

| Эндпоинт | Ответ 200 |
|---|---|
| `GET /auth/me` | объект пользователя, как в `complete-profile` |
| `POST /auth/logout` | `{ "ok": true }`; удаляет сессию токена из запроса |
| `POST /auth/logout/all` | `{ "ok": true }`; удаляет все сессии пользователя |

### Служебные

| Эндпоинт | |
|---|---|
| `GET /` | информация о сервисе |
| `GET /health` | проверка работоспособности |

## Структура

```
lib/src/
├── server.dart              # пайплайн, HTTP-сервер, корректная остановка
├── app_module.dart          # корневой роутер: /, /health, /auth
├── core/
│   ├── config/              # DbConfig из окружения
│   ├── data/                # миксин разбора ошибок Postgres
│   ├── di/                  # get_it + injectable, пул соединений
│   ├── api/                 # JSON-ответы
│   └── errors/              # иерархия AppException, коды ошибок
├── middleware/              # логирование, ошибки, авторизация
└── features/auth/
    ├── auth_controller.dart # маршруты /auth/*
    ├── register/            # start, verify_email, complete_profile, cancel
    ├── login/               # password, request, verify
    ├── logout/
    ├── me/
    └── shared/              # токены, коды из писем, сроки жизни, политики
```

У каждого действия есть слои `api` (DTO, мапперы), `domain` (use case, интерфейс репозитория, валидация) и `data` (SQL-репозиторий).

## Тесты

```bash
dart test
```

59 юнит-тестов, база данных не нужна. Тесты эндпоинтов в `test/unit/features/auth/api/` прогоняют запросы через настоящий роутер и middleware с поддельными use case. Защищённые маршруты проверяются через тот же `authMiddleware`, что и в продакшене.

## Ручная проверка

Коллекции и окружение для Postman лежат в [`postman/`](postman). При запущенном сервере:

1. `register/start` → взять код из лога → `register/verify-email` → `register/complete-profile`.
2. `login/password` или `login/code/request` + `login/code/verify` → скопировать `access_token`.
3. `GET /auth/me` с токеном → `200`.
4. `POST /auth/logout` → `GET /auth/me` → `401`.
