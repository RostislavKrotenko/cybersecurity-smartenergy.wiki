# Запуск Системи

## Передумови

- Python 3.11+
- Docker + Docker Compose

## Локальне налаштування

```bash
git clone https://github.com/RostislavKrotenko/cybersecurity-smartenergy.git
cd cybersecurity-smartenergy
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install -e .
```

## Пакетний режим (локально)

```bash
make demo-local
```

Або покроково:

```bash
make generate
make analyze
make ui
```

## Live режим (локально)

```bash
make demo-live
```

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
