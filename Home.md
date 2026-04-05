# SmartEnergy Cyber-Resilience Analyzer

Ласкаво просимо до Wiki проєкту SmartEnergy Cyber-Resilience Analyzer.

Це прототип closed-loop кіберреагування: від генерації подій до автоматичних дій і live-відображення стану інфраструктури.

## Загальна архітектура

| Модуль | Роль |
|---|---|
| Emulator | Генерація фонових та атакуючих подій, live-потік, closed-loop застосування дій |
| Analyzer | Детекція, кореляція, метрики, рішення (actions), обробка ACK |
| API | REST API бекенд (FastAPI) |
| Frontend | React-інтерфейс для KPI, інцидентів, дій та станів компонентів |
| Normalizer | Опціональний інструмент для нормалізації сирих логів у Event Contract |

## Live режим

Поточний Docker-режим використовує профіль `live`:

- Emulator -> `data/live/events.jsonl` -> Analyzer
- Analyzer -> `data/live/actions.jsonl` -> виконавці
- Виконавці -> `data/live/actions_applied.jsonl` -> Analyzer
- API + Frontend відображають поточний стан і метрики

## Що важливо знати

- Час зберігається в UTC.
- API та Frontend конвертують час лише для відображення.
- Для `db` та `network` працюють окремі виконавці (`db_writer`, `network_sim`) з ACK у `actions_applied.jsonl`.
- У Analyzer є захист від action-storm: cooldown і lock для `restore_db`.
- Для уникнення помилок запускайте Docker-команди з кореня `cybersecurity-smartenergy` (або з `-f /absolute/path/docker-compose.yml`).

## Розділи Wiki

- [[Running]] — як запускати проєкт (локально та Docker)
- [[Architecture]] — актуальна схема модулів і потоків
- [[Event-Contract]] — схема нормалізованої події та формати
- [[Policies]] — політики безпеки, playbook і логіка реагування
- [[Metrics]] — формули метрик і трактування downtime
- [[Testing]] — стратегія тестування, команди, покриття рівнів та критерії готовності
- [[Integration-Readiness]] — контракт інтеграції, сертифікація адаптерів, надійність, rollout і acceptance-критерії
