# Effective Mobile - Простое веб-приложение

Простое веб-приложение с Node.js backend и Nginx reverse proxy, упакованное в Docker.  
Проект демонстрирует базовую настройку backend-сервиса и обратного прокси через Nginx.

---

## Структура проекта

effective_mobile_tz/
├── backend/
│ ├── Dockerfile
│ └── index.js
├── nginx/
│ ├── Dockerfile
│ └── nginx.conf
├── docker-compose.yml
└── README.md

markdown
Копировать код

- **backend/** — Node.js сервер, отвечает на `/` текстом `"Hello from Effective Mobile!"`  
- **nginx/** — Nginx reverse proxy, проксирует запросы к backend  
- **docker-compose.yml** — поднимает два сервиса и настраивает сеть  

---

## Запуск проекта

1. Клонируйте репозиторий:

```bash
git clone <url_репозитория>
cd effective_mobile_tz
Соберите и запустите контейнеры:

bash
Копировать код
docker compose build
docker compose up -d
Проверьте работоспособность:

bash
Копировать код
curl http://localhost:8080
Ожидаемый результат:

csharp
Копировать код
Hello from Effective Mobile!
Технологии
Docker

Docker Compose

Node.js

Nginx
