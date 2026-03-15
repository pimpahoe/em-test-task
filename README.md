# Effective Mobile — DevOps Test Task

Простое веб-приложение, развёрнутое в Docker-контейнерах с nginx в роли reverse proxy.

## Стек технологий

| Компонент | Технология         |
|-----------|--------------------|
| Backend   | Python 3.12-slim   |
| Proxy     | nginx 1.27-alpine  |
| Оркестрация | Docker Compose   |
| Сеть      | Bridge network     |

## Архитектура

```
User / curl
    │
    │  HTTP :80
    ▼
┌─────────────┐
│    nginx    │  (em-nginx)  — публичный, слушает :80
│  port 80    │
└──────┬──────┘
       │  proxy_pass → backend:8080
       │  (внутренняя docker-сеть em-network)
       ▼
┌─────────────┐
│   backend   │  (em-backend) — закрытый, порт не пробрасывается на хост
│  port 8080  │
└─────────────┘
```

Браузер или curl обращается к nginx на порт 80. nginx проксирует запрос на backend-сервис по имени `backend:8080` внутри изолированной docker-сети. Backend отвечает текстом `Hello from Effective Mobile!`.

## Структура проекта

```
.
├── backend/
│   ├── Dockerfile   # образ Python-сервера
│   └── app.py       # HTTP-сервер на stdlib
├── nginx/
│   └── nginx.conf   # конфиг reverse proxy
├── docker-compose.yml
├── .env             # переменные окружения
├── .gitignore
└── README.md
```

## Запуск

### Требования

- Docker >= 24
- Docker Compose >= 2.20

### Шаги

```bash
# 1. Клонировать репозиторий
git clone https://github.com/<your-username>/<repo>.git
cd <repo>

# 2. Запустить
docker compose up -d --build

# 3. Убедиться, что контейнеры здоровы
docker compose ps
```

## Проверка работоспособности

```bash
curl http://localhost
```

Ожидаемый ответ:

```
Hello from Effective Mobile!
```

## Остановка

```bash
docker compose down
```

## Безопасность

- Backend недоступен с хоста — порт 8080 не пробрасывается
- Приложение запускается от непривилегированного пользователя (`appuser`)
- Секреты не хранятся в репозитории (`.env` в `.gitignore` при необходимости)
- nginx монтирует конфиг в режиме read-only (`:ro`)
