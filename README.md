# ДушуГрею

## Описание
Веб-приложение, созданное с использованием Django на серверной стороне и React на клиентской стороне. Проект включает в себя функциональность чатов для обычных пользователей и VIP-пользователей, а также мастер-классы и корзину для покупок.

## Локальный запуск (Docker)

1. Скопируйте env-файл:
```
cp backend/.env.dev.example backend/.env
```

2. Впишите SECRET_KEY:
```
python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"
```

3. Поднимите контейнеры:
```
make dev-up
```

4. Примените миграции, создайте суперпользователя, соберите статику:
```
make dev-migrate
make dev-superuser
make dev-static
```
5. Приложение: http://localhost, админка http://localhost/admin

## Лицензия
Этот проект лицензирован под MIT License - подробности см. в файле [LICENSE](LICENSE).
