# Запуск

## Запуск через Docker (основний спосіб)

### Batch-режим (demo)

Генерація подій, аналіз та запуск дашборду однією командою:

```bash
make demo
```

Це послідовно виконує:

1. Збірку Docker-образу.
2. Emulator: генерація `data/events.csv`.
3. Analyzer: аналіз подій, запис `out/results.csv`, `out/incidents.csv`, звітів та графіків.
4. Dashboard: запуск Streamlit UI на порту 8501.

Або покроково:

```bash
# Збірка
docker compose --profile demo build

# Тільки генерація подій
docker compose run --rm emulator

# Тільки аналіз
docker compose run --rm analyzer

# Тільки UI
docker compose up ui
```

### Live-режим (стрімінг)

Безперервна генерація, аналіз та дашборд в реальному часі:

```bash
docker compose --profile live up --build
```

Або через make:

```bash
make docker-live
```

Це запускає три сервіси паралельно:

- `emulator-live` -- стрімить JSONL-події у `data/live/events.jsonl` з інтервалом 500 мс.
- `analyzer-live` -- хвостить JSONL-файл у watch-режимі, перерахунок кожну секунду.
- `ui-live` -- Streamlit дашборд з автооновленням.

Дашборд доступний на порту 8501.

### Normalizer (окремо)

Нормалізація сирих лог-файлів з `logs/`:

```bash
docker compose run --rm normalizer
```

### Зупинка контейнерів

```bash
docker compose down --remove-orphans

# Повне очищення (образи + volumes)
make docker-clean
```

## Запуск локально (без Docker)

### Підготовка

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
pip install -e .
```

Або через make:

```bash
make install
```

### Послідовний запуск

```bash
# 1. Генерація подій
python -m src.emulator --seed 42 --out data/events.csv --log-level INFO

# 2. Аналіз
python -m src.analyzer --input data/events.csv --out-dir out --policies all --horizon-days 1

# 3. Дашборд
streamlit run src/dashboard/app.py --server.headless true --server.port 8501
```

Або однією командою:

```bash
make demo-local
```

### Live-режим локально

```bash
make demo-live
```

Це запускає emulator, analyzer та dashboard у фоні. Зупинити -- Ctrl+C.

## Типові CLI-прапорці

### Emulator

| Прапорець | Опис | За замовчуванням |
|-----------|------|-----------------|
| `--seed` | Random seed для детермінованих результатів | 42 |
| `--days` | Тривалість симуляції в днях (перевизначає YAML) | з scenarios.yaml |
| `--out` | Шлях вихідного файлу | `data/events.csv` |
| `--format` | Формат виходу: `csv` або `jsonl` | `csv` |
| `--live` | Увімкнути live (нескінченний) стрімінг | false |
| `--live-interval-ms` | Інтервал між подіями у live-режимі | 500 |
| `--max-events` | Макс. кількість подій у live-режимі | без обмежень |

### Analyzer

| Прапорець | Опис | За замовчуванням |
|-----------|------|-----------------|
| `--input` | Вхідний файл (CSV або JSONL) | `data/events.csv` |
| `--out-dir` | Тека для результатів | `out` |
| `--policies` | Політики через кому або `all` | `all` |
| `--horizon-days` | Горизонт аналізу в днях | з даних |
| `--watch` | Watch-режим (tail JSONL) | false |
| `--poll-interval-ms` | Інтервал опитування у watch-режимі | 1000 |

### Normalizer

| Прапорець | Опис | За замовчуванням |
|-----------|------|-----------------|
| `--inputs` | Glob-патерн для вхідних файлів | `logs/*.log` |
| `--mapping` | Шлях до mapping config | `config/mapping.yaml` |
| `--out` | Вихідний CSV | `data/events.csv` |
| `--quarantine` | CSV для нерозпарсених рядків | `out/quarantine.csv` |
| `--timezone` | Часова зона вхідних логів | `UTC` |

## Де лежать результати

| Шлях | Вміст |
|------|-------|
| `data/events.csv` | Згенеровані/нормалізовані події (batch). |
| `data/live/events.jsonl` | Стрім подій (live). |
| `out/results.csv` | Агреговані метрики по політиках. |
| `out/incidents.csv` | Усі інциденти. |
| `out/report.txt` | Текстовий звіт. |
| `out/report.html` | HTML-звіт. |
| `out/plots/` | PNG-графіки (availability, downtime, mttd_mttr). |
| `out/quarantine.csv` | Нерозпарсені рядки (normalizer). |
| `out/normalize_stats.json` | Статистика нормалізації. |
