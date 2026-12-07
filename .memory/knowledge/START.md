# Память Poputchiki: карта по задачам

Это входная карта, а не указание читать всю базу. Открывай 1–3 ссылки, подходящие текущей задаче; за смежными статьями иди в [полный индекс](index.md). Исторические выводы проверяй по текущему коду и CI.

- Бронирования и гонки БД: [место при принятии заявки](concepts/book-seat-on-accept-not-request.md), [атомарный UPDATE](concepts/atomic-update-where-guard.md), [блокировки и пул](concepts/advisory-lock-pool-safety.md).
- Расписание поездок: [генерация дат в SQL](concepts/generate-series-cron-expand.md), [старт cron и расписание](concepts/cron-startup-vs-scheduled-trap.md).
- Telegram Mini App: [кэш JS в WebView](concepts/tg-webview-inprocess-cache.md), [кэш адреса BotFather](concepts/telegram-desktop-miniapp-url-cache.md), [авторизация](concepts/useme-auth-flow.md).
- Карта и загрузка интерфейса: [загрузка карты без блокировки](concepts/non-blocking-map-loading.md), [согласованность фильтров](concepts/feed-map-filter-symmetry.md).
- Уведомления и SSE: [связка notifier и API](concepts/notifier-api-sse-bridge.md), [лимит подключений](concepts/sse-pool-connection-ceiling.md).
- Деплой, проверки и откат: [безопасный deploy.sh](concepts/deploy-bash-set-e.md), [цепочка выкладки](concepts/deployment-pipeline.md), [триггеры CI](concepts/ci-workflow-branch-triggers.md).

Датированные `.memory/daily/` — первоисточники. Открывай только дату из статьи, когда нужно проверить факт.