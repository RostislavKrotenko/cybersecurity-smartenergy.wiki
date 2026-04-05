# План тестування

Цей документ описує повний процес тестування SmartEnergy Cyber-Resilience Analyzer: що тестується, як тестується, які тест-кейси є обов'язковими, та за якими критеріями ітерація вважається готовою.

## 1. Мета і завдання

1. Підтвердити коректність closed-loop циклу: подія -> детекція -> інцидент -> рішення -> дія -> ACK/state update.
2. Підтвердити функціональну стійкість системи за метриками Availability, MTTD, MTTR.
3. Виявляти регресії у правилах детекції, політиках, метриках, контрактах даних і API.
4. Забезпечити відтворюваність результатів тестування між локальним запуском і CI.

## 2. Обсяг тестування

### 2.1 Що тестується

1. Контракт подій і формати даних: CSV/JSONL.
2. Детекція загроз: credential_attack, availability_attack, integrity_attack, outage, network_failure.
3. Кореляція алертів в інциденти.
4. Прийняття рішень і емісія дій (actions).
5. Підтвердження виконання дій через ACK та оновлення state.
6. Розрахунок метрик (downtime, availability, MTTD, MTTR).
7. API-читання результатів і стану.
8. Сценарії відновлення (backup/restore).

### 2.2 Що не входить у поточний обсяг

1. Hardware-in-the-loop (HiL).
2. Повноцінні навантажувальні тести окремим інструментом (k6/locust).
3. Мутаційне тестування як gate у CI.

## 3. Рівні і типи тестування

1. Unit:
Перевірка ізольованої логіки модулів detector/correlator/policy_engine/parser/state_store/contracts.

2. Integration:
Перевірка ланцюжка detect -> correlate -> metrics та інтеграції модулів між собою.

3. End-to-End:
Перевірка повного closed-loop з подіями, діями, ACK і зміною стану.

4. Data/Contract:
Перевірка читання/запису CSV/JSONL, стійкості до невалідних або частково пошкоджених записів.

5. Recovery/Resilience:
Перевірка сценаріїв backup -> corrupt -> restore та коректності відновлення.

6. Regression:
Повторний прогін критичних тест-кейсів після змін у правилах, політиках, пайплайні, API чи Docker-оточенні.

## 4. Процес тестування

1. Планування:
Визначення ризиків, змінених зон коду та обов'язкового набору тестів для ітерації.

2. Дизайн тестів:
Оновлення або додавання тест-кейсів, фіксація очікуваних результатів і даних для перевірки.

3. Підготовка середовища:
Локальне середовище або Docker live-профіль, валідація доступності залежних сервісів.

4. Виконання:
Прогін unit -> integration -> e2e, далі environment-dependent тести.

5. Аналіз дефектів:
Класифікація дефектів за критичністю, локалізація першопричини, підтвердження фіксу.

6. Регресія:
Повторний прогін релевантного набору тестів після виправлень.

7. Звітність і завершення:
Фіксація результатів, покриття, відомих обмежень і рішення про готовність.

## 5. Критерії входу/виходу

### 5.1 Entry criteria

1. Оновлений код зібраний і запускається.
2. Тестове середовище готове (локально або Docker).
3. Визначено перелік обов'язкових тест-кейсів для змінених модулів.

### 5.2 Exit criteria

1. `make lint` завершився без помилок.
2. `make test` завершився без падінь.
3. Для змін у ядрі пайплайна або метрик виконано `make test-cov`.
4. Для змін у live-контурі перевірено роботу сервісів у Docker та ключові API endpoints.
5. Критичні/блокуючі дефекти закриті або формально зафіксовані як accepted risk.

## 6. Тестове середовище

1. Local Python environment:
Python 3.11+, встановлені залежності, запуск через `.venv`.

2. Docker live environment:
`emulator`, `analyzer`, `api-live`, `frontend`, `postgres`, `db-writer`, `network-sim`.

3. Дані:
`data/live/*.jsonl`, `out/*.csv`, `logs/live/*`.

## 7. Каталог обов'язкових тест-кейсів

| ID | Що перевіряємо | Передумови | Кроки | Очікуваний результат | Автоматизація |
|---|---|---|---|---|---|
| TC-DET-001 | Brute-force детекція | Є події `auth_failure` від одного IP | Запустити детектор на наборі подій | Створено алерт `credential_attack` із correct severity/confidence | Так |
| TC-DET-002 | DDoS/availability детекція | Є події `rate_exceeded` | Запустити детектор | Створено алерт `availability_attack` | Так |
| TC-COR-001 | Кореляція алертів | Є множина алертів одного типу | Запустити корелятор | Алерти об'єднано в інцидент(и) з коректними таймстампами | Так |
| TC-ACT-001 | Вибір response action | Є інцидент `credential_attack` | Запустити decision engine | Створено `block_actor` для `auth` | Так |
| TC-ACT-002 | Захист від action storm | Є повторюваний `outage` | Запустити watch pipeline | `restore_db` не дублюється під lock/cooldown | Так |
| TC-E2E-001 | Closed-loop для credential attack | Запущений повний цикл | Подати атаку, дочекатися обробки | Є action, ACK і зміна стану (`blocked actor/ip`) | Так |
| TC-E2E-002 | Mixed attack e2e | Події кількох типів атак | Запустити повний пайплайн | Є інциденти різних threat types і коректні метрики | Так |
| TC-MET-001 | Формула downtime | Є інциденти high/critical | Обчислити метрики | Downtime = `detect_ts -> recover_ts`, availability коректна | Так |
| TC-DATA-001 | Стійкість JSONL loader | Є валідні й частково биті записи | Прочитати потік | Невалідні рядки оброблено без падіння всього пайплайна | Так |
| TC-DB-001 | Backup/restore цикл | Доступний Postgres + `pg_dump/psql` | Backup -> corrupt -> restore -> verify | Дані відновлено, integrity marker коректний | Так |
| TC-API-001 | Читання інцидентів через API | Піднятий `api-live` | Викликати `/api/incidents` | 200 OK, валідна структура відповіді | Частково |
| TC-API-002 | Health endpoint | Піднятий `api-live` | Викликати `/healthz` | 200 OK | Частково |

## 8. Трасування test coverage до модулів

1. Detector/Correlator/Policies:
`tests/test_detector.py`, `tests/test_correlator.py`, `tests/test_policy_engine.py`.

2. Contracts/Parser/Normalizer:
`tests/test_contracts.py`, `tests/test_parser.py`, `tests/test_normalizer.py`, `tests/test_normalizer_pipeline.py`.

3. Closed-loop and state:
`tests/test_actions_loop.py`, `tests/test_closed_loop.py`, `tests/test_state_store.py`.

4. Metrics:
`tests/test_metrics.py`, `tests/test_integration.py`.

5. DB recovery:
`tests/test_db_restore.py`.

## 9. Команди виконання

Базовий прогін:

```bash
make lint
make test
```

Розширений прогін:

```bash
make test-cov
make test-slow
```

Прямі команди без Makefile:

```bash
.venv/bin/python -m pytest tests -v --tb=short
.venv/bin/python -m pytest tests -v --tb=short --cov=src --cov-report=term-missing
.venv/bin/python -m ruff check src tests
```

## 10. Артефакти і звітність

1. Test run logs (stdout/CI logs).
2. Coverage report (`--cov-report=term-missing`).
3. Runtime outputs: `out/incidents.csv`, `out/actions.csv`, `out/state.csv`, `out/results.csv`.
4. Live streams: `data/live/events.jsonl`, `data/live/actions.jsonl`, `data/live/actions_applied.jsonl`.

## 11. Ризики та контрольні заходи

1. Ризик: різниця між локальним та docker-середовищем.
Контроль: обов'язкова перевірка ключових сценаріїв у live-профілі.

2. Ризик: пропуск регресій у метриках.
Контроль: окремий набір тестів для downtime/availability/MTTD/MTTR.

3. Ризик: зовнішні залежності DB-тестів.
Контроль: чіткі preconditions і skip-механізм при недоступності Postgres.

## 12. План розвитку тестування

1. Додати mutation testing для `detector`, `correlator`, `metrics`.
2. Винести load/performance тести в окремий контур.
3. Додати формальні acceptance-чеки для pre-release гейту.
