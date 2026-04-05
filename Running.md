# Запуск Системи

## Передумови

- Python 3.11+
- Node.js 20+
- Docker + Docker Compose

## Важливо про робочий каталог

Виконуйте `docker compose` з кореня репозиторію `cybersecurity-smartenergy`.

Якщо запускаєте з іншого каталогу, використовуйте явний файл:

```bash
docker compose -f /absolute/path/to/cybersecurity-smartenergy/docker-compose.yml --profile live up -d --build --force-recreate
```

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
docker compose --profile live down -v && docker compose --profile live up -d --build --force-recreate
```

Потік:
- `Emulator -> data/live/events.jsonl -> Analyzer`
- `Analyzer -> actions.jsonl -> executors -> actions_applied.jsonl -> Analyzer`
- `API + Frontend` відображають результати в реальному часі

Основні URL:

- Frontend: http://localhost:5173
- API docs: http://localhost:8000/api/docs

Додатково:

- Health: http://localhost:8000/healthz

## Live через Makefile

```bash
make docker-live
```

`make docker-live` працює у foreground. Для від'єднаного режиму використовуйте команду з `-d` вище.

## Перевірка стану у live

```bash
wc -l data/live/events.jsonl
wc -l data/live/actions.jsonl data/live/actions_applied.jsonl
tail -n 20 out/state.csv
docker compose ps
```

Логи сервісів:

```bash
docker compose logs --tail=100 emulator
docker compose logs --tail=100 analyzer
docker compose logs --tail=100 api-live
docker compose logs --tail=100 frontend
docker compose logs --tail=100 db-writer
docker compose logs --tail=100 network-sim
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
