# Effective Mobile - Простое веб-приложение

Простое веб-приложение с Node.js backend и Nginx reverse proxy, упакованное в Docker.  
Проект демонстрирует базовую настройку backend-сервиса и обратного прокси через Nginx.

---

## Структура проекта
```
effective_mobile_tz/
├── backend/
│ ├── Dockerfile
│ └── index.js
├── nginx/
│ ├── Dockerfile
│ └── nginx.conf
├── docker-compose.yml
└── README.md
```
- **backend/** — Node.js сервер, отвечает на `/` текстом `"Hello from Effective Mobile!"`  
- **nginx/** — Nginx reverse proxy, проксирует запросы к backend  
- **docker-compose.yml** — поднимает два сервиса и настраивает сеть  

---


## Запуск проекта

1. Клонируйте репозиторий:

```
git clone <url_репозитория>
cd effective_mobile_tz
```

Соберите и запустите контейнеры:
```
docker compose build
docker compose up -d
```

Проверьте работоспособность:
```
curl http://localhost:8080
```

Ожидаемый результат:
```
Hello from Effective Mobile!
```

Список использованных технологий:
- Docker
- Docker Compose
- Node.js
- Nginx
