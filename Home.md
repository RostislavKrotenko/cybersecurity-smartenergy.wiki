# SmartEnergy Cyber-Resilience Analyzer

<<<<<<< HEAD
Система моделювання кібератак на компоненти розумних енергомереж та оцінки ефективності політик безпеки.

## Архітектура

Платформа складається з чотирьох модулів:

| Модуль | Призначення |
|--------|-------------|
| **Emulator** | Генерує синтетичні події безпеки (brute-force, DDoS, telemetry spoofing, outages) |
| **Normalizer** | Конвертує сирі логи у єдиний нормалізований формат |
| **Analyzer** | Детекція загроз, кореляція алертів у інциденти, метрики стійкості (Availability, MTTD, MTTR) |
| **Dashboard** | Streamlit UI з графіками та таблицями в реальному часі |

### Потік даних
=======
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
>>>>>>> ab3854e (docs(wiki): оновити core-сторінки українською за актуальним кодом)

1. `live_direct`
- Emulator -> events.jsonl -> Analyzer

<<<<<<< HEAD
Події генеруються у UTC, нормалізуються та аналізуються по кожній політиці. Дашборд конвертує timestamps у вибраний користувачем часовий пояс лише для відображення.

### Моделювання безпекових контролів

Усі безпекові контролі, що згадуються у проєкті (MFA, RBAC, rate limiting, network segmentation тощо), **моделюються через параметри детекції та коефіцієнти впливу**, визначені у `policies.yaml`. Прототип не інтегрується з реальним IAM-провайдером, MFA-сервісом чи файрволом. Ефект кожного контролю виражається набором мультиплікаторів (`mttd_multiplier`, `mttr_multiplier`, `prob_multiplier`, `impact_multiplier`, `threshold_multiplier`, `window_multiplier`), що змінюють чутливість детекції та тайминг інцидентів. Детальніше — на сторінці [[Policies]].

## Сторінки

- [[Architecture]] -- детальна архітектура системи
- [[Scenarios]] -- сценарії атак та фоновий трафік
- [[Detection-Rules]] -- правила детекції та їх параметри
- [[Policies]] -- моделі політик безпеки та мультиплікатори
- [[Metrics]] -- визначення метрик стійкості та формули
- [[Event-Contract]] -- схема нормалізованих подій та конвенції timestamps
- [[Normalizer]] -- парсинг сирих логів
- [[Running]] -- запуск системи локально та у Docker
- [[Development]] -- розробка та тестування

## Швидкий старт

```bash
# Локальний демо-режим
make demo-local

# Docker live-режим (рекомендовано)
docker compose --profile live_direct up --build
```

Дашборд: http://localhost:8501
=======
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
>>>>>>> ab3854e (docs(wiki): оновити core-сторінки українською за актуальним кодом)
