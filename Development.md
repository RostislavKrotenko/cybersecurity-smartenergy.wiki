# Розробка

## Структура

```text
src/
  adapters/
  api/
  analyzer/
  contracts/
  emulator/
  normalizer/
  shared/
frontend/
config/
tests/
```

## Локальне середовище

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install -e .
```

Frontend:

```bash
cd frontend
npm install
npm run dev
```

## Якість коду

```bash
make lint
make format
make test
make test-cov
```

Або напряму:

```bash
.venv/bin/python -m ruff check src tests
.venv/bin/python -m pytest tests -v
```

## Патерн змін у аналізаторі

При змінах у реакціях перевіряйте:

1. `decision.py` (playbook)
2. `pipeline.py` (watch-loop, emit, ack, throttle, lock)
3. `state_store.py` (відображення state events у `out/state.csv`)
4. API-моделі/роути та відображення у Frontend

## Патерн змін у normalizer (опційний режим)

1. Додати/підправити mapping профілі у `config/mapping.yaml`.
2. Переконатися, що нормалізатор пропускає потрібні події у `normalized.jsonl`.
3. Перевірити інциденти/дії у `out/incidents.csv` і `out/actions.csv`.

## Корисні команди дебагу

```bash
docker compose --profile live down -v && docker compose --profile live up -d --build --force-recreate
docker compose ps
docker compose logs --tail=100 analyzer
docker compose logs --tail=100 api-live
docker compose logs --tail=100 frontend
docker compose logs --tail=100 db-writer
docker compose logs --tail=100 network-sim
docker compose logs --tail=100 emulator

jq -r '.action' data/live/actions.jsonl | sort | uniq -c
jq -r '.action + " " + .result' data/live/actions_applied.jsonl | tail -n 50
```

## Коміт/реліз

- Короткі атомарні коміти.
- Перед push: lint + ключові тести.
- Для Wiki використовується окремий репозиторій `*.wiki.git`.
