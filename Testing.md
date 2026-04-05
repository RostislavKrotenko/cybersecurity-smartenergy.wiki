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

## 18. Повний каталог реалізованих тест-кейсів (tests/)

Нижче наведено повний перелік тест-кейсів із директорії tests, згрупований за типом тестування та компонентами. Для кожного кейсу вказано самарі, опис і пріоритетність.

Шкала пріоритету: Критичний, Високий, Середній.

### Unit

#### Analyzer / Correlator

- Файл: `tests/test_correlator.py`

| Тест-кейс | Самарі | Опис | Пріоритет |
|---|---|---|---|
| `TestHelpers.test_extract_cor_ids_single` | Extract cor IDs single | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Correlator. Сценарій: Extract cor IDs single. | Середній |
| `TestHelpers.test_extract_cor_ids_multiple` | Extract cor IDs multiple | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Correlator. Сценарій: Extract cor IDs multiple. | Середній |
| `TestHelpers.test_extract_cor_ids_none` | Extract cor IDs none | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Correlator. Сценарій: Extract cor IDs none. | Середній |
| `TestHelpers.test_extract_cor_ids_empty` | Extract cor IDs empty | Перевіряє коректну обробку порожнього вводу або стану без збоїв. Компонент: Analyzer / Correlator. Сценарій: Extract cor IDs empty. | Середній |
| `TestHelpers.test_max_sev_critical_wins` | Max sev critical wins | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Correlator. Сценарій: Max sev critical wins. | Критичний |
| `TestHelpers.test_max_sev_high_over_medium` | Max sev high over medium | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Correlator. Сценарій: Max sev high over medium. | Середній |
| `TestHelpers.test_max_sev_same` | Max sev same | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Correlator. Сценарій: Max sev same. | Середній |
| `TestCorrelate.test_empty_alerts_returns_empty` | Empty alerts returns empty | Перевіряє коректну обробку порожнього вводу або стану без збоїв. Компонент: Analyzer / Correlator. Сценарій: Empty alerts returns empty. | Середній |
| `TestCorrelate.test_single_alert_one_incident` | Single alert one incident | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Correlator. Сценарій: Single alert one incident. | Середній |
| `TestCorrelate.test_alerts_same_cor_id_grouped` | Alerts same cor ID grouped | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Correlator. Сценарій: Alerts same cor ID grouped. | Середній |
| `TestCorrelate.test_different_cor_ids_separate_incidents` | Different cor IDs separate incidents | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Correlator. Сценарій: Different cor IDs separate incidents. | Середній |
| `TestCorrelate.test_no_cor_id_grouped_by_time_component_threat` | No cor ID grouped by time component threat | Перевіряє негативний сценарій: небажана реакція або алерт не формується. Компонент: Analyzer / Correlator. Сценарій: No cor ID grouped by time component threat. | Середній |
| `TestCorrelate.test_no_cor_id_different_components_separate` | No cor ID different components separate | Перевіряє негативний сценарій: небажана реакція або алерт не формується. Компонент: Analyzer / Correlator. Сценарій: No cor ID different components separate. | Середній |
| `TestCorrelate.test_no_cor_id_outside_merge_window_separate` | No cor ID outside merge window separate | Перевіряє негативний сценарій: небажана реакція або алерт не формується. Компонент: Analyzer / Correlator. Сценарій: No cor ID outside merge window separate. | Високий |
| `TestCorrelate.test_incidents_sorted_by_start_ts` | Incidents sorted by start ts | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Correlator. Сценарій: Incidents sorted by start ts. | Середній |
| `TestCorrelate.test_policy_modifiers_affect_timing` | Policy modifiers affect timing | Перевіряє вплив політики або policy-modifier на поведінку системи. Компонент: Analyzer / Correlator. Сценарій: Policy modifiers affect timing. | Високий |
| `TestBuildIncident.test_basic_incident_fields` | Basic incident fields | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Correlator. Сценарій: Basic incident fields. | Середній |
| `TestBuildIncident.test_severity_escalated_to_max` | Severity escalated to max | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Correlator. Сценарій: Severity escalated to max. | Середній |
| `TestBuildIncident.test_impact_score_formula` | Impact score formula | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Correlator. Сценарій: Impact score formula. | Середній |
| `TestBuildIncident.test_impact_score_with_policy_modifier` | Impact score with policy modifier | Перевіряє вплив політики або policy-modifier на поведінку системи. Компонент: Analyzer / Correlator. Сценарій: Impact score with policy modifier. | Високий |
| `TestBuildIncident.test_impact_score_capped_at_one` | Impact score capped at one | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Correlator. Сценарій: Impact score capped at one. | Середній |
| `TestBuildIncident.test_mttd_mttr_with_modifiers` | MTTD MTTR with modifiers | Перевіряє коректність розрахунків метрик стійкості. Компонент: Analyzer / Correlator. Сценарій: MTTD MTTR with modifiers. | Середній |
| `TestBuildIncident.test_detect_and_recover_timestamps` | Detect and recover timestamps | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Correlator. Сценарій: Detect and recover timestamps. | Високий |
| `TestBuildIncident.test_components_joined` | Components joined | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Correlator. Сценарій: Components joined. | Середній |
| `TestBuildIncident.test_unknown_threat_type_uses_defaults` | Unknown threat type uses defaults | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Correlator. Сценарій: Unknown threat type uses defaults. | Середній |

#### Analyzer / Detector

- Файл: `tests/test_detector.py`

| Тест-кейс | Самарі | Опис | Пріоритет |
|---|---|---|---|
| `TestTimestampUtils.test_ts_parses_iso_with_z` | Ts parses ISO with z | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Detector. Сценарій: Ts parses ISO with z. | Середній |
| `TestTimestampUtils.test_ts_parses_iso_with_offset` | Ts parses ISO with offset | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Detector. Сценарій: Ts parses ISO with offset. | Середній |
| `TestTimestampUtils.test_diff_sec_positive` | Diff sec positive | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Detector. Сценарій: Diff sec positive. | Середній |
| `TestTimestampUtils.test_diff_sec_zero` | Diff sec zero | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Detector. Сценарій: Diff sec zero. | Середній |
| `TestTimestampUtils.test_diff_sec_negative` | Diff sec negative | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Detector. Сценарій: Diff sec negative. | Середній |
| `TestDetect.test_empty_events_returns_empty` | Empty events returns empty | Перевіряє коректну обробку порожнього вводу або стану без збоїв. Компонент: Analyzer / Detector. Сценарій: Empty events returns empty. | Середній |
| `TestDetect.test_disabled_rule_skipped` | Disabled rule skipped | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Detector. Сценарій: Disabled rule skipped. | Середній |
| `TestDetect.test_unknown_rule_prefix_skipped` | Unknown rule prefix skipped | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Detector. Сценарій: Unknown rule prefix skipped. | Середній |
| `TestDetect.test_alerts_sorted_by_timestamp` | Alerts sorted by timestamp | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Detector. Сценарій: Alerts sorted by timestamp. | Середній |
| `TestDetect.test_policy_modifiers_adjust_threshold` | Policy modifiers adjust threshold | Перевіряє вплив політики або policy-modifier на поведінку системи. Компонент: Analyzer / Detector. Сценарій: Policy modifiers adjust threshold. | Високий |
| `TestDetect.test_policy_modifiers_adjust_window` | Policy modifiers adjust window | Перевіряє вплив політики або policy-modifier на поведінку системи. Компонент: Analyzer / Detector. Сценарій: Policy modifiers adjust window. | Високий |
| `TestDetectBruteForce.test_fires_when_threshold_reached` | Fires when threshold reached | Перевіряє позитивний сценарій: реакція або алерт формується за умовою. Компонент: Analyzer / Detector. Сценарій: Fires when threshold reached. | Високий |
| `TestDetectBruteForce.test_no_alert_below_threshold` | No alert below threshold | Перевіряє негативний сценарій: небажана реакція або алерт не формується. Компонент: Analyzer / Detector. Сценарій: No alert below threshold. | Високий |
| `TestDetectBruteForce.test_groups_by_ip_and_source` | Groups by IP and source | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Detector. Сценарій: Groups by IP and source. | Середній |
| `TestDetectBruteForce.test_events_outside_window_evicted` | Events outside window evicted | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Detector. Сценарій: Events outside window evicted. | Високий |
| `TestDetectBruteForce.test_alert_id_uses_counter` | Alert ID uses counter | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Detector. Сценарій: Alert ID uses counter. | Середній |
| `TestDetectBruteForce.test_description_contains_ip` | Description contains IP | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Detector. Сценарій: Description contains IP. | Середній |
| `TestDetectDDoS.test_fires_on_rate_exceeded_burst` | Fires on rate exceeded burst | Перевіряє позитивний сценарій: реакція або алерт формується за умовою. Компонент: Analyzer / Detector. Сценарій: Fires on rate exceeded burst. | Середній |
| `TestDetectDDoS.test_no_alert_below_threshold` | No alert below threshold | Перевіряє негативний сценарій: небажана реакція або алерт не формується. Компонент: Analyzer / Detector. Сценарій: No alert below threshold. | Високий |
| `TestDetectDDoS.test_escalates_on_service_impact` | Escalates on service impact | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Detector. Сценарій: Escalates on service impact. | Середній |
| `TestDetectTelemetrySpoof.test_fires_on_out_of_bounds_values` | Fires on out of bounds values | Перевіряє позитивний сценарій: реакція або алерт формується за умовою. Компонент: Analyzer / Detector. Сценарій: Fires on out of bounds values. | Середній |
| `TestDetectTelemetrySpoof.test_no_alert_within_bounds` | No alert within bounds | Перевіряє негативний сценарій: небажана реакція або алерт не формується. Компонент: Analyzer / Detector. Сценарій: No alert within bounds. | Середній |
| `TestDetectTelemetrySpoof.test_fires_on_large_delta` | Fires on large delta | Перевіряє позитивний сценарій: реакція або алерт формується за умовою. Компонент: Analyzer / Detector. Сценарій: Fires on large delta. | Середній |
| `TestDetectTelemetrySpoof.test_non_numeric_values_skipped` | Non numeric values skipped | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Detector. Сценарій: Non numeric values skipped. | Середній |
| `TestDetectTelemetrySpoof.test_severity_escalates_for_5_plus_anomalies` | Severity escalates for 5 plus anomalies | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Detector. Сценарій: Severity escalates for 5 plus anomalies. | Середній |
| `TestDetectUnauthorizedCmd.test_fires_on_unknown_actor` | Fires on unknown actor | Перевіряє позитивний сценарій: реакція або алерт формується за умовою. Компонент: Analyzer / Detector. Сценарій: Fires on unknown actor. | Середній |
| `TestDetectUnauthorizedCmd.test_no_alert_for_allowed_actor` | No alert for allowed actor | Перевіряє негативний сценарій: небажана реакція або алерт не формується. Компонент: Analyzer / Detector. Сценарій: No alert for allowed actor. | Середній |
| `TestDetectUnauthorizedCmd.test_admin_allowed` | Admin allowed | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Detector. Сценарій: Admin allowed. | Середній |
| `TestDetectUnauthorizedCmd.test_empty_actor_triggers` | Empty actor triggers | Перевіряє коректну обробку порожнього вводу або стану без збоїв. Компонент: Analyzer / Detector. Сценарій: Empty actor triggers. | Середній |
| `TestDetectUnauthorizedCmd.test_confidence_escalation_on_multiple` | Confidence escalation on multiple | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Detector. Сценарій: Confidence escalation on multiple. | Середній |
| `TestDetectOutage.test_fires_on_degraded_status` | Fires on degraded status | Перевіряє позитивний сценарій: реакція або алерт формується за умовою. Компонент: Analyzer / Detector. Сценарій: Fires on degraded status. | Критичний |
| `TestDetectOutage.test_severity_override_for_down` | Severity override for down | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Detector. Сценарій: Severity override for down. | Середній |
| `TestDetectOutage.test_no_alert_for_healthy_status` | No alert for healthy status | Перевіряє негативний сценарій: небажана реакція або алерт не формується. Компонент: Analyzer / Detector. Сценарій: No alert for healthy status. | Критичний |
| `TestDetectOutage.test_groups_by_source` | Groups by source | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Detector. Сценарій: Groups by source. | Середній |
| `TestDetectNetworkFailure.test_fires_on_degraded_network` | Fires on degraded network | Перевіряє позитивний сценарій: реакція або алерт формується за умовою. Компонент: Analyzer / Detector. Сценарій: Fires on degraded network. | Критичний |
| `TestDetectNetworkFailure.test_severity_override_for_down` | Severity override for down | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Detector. Сценарій: Severity override for down. | Середній |
| `TestDetectNetworkFailure.test_no_alert_for_non_network_component` | No alert for non network component | Перевіряє негативний сценарій: небажана реакція або алерт не формується. Компонент: Analyzer / Detector. Сценарій: No alert for non network component. | Середній |
| `TestDetectNetworkFailure.test_escalates_on_port_status` | Escalates on port status | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Detector. Сценарій: Escalates on port status. | Середній |
| `TestDetectNetworkFailure.test_below_threshold_no_alert` | Below threshold no alert | Перевіряє негативний сценарій: небажана реакція або алерт не формується. Компонент: Analyzer / Detector. Сценарій: Below threshold no alert. | Високий |

#### Analyzer / Filters

- Файл: `tests/test_filters.py`

| Тест-кейс | Самарі | Опис | Пріоритет |
|---|---|---|---|
| `TestDeduplicate.test_empty_list` | Empty list | Перевіряє коректну обробку порожнього вводу або стану без збоїв. Компонент: Analyzer / Filters. Сценарій: Empty list. | Середній |
| `TestDeduplicate.test_no_duplicates_unchanged` | No duplicates unchanged | Перевіряє негативний сценарій: небажана реакція або алерт не формується. Компонент: Analyzer / Filters. Сценарій: No duplicates unchanged. | Середній |
| `TestDeduplicate.test_exact_duplicate_within_window_removed` | Exact duplicate within window removed | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Filters. Сценарій: Exact duplicate within window removed. | Високий |
| `TestDeduplicate.test_duplicate_outside_window_kept` | Duplicate outside window kept | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Filters. Сценарій: Duplicate outside window kept. | Високий |
| `TestDeduplicate.test_different_source_not_duplicate` | Different source not duplicate | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Filters. Сценарій: Different source not duplicate. | Середній |
| `TestDeduplicate.test_different_event_not_duplicate` | Different event not duplicate | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Filters. Сценарій: Different event not duplicate. | Середній |
| `TestDeduplicate.test_different_key_not_duplicate` | Different key not duplicate | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Filters. Сценарій: Different key not duplicate. | Середній |
| `TestDeduplicate.test_different_value_not_duplicate` | Different value not duplicate | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Filters. Сценарій: Different value not duplicate. | Середній |
| `TestDeduplicate.test_window_zero_removes_exact_same_ts` | Window zero removes exact same ts | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Filters. Сценарій: Window zero removes exact same ts. | Високий |
| `TestDeduplicate.test_chain_of_duplicates` | Chain of duplicates | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Filters. Сценарій: Chain of duplicates. | Середній |
| `TestDeduplicate.test_duplicate_after_gap_creates_new_chain` | Duplicate after gap creates new chain | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Filters. Сценарій: Duplicate after gap creates new chain. | Середній |
| `TestValidateEvent.test_valid_event_no_warnings` | Valid event no warnings | Перевіряє негативний сценарій: небажана реакція або алерт не формується. Компонент: Analyzer / Filters. Сценарій: Valid event no warnings. | Середній |
| `TestValidateEvent.test_unknown_severity` | Unknown severity | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Filters. Сценарій: Unknown severity. | Середній |
| `TestValidateEvent.test_unknown_component` | Unknown component | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Filters. Сценарій: Unknown component. | Середній |
| `TestValidateEvent.test_empty_timestamp` | Empty timestamp | Перевіряє коректну обробку порожнього вводу або стану без збоїв. Компонент: Analyzer / Filters. Сценарій: Empty timestamp. | Середній |
| `TestValidateEvent.test_multiple_warnings` | Multiple warnings | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Filters. Сценарій: Multiple warnings. | Середній |
| `TestValidateEvent.test_all_valid_severities` | All valid severities | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Filters. Сценарій: All valid severities. | Середній |
| `TestValidateEvent.test_all_valid_components` | All valid components | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Filters. Сценарій: All valid components. | Середній |

#### Analyzer / Metrics

- Файл: `tests/test_metrics.py`

| Тест-кейс | Самарі | Опис | Пріоритет |
|---|---|---|---|
| `TestMergeIntervals.test_empty_list` | Empty list | Перевіряє коректну обробку порожнього вводу або стану без збоїв. Компонент: Analyzer / Metrics. Сценарій: Empty list. | Середній |
| `TestMergeIntervals.test_single_interval` | Single interval | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Metrics. Сценарій: Single interval. | Середній |
| `TestMergeIntervals.test_non_overlapping` | Non overlapping | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Metrics. Сценарій: Non overlapping. | Середній |
| `TestMergeIntervals.test_overlapping_merged` | Overlapping merged | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Metrics. Сценарій: Overlapping merged. | Середній |
| `TestMergeIntervals.test_adjacent_intervals_merged` | Adjacent intervals merged | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Metrics. Сценарій: Adjacent intervals merged. | Середній |
| `TestMergeIntervals.test_nested_interval` | Nested interval | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Metrics. Сценарій: Nested interval. | Середній |
| `TestMergeIntervals.test_unsorted_input` | Unsorted input | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Metrics. Сценарій: Unsorted input. | Середній |
| `TestMergeIntervals.test_multiple_overlapping_chains` | Multiple overlapping chains | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Metrics. Сценарій: Multiple overlapping chains. | Середній |
| `TestCompute.test_no_incidents_100_percent_availability` | No incidents 100 percent availability | Перевіряє негативний сценарій: небажана реакція або алерт не формується. Компонент: Analyzer / Metrics. Сценарій: No incidents 100 percent availability. | Критичний |
| `TestCompute.test_single_high_incident` | Single high incident | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Metrics. Сценарій: Single high incident. | Середній |
| `TestCompute.test_critical_incident_counts_as_downtime` | Critical incident counts as downtime | Перевіряє коректність розрахунків метрик стійкості. Компонент: Analyzer / Metrics. Сценарій: Critical incident counts as downtime. | Критичний |
| `TestCompute.test_low_severity_no_downtime` | Low severity no downtime | Перевіряє негативний сценарій: небажана реакція або алерт не формується. Компонент: Analyzer / Metrics. Сценарій: Low severity no downtime. | Середній |
| `TestCompute.test_medium_severity_no_downtime` | Medium severity no downtime | Перевіряє негативний сценарій: небажана реакція або алерт не формується. Компонент: Analyzer / Metrics. Сценарій: Medium severity no downtime. | Середній |
| `TestCompute.test_overlapping_high_incidents_merged` | Overlapping high incidents merged | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Metrics. Сценарій: Overlapping high incidents merged. | Середній |
| `TestCompute.test_zero_horizon_gives_100_pct` | Zero horizon gives 100 pct | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Metrics. Сценарій: Zero horizon gives 100 pct. | Середній |
| `TestCompute.test_incidents_by_threat_counted` | Incidents by threat counted | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Metrics. Сценарій: Incidents by threat counted. | Середній |
| `TestCompute.test_mttd_mttr_averages` | MTTD MTTR averages | Перевіряє коректність розрахунків метрик стійкості. Компонент: Analyzer / Metrics. Сценарій: MTTD MTTR averages. | Середній |
| `TestDowntimeDefinition.test_downtime_equals_detect_to_recover` | Downtime equals detect to recover | Перевіряє коректність розрахунків метрик стійкості. Компонент: Analyzer / Metrics. Сценарій: Downtime equals detect to recover. | Високий |
| `TestDowntimeDefinition.test_downtime_excludes_low_medium` | Downtime excludes low medium | Перевіряє коректність розрахунків метрик стійкості. Компонент: Analyzer / Metrics. Сценарій: Downtime excludes low medium. | Середній |
| `TestDowntimeDefinition.test_overlapping_intervals_merged_correctly` | Overlapping intervals merged correctly | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Metrics. Сценарій: Overlapping intervals merged correctly. | Середній |
| `TestDowntimeDefinition.test_availability_uses_correct_downtime` | Availability uses correct downtime | Перевіряє коректність розрахунків метрик стійкості. Компонент: Analyzer / Metrics. Сценарій: Availability uses correct downtime. | Критичний |
| `TestDowntimeDefinition.test_missing_detect_ts_skipped` | Missing detect ts skipped | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Metrics. Сценарій: Missing detect ts skipped. | Високий |
| `TestDowntimeDefinition.test_missing_recover_ts_skipped` | Missing recover ts skipped | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Metrics. Сценарій: Missing recover ts skipped. | Середній |
| `TestPolicyMetricsSerialization.test_csv_header_matches_columns` | CSV header matches columns | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Metrics. Сценарій: CSV header matches columns. | Середній |
| `TestPolicyMetricsSerialization.test_to_csv_row_default_values` | To CSV row default values | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Metrics. Сценарій: To CSV row default values. | Середній |
| `TestPolicyMetricsSerialization.test_to_csv_row_with_data` | To CSV row with data | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Metrics. Сценарій: To CSV row with data. | Середній |

#### Analyzer / Policy Engine

- Файл: `tests/test_policy_engine.py`

| Тест-кейс | Самарі | Опис | Пріоритет |
|---|---|---|---|
| `TestGetModifiers.test_returns_modifiers_for_known_policy` | Returns modifiers for known policy | Перевіряє вплив політики або policy-modifier на поведінку системи. Компонент: Analyzer / Policy Engine. Сценарій: Returns modifiers for known policy. | Високий |
| `TestGetModifiers.test_unknown_policy_returns_empty` | Unknown policy returns empty | Перевіряє коректну обробку порожнього вводу або стану без збоїв. Компонент: Analyzer / Policy Engine. Сценарій: Unknown policy returns empty. | Високий |
| `TestGetModifiers.test_minimal_has_higher_multipliers` | Minimal has higher multipliers | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Policy Engine. Сценарій: Minimal has higher multipliers. | Середній |
| `TestGetModifiers.test_standard_has_lower_multipliers` | Standard has lower multipliers | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Policy Engine. Сценарій: Standard has lower multipliers. | Середній |
| `TestGetPolicyMeta.test_returns_full_dict` | Returns full dict | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Policy Engine. Сценарій: Returns full dict. | Середній |
| `TestGetPolicyMeta.test_unknown_policy_empty` | Unknown policy empty | Перевіряє коректну обробку порожнього вводу або стану без збоїв. Компонент: Analyzer / Policy Engine. Сценарій: Unknown policy empty. | Високий |
| `TestListPolicyNames.test_lists_all` | Lists all | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Policy Engine. Сценарій: Lists all. | Середній |
| `TestListPolicyNames.test_empty_config` | Empty config | Перевіряє коректну обробку порожнього вводу або стану без збоїв. Компонент: Analyzer / Policy Engine. Сценарій: Empty config. | Середній |
| `TestRankControls.test_standard_ranked_higher_than_minimal` | Standard ranked higher than minimal | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Policy Engine. Сценарій: Standard ranked higher than minimal. | Середній |
| `TestRankControls.test_effectiveness_values` | Effectiveness values | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Policy Engine. Сценарій: Effectiveness values. | Середній |
| `TestRankControls.test_enabled_controls_counted` | Enabled controls counted | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / Policy Engine. Сценарій: Enabled controls counted. | Середній |

#### Analyzer / State Store

- Файл: `tests/test_state_store.py`

| Тест-кейс | Самарі | Опис | Пріоритет |
|---|---|---|---|
| `TestComponentStateStore.test_rate_limit_enabled` | Rate limit enabled | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / State Store. Сценарій: Rate limit enabled. | Середній |
| `TestComponentStateStore.test_rate_limit_expired` | Rate limit expired | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / State Store. Сценарій: Rate limit expired. | Середній |
| `TestComponentStateStore.test_isolation_enabled` | Isolation enabled | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / State Store. Сценарій: Isolation enabled. | Середній |
| `TestComponentStateStore.test_isolation_released` | Isolation released | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / State Store. Сценарій: Isolation released. | Середній |
| `TestComponentStateStore.test_isolation_expired` | Isolation expired | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / State Store. Сценарій: Isolation expired. | Середній |
| `TestComponentStateStore.test_actor_blocked` | Actor blocked | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / State Store. Сценарій: Actor blocked. | Середній |
| `TestComponentStateStore.test_actor_unblocked` | Actor unblocked | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / State Store. Сценарій: Actor unblocked. | Середній |
| `TestComponentStateStore.test_block_expired` | Block expired | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / State Store. Сценарій: Block expired. | Середній |
| `TestComponentStateStore.test_restore_started` | Restore started | Перевіряє відновлення після відмови або пошкодження та контроль цілісності. Компонент: Analyzer / State Store. Сценарій: Restore started. | Критичний |
| `TestComponentStateStore.test_restore_completed` | Restore completed | Перевіряє відновлення після відмови або пошкодження та контроль цілісності. Компонент: Analyzer / State Store. Сценарій: Restore completed. | Критичний |
| `TestComponentStateStore.test_backup_created` | Backup created | Перевіряє відновлення після відмови або пошкодження та контроль цілісності. Компонент: Analyzer / State Store. Сценарій: Backup created. | Критичний |
| `TestComponentStateStore.test_non_state_events_ignored` | Non state events ignored | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / State Store. Сценарій: Non state events ignored. | Високий |
| `TestComponentStateStore.test_write_csv` | Write CSV | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / State Store. Сценарій: Write CSV. | Середній |
| `TestComponentStateStore.test_write_csv_atomic_no_temp_files` | Write CSV atomic no temp files | Перевіряє негативний сценарій: небажана реакція або алерт не формується. Компонент: Analyzer / State Store. Сценарій: Write CSV atomic no temp files. | Середній |
| `TestEndToEndActionToState.test_rate_limit_action_to_state` | Rate limit action to state | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / State Store. Сценарій: Rate limit action to state. | Високий |
| `TestEndToEndActionToState.test_isolation_action_to_state` | Isolation action to state | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / State Store. Сценарій: Isolation action to state. | Високий |
| `TestEndToEndActionToState.test_block_actor_action_to_state` | Block actor action to state | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / State Store. Сценарій: Block actor action to state. | Критичний |
| `TestEndToEndActionToState.test_restore_db_action_to_state` | Restore DB action to state | Перевіряє відновлення після відмови або пошкодження та контроль цілісності. Компонент: Analyzer / State Store. Сценарій: Restore DB action to state. | Критичний |
| `TestEndToEndActionToState.test_full_cycle_to_csv` | Full cycle to CSV | Перевіряє наскрізний сценарій у повному контурі обробки подій і дій. Компонент: Analyzer / State Store. Сценарій: Full cycle to CSV. | Критичний |
| `TestParseKv.test_simple` | Simple | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / State Store. Сценарій: Simple. | Середній |
| `TestParseKv.test_with_equals_in_value` | With equals in value | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Analyzer / State Store. Сценарій: With equals in value. | Середній |
| `TestParseKv.test_empty` | Empty | Перевіряє коректну обробку порожнього вводу або стану без збоїв. Компонент: Analyzer / State Store. Сценарій: Empty. | Середній |

#### Contracts / Data Models

- Файл: `tests/test_contracts.py`

| Тест-кейс | Самарі | Опис | Пріоритет |
|---|---|---|---|
| `TestEvent.test_csv_header_matches_columns` | CSV header matches columns | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Contracts / Data Models. Сценарій: CSV header matches columns. | Середній |
| `TestEvent.test_to_csv_row` | To CSV row | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Contracts / Data Models. Сценарій: To CSV row. | Середній |
| `TestEvent.test_to_json` | To json | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Contracts / Data Models. Сценарій: To json. | Середній |
| `TestEvent.test_default_optional_fields` | Default optional fields | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Contracts / Data Models. Сценарій: Default optional fields. | Середній |
| `TestEvent.test_csv_roundtrip` | CSV roundtrip | Перевіряє коректну серіалізацію та зворотне відновлення даних без втрат. Компонент: Contracts / Data Models. Сценарій: CSV roundtrip. | Середній |
| `TestAlert.test_alert_fields` | Alert fields | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Contracts / Data Models. Сценарій: Alert fields. | Середній |
| `TestAlert.test_alert_response_hint` | Alert response hint | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Contracts / Data Models. Сценарій: Alert response hint. | Середній |
| `TestIncident.test_csv_header` | CSV header | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Contracts / Data Models. Сценарій: CSV header. | Середній |
| `TestIncident.test_to_csv_row` | To CSV row | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Contracts / Data Models. Сценарій: To CSV row. | Середній |
| `TestIncident.test_csv_roundtrip` | CSV roundtrip | Перевіряє коректну серіалізацію та зворотне відновлення даних без втрат. Компонент: Contracts / Data Models. Сценарій: CSV roundtrip. | Середній |
| `TestEnums.test_severity_values` | Severity values | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Contracts / Data Models. Сценарій: Severity values. | Середній |
| `TestEnums.test_component_values` | Component values | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Contracts / Data Models. Сценарій: Component values. | Середній |
| `TestEnums.test_event_type_values` | Event type values | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Contracts / Data Models. Сценарій: Event type values. | Середній |

#### Emulator / Event Generation

- Файл: `tests/test_emulator.py`

| Тест-кейс | Самарі | Опис | Пріоритет |
|---|---|---|---|
| `TestBuildDeviceIndex.test_basic_index` | Basic index | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Emulator / Event Generation. Сценарій: Basic index. | Середній |
| `TestBuildDeviceIndex.test_empty_config` | Empty config | Перевіряє коректну обробку порожнього вводу або стану без збоїв. Компонент: Emulator / Event Generation. Сценарій: Empty config. | Середній |
| `TestBuildDeviceIndex.test_default_ip` | Default IP | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Emulator / Event Generation. Сценарій: Default IP. | Середній |
| `TestEmulatorEngineInit.test_default_seed` | Default seed | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Emulator / Event Generation. Сценарій: Default seed. | Середній |
| `TestEmulatorEngineInit.test_days_override` | Days override | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Emulator / Event Generation. Сценарій: Days override. | Середній |
| `TestEmulatorEngineInit.test_custom_start_time` | Custom start time | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Emulator / Event Generation. Сценарій: Custom start time. | Середній |
| `TestEmulatorEngineInit.test_scenario_set_stored` | Scenario set stored | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Emulator / Event Generation. Сценарій: Scenario set stored. | Середній |
| `TestEmulatorEngineRun.test_run_no_background_no_attacks` | Run no background no attacks | Перевіряє негативний сценарій: небажана реакція або алерт не формується. Компонент: Emulator / Event Generation. Сценарій: Run no background no attacks. | Високий |
| `TestEmulatorEngineRun.test_run_returns_sorted_events` | Run returns sorted events | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Emulator / Event Generation. Сценарій: Run returns sorted events. | Середній |
| `TestScenarioRegistry.test_all_expected_scenarios_registered` | All expected scenarios registered | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Emulator / Event Generation. Сценарій: All expected scenarios registered. | Середній |
| `TestScenarioRegistry.test_registry_values_are_classes` | Registry values are classes | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Emulator / Event Generation. Сценарій: Registry values are classes. | Середній |
| `TestWriters.test_write_csv` | Write CSV | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Emulator / Event Generation. Сценарій: Write CSV. | Середній |
| `TestWriters.test_write_jsonl` | Write JSONL | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Emulator / Event Generation. Сценарій: Write JSONL. | Високий |
| `TestWriters.test_write_csv_creates_parent_dirs` | Write CSV creates parent dirs | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Emulator / Event Generation. Сценарій: Write CSV creates parent dirs. | Середній |
| `TestSeedReproducibility.test_same_seed_same_hash` | Same seed same hash | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Emulator / Event Generation. Сценарій: Same seed same hash. | Середній |
| `TestSeedReproducibility.test_event_count_4507` | Event count 4507 | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Emulator / Event Generation. Сценарій: Event count 4507. | Середній |
| `TestSeedReproducibility.test_different_seed_differs` | Different seed differs | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Emulator / Event Generation. Сценарій: Different seed differs. | Середній |
| `TestSeedReproducibility.test_write_csv_roundtrip` | Write CSV roundtrip | Перевіряє коректну серіалізацію та зворотне відновлення даних без втрат. Компонент: Emulator / Event Generation. Сценарій: Write CSV roundtrip. | Середній |

#### Normalizer / Parser

- Файл: `tests/test_parser.py`

| Тест-кейс | Самарі | Опис | Пріоритет |
|---|---|---|---|
| `TestBuildAndSelectProfile.test_build_profiles_from_config` | Build profiles from config | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Parser. Сценарій: Build profiles from config. | Середній |
| `TestBuildAndSelectProfile.test_select_profile_matches_filename` | Select profile matches filename | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Parser. Сценарій: Select profile matches filename. | Середній |
| `TestBuildAndSelectProfile.test_select_profile_no_match` | Select profile no match | Перевіряє негативний сценарій: небажана реакція або алерт не формується. Компонент: Normalizer / Parser. Сценарій: Select profile no match. | Середній |
| `TestParseLine.test_successful_api_line` | Successful API line | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Parser. Сценарій: Successful API line. | Високий |
| `TestParseLine.test_empty_line_quarantined` | Empty line quarantined | Перевіряє коректну обробку порожнього вводу або стану без збоїв. Компонент: Normalizer / Parser. Сценарій: Empty line quarantined. | Середній |
| `TestParseLine.test_whitespace_only_quarantined` | Whitespace only quarantined | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Parser. Сценарій: Whitespace only quarantined. | Середній |
| `TestParseLine.test_unparseable_line_quarantined` | Unparseable line quarantined | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Parser. Сценарій: Unparseable line quarantined. | Середній |
| `TestParseLine.test_severity_from_level_field` | Severity from level field | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Parser. Сценарій: Severity from level field. | Середній |
| `TestParseLine.test_ip_extraction` | IP extraction | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Parser. Сценарій: IP extraction. | Середній |
| `TestParseLine.test_actor_extraction` | Actor extraction | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Parser. Сценарій: Actor extraction. | Середній |
| `TestParseLine.test_event_type_detection_auth_failure` | Event type detection auth failure | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Parser. Сценарій: Event type detection auth failure. | Високий |
| `TestParseLine.test_event_type_detection_rate_limit` | Event type detection rate limit | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Parser. Сценарій: Event type detection rate limit. | Високий |
| `TestParseLine.test_syslog_format_parsing` | Syslog format parsing | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Parser. Сценарій: Syslog format parsing. | Середній |
| `TestParseLine.test_strips_trailing_newline` | Strips trailing newline | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Parser. Сценарій: Strips trailing newline. | Середній |
| `TestDetectSeverity.test_from_level_field` | From level field | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Parser. Сценарій: From level field. | Середній |
| `TestDetectSeverity.test_from_message_fallback` | From message fallback | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Parser. Сценарій: From message fallback. | Високий |
| `TestDetectSeverity.test_defaults_to_low` | Defaults to low | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Parser. Сценарій: Defaults to low. | Середній |
| `TestDetectSeverity.test_none_level_field_uses_message` | None level field uses message | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Parser. Сценарій: None level field uses message. | Середній |
| `TestDetectComponent.test_api_component` | API component | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Parser. Сценарій: API component. | Високий |
| `TestDetectComponent.test_db_component` | DB component | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Parser. Сценарій: DB component. | Середній |
| `TestDetectComponent.test_unknown_component` | Unknown component | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Parser. Сценарій: Unknown component. | Середній |
| `TestDetectEvent.test_http_request` | Http request | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Parser. Сценарій: Http request. | Середній |
| `TestDetectEvent.test_rate_exceeded` | Rate exceeded | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Parser. Сценарій: Rate exceeded. | Середній |
| `TestDetectEvent.test_default_event` | Default event | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Parser. Сценарій: Default event. | Середній |
| `TestExtractIp.test_from_prefix` | From prefix | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Parser. Сценарій: From prefix. | Середній |
| `TestExtractIp.test_no_ip` | No IP | Перевіряє негативний сценарій: небажана реакція або алерт не формується. Компонент: Normalizer / Parser. Сценарій: No IP. | Середній |
| `TestExtractIp.test_none_regex` | None regex | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Parser. Сценарій: None regex. | Середній |
| `TestExtractActor.test_user_equals` | User equals | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Parser. Сценарій: User equals. | Середній |
| `TestExtractActor.test_no_actor` | No actor | Перевіряє негативний сценарій: небажана реакція або алерт не формується. Компонент: Normalizer / Parser. Сценарій: No actor. | Середній |
| `TestExtractKv.test_kv_found` | KV found | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Parser. Сценарій: KV found. | Середній |
| `TestExtractKv.test_kv_no_unit` | KV no unit | Перевіряє негативний сценарій: небажана реакція або алерт не формується. Компонент: Normalizer / Parser. Сценарій: KV no unit. | Середній |
| `TestExtractKv.test_fallback_to_message` | Fallback to message | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Parser. Сценарій: Fallback to message. | Високий |

#### Normalizer / Rules & Mapping

- Файл: `tests/test_normalizer.py`

| Тест-кейс | Самарі | Опис | Пріоритет |
|---|---|---|---|
| `TestParserSuccess.test_api_info_line` | API info line | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Rules & Mapping. Сценарій: API info line. | Високий |
| `TestParserSuccess.test_api_error_line` | API error line | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Rules & Mapping. Сценарій: API error line. | Високий |
| `TestParserSuccess.test_auth_syslog_line` | Auth syslog line | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Rules & Mapping. Сценарій: Auth syslog line. | Середній |
| `TestParserQuarantine.test_empty_line` | Empty line | Перевіряє коректну обробку порожнього вводу або стану без збоїв. Компонент: Normalizer / Rules & Mapping. Сценарій: Empty line. | Середній |
| `TestParserQuarantine.test_garbage_line` | Garbage line | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Rules & Mapping. Сценарій: Garbage line. | Середній |
| `TestParserQuarantine.test_whitespace_only` | Whitespace only | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Rules & Mapping. Сценарій: Whitespace only. | Середній |
| `TestDedup.test_removes_within_window` | Removes within window | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Rules & Mapping. Сценарій: Removes within window. | Високий |
| `TestDedup.test_keeps_beyond_window` | Keeps beyond window | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Rules & Mapping. Сценарій: Keeps beyond window. | Високий |
| `TestDedup.test_different_fingerprint_kept` | Different fingerprint kept | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Rules & Mapping. Сценарій: Different fingerprint kept. | Середній |
| `TestValidateEvent.test_valid_event` | Valid event | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Rules & Mapping. Сценарій: Valid event. | Середній |
| `TestValidateEvent.test_unknown_severity` | Unknown severity | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Rules & Mapping. Сценарій: Unknown severity. | Середній |
| `TestValidateEvent.test_unknown_component` | Unknown component | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Rules & Mapping. Сценарій: Unknown component. | Середній |
| `TestValidateEvent.test_empty_timestamp` | Empty timestamp | Перевіряє коректну обробку порожнього вводу або стану без збоїв. Компонент: Normalizer / Rules & Mapping. Сценарій: Empty timestamp. | Середній |

### Integration

#### Adapters / Live JSONL-CSV IO

- Файл: `tests/test_jsonl_live.py`

| Тест-кейс | Самарі | Опис | Пріоритет |
|---|---|---|---|
| `TestParseEvent.test_full_dict` | Full dict | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Adapters / Live JSONL-CSV IO. Сценарій: Full dict. | Середній |
| `TestParseEvent.test_missing_optional_fields` | Missing optional fields | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Adapters / Live JSONL-CSV IO. Сценарій: Missing optional fields. | Середній |
| `TestParseEvent.test_empty_dict_defaults` | Empty dict defaults | Перевіряє коректну обробку порожнього вводу або стану без збоїв. Компонент: Adapters / Live JSONL-CSV IO. Сценарій: Empty dict defaults. | Середній |
| `TestLoadEventsJsonl.test_basic_load` | Basic load | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Adapters / Live JSONL-CSV IO. Сценарій: Basic load. | Середній |
| `TestLoadEventsJsonl.test_blank_lines_skipped` | Blank lines skipped | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Adapters / Live JSONL-CSV IO. Сценарій: Blank lines skipped. | Середній |
| `TestLoadEventsJsonl.test_malformed_lines_skipped` | Malformed lines skipped | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Adapters / Live JSONL-CSV IO. Сценарій: Malformed lines skipped. | Середній |
| `TestLoadEventsAutoDetect.test_csv_detected` | CSV detected | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Adapters / Live JSONL-CSV IO. Сценарій: CSV detected. | Високий |
| `TestLoadEventsAutoDetect.test_jsonl_detected` | JSONL detected | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Adapters / Live JSONL-CSV IO. Сценарій: JSONL detected. | Високий |
| `TestCsvJsonlParity.test_parity_fields` | Parity fields | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Adapters / Live JSONL-CSV IO. Сценарій: Parity fields. | Середній |
| `TestStreamJsonl.test_stream_creates_file` | Stream creates file | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Adapters / Live JSONL-CSV IO. Сценарій: Stream creates file. | Середній |
| `TestStreamJsonl.test_stream_valid_jsonl` | Stream valid JSONL | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Adapters / Live JSONL-CSV IO. Сценарій: Stream valid JSONL. | Високий |
| `TestStreamJsonl.test_stream_max_events_cap` | Stream max events cap | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Adapters / Live JSONL-CSV IO. Сценарій: Stream max events cap. | Середній |
| `TestStreamJsonl.test_stream_appends_to_existing` | Stream appends to existing | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Adapters / Live JSONL-CSV IO. Сценарій: Stream appends to existing. | Середній |

#### Analyzer / Pipeline Integration

- Файл: `tests/test_integration.py`

| Тест-кейс | Самарі | Опис | Пріоритет |
|---|---|---|---|
| `TestDetectorToCorrelatorToMetrics.test_brute_force_e2e` | Brute force E2E | Перевіряє наскрізний сценарій у повному контурі обробки подій і дій. Компонент: Analyzer / Pipeline Integration. Сценарій: Brute force E2E. | Критичний |
| `TestDetectorToCorrelatorToMetrics.test_mixed_attacks_e2e` | Mixed attacks E2E | Перевіряє наскрізний сценарій у повному контурі обробки подій і дій. Компонент: Analyzer / Pipeline Integration. Сценарій: Mixed attacks E2E. | Критичний |
| `TestDetectorToCorrelatorToMetrics.test_policy_comparison_e2e` | Policy comparison E2E | Перевіряє наскрізний сценарій у повному контурі обробки подій і дій. Компонент: Analyzer / Pipeline Integration. Сценарій: Policy comparison E2E. | Критичний |
| `TestDetectorToCorrelatorToMetrics.test_no_events_produces_clean_metrics` | No events produces clean metrics | Перевіряє негативний сценарій: небажана реакція або алерт не формується. Компонент: Analyzer / Pipeline Integration. Сценарій: No events produces clean metrics. | Високий |

#### DB Writer / Backup-Restore

- Файл: `tests/test_db_restore.py`

| Тест-кейс | Самарі | Опис | Пріоритет |
|---|---|---|---|
| `TestDbBackupRestoreCycle.test_integrity_check_initial` | Integrity check initial | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: DB Writer / Backup-Restore. Сценарій: Integrity check initial. | Високий |
| `TestDbBackupRestoreCycle.test_telemetry_table_has_rows` | Telemetry table has rows | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: DB Writer / Backup-Restore. Сценарій: Telemetry table has rows. | Високий |
| `TestDbBackupRestoreCycle.test_backup_corrupt_restore_verify` | Backup corrupt restore verify | Перевіряє відновлення після відмови або пошкодження та контроль цілісності. Компонент: DB Writer / Backup-Restore. Сценарій: Backup corrupt restore verify. | Критичний |
| `TestNetworkSimIntegration.test_status_healthy_by_default` | Status healthy by default | Перевіряє доступність та коректну відповідь health endpoint. Компонент: DB Writer / Backup-Restore. Сценарій: Status healthy by default. | Критичний |
| `TestNetworkSimIntegration.test_degrade_and_reset` | Degrade and reset | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: DB Writer / Backup-Restore. Сценарій: Degrade and reset. | Критичний |

#### Normalizer / Pipeline

- Файл: `tests/test_normalizer_pipeline.py`

| Тест-кейс | Самарі | Опис | Пріоритет |
|---|---|---|---|
| `TestResolveTz.test_utc` | Utc | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Pipeline. Сценарій: Utc. | Середній |
| `TestResolveTz.test_named_timezone` | Named timezone | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Pipeline. Сценарій: Named timezone. | Середній |
| `TestNormalizerPipeline.test_run_with_valid_input` | Run with valid input | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Pipeline. Сценарій: Run with valid input. | Середній |
| `TestNormalizerPipeline.test_run_with_no_matching_files` | Run with no matching files | Перевіряє негативний сценарій: небажана реакція або алерт не формується. Компонент: Normalizer / Pipeline. Сценарій: Run with no matching files. | Середній |
| `TestNormalizerPipeline.test_quarantine_lines_with_no_matching_profile` | Quarantine lines with no matching profile | Перевіряє негативний сценарій: небажана реакція або алерт не формується. Компонент: Normalizer / Pipeline. Сценарій: Quarantine lines with no matching profile. | Середній |
| `TestNormalizerPipeline.test_dedup_enabled` | Dedup enabled | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Normalizer / Pipeline. Сценарій: Dedup enabled. | Високий |

### End-to-End

#### Closed-loop / Actions Pipeline

- Файл: `tests/test_actions_loop.py`

| Тест-кейс | Самарі | Опис | Пріоритет |
|---|---|---|---|
| `TestClosedLoopActionCycle.test_brute_force_blocks_actor` | Brute force blocks actor | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Closed-loop / Actions Pipeline. Сценарій: Brute force blocks actor. | Критичний |
| `TestClosedLoopActionCycle.test_ddos_enables_rate_limit` | DDoS enables rate limit | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Closed-loop / Actions Pipeline. Сценарій: DDoS enables rate limit. | Критичний |
| `TestClosedLoopActionCycle.test_file_roundtrip` | File roundtrip | Перевіряє коректну серіалізацію та зворотне відновлення даних без втрат. Компонент: Closed-loop / Actions Pipeline. Сценарій: File roundtrip. | Критичний |
| `TestActionConfirmation.test_confirm_marks_applied` | Confirm marks applied | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Closed-loop / Actions Pipeline. Сценарій: Confirm marks applied. | Критичний |
| `TestActionConfirmation.test_ignores_non_state_events` | Ignores non state events | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Closed-loop / Actions Pipeline. Сценарій: Ignores non state events. | Критичний |
| `TestActionConfirmation.test_idempotent_no_duplicate_update` | Idempotent no duplicate update | Перевіряє негативний сценарій: небажана реакція або алерт не формується. Компонент: Closed-loop / Actions Pipeline. Сценарій: Idempotent no duplicate update. | Критичний |
| `TestActionConfirmation.test_unknown_cor_id_ignored` | Unknown cor ID ignored | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Closed-loop / Actions Pipeline. Сценарій: Unknown cor ID ignored. | Критичний |
| `TestActionConfirmation.test_full_cycle_emit_apply_confirm` | Full cycle emit apply confirm | Перевіряє наскрізний сценарій у повному контурі обробки подій і дій. Компонент: Closed-loop / Actions Pipeline. Сценарій: Full cycle emit apply confirm. | Критичний |
| `TestActionAckMechanism.test_action_ack_json_roundtrip` | Action ACK json roundtrip | Перевіряє коректну серіалізацію та зворотне відновлення даних без втрат. Компонент: Closed-loop / Actions Pipeline. Сценарій: Action ACK json roundtrip. | Критичний |
| `TestActionAckMechanism.test_action_has_action_id` | Action has action ID | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Closed-loop / Actions Pipeline. Сценарій: Action has action ID. | Критичний |
| `TestActionAckMechanism.test_action_id_in_json` | Action ID in json | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Closed-loop / Actions Pipeline. Сценарій: Action ID in json. | Критичний |
| `TestActionAckMechanism.test_read_acks_updates_status_and_state` | Read acks updates status and state | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Closed-loop / Actions Pipeline. Сценарій: Read acks updates status and state. | Критичний |
| `TestActionAckMechanism.test_read_acks_failed_action` | Read acks failed action | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Closed-loop / Actions Pipeline. Сценарій: Read acks failed action. | Критичний |

#### Closed-loop / End-to-End Flow

- Файл: `tests/test_closed_loop.py`

| Тест-кейс | Самарі | Опис | Пріоритет |
|---|---|---|---|
| `TestActionContract.test_action_to_json_roundtrip` | Action to json roundtrip | Перевіряє коректну серіалізацію та зворотне відновлення даних без втрат. Компонент: Closed-loop / End-to-End Flow. Сценарій: Action to json roundtrip. | Критичний |
| `TestActionContract.test_action_from_dict` | Action from dict | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Closed-loop / End-to-End Flow. Сценарій: Action from dict. | Критичний |
| `TestActionContract.test_action_csv_row` | Action CSV row | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Closed-loop / End-to-End Flow. Сценарій: Action CSV row. | Критичний |
| `TestActionContract.test_action_csv_header` | Action CSV header | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Closed-loop / End-to-End Flow. Сценарій: Action CSV header. | Критичний |
| `TestActionContract.test_all_action_types_exist` | All action types exist | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Closed-loop / End-to-End Flow. Сценарій: All action types exist. | Критичний |
| `TestWorldState.test_enable_rate_limit` | Enable rate limit | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Closed-loop / End-to-End Flow. Сценарій: Enable rate limit. | Критичний |
| `TestWorldState.test_disable_rate_limit` | Disable rate limit | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Closed-loop / End-to-End Flow. Сценарій: Disable rate limit. | Критичний |
| `TestWorldState.test_isolate_component` | Isolate component | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Closed-loop / End-to-End Flow. Сценарій: Isolate component. | Критичний |
| `TestWorldState.test_release_isolation` | Release isolation | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Closed-loop / End-to-End Flow. Сценарій: Release isolation. | Критичний |
| `TestWorldState.test_block_actor` | Block actor | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Closed-loop / End-to-End Flow. Сценарій: Block actor. | Критичний |
| `TestWorldState.test_unblock_actor` | Unblock actor | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Closed-loop / End-to-End Flow. Сценарій: Unblock actor. | Критичний |
| `TestWorldState.test_backup_db` | Backup DB | Перевіряє відновлення після відмови або пошкодження та контроль цілісності. Компонент: Closed-loop / End-to-End Flow. Сценарій: Backup DB. | Критичний |
| `TestWorldState.test_restore_db` | Restore DB | Перевіряє відновлення після відмови або пошкодження та контроль цілісності. Компонент: Closed-loop / End-to-End Flow. Сценарій: Restore DB. | Критичний |
| `TestWorldState.test_restore_db_missing_snapshot` | Restore DB missing snapshot | Перевіряє відновлення після відмови або пошкодження та контроль цілісності. Компонент: Closed-loop / End-to-End Flow. Сценарій: Restore DB missing snapshot. | Критичний |
| `TestWorldState.test_expire_state_rate_limit` | Expire state rate limit | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Closed-loop / End-to-End Flow. Сценарій: Expire state rate limit. | Критичний |
| `TestWorldState.test_expire_state_db_restore` | Expire state DB restore | Перевіряє відновлення після відмови або пошкодження та контроль цілісності. Компонент: Closed-loop / End-to-End Flow. Сценарій: Expire state DB restore. | Критичний |
| `TestDecisionEngine.test_decide_credential_attack` | Decide credential attack | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Closed-loop / End-to-End Flow. Сценарій: Decide credential attack. | Критичний |
| `TestDecisionEngine.test_decide_availability_attack` | Decide availability attack | Перевіряє коректність розрахунків метрик стійкості. Компонент: Closed-loop / End-to-End Flow. Сценарій: Decide availability attack. | Критичний |
| `TestDecisionEngine.test_decide_integrity_attack` | Decide integrity attack | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Closed-loop / End-to-End Flow. Сценарій: Decide integrity attack. | Критичний |
| `TestDecisionEngine.test_decide_outage` | Decide outage | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Closed-loop / End-to-End Flow. Сценарій: Decide outage. | Критичний |
| `TestDecisionEngine.test_decide_no_duplicate` | Decide no duplicate | Перевіряє негативний сценарій: небажана реакція або алерт не формується. Компонент: Closed-loop / End-to-End Flow. Сценарій: Decide no duplicate. | Критичний |
| `TestDecisionEngine.test_emit_actions_to_file` | Emit actions to file | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Closed-loop / End-to-End Flow. Сценарій: Emit actions to file. | Критичний |
| `TestReadNewActions.test_read_new_actions` | Read new actions | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Closed-loop / End-to-End Flow. Сценарій: Read new actions. | Критичний |
| `TestAtomicWrite.test_atomic_write_creates_file` | Atomic write creates file | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Closed-loop / End-to-End Flow. Сценарій: Atomic write creates file. | Критичний |
| `TestAtomicWrite.test_atomic_write_replaces_file` | Atomic write replaces file | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Closed-loop / End-to-End Flow. Сценарій: Atomic write replaces file. | Критичний |
| `TestAtomicWrite.test_atomic_write_no_partial_content` | Atomic write no partial content | Перевіряє негативний сценарій: небажана реакція або алерт не формується. Компонент: Closed-loop / End-to-End Flow. Сценарій: Atomic write no partial content. | Критичний |
| `TestAtomicWrite.test_actions_csv_atomic` | Actions CSV atomic | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Closed-loop / End-to-End Flow. Сценарій: Actions CSV atomic. | Критичний |
| `TestMetricsWithActions.test_metrics_compute_with_incidents` | Metrics compute with incidents | Перевіряє очікувану поведінку компонента у вказаному сценарії. Компонент: Closed-loop / End-to-End Flow. Сценарій: Metrics compute with incidents. | Критичний |
| `TestMetricsWithActions.test_metrics_empty_incidents` | Metrics empty incidents | Перевіряє коректну обробку порожнього вводу або стану без збоїв. Компонент: Closed-loop / End-to-End Flow. Сценарій: Metrics empty incidents. | Критичний |
| `TestEndToEndClosedLoop.test_full_closed_loop_cycle` | Full closed loop cycle | Перевіряє наскрізний сценарій у повному контурі обробки подій і дій. Компонент: Closed-loop / End-to-End Flow. Сценарій: Full closed loop cycle. | Критичний |
| `TestEndToEndClosedLoop.test_actions_roundtrip_through_file` | Actions roundtrip through file | Перевіряє коректну серіалізацію та зворотне відновлення даних без втрат. Компонент: Closed-loop / End-to-End Flow. Сценарій: Actions roundtrip through file. | Критичний |
| `TestEndToEndClosedLoop.test_availability_critical_triggers_isolation` | Availability critical triggers isolation | Перевіряє позитивний сценарій: реакція або алерт формується за умовою. Компонент: Closed-loop / End-to-End Flow. Сценарій: Availability critical triggers isolation. | Критичний |
| `TestEndToEndClosedLoop.test_availability_high_no_isolation` | Availability high no isolation | Перевіряє негативний сценарій: небажана реакція або алерт не формується. Компонент: Closed-loop / End-to-End Flow. Сценарій: Availability high no isolation. | Критичний |
