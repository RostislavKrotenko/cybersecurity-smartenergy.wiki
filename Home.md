# SmartEnergy Cyber-Resilience Analyzer

SmartEnergy Cyber-Resilience Analyzer -- це прототип платформи для оцінки кіберстійкості інфраструктури розумних енергомереж. Система емулює реалістичний мережевий трафік та сценарії атак на модельну smart energy grid, а потім аналізує отриманий потік подій за допомогою конфігурованих правил детекції та безпекових політик. Три рівні політик (minimal, baseline, standard) порівнюються паралельно, щоб кількісно оцінити вплив таких засобів захисту як MFA, rate limiting, RBAC та мережева сегментація на час детекції та відновлення. Основний pipeline: Emulator генерує події, Analyzer детектує загрози та корелює їх в інциденти, Dashboard візуалізує результати. Опціональний модуль Normalizer конвертує сирі гетерогенні логи у уніфікований формат Event Contract перед аналізом. Проєкт упакований з Docker Compose для запуску однією командою як у batch, так і в live streaming режимі.

## Вихідні артефакти (out/)

| Файл | Опис |
|------|------|
| `out/results.csv` | Один рядок на політику з агрегованими метриками: availability, downtime, MTTD, MTTR, кількість інцидентів. |
| `out/incidents.csv` | Всі інциденти по всіх політиках з таймінгами, severity та response actions. |
| `out/report.txt` | Людиночитабельний звіт з порівнянням політик та рейтингом ефективних контролів. |
| `out/report.html` | Самодостатній HTML-звіт з тими ж даними. |
| `out/plots/availability.png` | Стовпчикова діаграма порівняння availability між політиками. |
| `out/plots/downtime.png` | Стовпчикова діаграма порівняння downtime між політиками. |
| `out/plots/mttd_mttr.png` | Групована діаграма середніх MTTD та MTTR по політиках. |

## Dashboard (Streamlit UI)

Streamlit-дашборд на порту 8501 надає:

- KPI-картки по кожній політиці (availability, downtime, MTTD, MTTR).
- Інтерактивні стовпчикові діаграми availability та downtime.
- Таблицю інцидентів з фільтрацією за політикою, severity, threat type.
- Підтримку автооновлення у live-режимі.

## Сторінки Wiki

- Architecture -- потік даних, модулі, високорівнева архітектура.
- Event-Contract -- повна схема подій, формати CSV та JSONL, валідація.
- Policies -- політики minimal / baseline / standard та їхні мультиплікатори.
- Scenarios -- п'ять сценаріїв атак та відмов, що емулюються системою.
- Detection-Rules -- параметри правил, пороги та як додати нове правило.
- Normalizer -- парсинг сирих логів, профілі маппінгу, карантин.
- Metrics -- формули для availability, downtime, MTTD, MTTR, impact.
- Running -- команди запуску через Docker та локально.
- Development -- структура репозиторію, тести, лінтинг, правила контрибуції.
