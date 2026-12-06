# Рабочий процесс и проверки

Указатель: [AGENTS.md](../../AGENTS.md).

## Как работаем

Без bash-скрипта. Антон запускает Codex в этой папке + говорит «продолжай» (или `/loop` skill для self-pacing). Агент следует процессу ниже.
Очередь — `tasks.json` (атомарные, статусы pending/done/blocked). Журнал — `progress.txt`. Между сессиями — `.memory/` (Codex-memory-compiler).
Тяжёлая сессия (≥50 задач выполнено / контекст >70%) → Антон делает `/clear`, новая сессия. Состояние восстанавливается из `tasks.json` + `progress.txt` + `.memory/` + [карты проекта](../../AGENTS.md) и этой инструкции.

## Процесс одной итерации (обязательный)

13 шагов: Pre-flight → Snapshot SHA → Выбор задачи → TDD → Quality gates (CI only) → Coverage gate (95%) → Коммит → tasks.json+progress.txt → Push → Маркер → TG-нотификация → Code review на вехах → Следующая.
Полные команды и детали → `.codex/ITERATION-PROCESS.md`. Читать в начале каждой итерации.

## Жёсткие правила

- TDD строго: тесты ПЕРЕД кодом, всегда
- Одна задача за раз: никаких бонусных правок, занялся → закончи или верни в pending
- Работаем ВСЕГДА в `dev`. Никаких фича-веток, никаких PR — только прямые коммиты в `dev`. `main` ТОЛЬКО через merge из `dev`. Прямые коммиты/push в `main` ЗАПРЕЩЕНЫ — никогда. НИКОГДА не мерджить в main самостоятельно — только по явному приказу пользователя. Зелёный CI НЕ является разрешением. Merge БЕЗ сквоша (fast-forward или обычный merge, НЕ squash merge) — история dev и main должна быть идентична. CI красный → чинить в `dev`. Hook `PreToolUse(Bash:git push origin main)` блокирует несанкционированный push
- Не писать секреты в код/коммит/чат/логи: только `process.env.X` из `.env`
- Phase порядок: сначала все `phase=mvp`, потом `phase=prod-deploy`. Внутри фазы — по dependencies + priority. Из `prod-deploy` бери только когда ВСЕ `mvp` зелёные
- Production deploy в рамках `phase=prod-deploy` (TASK-115..125). Любой rollback / `docker compose down` на production — только через `scripts/rollback.sh` либо ручной command от Антона
- ЗАПРЕТ ИЗМЕНЯЮЩИХ действий на проде: никаких mutating операций через прямой SSH (docker compose up/down/restart, docker exec с записью, psql UPDATE/INSERT/DELETE, ручные migrate, правки файлов на сервере, redeploy руками). Единственный путь изменений в проде: push в dev → зелёный CI → merge dev→main → GHA deploy workflow. Read-only через SSH РАЗРЕШЕН для диагностики: `docker logs`, `docker ps`, `docker inspect`, `psql SELECT`, `cat`/`tail` файлов конфигов, проверка health endpoints, `docker compose ps`. Нарушение mutating-правила = критическая ошибка
- Никаких внешних managed: Supabase / Neon / Vercel / Cloudflare Pages / Fly.io / PostHog Cloud в коде запрещено. Задача требует external service → BLOCKED + согласование
- Threat model: каждый юзер = потенциальный взломщик. Deny-by-default везде (RLS, auth, валидация)
- Bun не Node: `bun run`, `bun test`, `bun add`, `bun install`
- Локально запускать только быстрый linter: `bun run lint`. Все тесты, typecheck, build, coverage, integration/E2E/security — только CI.
- Самоостанов: 5 итераций подряд BLOCKED → стоп, доложи Антону
- Нет idle CI waiting: пока CI бежит — бери следующую pending задачу и работай. Нет задач → читай код и исправляй найденные проблемы. Никогда не пиши "жду CI" без параллельной работы
