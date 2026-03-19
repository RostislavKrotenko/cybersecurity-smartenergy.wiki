# Архітектура

## Високорівневий потік

```text
Emulator -> (raw logs) -> Normalizer -> Analyzer -> out/*.csv -> Dashboard
          \-> data/live/events.jsonl ------^ (state-stream у live_normalized)

Analyzer -> data/live/actions.jsonl -> Executors (db_writer/network_sim/emulator world)
         <- data/live/actions_applied.jsonl (ACK)
```

## Основні модулі

| Модуль | Призначення |
|---|---|
| Emulator | Генерація фонового та атакуючого трафіку, closed-loop застосування частини дій |
| Normalizer | Парсинг сирих логів у Event Contract (`normalized.jsonl`) |
| Analyzer | Детекція, кореляція, метрики, playbook-рішення, ACK-підтвердження |
| Dashboard | Live-візуалізація KPI, інцидентів, дій і станів компонентів |

## Live профілі

1. `live_direct`
- Analyzer читає `data/live/events.jsonl` без Normalizer.

2. `live_normalized`
- Normalizer читає `logs/live/*.log` -> пише `data/live/normalized.jsonl`.
- Analyzer детектить по `normalized.jsonl`.
- Analyzer паралельно читає `events.jsonl` як state-stream.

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
- Dashboard може конвертувати у локальний timezone лише для відображення.
