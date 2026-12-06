# Git и секреты

Указатель: [AGENTS.md](../../AGENTS.md).

## .gitignore — ТОЛЬКО для секретов

Разрешено:
- `.env`, `.env.local`, `.env.*.local`
- `*.pem`, `*.key`, `secrets/`
- runtime data volumes внутри проекта (например `.docker-data/`) — исключение, договорились 2026-05-01
Всё остальное коммитится — `node_modules/`, артефакты сборки, логи, кэш. Репо приватный, история нужна полная.
Инструмент сгенерировал широкий `.gitignore` (Next.js, create-vite) → удалить, оставить только наш минимальный.

## Секреты

Два места:
1. GitHub Secrets — `gh secret set <NAME> -R thesmithmode/Poputchiki` (значение через stdin)
2. Локальный `.env` — для разработки и Ralph-цикла. В `.gitignore`, не пушится. `.env.example` — шаблон в репо
Текущие секреты: `BOT_TOKEN`, `ADMIN_TG_ID`, `ADMIN_TG_CHAT_ID`, `POSTGRES_*`, `JWT_SECRET`. Variable: `DOMAIN`.
Никогда не выводить значения секретов в чат/stdout/логи/коммит. Засветил → `gh secret set` перегенерированное + revoke оригинала (bot tokens — `/revoke` в @BotFather).
