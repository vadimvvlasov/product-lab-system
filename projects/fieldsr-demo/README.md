---
kind: project
id: FIELDSR
status: active
production: https://app.field-map.workers.dev
repository: /home/vadim/work/agro-mon/repos/train/fieldsr-demo
verified_at: 2026-01-28
north_star: paying_customers
portfolio_north_star:
month_hours_budget:
paying_customers: 0
revenue_total: 0
---

# Project: fieldsr-demo

> Field boundaries by click: pick a point on map, get AI-detected field polygons from Sentinel-2 satellite imagery. The system runs the [fieldsr](https://github.com/agromonitoring/fieldsr) deep learning model locally on GPU, returning field boundary polygons for a 10km cell. Built as learning project (AI Dev Tools Zoomcamp); no commercial evidence yet, Discover and Screen done retrospectively.

**Роль в Product Lab:** Оценка коммерческой жизнеспособности технологического демо, которое уже работает в production.

**Основная идея:** [[idea-fieldsr-001-automated-field-boundaries]] — автоматическая детекция границ сельскохозяйственных полей из спутниковых снимков для precision agriculture.

## Источники истины в репозитории

| Что | Где |
|---|---|
| Состояние и возможности | README.md, AGENTS.md |
| Спецификация | docs/plan-frontend-v2.md, openapi.yaml |
| Правила для coding agent | AGENTS.md |
| События аналитики и воронка | — |
| Качество / eval | — |
| Мониторинг и ops | systemd unit, runner logs |
| Данные и приватность | .env.example (access keys SHA-256 only) |

## Треки

- **Business:** будут ли платить за автоматическую детекцию границ полей? Кто целевой плательщик: фермер, агросервис, страховая, кредитная организация?
- **Portfolio:** демонстрация работы с ML моделями (fieldsr), спутниковыми данными (Sentinel-2 через Element84), Cloudflare Workers, GPU inference pipeline, geospatial обработка.

## Бюджет часов

`month_hours_budget` не задан — проект пока в оценке.

## Идеи и эксперименты

Ведутся в `ideas/`, `experiments/` и `leads/` этой папки; сводка — в [[registry.base]] и [[leads.base]].

**Главная метрика:**
- Пока платежей нет — пользователи с L4 (реальное использование на своих задачах).
- После появления платной версии — `paying_customers`.
