# API Yatube

## Описание

Yatube — API для публикаций, комментариев, сообществ и подписок. Публикации,
комментарии и список сообществ доступны всем. Пользователи с JWT-токеном могут
публиковать записи, оставлять комментарии, изменять и удалять свой контент,
а также подписываться на авторов и искать по своим подпискам.

Проект использует Django, Django REST Framework, Simple JWT и SQLite.
Описание всех маршрутов и полей доступно в [Redoc](http://127.0.0.1:8000/redoc/).

## Установка

Выполните команды из корневой директории проекта с Python 3.10.

```text
python -m venv .venv
```

Активируйте окружение в PowerShell.

```powershell
.\.venv\Scripts\Activate.ps1
```

В Linux или macOS используйте команду `source .venv/bin/activate`.
Установите зависимости, примените миграции и запустите сервер.

```text
python -m pip install -r requirements.txt
python yatube_api/manage.py migrate
python yatube_api/manage.py createsuperuser
python yatube_api/manage.py runserver
```

Для входа в [административную панель](http://127.0.0.1:8000/admin/) используйте
созданную учётную запись. В панели можно добавлять пользователей и сообщества.

## Примеры запросов

Запросите токены для существующего пользователя.

```http
POST /api/v1/jwt/create/
Content-Type: application/json

{"username": "alice", "password": "<пароль>"}
```

Создайте публикацию, подставив полученный токен `access`.

```http
POST /api/v1/posts/
Authorization: Bearer <access>
Content-Type: application/json

{"text": "Моя первая публикация"}
```

Прочитайте публикации с пагинацией. `offset` задаёт число записей, которые
нужно пропустить. Без `limit` API возвращает обычный список.

```http
GET /api/v1/posts/?limit=10&offset=0
```

Подпишитесь на существующего пользователя `bob`.

```http
POST /api/v1/follow/
Authorization: Bearer <access>
Content-Type: application/json

{"following": "bob"}
```

Найдите подписки по имени автора.

```http
GET /api/v1/follow/?search=bob
Authorization: Bearer <access>
```

## Тесты

Запустите `python -m pytest` из корневой директории проекта.
