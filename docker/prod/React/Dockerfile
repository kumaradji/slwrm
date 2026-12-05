### Builder ###
FROM node:24-alpine AS builder

WORKDIR /app/frontend

COPY ./frontend/package*.json ./
RUN npm ci

COPY ./frontend ./
RUN npm run build

### Runtime ###
FROM node:24-alpine

RUN npm install -g serve

WORKDIR /app/frontend

COPY --from=builder /app/frontend/build ./build
COPY --from=builder /app/frontend/public/videos ./build/videos

EXPOSE 3000

CMD ["serve", "-s", "build", "-l", "3000"]