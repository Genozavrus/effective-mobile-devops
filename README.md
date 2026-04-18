# Effective Mobile — тестовое DevOps

Простое веб-приложение за **nginx** reverse proxy в Docker.

## Архитектура

```
[ Host :80 ] → nginx (контейнер) → backend Python :8080 (только внутри Docker-сети)
```

- Снаружи доступен только **порт 80** nginx.
- Backend слушает **8080** и не пробрасывается на хост.

## Требования

- Docker
- Docker Compose v2 (`docker compose`)

## Запуск

```bash
docker compose up -d --build
```

При занятом порту 80:

```bash
NGINX_HOST_PORT=8080 docker compose up -d --build
curl "http://localhost:${NGINX_HOST_PORT:-80}"
```

## Проверка

```bash
curl http://localhost
```

Ожидаемый ответ (тело ответа):

```
Hello from Effective Mobile!
```

Проверка, что backend **не** доступен с хоста напрямую:

```bash
curl -v --connect-timeout 2 http://127.0.0.1:8080 || echo "OK: 8080 closed on host"
```

Должно завершиться ошибкой подключения (порт не опубликован).

## Остановка

```bash
docker compose down
```

## Технологии

- Python 3.12 (`http.server`-совместимый обработчик)
- nginx 1.26 (официальный образ Alpine)
- Docker Compose
