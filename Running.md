<<<<<<< HEAD
# Запуск
=======
# Запуск Системи
>>>>>>> ab3854e (docs(wiki): оновити core-сторінки українською за актуальним кодом)

## Передумови

- Python 3.11+
<<<<<<< HEAD
- Docker та Docker Compose (для контейнеризованого режиму)
=======
- Docker + Docker Compose
>>>>>>> ab3854e (docs(wiki): оновити core-сторінки українською за актуальним кодом)

## Локальне налаштування

```bash
git clone https://github.com/RostislavKrotenko/cybersecurity-smartenergy.git
cd cybersecurity-smartenergy
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install -e .
```

<<<<<<< HEAD
## Batch-режим (Make)
=======
## Пакетний режим (локально)
>>>>>>> ab3854e (docs(wiki): оновити core-сторінки українською за актуальним кодом)

```bash
make demo-local
```

Або покроково:

```bash
<<<<<<< HEAD
make generate    # Емуляція подій -> data/events.csv
make analyze     # Аналіз -> out/results.csv, out/incidents.csv
make ui          # Дашборд -> http://localhost:8501
```

## Live-режим (без Docker)
=======
make generate
make analyze
make ui
```

## Live режим (локально)
>>>>>>> ab3854e (docs(wiki): оновити core-сторінки українською за актуальним кодом)

```bash
make demo-live
```

<<<<<<< HEAD
Emulator безперервно генерує події, analyzer обробляє їх у реальному часі, а дашборд автоматично оновлюється.

## Docker Compose (рекомендовано)

```bash
# Live-режим (direct)
docker compose --profile live_direct up --build

# Live-режим (з нормалізацією)
docker compose --profile live_normalized up --build

# Batch-режим
make demo
```

Дашборд: http://localhost:8501

## Docker профілі

| Профіль | Опис | Сервіси |
|---------|------|---------|
| `demo` | Пакетний режим (one-shot) | emulator, analyzer, ui |
| `live_direct` | Live без normalizer | postgres, db-writer, network-sim, emulator-live, analyzer-live, ui-live |
| `live_normalized` | Live з normalizer | все з live_direct + normalizer-live |

## Тестування

```bash
make test        # Запуск тестів
make test-cov    # Тести з покриттям
make lint        # Якість коду (ruff)
```

## Timestamps та часовий пояс відображення

Усі data-файли (`data/events.csv`, `data/live/events.jsonl`, `out/incidents.csv`, `out/results.csv`) зберігають timestamps у **UTC**.

Бічна панель дашборду містить селектор **Часовий пояс відображення** (за замовчуванням: `Europe/Kyiv`). Коли вибрано часовий пояс, відмінний від UTC, UI конвертує timestamps для осей графіків та колонок таблиць перед рендерингом. Ця конвертація відбувається виключно у Streamlit frontend (`src/dashboard/ui/charts.py` та `src/dashboard/data_access.py`); жоден backend-модуль не виконує конвертацію часових поясів.

Якщо ви спостерігаєте зсунуті timestamps, перевірте селектор часового поясу у бічній панелі. Сирі дані завжди у UTC.

## Demo High-Rate профіль

Профіль `demo_high_rate` генерує приблизно 3--6 інцидентів на хвилину. Це профіль за замовчуванням при запуску через Docker Compose.

### Параметри CLI Emulator

| Параметр | За замовч. | Опис |
|----------|------------|------|
| `--profile demo_high_rate` | `default` | Активує high-rate потік подій |
| `--live-interval-ms` | `250` | Інтервал між тіками (мс) |
| `--attack-every-sec` | `10` | Секунди між burst-ін'єкціями |
| `--background-events-per-tick` | `20` | Фонові події на тік |
| `--max-file-mb` | `50` | Поріг ротації файлу (МБ) |

### Ручний запуск (без Docker)

```bash
# Термінал 1 -- emulator
python -m src.emulator \
  --live \
  --profile demo_high_rate \
  --live-interval-ms 250 \
  --attack-every-sec 10 \
  --background-events-per-tick 20 \
  --max-file-mb 50 \
  --out data/live/events.jsonl \
  --raw-log-dir logs/live \
  --csv-out data/live/events.csv

# Термінал 2 -- analyzer (watch mode)
python -m src.analyzer \
  --input data/live/events.jsonl \
  --watch \
  --poll-interval-ms 1000 \
  --out-dir out \
  --policies all

# Термінал 3 -- dashboard (auto-refresh 3 сек)
SMARTENERGY_LIVE_MODE=1 streamlit run src/dashboard/app.py
```

## Closed-Loop режим

У live-режимах система працює як closed-loop:

1. **Emulator** генерує події та читає `actions.jsonl`
2. **Analyzer** детектує загрози та записує відповіді у `actions.jsonl`
3. **WorldState** у Emulator застосовує дії (rate limiting, isolation, block)
4. Результат записується у `actions_applied.jsonl`

```
Emulator --events.jsonl--> Analyzer
    ^                          |
    |                          v
    +<--actions.jsonl----------+
```
=======
`demo-live` запускає повний closed-loop через:
- `data/live/events.jsonl`
- `data/live/actions.jsonl`
- `data/live/actions_applied.jsonl`

## Live режим через Docker

### Варіант 1: direct

```bash
docker compose --profile live_direct up --build
```

Потік:
Emulator -> events.jsonl -> Analyzer

### Варіант 2: normalized

```bash
docker compose --profile live_normalized up --build
```

Потік:
Emulator -> raw logs -> Normalizer -> normalized.jsonl -> Analyzer

Dashboard: http://localhost:8501

## Live через Makefile

```bash
# default = live_direct
make docker-live

# примусово normalized
make docker-live LIVE_PROFILE=live_normalized
```

## Перевірка стану у live

```bash
wc -l data/live/events.jsonl data/live/normalized.jsonl
wc -l data/live/actions.jsonl data/live/actions_applied.jsonl
tail -n 20 out/state.csv
```

## Тестування та якість

```bash
make test
make test-cov
make lint
```

## Часові мітки

- У файлах зберігається UTC.
- У Dashboard час може конвертуватися тільки для відображення.
>>>>>>> ab3854e (docs(wiki): оновити core-сторінки українською за актуальним кодом)
