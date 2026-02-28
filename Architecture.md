# Архітектура

## Потік даних

```
Emulator ──> data/events.csv (.jsonl)
                │
                ▼
          [Normalizer]  (опціонально: сирі логи → Event Contract)
                │
                ▼
           Analyzer
           ├── Detector     (події → алерти)
           ├── Correlator   (алерти → інциденти)
           ├── PolicyEngine (застосування мультиплікаторів політик)
           ├── Metrics      (інциденти → availability / downtime / MTTD / MTTR)
           └── Reporter     (запис CSV, TXT, HTML, PNG)
                │
                ▼
            out/*
            ├── results.csv
            ├── incidents.csv
            ├── report.txt
            ├── report.html
            └── plots/
                │
                ▼
           Dashboard (Streamlit, порт 8501)
```

У **batch-режимі** Emulator записує CSV-файл одноразово, Analyzer обробляє його, а Dashboard читає результати з `out/`.

У **live-режимі** Emulator безперервно стрімить події як JSONL у `data/live/events.jsonl`, Analyzer хвостить файл у watch-режимі та перераховує результати при кожному циклі опитування, а Dashboard автоматично оновлюється.

## Event Contract (коротко)

Всі модулі обмінюються даними через єдиний канонічний формат подій, визначений у `src/contracts/event.py`. Подія має 12 полів (7 обов'язкових, 5 опціональних). Підтримувані серіалізації: CSV з фіксованим порядком колонок та JSONL (один JSON-об'єкт на рядок). Повний опис -- на сторінці Event-Contract.

## Модулі

### Emulator (`src/emulator/`)

Генерує синтетичні потоки подій SmartEnergy. Читає `config/components.yaml` (топологія інфраструктури) та `config/scenarios.yaml` (фоновий трафік і визначення атак). Підтримує batch (CSV/JSONL) та live (нескінченний JSONL-стрім) режими. Детерміновані результати через `--seed`.

Ключові файли:

| Файл | Відповідальність |
|------|-----------------|
| `engine.py` | Оркеструє фонові генератори та ін'єкцію сценаріїв атак. |
| `devices.py` | Будує індекс пристроїв з `components.yaml`. |
| `noise.py` | Фонові генератори: телеметрія, доступ, авторизація, стан системи. |
| `scenarios/*.py` | По одному класу на сценарій атаки (brute force, DDoS, spoofing, unauthorized cmd, outage). |
| `cli.py` | Argparse CLI з `--seed`, `--days`, `--live`, `--format` тощо. |

### Normalizer (`src/normalizer/`)

Конвертує гетерогенні сирі лог-файли у уніфікований Event Contract CSV. Використовує regex-профілі з `config/mapping.yaml` для парсингу різних форматів логів (API gateway, syslog, edge-пристрої). Рядки, що не вдалося розпарсити, потрапляють у карантинний CSV.

| Файл | Відповідальність |
|------|-----------------|
| `parser.py` | Компілює профілі маппінгу, парсить окремі рядки. |
| `filters.py` | Постпарсинг: дедуплікація та валідація. |
| `pipeline.py` | Оркеструє glob, парсинг, дедуплікацію, запис. |
| `cli.py` | CLI з `--inputs`, `--mapping`, `--out`, `--quarantine`, `--timezone`. |

### Analyzer (`src/analyzer/`)

Аналітичний движок. Приймає події (CSV або JSONL), запускає правила детекції, корелює алерти в інциденти, обчислює метрики стійкості по кожній політиці та записує результати.

| Файл | Відповідальність |
|------|-----------------|
| `detector.py` | Детекція на базі правил: потік подій → алерти. Підтримує brute force, DDoS, telemetry spoofing, unauthorized command та outage. |
| `correlator.py` | Групує алерти в інциденти за correlation ID або за часовим вікном + компонент + threat type. |
| `policy_engine.py` | Завантажує `policies.yaml`, надає мультиплікатори по threat_type для порогів, вікон, MTTD, MTTR, impact. |
| `metrics.py` | Обчислює availability, downtime (злиття інтервалів для severity >= high), середні MTTD, MTTR. |
| `reporter.py` | Записує `results.csv`, `incidents.csv`, `report.txt`, `report.html`, PNG-графіки. |
| `pipeline.py` | Оркеструє повний flow. Підтримує batch та watch режим. |
| `cli.py` | CLI з `--input`, `--policies`, `--watch`, `--horizon-days`. |

### Contracts (`src/contracts/`)

Data-класи, спільні для всіх модулів.

| Файл | Вміст |
|------|-------|
| `event.py` | Dataclass `Event`, `CSV_COLUMNS`, методи серіалізації. |
| `alert.py` | Dataclass `Alert`, що генерується Detector. |
| `incident.py` | Dataclass `Incident` з MTTD/MTTR/impact_score, CSV-серіалізація. |
| `enums.py` | Перелічення `Severity`, `Component`, `EventType`. |

### Dashboard (`src/dashboard/`)

Streamlit веб-додаток. Читає `out/results.csv` та `out/incidents.csv`, відображає KPI-картки, стовпчикові діаграми (availability, downtime, MTTD/MTTR) та таблицю інцидентів з фільтрацією. Кастомна тема через `styles/theme.css`.

### Shared (`src/shared/`)

| Файл | Відповідальність |
|------|-----------------|
| `config_loader.py` | Допоміжний завантажувач YAML. |
| `logger.py` | Централізоване налаштування логування. |
| `seed.py` | Утиліта керування seed. |

## Конфігураційні файли (`config/`)

| Файл | Призначення |
|------|-------------|
| `components.yaml` | Топологія інфраструктури: edge, api, db, ui, collector, inverter, network. Інстанси, IP, зони. |
| `scenarios.yaml` | Параметри фонового трафіку та визначення 5 сценаріїв атак. |
| `rules.yaml` | Правила детекції з вікнами, порогами, межами, підправилами. |
| `policies.yaml` | Три профілі безпекових політик з мультиплікаторами по threat_type. |
| `mapping.yaml` | Профілі парсингу Normalizer для різних форматів логів. |
