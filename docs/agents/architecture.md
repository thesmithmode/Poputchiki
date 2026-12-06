# Архитектура и источники

Указатель: [AGENTS.md](../../AGENTS.md).

## Что это

Poputchiki — Telegram MiniApp для попутчиков ЖК Царёво. Целевая нагрузка: **50 000 одновременных пользователей** — все архитектурные, DB и API решения принимаются с учётом этого масштаба. Стек: TypeScript + Hono + Bun (backend), Vite + React (SPA), self-hosted PostgreSQL 16 в Docker (НЕ Supabase, НЕ Neon, НЕ managed), Docker Compose микросервисы (`api`, `notifier`, `cron`, `webhook`, `web-server`, `postgres`, `nominatim`), Traefik + Let's Encrypt на личном сервере заказчика.
Фаза: full-MVP с автономным go-to-prod. `phase=mvp` (TASK-001..114) → `phase=prod-deploy` (TASK-115..125) → пайплайн деплоя.
RLS identity: НЕТ Supabase `auth.uid()`/`auth.jwt()`. GUC `app.current_user_id`/`app.current_user_tg_id`/`app.current_user_role`, выставляются `apps/api` через `set_config(..., true)` в начале каждой транзакции (SPEC §3.4).
Документы (любое арх/прод решение → сначала docs, потом код):
- `docs/PRD-Poputchiki-v0.1.md` — продуктовые требования (v0.4)
- `docs/SPEC-Architecture-v0.1.md` — архитектура + схема БД (v0.5)
- `docs/OPEN-QUESTIONS-v0.1.md` — слепые зоны и решения (v0.4)
- `docs/AUTOMATION.md` — стратегия автономной разработки

## Стек напоминание

- Backend: TypeScript + Hono + Bun
- Frontend: TypeScript + Vite + React (SPA), отдаётся Caddy за Traefik
- БД: self-hosted PostgreSQL 16 в Docker (`postgres:16-alpine`). НЕ Supabase, НЕ Neon, НЕ managed
- Auth: собственный JWT (HS256, `JWT_SECRET` из env) после HMAC-проверки Telegram initData. Refresh-tokens с ротацией через таблицу `revoked_tokens`
- Realtime: SSE через Hono + Postgres `LISTEN/NOTIFY`. Fallback на 30s polling
- Карта: Leaflet + OpenStreetMap (без API-key)
- Geocoding: self-hosted Nominatim (`mediagis/nominatim`) контейнер с импортом региона Татарстан
- PII: pgcrypto `pgp_sym_encrypt` для phone/apt_number, ключ `PGCRYPTO_KEY` из env
- Тесты: Vitest (unit, integration, contract, security), Playwright (E2E), StrykerJS (mutation, nightly), OWASP ZAP baseline (nightly)
- Lint/format: Biome
- Workspace: Bun workspaces (monorepo: `apps/api`, `apps/notifier`, `apps/cron`, `apps/webhook`, `apps/web-server`, `web`, `packages/shared`)
- Docker: `infra/docker-compose.dev.yml` (local: postgres + nominatim), `infra/docker-compose.prod.yml` (prod: api+notifier+cron+webhook+web-server+postgres+nominatim, опц. observability stack)
- Деплой: GHA workflow `deploy.yml` → build images в GHCR → SSH на сервер → `scripts/deploy.sh ${SHA}` → backup pre-deploy → migrate → docker compose up -d → smoke /health → rollback при fail. Domain: `poputchiki.searchingforgamesforever.online` (поддомены `app.`, `api.`, `webhook.`)
- Observability: pino logs → файл с rotation; опц. Prometheus + Grafana + Uptime Kuma compose; Sentry self-hosted (план A) либо `error_log` table + admin TG-alert (план B)
