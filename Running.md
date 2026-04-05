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
make api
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

### Рекомендовано: повний live-профіль

```bash
docker compose --profile live up --build
```

Потік:
- `Emulator -> data/live/events.jsonl -> Analyzer`
- `Analyzer -> actions.jsonl -> executors -> actions_applied.jsonl -> Analyzer`
- `API + Frontend` відображають результати в реальному часі

Основні URL:

- Frontend: http://localhost:5173
- API docs: http://localhost:8000/api/docs

## Live через Makefile

```bash
make docker-live
```

## Перевірка стану у live

```bash
wc -l data/live/events.jsonl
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
- У Frontend час може конвертуватися тільки для відображення.
