FROM node:18-alpine

RUN addgroup -S em_app && adduser -S em_app -G em_app

WORKDIR /app

COPY index.js .

EXPOSE 8080

USER em_app

CMD ["node", "index.js"]
