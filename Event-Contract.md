# Event Contract

Усі модулі SmartEnergy обмінюються даними через єдину нормалізовану схему подій, визначену у `src/contracts/event.py`.

## Поля події

| Поле | Тип | Обов'язкове | Опис |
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
