# Klarbuild (`klarbuild.eu`)

Структура проекта:
- `web/` — публичные файлы сайта (публикуются через Cloudflare Workers Static Assets).
- `wrangler.jsonc` — конфигурация Cloudflare Workers (`./web`).

## Локальный просмотр
```bash
python3 -m http.server 8788 --bind 127.0.0.1 --directory web
```
Откройте `http://127.0.0.1:8788/`.

## Деплой
Деплой настроен через Cloudflare Workers (`npx wrangler deploy`) из ветки `main`.
