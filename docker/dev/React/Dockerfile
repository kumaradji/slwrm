FROM node:24-alpine

# Установка рабочей директории
WORKDIR /app/frontend

COPY ./frontend/package*.json ./
RUN npm ci

COPY ./frontend .
RUN npm run build

# Запуск сервера React
RUN npm install -g serve
CMD ["serve", "-s", "build", "-l", "3000"]