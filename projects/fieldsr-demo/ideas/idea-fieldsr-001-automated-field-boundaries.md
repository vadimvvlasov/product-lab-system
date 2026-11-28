---
kind: idea
id: IDEA-FIELDSR-001
project: "[[projects/fieldsr-demo/README|fieldsr-demo]]"
status: screened
track: business
score: 68
confidence: C
portfolio_value: 4
timebox_hours:
test_cost: S
weeks_to_revenue: 12
weeks_to_revenue_low: 8
weeks_to_revenue_high: 20
weeks_to_revenue_basis: "Outreach к авторам жалоб на manual digitization (Reddit, GIS forums), демо готово, нужна интеграция с их workflow и ценовой эксперимент"
budget_until: 2026-03-31
budget_signal: L4
owner: vadim
created: 2026-01-28
review_date:
origin: existing_project
---

# IDEA-FIELDSR-001: Автоматическая детекция границ полей из спутниковых снимков

> Discover и Screen проведены ретроспективно для работающего демо. Продукт существует, но коммерческая гипотеза не проверялась.

## 1. Проблема и сегмент

**Сегмент:** 
- **Первичный (B2B):** Precision agriculture сервисы, agtech стартапы, консультанты (need field boundaries для crop monitoring, yield estimation, variable rate application)
- **Вторичный:** Страховые и кредитные организации (для верификации площадей, мониторинга рисков)
- **Третичный:** Крупные фермерские хозяйства с собственными GIS-специалистами

**Best-fit сегмент:** Agtech сервисы с существующей базой клиентов-фермеров, которым нужна автоматизация field boundary onboarding и снижение friction при регистрации.

**Ситуация / триггер:** 
- Запуск нового agtech сервиса (crop monitoring, insurance, lending, precision ag platform)
- Онбординг фермера в существующий сервис
- Обновление полевых границ при смене сезона/севооборота
- Верификация площадей для subsidy allocation

**Проблема:** 
Границы сельскохозяйственных полей не записаны в кадастр (в отличие от property boundaries). Цифровые агросервисы просят пользователей вручную обвести свои поля на карте, что:
- **Трудоёмко:** профессиональный картограф тратит 20-40 секунд на одно поле среднего размера; 5 га поле = ~1 минута ручной работы
- **Создаёт барьер входа (friction):** пользователь бросает onboarding, не завершив его
- **Масштабируется плохо:** EU ~34.6M полей, US ~32M (не обновлялись с 2008), 66.6M границ вручную = 125 лет работы одного человека
- **Подвержено ошибкам:** неточные boundary → неточные метрики площади, yield, crop health

**Что люди делают сейчас:**
1. **Вручную обводят на картах** (web UI field drawing tools, GPS-трекинг по периметру)
2. **Платят за manual digitization services** (от картографов, GIS-специалистов)
3. **Используют существующие коммерческие API:** MapMyCrop, EOS Crop Monitoring, DigiFarm (цены непрозрачны или высоки)
4. **Используют open-source решения:** требуют технической экспертизы, ML инфраструктуры, обучения моделей

**Цена проблемы:**
- **Время:** 1 мин на поле × сотни/тысячи полей = дни/недели работы
- **Деньги:** manual digitization услуги, стоимость GIS-специалистов, lost revenue из-за incomplete onboarding
- **Упущенная выручка:** пользователи не завершают регистрацию из-за высокого friction
- **Ошибки:** неточные границы → неправильные расчёты применения удобрений, yield estimation, insurance claims

**Канал доступа к пользователям:**
- Reddit: r/gis, r/agriculture, r/agtech
- GIS forums: GIS Stack Exchange, ESRI Community
- GitHub: Issues в открытых полевых detection проектах
- LinkedIn: precision agriculture groups, agtech communities
- Прямой outreach к авторам жалоб на manual field delineation

### Позиционирование

1. **Best-fit сегмент:** Agtech B2B-сервисы, которым нужна автоматизация field boundary onboarding
2. **Что покупатель делает сейчас:** Просит пользователей вручную обводить поля (high friction) или платит за коммерческие API без прозрачного pricing
3. **Уникальная ценность:** 
   - **Self-hosted GPU inference** → данные не покидают инфраструктуру клиента (privacy, compliance)
   - **Free tier с open model (fieldsr)** → low barrier для экспериментов
   - **Click-to-boundary**: пользователь кликает точку → система возвращает 10km cell полей за секунды
4. **Категория / контекст:** Agtech automation API / field boundary detection service (сравнение с MapMyCrop API, EOS.com, Google Agricultural Understanding Platform)
5. **Доказательство:** 
   - **L2 signals:** Множественные академические статьи и EU-проекты указывают на проблему manual digitization (MDPI, CORDIS)
   - **Существующие коммерческие решения:** MapMyCrop, EOS, DigiFarm → подтверждают willingness-to-pay
   - **L0-L1 сейчас:** нет независимых пользователей, жалоб на конкретные затраты, платежей

## 2. Свидетельства

- Evidence-таблица: [[evidence-idea-fieldsr-001]]
- Независимых первоисточников: 15+ (academic papers, EU projects, vendor sites)
- Самый сильный сигнал (L0–L5): **L2** (конкретные случаи проблемы из публикаций, измеримые затраты времени)
- **Подтверждено:** 
  - **Проблема:** подтверждена (L2) — manual field delineation time-consuming, creates friction, error-prone
  - **Использование:** не подтверждено (нет L3+)
  - **Оплата:** косвенно подтверждена (L2) — существуют коммерческие решения (MapMyCrop, EOS, DigiFarm)
- **Неразрешённый контраргумент:** 
  1. **Google Agricultural Understanding Platform** (2026) предлагает field boundaries + crop classification бесплатно через API — крупный игрок может убить рынок
  2. Фермеры могут не платить за boundaries сами (цена отсечения неизвестна)
- **Что пока неизвестно:**
  1. Кто реальный плательщик: фермер, agtech-сервис, страховая, кредитная организация?
  2. Готовы ли платить за API или предпочтут self-hosted open-source?
  3. Какова price sensitivity и сравнение с manual digitization cost?
  4. Насколько privacy/compliance важны (self-hosted GPU vs cloud API)?
  5. Достаточно ли качества модели fieldsr для production use cases?
  6. Какова частота использования: одноразово при onboarding или recurring (crop rotation tracking)?

### Критическое допущение

- **Допущение:** Agtech-сервисы будут платить за API автоматической детекции полей (или за hosted/managed version), чтобы снизить friction при onboarding фермеров.
- **Категория:** `viability` (willingness-to-pay) + `desirability` (достаточно ли ценность vs Google бесплатный API).
- **Почему оно самое рискованное:** Если Google API закрывает нишу бесплатно, или если privacy/self-hosted не критичны, рыночная ниша исчезает.
- **Какое допущение проверяет следующий тест:** Outreach к авторам жалоб на manual digitization (GIS forums, Reddit) → спросить о текущих затратах, альтернативах, готовности платить за self-hosted API.

### Для теста C

- **Неподтверждённый факт:** Готовность платить за field boundary detection API (особенно self-hosted variant). Нет L3+ сигналов от целевого сегмента.
- **Источник неопределённости:** 
  - Нет человеческой проверки свидетельств (ни одна строка evidence не verified_by: human)
  - Нет независимых авторов из целевого сегмента (только researchers, EU projects, vendors)
  - Контраргумент: Google бесплатный API
- **Что повысит или понизит confidence:**
  - **C→B:** 3+ independent authors (agtech services, GIS consultants) подтверждают проблему и текущие затраты (L2), human-verified evidence
  - **B→A:** Демо с конкретным agtech-сервисом → L4 (используют на реальных задачах) или paid pilot (L5)
  - **C→kill:** Outreach показывает, что Google API полностью закрывает нишу, или что self-hosted не нужен

## 3. Альтернативы

Протокол — [[competitor-scan]]. Лёгкий вариант: каждая корзина заполнена хотя бы одной строкой.

| Корзина | Альтернатива | За что платят / цена | На что жалуются | Что остаётся вручную | Evidence |
|---|---|---|---|---|---|
| Прямые инструменты | MapMyCrop API | Per-hectare/year или API call; free <1 acre | Pricing непрозрачен для API, нужен enterprise контакт | Не найдено | E-001 |
| Прямые инструменты | EOS Crop Monitoring | Не раскрывают pricing публично | Нужен sales контакт | Не найдено | E-002 |
| Прямые инструменты | DigiFarm Automated Field Boundaries | Не раскрывают pricing | Нужен enterprise контакт | Не найдено | E-003 |
| Прямые инструменты | Google Agricultural Understanding Platform | Бесплатно (2026) | Новый, coverage ограничен регионами | Cloud-only, нет self-hosted | E-004 |
| Смежные инструменты | Climate FieldView | $0-649/year (Basic-Plus), data management services | Дорого для мелких ферм, field drawing manual | Ручное обведение полей в UI | E-005 |
| Смежные инструменты | Granular (Corteva) | Pricing by contact | Field boundary verification manual | Ручное редактирование | E-006 |
| Смежные инструменты | ArcGIS Field Maps | $500-1000+/year per user | Дорого, сложная настройка | Offline-capture, но manual tracing | E-007 |
| Услуги | GIS-специалисты / manual digitization | 20-40 sec/field → $X per field or hourly rate | Time-consuming, дорого на масштабе | Всё вручную | E-008 |
| Самодельное (в том числе бесплатные замены) | QGIS + open datasets | Бесплатно | Требует GIS expertise, manual tracing | Manual digitization | E-009 |
| Самодельное (в том числе бесплатные замены) | Open-source ML (EveryField, Delineate-Anything, agribound на GitHub) | Бесплатно | Требует ML expertise, GPU infra, обучение моделей | Настройка pipeline, training data | E-010 |

- **Незакрытый разрыв:** 
  1. **Self-hosted / on-premise** для privacy/compliance → коммерческие API не предлагают
  2. **Простота интеграции:** большинство решений требуют либо manual work (FieldView, Granular), либо ML expertise (open-source)
  3. **Прозрачный pricing:** MapMyCrop, EOS, DigiFarm не раскрывают API pricing публично
- **Где теряется клиент:** 
  - **Привлечение:** нет проблем (проблема известна)
  - **Первый запуск / onboarding:** Google бесплатный API может переключить внимание на cloud-only решение
  - **Основной процесс:** качество модели fieldsr неизвестно для production
  - **Результат:** неизвестно, достаточно ли точности для use cases (insurance, subsidy verification)
  - **Оплата и поддержка:** pricing model не определён (per-API-call, per-hectare, flat subscription, managed service?)
- **«Не найдено»:** Запросы "field boundary detection pricing", "mapmycrop API cost", "EOS field boundaries price"; площадки: vendor sites, Reddit r/agtech, GIS Stack Exchange; дата: 2026-01-28; **что не проверено:** детальный competitor scan с pricing (нужен enterprise contact), жалобы real users на конкретные альтернативы.

## Возможность (опционально)

- **Возможность:** Автоматизация field boundary onboarding для agtech-сервисов, снижение friction и времени регистрации.
- **Вариант A — API-as-a-Service (hosted):** 
  - Cloudflare Workers + managed GPU runner
  - Pricing: per API call или per hectare/month
  - **Тест:** Landing page + pricing calculator + waitlist → L3 (email signup), затем paid pilot → L5
- **Вариант B — Self-hosted / On-premise:**
  - Docker-compose package с fieldsr + runner
  - Pricing: license per GPU или per year, support subscription
  - **Тест:** Outreach к privacy-sensitive agtech (insurance, lending) → demo + pilot
- **Вариант C — Open-source + Enterprise support:**
  - Открыть код полностью, монетизировать support, managed hosting, custom models
  - **Тест:** GitHub release + documentation → measure adoption, outreach для enterprise contracts

**Высокий риск:** Google бесплатный API + неизвестная willingness-to-pay → нужно минимум два варианта решения (hosted API vs self-hosted) с тестами до production-кода.

## 4. Scoring

| Критерий | Вес | Оценка 0–5 | Баллы | Сигнал (L) | Авторов | Evidence / комментарий |
|---|---:|---:|---:|---|---:|---|
| Боль и затраты | 30 | 4 | 24 | L2 | 5+ | Manual digitization: 1 min/field, 125 years for 66M fields (EU project E-011), time-consuming (MDPI E-012), creates friction (MDPI E-013) |
| Частота | 20 | 3 | 12 | L2 | 3+ | Onboarding (one-time), seasonal updates (crop rotation), но frequency per user неизвестна * |
| Готовность платить | 20 | 3 | 12 | L2 | 4+ | Существуют коммерческие решения (MapMyCrop, EOS, DigiFarm E-001,002,003), FieldView $0-649/year (E-005), но нет direct payment signals от целевого сегмента * |
| Доступность аудитории | 15 | 4 | 12 | L1 | — | Reddit (r/agtech, r/gis), GIS forums, GitHub, LinkedIn ag groups, прямой outreach к публичным авторам жалоб |
| Недостатки альтернатив | 15 | 3 | 8 | L2 | 3+ | Pricing непрозрачен (E-001,002,003), Google cloud-only (E-004), manual tools high friction (E-013), open-source требует expertise (E-010) |
| **Итого** | **100** | | **68** | | | |

Оценка без сигнала L2+ помечается `*`.

- **Confidence:** **C** — основная часть оценок опирается на L2 (публикации, EU projects, vendors), но:
  - **Нет human-verified evidence** (ни одна строка evidence не проверена человеком)
  - **Нет 3+ independent authors из целевого сегмента** (agtech services, GIS consultants) — только researchers и vendors
  - **Контраргумент:** Google бесплатный API
  - Для B нужны: 3+ L2-авторов из целевого сегмента, human-verified evidence, отсутствие неразрешённого контраргумента
- **Стоимость проверки:** **S** (до дня) — `outreach` к авторам жалоб на manual digitization (Reddit, GIS forums, GitHub issues) + `demo` (демо уже готово).

## 5. Следующий шаг

**Самый дешёвый следующий тест** (`method`): **outreach** (S)

**Критическая гипотеза:** 
1. Agtech-сервисы испытывают конкретные затраты из-за manual field boundary onboarding (подтвердить L2 от целевого сегмента)
2. Self-hosted / privacy-critical вариант имеет ценность vs Google cloud API
3. Willingness-to-pay существует при reasonable price point

**Почему этот тест:**
- Демо уже готово → не нужен код
- Outreach к публичным авторам жалоб (GIS Stack Exchange, Reddit r/gis, GitHub issues) дешевле, чем building full API
- Быстро проверяет willingness-to-pay и позиционирование vs Google
- Если outreach даёт 3+ L2-авторов из целевого сегмента + interest in demo → confidence поднимается до B, можно запускать paid pilot (L5)

**Что остаётся непроверенным:** 
- Actual payment (L5) — остаётся до paid pilot
- Production quality модели fieldsr — остаётся до реального использования (L4)
- Оптимальный pricing model (per-call, per-hectare, subscription) — остаётся до pricing experiment

## Эксперименты

См. backlinks и [[registry.base]].
