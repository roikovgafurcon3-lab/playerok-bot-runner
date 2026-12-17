# Playerok Bot Runner

Публичный раннер для приватного репозитория `roikovgafurcon3-lab/playerok-bot`.

Workflow `.github/workflows/bot.yml` запускается вручную и каждые 5 минут по расписанию:
поднимает раннер на 5ч40м, расшифровывает базу `.state/playerok_bot.db.enc` ключом `STATE_KEY`,
запускает `main.py` и сохраняет состояние обратно в приватный репозиторий.

## Секреты

Settings → Secrets and variables → Actions:

| Секрет | Значение |
|---|---|
| `ENV_FILE` | полный текст `.env` для бота |
| `STATE_KEY` | пароль шифрования базы (новый случайный) |
| `PRIVATE_TOKEN` | GitHub PAT с доступом к приватному `playerok-bot` |
