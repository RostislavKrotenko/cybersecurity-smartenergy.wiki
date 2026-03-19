# Event Contract

<<<<<<< HEAD
Усі модулі SmartEnergy обмінюються даними через єдину нормалізовану схему подій, визначену у `src/contracts/event.py`.
=======
Усі модулі обмінюються подіями через єдиний нормалізований контракт (`Event`).
>>>>>>> ab3854e (docs(wiki): оновити core-сторінки українською за актуальним кодом)

## Поля події

| Поле | Тип | Обов'язкове | Опис |
<<<<<<< HEAD
|------|-----|-------------|------|
| `timestamp` | string | так | ISO-8601 datetime у **UTC** (має закінчуватися на `Z` або `+00:00`) |
| `source` | string | так | Ідентифікатор пристрою або сервісу-джерела (напр. `api-gw-01`) |
| `component` | string | так | Логічний компонент: `edge`, `api`, `db`, `ui`, `collector`, `inverter`, `network` |
| `event` | string | так | Тип події (дивись нижче) |
| `key` | string | так | Ключ метрики або логу (напр. `message`, `voltage`, `status`) |
| `value` | string | так | Значення (числове або текстове) |
| `severity` | string | так | `low`, `medium`, `high` або `critical` |
| `actor` | string | ні | Username або service account, що виконує дію |
| `ip` | string | ні | IP-адреса джерела |
| `unit` | string | ні | Одиниця виміру (напр. `V`, `ms`, `req/s`) |
| `tags` | string | ні | Теги, розділені крапкою з комою |
| `correlation_id` | string | ні | Ідентифікатор для зв'язування пов'язаних подій (формат: `COR-XXXX`) |

## Типи подій

Визначені у `src/contracts/enums.py`:

| Значення | Опис |
|----------|------|
| `telemetry_read` | Зчитування сенсора або інвертора |
| `auth_failure` | Невдала спроба авторизації |
| `auth_success` | Успішна авторизація |
| `http_request` | HTTP API виклик |
| `rate_exceeded` | Перевищення rate limit |
| `cmd_exec` | Виконання команди на пристрої |
| `service_status` | Зміна статусу здоров'я сервісу |
| `db_error` | Помилка бази даних |
| `port_status` | Зміна статусу мережевого порту |
| `power_output` | Зчитування генерації потужності |
| `raw_log` | Неструктурований рядок логу |

## Конвенція timestamps

**Зберігання:** усі timestamps у UTC. Emulator генерує їх із суфіксом `Z`. Normalizer зберігає UTC. Вихідні файли CSV та JSONL містять лише UTC timestamps.

**Відображення:** дашборд конвертує UTC timestamps у часовий пояс, вибраний у бічній панелі (за замовчуванням: `Europe/Kyiv`) для осей графіків та колонок таблиць. Ця конвертація застосовується у `src/dashboard/ui/charts.py` (функція `incidents_per_minute`) та `src/dashboard/data_access.py` (pandas `utc=True` парсинг). Жоден інший модуль не виконує конвертацію часових поясів.

**Чому UTC:** зберігання всього в UTC усуває неоднозначність при кореляції подій між компонентами та уникає edge-кейсів з переходом на літній/зимовий час.

## Формати серіалізації

| Формат | Розташування | Примітки |
|--------|--------------|----------|
| CSV | `data/events.csv`, `data/live/events.csv` | Comma-separated, рядок заголовка, поля у порядку колонок вище |
| JSONL | `data/live/events.jsonl` | Один JSON-об'єкт на рядок, ключі відповідають назвам полів вище |

## Контракти Alert та Incident

Події потрапляють до детектора, який генерує об'єкти `Alert` (дивись `src/contracts/alert.py`). Корелятор групує алерти в об'єкти `Incident` (дивись `src/contracts/incident.py`). Обидва контракти зберігають timestamps у UTC за тією ж конвенцією.

### Alert

```python
@dataclass
class Alert:
    alert_id: str       # ALR-0001
    rule_id: str        # RULE-BF-001
    rule_name: str      # Brute-Force Authentication
    threat_type: str    # credential_attack, availability_attack, тощо
    severity: str       # low, medium, high, critical
    confidence: float   # 0.0 - 1.0
    timestamp: str      # ISO-8601 (перша подія)
    component: str      # api, edge, db
    source: str         # api-gw-01
    description: str    # текстовий опис
    event_count: int    # кількість подій
    event_ids: str      # ;-separated correlation_ids
    response_hint: str  # block_ip, rate_limit_ip_range
```

### Incident

```python
@dataclass
class Incident:
    incident_id: str    # INC-001
    policy: str         # baseline, minimal, standard
    threat_type: str    # credential_attack, availability_attack, тощо
    severity: str       # ескальована severity
    component: str      # ;-separated компоненти
    event_count: int    # загальна кількість подій
    start_ts: str       # ISO-8601 початок атаки
    detect_ts: str      # ISO-8601 момент детекції
    recover_ts: str     # ISO-8601 момент відновлення
    mttd_sec: float     # Mean Time To Detect (секунди)
    mttr_sec: float     # Mean Time To Recover (секунди)
    impact_score: float # 0.0 - 1.0
    description: str    # текстовий опис
    response_action: str # рекомендована дія
```
=======
|---|---|---|---|
| `timestamp` | string | так | ISO-8601 UTC (`...Z`) |
| `source` | string | так | Джерело (host/device/service) |
| `component` | string | так | Логічний компонент (`gateway`, `api`, `auth`, `db`, `network`, `edge`, ...) |
| `event` | string | так | Тип події |
| `key` | string | так | Ключ метрики/повідомлення |
| `value` | string | так | Значення |
| `severity` | string | так | `low`, `medium`, `high`, `critical` |
| `actor` | string | ні | Користувач/актор |
| `ip` | string | ні | IP джерела |
| `unit` | string | ні | Одиниця виміру |
| `tags` | string | ні | Теги (через `;`) |
| `correlation_id` | string | ні | Ідентифікатор зв'язаного ланцюжка |

## Типові події

Найуживаніші події в поточному коді:

- `auth_failure`
- `auth_success`
- `http_request`
- `rate_exceeded`
- `cmd_exec`
- `telemetry_read`
- `service_status`
- `db_error`
- `port_status`
- `raw_log`

Також у live-циклі використовуються state-change події від виконання дій:

- `rate_limit_enabled` / `rate_limit_expired`
- `isolation_enabled` / `isolation_expired`
- `actor_blocked` / `block_expired`
- `backup_created`, `restore_started`, `restore_completed`, `restore_failed`
- `network_degraded`, `network_reset_applied`

## Формати зберігання

| Формат | Файли | Призначення |
|---|---|---|
| CSV | `data/events.csv`, `out/incidents.csv`, `out/results.csv`, `out/state.csv`, `out/actions.csv` | batch і dashboard exports |
| JSONL | `data/live/events.jsonl`, `data/live/normalized.jsonl`, `data/live/actions.jsonl`, `data/live/actions_applied.jsonl` | live-потоки |

## UTC та відображення часу

- У файлових потоках час зберігається у UTC.
- Dashboard може показувати локальний час тільки на рівні UI.

## Де використовується контракт

1. Emulator генерує Event.
2. Normalizer парсить raw рядки в Event.
3. Analyzer читає Event і будує Alert/Incident.
4. Dashboard відображає зведення на базі `out/*.csv`.
>>>>>>> ab3854e (docs(wiki): оновити core-сторінки українською за актуальним кодом)
