# Langflow FastAPI Proxy

FastAPI-сервис, который выступает прокси между фронтендом (например, Lovable) и [Langflow](https://www.langflow.org/). Принимает запросы с числами, формирует выражение и отправляет его в Langflow-флоу, возвращая ответ пользователю.

## Возможности

- **POST /multiply** — передаёте список чисел, сервис строит выражение вида `a * b * c`, вызывает Langflow и возвращает текстовый результат и сырой JSON.
- **GET /** и **GET /health** — проверка доступности сервиса.
- CORS настроен под фронтенд (Lovable или свой origin).
- Поддержка двух способов авторизации к Langflow: Bearer и `x-api-key`.

## Требования

- Python 3.8+
- Доступный инстанс Langflow с настроенным флоу и API.

## Установка и запуск

```bash
# Клонирование / переход в каталог проекта
cd PE_L_06

# Виртуальное окружение (рекомендуется)
python -m venv .venv
.venv\Scripts\activate   # Windows
# source .venv/bin/activate  # Linux/macOS

# Зависимости
pip install -r requirements.txt

# Переменные окружения — создайте .env (см. ниже)
# Запуск
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

Сервер будет доступен по адресу `http://localhost:8000`. Документация API: `http://localhost:8000/docs`.

## Переменные окружения

Создайте файл `.env` в корне проекта (на Railway/другом хосте задайте Variables).

| Переменная | Обязательная | Описание |
|------------|--------------|----------|
| `LANGFLOW_URL` | Да | URL Langflow (например `http://127.0.0.1:7860` или облачный). Без завершающего `/`. |
| `LANGFLOW_FLOW_ID` | Да | ID флоу в Langflow. |
| `LANGFLOW_API_KEY` | Да | API-ключ для доступа к Langflow. |
| `LANGFLOW_INPUT_TYPE` | Нет | Тип входа (по умолчанию `chat`). |
| `LANGFLOW_OUTPUT_TYPE` | Нет | Тип выхода (по умолчанию `chat`). |
| `LOVEABLE_ORIGIN` | Нет | Origin фронтенда для CORS (например `https://happy-multiply-box.lovable.app`). |
| `CORS_ALLOW_ALL` | Нет | `true` / `1` / `yes` — разрешить все origins (удобно для отладки). |

При отсутствии любой из обязательных переменных приложение не запустится и выведет ошибку.

## API

### GET /

Ответ: `{"status": "up"}`.

### GET /health

Ответ: `{"status": "ok"}`.

### POST /multiply

Тело запроса (JSON):

```json
{
  "numbers": [2, 3, 4],
  "session_id": "optional-session-id"
}
```

- `numbers` — массив из минимум двух чисел (float).
- `session_id` — необязательный идентификатор сессии для Langflow.

Ответ:

```json
{
  "input": "2 * 3 * 4",
  "auth_used": "bearer",
  "result_text": "текст ответа из Langflow",
  "raw": { ... }
}
```

- `input` — сформированное выражение.
- `auth_used` — использованный способ авторизации (`bearer` или `x-api-key`).
- `result_text` — извлечённый текст из ответа Langflow (или `null` при ошибке парсинга).
- `raw` — полный JSON-ответ Langflow.

## Деплой (Railway / Heroku)

В проекте есть `Procfile`:

```
web: uvicorn main:app --host 0.0.0.0 --port $PORT
```

Укажите в настройках сервиса переменные `LANGFLOW_URL`, `LANGFLOW_FLOW_ID`, `LANGFLOW_API_KEY` (и при необходимости остальные). Для продакшена лучше задать конкретный `LOVEABLE_ORIGIN` и не использовать `CORS_ALLOW_ALL=true`.

## Структура проекта

```
PE_L_06/
├── main.py          # FastAPI-приложение и логика прокси к Langflow
├── requirements.txt # Зависимости Python
├── Procfile         # Команда запуска для Railway/Heroku
├── .env             # Локальные переменные (не коммитить)
└── README.md        # Документация
```

## Зависимости

- **fastapi** — веб-фреймворк
- **uvicorn** — ASGI-сервер
- **httpx** — асинхронные HTTP-запросы к Langflow
- **python-dotenv** — загрузка `.env`
- **pydantic** — валидация моделей запросов/ответов
