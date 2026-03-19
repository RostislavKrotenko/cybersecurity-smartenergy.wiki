# SmartEnergy Cyber-Resilience Analyzer

Ласкаво просимо до Wiki проєкту SmartEnergy Cyber-Resilience Analyzer.

Це прототип closed-loop кіберреагування: від генерації/нормалізації подій до автоматичних дій і відображення стану компонентів у live-дашборді.

## Загальна архітектура

| Модуль | Роль |
|---|---|
| Emulator | Генерація фонових та атакуючих подій, live-потік, closed-loop застосування дій |
| Normalizer | Перетворення сирих логів у єдиний Event Contract |
| Analyzer | Детекція, кореляція, метрики, рішення (actions), обробка ACK |
| Dashboard | Візуалізація KPI, інцидентів, дій та станів компонентів |

## Live профілі

1. `live_direct`
- Emulator -> events.jsonl -> Analyzer

2. `live_normalized`
- Emulator -> raw logs -> Normalizer -> normalized.jsonl -> Analyzer
- Окремо Analyzer читає raw `events.jsonl` як state-stream

## Що важливо знати

- Час зберігається в UTC.
- Dashboard конвертує час лише для відображення.
- Для `db` та `network` працюють окремі виконавці (`db_writer`, `network_sim`) з ACK у `actions_applied.jsonl`.
- У Analyzer є захист від action-storm: cooldown і lock для `restore_db`.

## Розділи Wiki

- [[Running]] — як запускати проєкт (локально та Docker)
- [[Event-Contract]] — схема нормалізованої події та формати
- [[Policies]] — політики безпеки, playbook і логіка реагування
- [[Metrics]] — формули метрик і трактування downtime
