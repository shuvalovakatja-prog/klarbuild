# Klarbuild (`klarbuild.eu`)

Структура проекта:
- `web/` — только публичные файлы сайта (именно эта папка публикуется на `klarbuild.eu` через Cloudflare Workers Static Assets).
- `фриланс/` — закрытые материалы для продвижения и поиска заказов: план на 14 дней, площадки, прайс, шаблоны откликов и трекер лидов. **На хостинг не попадает.**
- `wrangler.jsonc` — указывает Cloudflare публиковать только `./web`.

## Локальный просмотр сайта
```bash
python3 -m http.server 8788 --bind 127.0.0.1 --directory web
```
Откройте `http://127.0.0.1:8788/`.

## Деплой на Cloudflare Workers
1. Запушьте папку `klarbuild/` в GitHub-репозиторий (если хотите держать `фриланс/` локально и не пушить в GitHub — добавьте `фриланс/` в `.gitignore`; в любом случае Cloudflare отдаёт наружу только `web/`).
2. В Cloudflare Dashboard: **Workers & Pages → Create → Import a repository** → команда `npx wrangler deploy`.
3. Подключите домен **`klarbuild.eu`** и включите **Email Routing** для `hallo@klarbuild.eu`.
