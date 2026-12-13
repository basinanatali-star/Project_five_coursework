# Трекер полезных привычек

## Описание проекта

Трекер полезных привычек — REST API-приложение на Django REST Framework для создания и отслеживания полезных и приятных привычек.

## Возможности

- Регистрация и авторизация пользователей.
- Создание, просмотр, редактирование и удаление привычек.
- Просмотр публичных привычек.
- Проверка правил создания привычек.
- Пагинация списка привычек.
- Подключение Telegram для получения напоминаний.
- Автоматическая отправка уведомлений с помощью Celery.
- Документация API через Swagger и ReDoc.

## Используемые технологии

- Python
- Django
- Django REST Framework
- PostgreSQL
- Redis
- Celery
- Nginx
- Docker
- Docker Compose
- GitHub Actions
- Simple JWT
- Telegram Bot API
- drf-spectacular

## Локальная установка и запуск

1. Клонировать репозиторий:

   ```bash
   git clone https://github.com/basinanatali-star/Project_five_coursework.git
   ```

2. Перейти в папку проекта:

   ```bash
   cd Project_five_coursework
   ```

3. Создать файл `.env` на основе `.env.template` и заполнить необходимые переменные окружения:

   - `SECRET_KEY` — секретный ключ Django.
   - `DB_NAME` — название базы данных.
   - `DB_USER` — пользователь PostgreSQL.
   - `DB_PASSWORD` — пароль PostgreSQL.
   - `DB_HOST` — адрес базы данных.
   - `DB_PORT` — порт PostgreSQL.
   - `TELEGRAM_BOT_TOKEN` — токен Telegram-бота.
   - `CELERY_BROKER_URL` — адрес Redis для Celery.
   - `CELERY_RESULT_BACKEND` — адрес хранилища результатов Celery.
   - `ALLOWED_HOSTS` — разрешённые адреса приложения.

4. Запустить все контейнеры одной командой:

   ```bash
   docker compose up -d --build
   ```

5. Проверить работу контейнеров:

   ```bash
   docker compose ps
   ```

Для остановки контейнеров:

```bash
docker compose down
```

## Docker Compose

Для запуска проекта используются следующие сервисы:

- **web** — Django и Gunicorn.
- **db** — база данных PostgreSQL.
- **redis** — брокер сообщений и хранилище результатов Celery.
- **celery** — выполнение фоновых задач.
- **celery-beat** — запуск задач по расписанию.
- **nginx** — веб-сервер и проксирование запросов к Django.
- **telegram_bot** — Telegram-бот для напоминаний.

Все сервисы описаны в файле `docker-compose.yml`.

## Документация API

После запуска проекта документация доступна по следующим адресам.

Локально:

- Swagger: http://localhost/api/docs/
- ReDoc: http://localhost/api/redoc/
- Схема API: http://localhost/api/schema/

На удалённом сервере:

- Swagger: http://153.51.183.9/api/docs/
- ReDoc: http://153.51.183.9/api/redoc/
- Схема API: http://153.51.183.9/api/schema/

## CI/CD и GitHub Actions

В проекте настроен GitHub Actions для автоматической проверки и деплоя.

Workflow выполняет следующие действия:

1. Запускает тесты проекта.
2. Проверяет код с помощью Flake8 и Black.
3. Проверяет возможность сборки Docker-образа.
4. После успешного выполнения проверок запускает деплой на удалённый сервер.

Проверки запускаются при отправке изменений в ветку `termwork` и при создании Pull Request в ветку `develop`.

Автоматический деплой выполняется при отправке изменений в ветку `termwork`, если все проверки прошли успешно.

## Деплой на удалённый сервер

Для деплоя используется виртуальная машина Yandex Cloud с установленными Docker и Docker Compose.

Для подключения GitHub Actions к серверу настроены секреты репозитория:

- `SERVER_HOST` — IP-адрес сервера.
- `SERVER_USER` — имя пользователя сервера.
- `SERVER_SSH_KEY` — приватный SSH-ключ для подключения.

После успешного выполнения проверок GitHub Actions подключается к серверу по SSH, получает последние изменения из ветки `termwork` и пересобирает и запускает контейнеры.

Для просмотра состояния контейнеров на сервере используется команда:

```bash
docker compose ps
```

Telegram Bot предусмотрен в Docker Compose для локальной работы проекта. На удалённом сервере этот контейнер не запускается.

Приложение на удалённом сервере доступно по адресу:

http://153.51.183.9/api/docs/
