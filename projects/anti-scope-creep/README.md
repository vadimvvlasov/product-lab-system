---
kind: project
id: ASC
status: active
stage: Experiment
next_action: "Владелец: подтвердить express-оценку IDEA-ASC-001 (R1.3a)"
next_action_due: 2026-12-28
blocked_by: "До первых DM: R2.0 (ASC #176, #167) и R1.4 (human-проверка лидов)"
last_movement_at: 2026-12-12
production: https://anti-scope-creep.vadimvlasov.workers.dev/
repository: https://github.com/vadimvvlasov/anti-scope-creep/
verified_at: 2026-10-19
north_star: paying_customers
month_hours_budget: 10
paying_customers: 0
revenue_total: 0
---

# Project: Anti-Scope Creep

> Карточка связывает проект с его идеями, экспериментами и репозиторием. Технические факты живут в репозитории; `verified_at` — дата последней сверки.

**Роль в Product Lab:** первый продукт, на котором проверяется весь повторяемый процесс — от web evidence и идеи до release, аналитики и решения о следующих инвестициях.

**Основная идея:** [[idea-asc-001-contract-risk-review]] — проблема, сегмент, свидетельства, неизвестные и score живут в карточке идеи.

## Источники истины в репозитории

| Что | Где |
|---|---|
| Состояние и возможности | [README](https://github.com/vadimvvlasov/anti-scope-creep#readme) — «Current status»; предупреждение о false alarms Groq на коммерческих договорах |
| Спецификация | [`docs/spec.md`](https://github.com/vadimvvlasov/anti-scope-creep/blob/main/docs/spec.md) |
| Правила для coding agent | [`AGENTS.md`](https://github.com/vadimvvlasov/anti-scope-creep/blob/main/AGENTS.md), [`docs/ai-workflow.md`](https://github.com/vadimvvlasov/anti-scope-creep/blob/main/docs/ai-workflow.md) |
| События аналитики и воронка | [`docs/analytics.md`](https://github.com/vadimvvlasov/anti-scope-creep/blob/main/docs/analytics.md), `scripts/funnel.sql` |
| Качество / eval | [`eval/README.md`](https://github.com/vadimvvlasov/anti-scope-creep/blob/main/eval/README.md) (метод), [`docs/eval.md`](https://github.com/vadimvvlasov/anti-scope-creep/blob/main/docs/eval.md) (результаты) |
| Мониторинг и ops | [`docs/architecture.md`](https://github.com/vadimvvlasov/anti-scope-creep/blob/main/docs/architecture.md) § 6 (план, phase 4), [`ops/README.md`](https://github.com/vadimvvlasov/anti-scope-creep/blob/main/ops/README.md) (runbook, инциденты) |
| Данные и приватность | [`docs/ai-data-policy.md`](https://github.com/vadimvvlasov/anti-scope-creep/blob/main/docs/ai-data-policy.md), [`security/README.md`](https://github.com/vadimvvlasov/anti-scope-creep/blob/main/security/README.md) |

### Сверка 2026-10-19

- Аналитика уже работает (PR #38, 2026-10-13): собственный `POST /events`, UTM first-touch, воронка `pageview → signup_completed → analysis_started → report_exported → pro_cta_clicked → pro_waitlist_joined`. Тексты договоров и PII в события не попадают.
- В production идёт проверка спроса Pro ($19/мес, waitlist) — зарегистрирована как [[exp-asc-005-pro-waitlist]].
- Мониторинг: runbook и разборы инцидентов есть; метрики, dashboards и alerts — план phase 4.
- History Search: UI на mock data, backend `POST /query` возвращает `501`. LoRA-классификатор не начат.

### События, которых не хватает экспериментам

Сверх текущей воронки: `sanitized_preview_opened`, `sanitized_preview_edited`, `analysis_confirmed` ([[exp-asc-001-anonymized-preview]]); `history_search_started`, `history_search_completed`, `history_search_helpful` ([[exp-asc-002-history-search]]); `analysis_completed`, `finding_feedback_submitted`, `second_analysis_completed` (качество и retention); `payment_completed` (когда появится оплата). Только минимальные метаданные — правила в `docs/analytics.md`.

## Каналы и посты

Гипотеза серии: целевые англоязычные freelancers сталкиваются с проблемными договорными условиями и готовы попробовать узкий инструмент анализа договоров, если показать конкретный сценарий и прозрачно объяснить обработку данных.

Каналы-кандидаты:

- LinkedIn: посты от личного профиля, кейсы, опросы и демонстрация работающего инструмента.
- Reddit: поиск и полезные комментарии в сообществах о freelance; сначала проверить правила каждого сабреддита, не спамить ссылками.
- Indie Hackers / r/SideProject: отзывы на продукт и инженерный подход; аудитория смещена к builders — не путать её реакцию со спросом целевых покупателей.
- Hacker News Show HN: технический запуск, если продукт соответствует правилам площадки; не делать его единственным каналом.
- Отзывы/сравнения существующих contract review tools: искать систематические жалобы и неудовлетворённые потребности.

Первые пользователи — через прямой контакт, посты — дополнение:

- [[exp-asc-004-outreach]] — outreach к фрилансерам, описавшим проблемный договор (заменяет pain-discovery пост).
- [[exp-asc-010-segment-agencies]] — тот же outreach во втором сегменте: агентства и малый бизнес.

Посты (каждый — отдельный эксперимент `method: post`):

1. ~~Pain discovery~~ — заменён outreach.
2. [[exp-asc-006-case-post]] — разбор обезличенного условия.
3. [[exp-asc-007-demo-post]] — работающий продукт.
4. [[exp-asc-008-feature-post]] — конкретное улучшение (preview или History Search).
5. [[exp-asc-009-follow-up-post]] — результаты улучшений.

Правила для всех постов проекта:

- Не публиковать и не просить присылать конфиденциальные документы в открытые комментарии.
- Не утверждать, что продукт заменяет юриста или гарантирует отсутствие риска.
- Учитывать правила рекламы/самопродвижения площадки.
- Прямо указывать, что продукт внешний и использует AI; объяснять обработку данных до загрузки договора.
- UTM по формату из `docs/analytics.md`: `utm_source=<site>&utm_medium=<post|video|listing|comment>&utm_campaign=<what>`.

После серии: какой канал привёл целевых людей и какие гипотезы подтвердились. Реакция без продуктовых действий — повод проверить предложение и аудиторию, а не объявлять спрос доказанным.

## План применения Product Lab

1. ~~Instrumentation и source attribution~~ — сделано в репо (`docs/analytics.md`).
2. Outreach к авторам свежих тредов о проблемных договорах — [[exp-asc-004-outreach]]; второй сегмент — [[exp-asc-010-segment-agencies]]. Приоритет: это самый быстрый путь к первым пользователям уровня L4.
3. Предпросмотр псевдонимизированного текста как гипотеза доверия — [[exp-asc-001-anonymized-preview]].
4. Посты, которые проверяют проблему и приводят целевую аудиторию; измерять core actions, а не только реакции — серия выше.
5. Text-to-SQL как retention/utility experiment для пользователей с несколькими договорами — [[exp-asc-002-history-search]].
6. Синтетика и LoRA как quality/portfolio workstream — [[exp-asc-003-synthetic-data-lora]]; не считать это свидетельством спроса; в пределах 30% часов, пока нет L5.
7. Discover/Screen для основной идеи ретроспективно: evidence-таблица и scoring в [[idea-asc-001-contract-risk-review]].
8. Выделить стартовый шаблон для следующих MVP из репо (авторизация, `/events` + UTM, диалог цены/waitlist, деплой, smoke test, правила для агента) — задача в репо, не эксперимент.
9. Оплата Pro — только после реализации платной функции; до этого цена проверяется waitlist ([[exp-asc-005-pro-waitlist]]).
10. На регулярном review объединять выводы из public evidence, production events, feedback и оплат.

## Треки

- **Business:** люди реально проверяют договоры, используют результаты, возвращаются и платят.
- **Portfolio:** хороший eval pipeline, безопасный text-to-SQL agent, воспроизводимый LoRA benchmark, documented architecture.

Обе цели допустимы, но отчётность и решения по ним ведутся отдельно. Сводка экспериментов — [[registry.base]], лидов — [[leads.base]] (заметки в `leads/`).

## Бюджет часов

`month_hours_budget: 10` ч/мес (решение владельца 2026-12-21, #45 R1.1b). Бюджет выделен на всю работу по проекту, а не только на эксперименты; плановая и фактическая доли портфельных часов считаются от него ([[00-model]], § Учёт портфельных часов).

**Главная метрика:** `paying_customers`; до релиза платной функции — пользователи с L4 из outreach.
