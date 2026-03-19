# Розробка

## Структура

```text
src/
  analyzer/
  contracts/
  dashboard/
  emulator/
  normalizer/
  shared/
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
4. Дашборд cards/charts

## Патерн змін у live_normalized

1. Додати/підправити mapping профілі у `config/mapping.yaml`.
2. Переконатися, що нормалізатор пропускає потрібні події у `normalized.jsonl`.
3. Перевірити інциденти/дії у `out/incidents.csv` і `out/actions.csv`.

## Корисні команди дебагу

```bash
docker compose --profile live_normalized up -d --build
docker compose logs --tail=100 analyzer-live-normalized
docker compose logs --tail=100 normalizer-live
docker compose logs --tail=100 db-writer
docker compose logs --tail=100 network-sim

jq -r '.action' data/live/actions.jsonl | sort | uniq -c
jq -r '.action + " " + .result' data/live/actions_applied.jsonl | tail -n 50
```

## Коміт/реліз

- Короткі атомарні коміти.
- Перед push: lint + ключові тести.
- Для Wiki використовується окремий репозиторій `*.wiki.git`.
