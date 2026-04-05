# Архітектура

## Високорівневий потік

```text
Emulator -> data/live/events.jsonl -> Analyzer -> out/*.csv -> API -> Frontend

Analyzer -> data/live/actions.jsonl -> Executors (db_writer/network_sim/emulator world)
         <- data/live/actions_applied.jsonl (ACK)
```

## Основні модулі

| Модуль | Призначення |
|---|---|
| Emulator | Генерація фонового та атакуючого трафіку, closed-loop застосування частини дій |
| Analyzer | Детекція, кореляція, метрики, playbook-рішення, ACK-підтвердження |
| API | REST-інтерфейс для читання інцидентів, дій, стану і метрик |
| Frontend | Live-візуалізація KPI, інцидентів, дій і станів компонентів |
| Normalizer | Опціональний парсинг сирих логів у Event Contract (`normalized.jsonl`) |

## Docker профілі

1. `live`
- Повний closed-loop: Emulator + Analyzer + API + Frontend + Postgres + виконавці (`db_writer`, `network_sim`).
- Перед стартом виконується `init`, який очищає runtime-артефакти (`data/live`, `out`, `logs/live`).

2. `api`
- Окремий REST API без live-циклу (працює з уже згенерованими артефактами в `out/`).

## Closed-loop виконавці

1. `db_writer`
- Обробляє `backup_db`, `restore_db`, `corrupt_db`.
- Пише ACK у `actions_applied.jsonl`.

2. `network_sim`
- Обробляє `degrade_network`, `reset_network`.
- Пише ACK і state events (`network_degraded`, `network_reset_applied`).

3. Emulator world
- Обробляє `enable_rate_limit`, `isolate_component`, `block_actor`, інші soft-action стани.

## Стійкість пайплайна дій

У `analyzer.pipeline` для watch-режиму є:

1. cooldown/throttle для дублюючих actions;
2. lock для `restore_db` (новий restore не емітиться, поки попередній unresolved).

Це запобігає action-storm і лавині `restore_failed`.

## Основні файли артефактів

- `data/live/events.jsonl`
- `data/live/normalized.jsonl`
- `data/live/actions.jsonl`
- `data/live/actions_applied.jsonl`
- `out/incidents.csv`
- `out/results.csv`
- `out/actions.csv`
- `out/state.csv`

## Час

- Зберігання: UTC.
- Frontend/API можуть конвертувати у локальний timezone лише для відображення.
