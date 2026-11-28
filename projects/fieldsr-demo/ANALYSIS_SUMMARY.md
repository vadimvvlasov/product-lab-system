# Product Lab Analysis: fieldsr-demo

**Дата анализа:** 2026-01-28  
**Статус:** Идея FIELDSR-001 в `screened`, готова к S-тесту (outreach)  
**Репозиторий:** `/home/vadim/work/agro-mon/repos/train/fieldsr-demo`

---

## 1. Краткое описание проекта (3-5 предложений)

**fieldsr-demo** — веб-приложение для автоматической детекции границ сельскохозяйственных полей из спутниковых снимков Sentinel-2. Пользователь кликает точку на карте, система запускает ML-модель [fieldsr](https://github.com/agromonitoring/fieldsr) на локальном GPU и возвращает векторные полигоны полей для 10×10 км ячейки. Технически зрелое демо (production на Cloudflare Workers, GPU-runner на systemd, React UI, OpenAPI контракт), но **коммерческая гипотеза не проверялась**. Проблема подтверждена академическими источниками и EU-проектами: manual field boundary digitization занимает 20-40 сек/поле, создаёт friction при onboarding в agtech-сервисы. Существуют коммерческие решения (MapMyCrop, EOS, DigiFarm), но pricing непрозрачен, а Google запустил бесплатный cloud API (контраргумент).

---

## 2. Таблица evidence с сигналами L0-L5

| ID | Source | Type | Signal | Segment | Key Finding | Verified |
|---|---|---|---|---|---|---|
| E-001 | MapMyCrop API | vendor | L2 | Agtech services | Commercial vendor exists (API field boundaries) | ❌ |
| E-002 | EOS Crop Monitoring | vendor | L2 | Precision ag | Commercial vendor exists (satellite-based) | ❌ |
| E-003 | DigiFarm | vendor | L2 | Precision ag | "Every precision ag service starts with field boundaries" | ❌ |
| E-004 | Google Ag Platform | vendor | L0 | Agtech services | **Counter-evidence:** Free cloud API (launched 2026) | ❌ |
| E-005 | FieldView pricing | community | L2 | Large farms | $0-649/year for farm management; manual field drawing | ❌ |
| E-006 | Granular review | community | L2 | Agronomy teams | Manual boundary digitizing with version control | ❌ |
| E-007 | ArcGIS Field Maps | community | L2 | GIS teams | Offline GIS capture; requires GIS expertise, manual tracing | ❌ |
| **E-008** | **EU CropCloud project** | **primary** | **L2** | **EU farmers, agtech** | **"5 ha field = 1 min; 66.6M fields = 125 years"** | ❌ |
| **E-009** | **GeoAlert (map makers)** | **primary** | **L2** | **GIS professionals** | **"20-40 sec/field for professional cartographers"** | ❌ |
| **E-010** | **MDPI Remote Sensing** | **primary** | **L2** | **Agtech services** | **"Manual drawing time-consuming, creates disincentives"** | ❌ |
| E-011 | arXiv preprint | primary | L2 | Researchers | "Manual input time-consuming and error-prone" | ❌ |
| E-012 | ResearchGate paper | primary | L2 | Researchers | "Manual processing time-consuming, human error" | ❌ |
| E-013 | MDPI fragmented landscapes | primary | L2 | Smallholder farmers | Difficult in fragmented landscapes (Ethiopia) | ❌ |
| E-014 | ECAAS report | primary | L2 | Global agtech | "Costly at scale; needs continuous updates (crop rotation)" | ❌ |
| E-015 | EveryField (GitHub) | community | L1 | Researchers | Open-source field delineation from Sentinel-2 | ❌ |
| E-016 | Delineate-Anything | community | L1 | Researchers | Foundation model for field boundaries (2025) | ❌ |
| E-017 | Agribound (GitHub) | community | L1 | Researchers | Toolkit combining foundation models | ❌ |
| E-018 | Courseplay issue | community | L1 | Gaming (not ag) | Field detection failed (Farming Simulator mod) | ❌ |

**Итого:** 18 свидетельств  
- **13× L2** (конкретные случаи проблемы, измеримые затраты времени, коммерческие альтернативы)
- **4× L1** (open-source проекты, интерес исследователей)
- **1× L0** (Google free API — контраргумент)

**Ключевые L2-сигналы:**
- **Боль:** 1 мин/поле (E-008), 20-40 сек/поле (E-009), time-consuming + friction (E-010)
- **Готовность платить:** Коммерческие vendors существуют (E-001,002,003), FieldView $649/year (E-005)
- **Частота:** Continuous updates из-за crop rotation (E-014)

**Контраргумент:**
- **E-004:** Google Agricultural Understanding Platform (бесплатный cloud API, 2026) — крупный игрок может убить рынок

**Проблема confidence:**
- ❌ **Ни одна строка не verified_by: human** (нужна человеческая проверка для B/A)
- ❌ Нет 3+ independent authors из **целевого сегмента** (agtech services, GIS consultants)
- ❌ Контраргумент не разрешён

---

## 3. Scoring таблица с обоснованием каждой оценки

| Критерий | Вес | Оценка | Баллы | Сигнал | Авторов | Обоснование |
|---|---:|---:|---:|---|---:|---|
| **Боль и затраты** | 30% | **4/5** | **24** | L2 | 5+ | **Заметные потери времени:** 1 мин/поле (E-008), 20-40 сек/поле (E-009), 125 person-years для 66.6M полей (E-008). **Создаёт friction:** "time-consuming and creates disincentives" (E-010), error-prone (E-011,012). **Якорь 4:** "заметные потери: часы в месяц, ошибки, ручной процесс". Не 5 (прямые потери денег), т.к. нет данных о lost revenue или client acquisition cost из-за incomplete onboarding. |
| **Частота** | 20% | **3/5** | **12** | L2 | 3+ | **Якорь 3:** "ежемесячно" — onboarding фермеров (одноразово per farmer), но **continuous updates** due to crop rotation (E-014). Unclear: как часто agtech-сервис onboards новых фермеров? Как часто границы меняются? Conservative estimate: ежемесячная активность для agtech с растущей базой. **Marked `*`** (нет прямых данных о frequency per user). |
| **Готовность платить** | 20% | **3/5** | **12** | L2 | 4+ | **Косвенная:** Существуют коммерческие vendors (MapMyCrop, EOS, DigiFarm E-001,002,003), FieldView $649/year (E-005). **Якорь 3:** "плательщик ясен, бюджет на смежные инструменты/услуги есть". Не 4/5 (не "платят за решение этой задачи"), т.к. **нет direct payment signals от целевого сегмента** (нет L4/L5). **Marked `*`** (нет прямых платежей от agtech за field boundary API). |
| **Доступность аудитории** | 15% | **4/5** | **12** | L1 | — | **Якорь 4:** "своя аудитория/контакты или концентрированный канал, где самопродвижение разрешено". Reddit (r/gis, r/agtech), GIS Stack Exchange, GitHub (issues в открытых проектах), LinkedIn ag groups. **Прямой outreach к публичным авторам жалоб** (E-008-014 авторы доступны через публикации). Не 5 (нет существующей аудитории), но каналы чёткие и допускают участие. |
| **Недостатки альтернатив** | 15% | **3/5** | **8** | L2 | 3+ | **Якорь 3:** "повторяющиеся жалобы на конкретный пробел". **Пробелы:** (1) **Pricing непрозрачен** (MapMyCrop, EOS, DigiFarm не раскрывают API pricing публично E-001,002,003), (2) **Manual tools high friction** (FieldView, Granular требуют ручного обведения E-005,006), (3) **Open-source требует ML expertise** (E-015,016,017), (4) **Google cloud-only** (E-004, нет self-hosted). Не 4/5 (не "решения нет, люди строят workarounds"), т.к. коммерческие решения **существуют** (пусть и с недостатками). |
| **Итого** | **100%** | — | **68** | — | — | **Score 68** → порог `60-74` → **дешёвая проверка** (post, demo, concierge) при confidence A/B; для C — **только S-тест**. |

**Итоговый score:** **68 / 100**

**Интерпретация:**
- **Порог 60-74:** "дешёвая проверка: post, demo, concierge" (для A/B); для C — только S-тест (outreach, research, post, demo)
- **Не проходит порог 75** для `feature | launch` → нужна либо дешёвая проверка, либо повышение score/confidence

---

## 4. Итоговый вердикт: платить будут / unlikely / нужен тест

### **Вердикт: НУЖЕН ТЕСТ (C-идея с S-приоритетом)**

**Обоснование:**

✅ **Проблема подтверждена** (L2):
- Manual field boundary digitization **трудоёмок** (1 мин/поле E-008, 20-40 сек/поле E-009)
- **Создаёт friction** при onboarding (E-010)
- **Масштабируется плохо** (125 person-years для 66.6M полей E-008)

✅ **Существуют коммерческие решения** → подтверждает willingness-to-pay:
- MapMyCrop, EOS, DigiFarm (vendors E-001,002,003)
- FieldView $649/year (E-005)

❌ **НО: Критические неизвестные (confidence C):**
1. **Нет прямых платежей от целевого сегмента** (agtech services, GIS consultants) — нет L3+
2. **Контраргумент не разрешён:** Google бесплатный cloud API (E-004) может убить рынок
3. **Нет human-verified evidence** → нельзя повысить до B/A без проверки
4. **Позиционирование неясно:** Self-hosted/privacy vs Google cloud-only — насколько это важно?

❌ **Score 68 < 75** → не проходит порог для `feature | launch`

**Вывод:**
- **НЕ "платить будут"** — слишком много неопределённости (confidence C, контраргумент, нет L3+)
- **НЕ "unlikely"** — проблема подтверждена, vendors существуют, score 68 reasonable
- ✅ **"НУЖЕН ТЕСТ"** — дешёвая проверка (S) может существенно снизить неопределённость

**Следующий шаг:** **Outreach (S-тест)** к авторам жалоб на manual digitization (GIS forums, Reddit, GitHub) → проверить:
1. Текущие затраты (подтвердить L2 от целевого сегмента)
2. Self-hosted/privacy важность vs Google cloud API
3. Willingness-to-pay при reasonable price point
4. Получить 3+ independent L2 authors → поднять confidence до B

---

## 5. Следующий шаг (если не kill)

### **Эксперимент: Outreach к авторам жалоб на manual field delineation**

**Method:** `outreach` (S-тест, до дня работы)

**Гипотеза:**
1. Agtech-сервисы испытывают конкретные затраты из-за manual field boundary onboarding (подтвердить L2 от целевого сегмента)
2. Self-hosted/privacy-critical вариант имеет ценность vs Google cloud API
3. Willingness-to-pay существует при reasonable price point ($X per API call, $Y per hectare/year, или $Z flat subscription)

**Target segment:**
- GIS consultants, agtech services, precision ag platforms (B2B)
- Авторы жалоб в GIS Stack Exchange, Reddit r/gis, r/agtech
- Участники GitHub issues в field boundary detection проектах (E-015,016,017)

**Message template (English):**
```
Subject: Field boundary automation — interested in your experience

Hi [Name],

I came across your [post/comment/paper] about [manual field delineation / field boundary challenges]. 

I'm researching the problem of field boundary detection for agtech services. I've built a demo (click-to-boundary from Sentinel-2, self-hosted GPU inference) and I'm curious:

1. How much time/money do you currently spend on field boundary onboarding/digitization?
2. What tools do you use? What are their biggest limitations?
3. Would self-hosted/on-premise matter for privacy/compliance reasons, or is cloud API acceptable?
4. Would you pay for an automated API? If yes, what's a reasonable price point?

Happy to share a quick demo if you're interested. No sales pitch — just validating the problem.

[Your contact]
```

**Success criteria (G2):**
- **L2 confirmation:** 3+ independent authors (agtech services, GIS consultants) confirm current time/money costs
- **Positioning clarity:** Self-hosted vs cloud-only importance clarified
- **Willingness-to-pay signal:** At least 1-2 express interest in paid pilot (L3: "show me a demo")
- **Confidence uplift:** If achieved → C → B, можно запускать paid pilot (L5)

**Failure criteria (stop rule):**
- **Google kills the niche:** 5+ responses say "Google API is free and good enough, no need for self-hosted"
- **No willingness-to-pay:** 5+ responses say "we'd only use it if it's free"
- **Problem doesn't exist:** 3+ responses say "manual digitization is not a real pain point"
- If any failure criteria met → decision: `park` or `kill`

**Timebox:** 1 day (6 hours)
- 2 hours: craft messages, identify 15-20 targets (GIS Stack Exchange, Reddit, GitHub, LinkedIn)
- 3 hours: send messages, follow up
- 1 hour: analyze responses, update evidence table

**Budget:**
- `budget_until`: 2026-03-31 (2 months)
- `budget_signal`: L4 (actual usage on real tasks) or L5 (paid pilot)

**After outreach:**
- If **C → B** (3+ L2 authors, human-verified) → next: `demo` with interested parties → L4 or paid pilot → L5
- If **failure criteria met** → decision: `park` (wait for Google API feedback) or `kill` (niche doesn't exist)

---

## Приложения

### A. Competitor landscape

| Product | Type | Pricing | Strengths | Weaknesses |
|---|---|---|---|---|
| **MapMyCrop** | Cloud API | Per-hectare/year or API call; free <1 acre | Automated, high accuracy (IoU >0.95), 0.02 ha min | Pricing not public (need enterprise contact) |
| **EOS Crop Monitoring** | Cloud API | Not disclosed | Satellite-based, crop monitoring bundle | Pricing not public |
| **DigiFarm** | Cloud API | Not disclosed | Precision ag focus | Pricing not public |
| **Google Ag Platform** | Cloud API | **Free** (2026) | Free, crop classification included | Cloud-only (no self-hosted), new (coverage limited) |
| **Climate FieldView** | Farm mgmt platform | $0-649/year | Integrated platform, farm management | Manual field drawing, expensive for small farms |
| **Granular** | Farm mgmt platform | By contact | Version control, audit-ready | Manual digitizing with georeferencing |
| **ArcGIS Field Maps** | GIS software | $500-1000+/user/year | Offline GIS capture, enterprise-grade | Requires GIS expertise, manual tracing, expensive |
| **Open-source** (EveryField, Delineate-Anything, agribound) | GitHub projects | Free | Customizable, no vendor lock-in | Requires ML/GIS expertise, GPU infra, model training |

**Незакрытый разрыв:**
1. **Self-hosted / on-premise** для privacy/compliance → коммерческие API не предлагают (только cloud)
2. **Прозрачный pricing** → MapMyCrop, EOS, DigiFarm требуют enterprise contact
3. **Low-barrier entry** → open-source требует ML expertise, commercial APIs дороги или непрозрачны

### B. Technology stack summary

- **Frontend:** React + Vite + Tailwind v4 + MapLibre GL (dark map-first design)
- **Backend:** Cloudflare Worker (Hono), Neon Postgres + PostGIS, KV (queue, polygons)
- **Inference:** GPU runner (Python) → `fieldsr pipeline` (Docker images fieldsr-core, fieldsr-da, fieldsr-sr)
- **Satellite data:** Sentinel-2 via Element84 Earth Search (free tier)
- **Auth:** Personal access keys (SHA-256 only) + session cookie
- **Deployment:** Cloudflare Workers (free tier), systemd GPU runner (self-hosted)
- **API contract:** OpenAPI 3.1 (openapi.yaml)

**Production status:**
- ✅ Работает на https://app.field-map.workers.dev (personal access keys)
- ✅ GPU runner на systemd (x99 host)
- ✅ OpenAPI contract, e2e tests (Playwright), unit tests
- ❌ Нет analytics, нет paying customers, нет коммерческого positioning

### C. References

**Ключевые источники:**
- [MDPI Remote Sensing 2021](https://www.mdpi.com/2072-4292/13/11/2197) — "manual drawing time-consuming, creates disincentives"
- [EU CropCloud project](https://cordis.europa.eu/project/id/190112197/reporting) — "5 ha field = 1 min; 66.6M fields = 125 years"
- [GeoAlert Medium](https://medium.com/geoalert-platform-urban-monitoring/extraction-of-agricultural-fields-boundaries-using-hi-res-satellite-imagery-24cfeca35486) — "20-40 sec/field for professional cartographers"
- [Google Agricultural Understanding Platform](https://developers.google.com/agricultural-understanding) — free cloud API (контраргумент)

**Методология Product Lab:**
- [[00-model]] — термины, лестница сигналов L0-L5, gates
- [[10-discover]] — Discover: сбор evidence, типы свидетельств
- [[20-screen]] — Screen: scoring, confidence A/B/C, пороги

---

**Создано:** 2026-01-28  
**Агент:** Kiro Product Lab Analysis  
**Следующая дата review:** После outreach S-теста (2026-02-15 ориентировочно)
