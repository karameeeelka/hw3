# homework
## Запуск:
1. Создать файл `.env` на основе примера:
```bash
cp .env.example .env
```
2. Собрать Docker-образ:
```bash
docker compose up -d --build
```
3. Проверить состояние контейнеров:
```bash
docker compose ps
```
4. Посмотреть логи:
```bash
docker compose logs
```
Настройки Compose:
1. `GREETING` — текст приветствия из `.env`

2. `STORAGE=redis` — выбор Redis в качестве хранилища

3. `ports` — публикация порта приложения на компьютере

4. `depends_on` с условием `service_healthy` — ожидание готовности Redis перед запуском приложения

5. `healthcheck` — проверка доступности приложения

6. Используется образ `redis:7.4-alpine`

7. Именованный volume `redis-data` используется для хранения данных в `/data`
