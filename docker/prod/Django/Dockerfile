### Builder ###
FROM python:3.12-slim AS builder

WORKDIR /app/backend

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        gcc \
        libpq-dev && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

COPY ./backend/requirements.txt /app/backend/requirements.txt

# Собираем ВСЕ wheels, включая транзитивные зависимости
RUN pip wheel --no-cache-dir --wheel-dir /wheels -r requirements.txt

### Runtime ###
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PIP_NO_CACHE_DIR=1 \
    PIP_DISABLE_PIP_VERSION_CHECK=1

RUN apt-get update && \
    apt-get install -y --no-install-recommends \
        netcat-openbsd \
        curl && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /app/backend

# Ставим пакеты из локальных wheels, без обращения к PyPI
COPY --from=builder /wheels /wheels
COPY --from=builder /app/backend/requirements.txt /app/backend/requirements.txt
RUN pip install --no-index --find-links=/wheels -r /app/backend/requirements.txt && \
    rm -rf /wheels

COPY ./backend /app/backend

EXPOSE 8000

CMD ["gunicorn", "soulwarm.wsgi:application", "--bind", "0.0.0.0:8000"]