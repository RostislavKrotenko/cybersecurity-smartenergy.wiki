# Розробка

## Структура репозиторію

```
src/
  contracts/          # Data-класи: Event, Alert, Incident, Enums
  emulator/           # Генератор синтетичних подій
    scenarios/        # Класи сценаріїв атак (по одному на файл)
  normalizer/         # Парсинг сирих логів → Event Contract
  analyzer/           # Детекція, кореляція, метрики, звіти
  dashboard/          # Streamlit UI
    styles/           # CSS-тема
    ui/               # Компоненти UI (cards, charts, tables, layout, state)
  shared/             # config_loader, logger, seed
config/
  components.yaml     # Топологія інфраструктури
  scenarios.yaml      # Фоновий трафік + 5 сценаріїв атак
  rules.yaml          # Правила детекції
  policies.yaml       # 3 безпекові політики з мультиплікаторами
  mapping.yaml        # Профілі парсингу для Normalizer
tests/
  conftest.py         # Спільні фікстури (make_event, make_alert, make_incident)
  test_contracts.py   # Тести data-класів
  test_detector.py    # Тести правил детекції
  test_correlator.py  # Тести кореляції алертів
  test_emulator.py    # Тести emulator engine
  test_metrics.py     # Тести обчислення метрик
  test_policy_engine.py # Тести policy engine
  test_parser.py      # Тести normalizer parser
  test_filters.py     # Тести дедуплікації та валідації
  test_normalizer.py          # Тести normalizer pipeline
  test_normalizer_pipeline.py # Інтеграційні тести normalizer
  test_integration.py # End-to-end тести
  test_jsonl_live.py  # Тести live JSONL
data/
  events/             # Приклади подій (CSV, JSONL)
  live/               # Тека для live-стріму
docs/                 # Додаткова документація та приклади
```

## Вимоги

- Python >= 3.11
- Залежності: `pyyaml` (core), `pandas`, `numpy`, `matplotlib`, `jinja2` (analyzer), `streamlit`, `plotly` (dashboard)
- Dev-залежності: `pytest`, `pytest-cov`, `ruff`

## Команди для тестування

```bash
# Швидкі тести (без seed-репродуктивності)
make test
# або
python -m pytest tests/ -v --tb=short

# Всі тести включно з повільними
make test-slow
# або
python -m pytest tests/ -v --tb=short -m slow

# Тести з покриттям
make test-cov
# або
python -m pytest tests/ -v --tb=short --cov=src --cov-report=term-missing
```

## Лінтинг та форматування

Проєкт використовує ruff для лінтингу та форматування:

```bash
# Перевірка
make lint
# або
python -m ruff check src/ tests/

# Автоформатування
make format
# або
python -m ruff format src/ tests/
```

Конфігурація ruff у `pyproject.toml`:

- `target-version`: py311
- `line-length`: 100
- Увімкнені правила: pycodestyle (E/W), pyflakes (F), isort (I), pep8-naming (N), pyupgrade (UP), bugbear (B), simplify (SIM), ruff-specific (RUF).

## Як додати новий сценарій

1. Створити файл `src/emulator/scenarios/my_scenario.py`, реалізувати базовий інтерфейс з `base.py`.
2. Додати конфігурацію у `config/scenarios.yaml` у секцію `attacks:`.
3. Зареєструвати клас у словнику `SCENARIO_REGISTRY` у `src/emulator/engine.py`.
4. Додати правило детекції у `config/rules.yaml`.
5. Додати обробник у `src/analyzer/detector.py` (гілка `elif rule_id.startswith(...)`).
6. Написати тести у `tests/`.

## Як додати нову політику

1. Додати секцію у `config/policies.yaml` з `name`, `description`, `controls`, `modifiers`.
2. Мультиплікатори визначити для кожного threat_type: `prob_multiplier`, `impact_multiplier`, `mttd_multiplier`, `mttr_multiplier`, `threshold_multiplier`, `window_multiplier`.
3. Запустити аналізатор з `--policies all` або з назвою нової політики.

## Правила для PR та комітів

- Одна фіча або фікс на PR.
- Описові commit-повідомлення англійською: `feat: add lateral movement scenario`, `fix: correct MTTD calculation for overlapping incidents`.
- Усі тести мають проходити (`make test`).
- Код має проходити лінтер (`make lint`).
- Formatування через `make format` перед комітом.
- PR-опис має містити: що змінено, чому, як тестувалось.

## Корисні make-команди

| Команда | Опис |
|---------|------|
| `make help` | Показати всі доступні команди. |
| `make install` | Створити venv та встановити залежності. |
| `make generate` | Запустити emulator (data/events.csv). |
| `make analyze` | Запустити analyzer (out/*). |
| `make ui` | Запустити Streamlit дашборд. |
| `make demo-local` | Повний локальний demo: generate + analyze + ui. |
| `make demo` | Повний Docker demo. |
| `make docker-live` | Docker live-режим. |
| `make test` | Швидкі тести. |
| `make test-cov` | Тести з покриттям. |
| `make lint` | Перевірка коду ruff. |
| `make format` | Автоформатування ruff. |
| `make clean` | Очистити згенеровані файли. |
