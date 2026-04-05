# План тестування

Цей документ описує повний процес тестування SmartEnergy Cyber-Resilience Analyzer: що тестується, як тестується, які тест-кейси є обов'язковими, та за якими критеріями ітерація вважається готовою.

Обмеження поточного проєкту:
1. Окремих виділених тестових середовищ (DEV/TEST/PRE-PROD/SIM) у цій реалізації немає.
2. Рольова модель процесу (Test Lead/QA/Automation/CI-CD) у цьому плані не формалізується.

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

0. Static testing:
Перевірка вимог, архітектурних рішень, конфігурацій і code review до виконання динамічних тестів.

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

2. Статична перевірка:
Review вимог/конфігурацій/ключових змін у коді до старту динамічного прогону.

3. Дизайн тестів:
Оновлення або додавання тест-кейсів, фіксація очікуваних результатів і даних для перевірки.

4. Підготовка запуску:
Локальне середовище або Docker live-профіль, валідація доступності залежних сервісів.

5. Виконання:
Прогін unit -> integration -> e2e, далі environment-dependent тести.

6. Аналіз дефектів:
Класифікація дефектів за критичністю, локалізація першопричини, підтвердження фіксу.

7. Регресія:
Повторний прогін релевантного набору тестів після виправлень.

8. Звітність і завершення:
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
6. Мінімальний набір наскрізних сценаріїв виконано успішно.

## 6. Контексти запуску тестів

1. Local run:
Python 3.11+, залежності встановлені, запуск через `.venv`.

2. Docker live run:
`emulator`, `analyzer`, `api-live`, `frontend`, `postgres`, `db-writer`, `network-sim`.

3. Джерела даних для валідації:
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

## 8. Мінімальний набір наскрізних сценаріїв

| ID | Сценарій | Передумови | Перевірка | Очікуваний результат |
|---|---|---|---|---|
| E2E-MIN-001 | Нормальний робочий цикл | Піднятий live-профіль | Генерація фонового трафіку без критичних атак | Потік даних стабільний, API/Frontend доступні |
| E2E-MIN-002 | Виявлення та реагування на атаку | Піднятий live-профіль | Згенерувати credential/availability атаку | З'являється інцидент, створюється action, фіксується ACK |
| E2E-MIN-003 | Збій DB і відновлення | Доступний Postgres | Виконати backup -> corrupt -> restore | Дані відновлено, integrity check пройдено |
| E2E-MIN-004 | Збій мережі і стабілізація | Працює network-sim | Ініціювати degrade/reset | Стани мережі і події коректно відображені |
| E2E-MIN-005 | Перевірка безпечного стану після реагування | Завершені дії реагування | Перевірити `out/state.csv` та API state | Компоненти повертаються до очікуваного стану |

## 9. Матриця трасування вимог

| Вимога | Компонент | Рівень тесту | Тест-кейси | Результат |
|---|---|---|---|---|
| RQ-01 Коректна детекція атак | detector, rules | Unit, Integration | TC-DET-001, TC-DET-002 | За результатами прогону |
| RQ-02 Коректна кореляція | correlator | Unit, Integration | TC-COR-001 | За результатами прогону |
| RQ-03 Автоматичне реагування | decision, pipeline | Unit, E2E | TC-ACT-001, TC-ACT-002, E2E-MIN-002 | За результатами прогону |
| RQ-04 Стійкість і відновлення | db_writer, network-sim | Integration, E2E | TC-DB-001, E2E-MIN-003, E2E-MIN-004 | За результатами прогону |
| RQ-05 Коректні метрики | metrics | Unit, Integration | TC-MET-001, E2E-MIN-001 | За результатами прогону |
| RQ-06 Цілісність даних | adapters, normalizer | Unit, Integration | TC-DATA-001 | За результатами прогону |
| RQ-07 Доступність API | api | Integration, E2E | TC-API-001, TC-API-002 | За результатами прогону |

## 10. Трасування test coverage до модулів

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

## 11. Нефункціональне тестування

### 11.1 Performance

1. Перевірка затримки обробки подій у live-контурі.
2. Перевірка стабільності під підвищеною інтенсивністю подій.

Критерії приймання:
1. Відсутні blocker/critical дефекти, що унеможливлюють live-роботу.
2. Немає деградації продуктивності, що ламає E2E-MIN сценарії.

### 11.2 Reliability

1. Перевірка відновлення після відмови БД і мережі.
2. Перевірка повторюваності результатів на однакових сценаріях.

Критерії приймання:
1. E2E-MIN-003 і E2E-MIN-004 проходять.
2. Після відновлення система повертається у консистентний стан.

### 11.3 Security-focused checks

1. Коректне виявлення credential/availability/integrity атак.
2. Коректне застосування дій реагування без дублювання штормом дій.

Критерії приймання:
1. TC-DET-001, TC-DET-002, TC-ACT-002 проходять.
2. Немає неконтрольованої емісії `restore_db`.

## 12. Команди виконання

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

## 13. Метрики якості тестування

1. Test Pass Rate:
`passed / executed * 100%`.

2. Defect Density:
`кількість дефектів / обсяг змін` (фіксується для порівняння між ітераціями).

3. Кількість blocker/critical/high дефектів за ітерацію.

4. Regression Escape Rate:
кількість дефектів, знайдених після релізу, які мали бути виявлені на етапі тестування.

## 14. Мутаційне тестування

1. Обов'язковий для реліз-кандидатів запуск мутаційних перевірок критичних модулів:
`detector`, `correlator`, `metrics`.

2. Цільовий mutation score:
не нижче 60% для критичних модулів на поточному етапі проєкту.

3. Якщо mutation score нижчий за ціль:
додаються нові тести, після чого мутаційний прогін повторюється.

## 15. Артефакти і звітність

1. Test run logs (stdout/CI logs).
2. Coverage report (`--cov-report=term-missing`).
3. Runtime outputs: `out/incidents.csv`, `out/actions.csv`, `out/state.csv`, `out/results.csv`.
4. Live streams: `data/live/events.jsonl`, `data/live/actions.jsonl`, `data/live/actions_applied.jsonl`.

## 16. Ризики та контрольні заходи

1. Ризик: різниця між локальним та docker-середовищем.
Контроль: обов'язкова перевірка ключових сценаріїв у live-профілі.

2. Ризик: пропуск регресій у метриках.
Контроль: окремий набір тестів для downtime/availability/MTTD/MTTR.

3. Ризик: зовнішні залежності DB-тестів.
Контроль: чіткі preconditions і skip-механізм при недоступності Postgres.

## 17. План розвитку тестування

1. Додати mutation testing для `detector`, `correlator`, `metrics`.
2. Винести load/performance тести в окремий контур.
3. Додати формальні acceptance-чеки для pre-release гейту.
