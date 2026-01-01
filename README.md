Простое веб-приложение с Node.js backend и Nginx reverse proxy в Docker.

Структура проекта:

effective_mobile_tz/
├── backend/
│ ├── Dockerfile
│ └── index.js
├── nginx/
│ ├── Dockerfile
│ └── nginx.conf
├── docker-compose.yml
└── README.md

- **backend/** - node.js сервер, отвечает на `/` текстом `"Hello from Effective Mobile!"`
- **nginx/** – nginx reverse proxy, проксирует запросы к backend
- **docker-compose.yml** – поднимает два сервиса и настраивает сеть


## Как запустить проект

1. Клонируйте репозиторий:

git clone url_репозитория
cd effective_mobile_tz

Соберите и запустите контейнеры:

docker compose build
docker compose up -d

для проверки работоспособности, выполните:

curl http://localhost:8080


Ожидаемый результат:

Hello from Effective Mobile!


Использованные технологии:
- Docker
- Docker Compose
- Node.js
- Nginx
