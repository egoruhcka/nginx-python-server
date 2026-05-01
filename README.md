# HTTP-сервер с nginx в Docker.

## Архитектура
```
┌─────────┐     ┌─────────┐     ┌──────────┐
│ Client  │────▶│  Nginx  │────▶│  App     │
│ curl    │ 80  │ port 80 │ 8080│ port 8080│
└─────────┘     └─────────┘     └──────────┘
                      │               │
                      └─── Docker network (internal)
                      App не доступен с хоста
```

## Технологии
- Python 3.11 (`http.server`)
- Nginx (`alpine`) — proxy
- Docker + Docker Compose

## Требования
- Docker ≥ 20.10
- Docker Compose ≥ 2.0

## Запуск и остановка
```bash
# 1. Клонировать и перейти в проект
git clone https://github.com/egoruhcka/nginx-python-server
cd nginx-python-server

# 2. подготовка файла с переменными окружения
cp .env.example .env

# 3. Запустить
docker compose up -d --build

# 4. Остановить
docker compose down
```

## Быстрая проверка
```bash
# Основной тест: запрос через nginx
curl http://localhost
# Ответ: Hello from effective mobile

# Backend скрыт от хоста (ожидаемо: Connection refused)
curl http://localhost:8080
# Ответ: Connection refused

# Статус контейнеров и healthcheck
docker compose ps
```

## Структура
```
.
├── backend/
│   ├── Dockerfile
│   └── app.py          # HTTP-сервер на port 8080
├── nginx/
│   ├── nginx.conf      # upstream + proxy_pass
│   └── proxy_params    # стандартные заголовки
├── docker-compose.yml
├── .env                # переменные окружения (не пушим)
├── .env.example        # переменные окружения без секретов (пушим)
├── .gitignore
├── .dockerignore
└── README.md
```
P.s сейчас секретов нет, но на будущее
## Конфигурация (.env)
| Переменная | Значение по умолчанию | Описание |
|------------|----------------------|----------|
| `APP_PORT` | `8080` | Порт backend-сервиса |
| `NGINX_PORT` | `80` | Публикуемый порт |
| `NETWORK_NAME` | `effective-mobile-net` | Имя docker-сети |
| `APP_IMAGE` | `effective-mobile-app` | Имя образа приложения |
| `NGINX_IMAGE` | `nginx:alpine` | Образ nginx |
## Возможные улучшения
- Чтение порта приложения из `.env` через envsubst/шаблонизацию nginx.conf
- Динамическая генерация конфигурации при старте
- Добавление endpoint `/health` для более точного healthcheck

Эти изменения добавили бы гибкости, но усложнили бы проверку базового функционала, поэтому намеренно опущены в рамках тестового задания

## Обоснование архитектурных решений
- В Docker backend оставил `EXPOSE` для документации портов
- Вынес параметры прокси в отдельный файл (`proxy_params`), чтобы при добавлении новых endpoint'ов не дублировать заголовки
- Оставил `curl` в образе backend для удобства отладки и healthcheck