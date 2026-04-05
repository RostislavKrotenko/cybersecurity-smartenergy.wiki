# Тестування

Цей розділ описує поточну стратегію тестування SmartEnergy Cyber-Resilience Analyzer та практичні команди для щоденної перевірки якості.

## Цілі тестування

1. Підтвердити коректність closed-loop циклу: подія -> детекція -> інцидент -> рішення -> дія -> ACK/state update.
2. Перевірити функціональну стійкість за метриками Availability, MTTD, MTTR.
3. Уникати регресій у контрактах даних, правилах детекції та обробці дій.

## Рівні тестування, що вже реалізовані

1. Unit
- Детектор, корелятор, політики, контракти, парсер, state store.
- Приклади: `tests/test_detector.py`, `tests/test_correlator.py`, `tests/test_policy_engine.py`, `tests/test_contracts.py`, `tests/test_parser.py`, `tests/test_state_store.py`.

2. Integration
- Пайплайн `detect -> correlate -> metrics`.
- Приклад: `tests/test_integration.py`.

3. End-to-End (closed-loop)
- Події -> інциденти -> actions -> apply -> state changes/ACK.
- Приклади: `tests/test_actions_loop.py`, `tests/test_closed_loop.py`.

4. Data/Normalization
- Перевірка CSV/JSONL потоків і нормалізації.
- Приклади: `tests/test_jsonl_live.py`, `tests/test_normalizer.py`, `tests/test_normalizer_pipeline.py`.

5. Resilience/Recovery
- Цикл backup -> corrupt -> restore -> verify для Postgres.
- Приклад: `tests/test_db_restore.py`.

6. Metrics correctness
- Регресійні перевірки розрахунків downtime/availability/MTTD/MTTR.
- Приклад: `tests/test_metrics.py`.

## Швидкі команди

Із кореня репозиторію `cybersecurity-smartenergy`:

```bash
make test
make test-cov
make lint
```

Додатково:

```bash
make format
make test-slow
```

Альтернатива без Makefile:

```bash
.venv/bin/python -m pytest tests -v --tb=short
.venv/bin/python -m pytest tests -v --tb=short --cov=src --cov-report=term-missing
.venv/bin/python -m ruff check src tests
.venv/bin/python -m ruff format src tests
```

## Тести, що залежать від середовища

`tests/test_db_restore.py` вимагає доступний Postgres і клієнтські утиліти `pg_dump`/`psql`.

Практика запуску:

1. Підняти live-стек через Docker.
2. Переконатися, що контейнер `postgres` healthy.
3. Запустити цільовий тест або весь набір.

## Мінімальний чек перед push

1. `make lint`
2. `make test`
3. Якщо змінювався пайплайн або метрики: `make test-cov`
4. Якщо змінювались Docker/live сервіси: перевірка `docker compose --profile live ...` + `docker compose logs`

## Поточні обмеження

1. Мутаційне тестування (mutmut/cosmic-ray) ще не інтегроване.
2. Окремий контур load/stress/performance-бенчмарків не винесений у dedicated інструмент (k6/locust/pytest-benchmark).
3. HiL (hardware-in-the-loop) відсутній для цього прототипу.

## Рекомендовані наступні кроки

1. Додати mutation testing для критичних модулів `detector/correlator/metrics`.
2. Додати базовий load-сценарій для API (`/api/incidents`, `/api/metrics`).
3. Зафіксувати entry/exit критерії для pre-release перевірки.
