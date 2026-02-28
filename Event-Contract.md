# Event Contract

Event Contract -- це єдине джерело істини для обміну даними між усіма модулями (Emulator, Normalizer, Analyzer, Dashboard). Визначений у `src/contracts/event.py`.

## Формат CSV

Заголовок та порядок колонок фіксовані:

```
timestamp,source,component,event,actor,ip,key,value,unit,severity,tags,correlation_id
```

### Опис колонок

| # | Колонка | Обов'язкова | Тип | Опис |
|---|---------|-------------|-----|------|
| 1 | `timestamp` | так | string | ISO-8601 UTC, напр. `2026-02-26T10:00:00Z` |
| 2 | `source` | так | string | Ідентифікатор пристрою або сервісу, напр. `gateway-01`, `api-gw-01` |
| 3 | `component` | так | string | Функціональна категорія (див. значення нижче) |
| 4 | `event` | так | string | Тип події (див. значення нижче) |
| 5 | `actor` | ні | string | Користувач або процес, що ініціював подію |
| 6 | `ip` | ні | string | IP-адреса джерела |
| 7 | `key` | так | string | Назва метрики або параметра, напр. `voltage`, `username`, `status` |
| 8 | `value` | так | string | Значення (завжди серіалізується як рядок) |
| 9 | `unit` | ні | string | Одиниця виміру, напр. `V`, `kW`, `req/s` |
| 10 | `severity` | так | string | `low`, `medium`, `high` або `critical` |
| 11 | `tags` | ні | string | Теги через крапку з комою, напр. `telemetry;periodic` |
| 12 | `correlation_id` | ні | string | Групує пов'язані події, напр. `COR-BF-001` |

### Значення component

Визначені у `src/contracts/enums.py`:

`edge`, `api`, `db`, `ui`, `collector`, `inverter`, `network`

### Типи подій

`telemetry_read`, `auth_failure`, `auth_success`, `http_request`, `rate_exceeded`, `cmd_exec`, `service_status`, `db_error`, `port_status`, `power_output`, `raw_log`

### Значення severity

`low`, `medium`, `high`, `critical`

## Формат JSONL

Кожен рядок -- самодостатній JSON-об'єкт з тими ж 12 полями:

```json
{"timestamp":"2026-02-26T10:00:00Z","source":"meter-17","component":"edge","event":"telemetry_read","actor":"system","ip":"10.0.1.17","key":"voltage","value":"230.1","unit":"V","severity":"low","tags":"telemetry;periodic","correlation_id":""}
```

## Приклади подій

```json
{"timestamp":"2026-02-26T10:00:15Z","source":"gateway-01","component":"edge","event":"auth_failure","actor":"unknown","ip":"192.168.8.55","key":"username","value":"admin","unit":"","severity":"medium","tags":"auth;failure","correlation_id":"COR-BF-001"}
{"timestamp":"2026-02-26T10:00:30Z","source":"api-gw-01","component":"api","event":"rate_exceeded","actor":"unknown","ip":"203.0.113.10","key":"requests_per_sec","value":"1850","unit":"req/s","severity":"high","tags":"network;flood","correlation_id":"COR-DDOS-001"}
{"timestamp":"2026-02-26T10:00:45Z","source":"meter-17","component":"edge","event":"telemetry_read","actor":"system","ip":"10.0.1.17","key":"voltage","value":"998.3","unit":"V","severity":"low","tags":"telemetry;periodic","correlation_id":"COR-SPOOF-001"}
{"timestamp":"2026-02-26T10:01:00Z","source":"scada-hmi-01","component":"api","event":"cmd_exec","actor":"readonly","ip":"10.0.5.88","key":"command","value":"breaker_open","unit":"","severity":"critical","tags":"command;unauthorized","correlation_id":"COR-UCMD-001"}
{"timestamp":"2026-02-26T10:01:20Z","source":"db-primary","component":"db","event":"db_error","actor":"system","ip":"10.0.3.1","key":"error_type","value":"integrity_violation","unit":"","severity":"critical","tags":"system;db;corruption","correlation_id":"COR-OUT-001"}
```

## Правила валідації

Обов'язкові поля (не можуть бути порожніми): `timestamp`, `source`, `component`, `event`, `key`, `value`, `severity`.

Опціональні поля (можуть бути порожнім рядком): `actor`, `ip`, `unit`, `tags`, `correlation_id`.

Значення `severity` має бути одним з: `low`, `medium`, `high`, `critical`.

Значення `component` має бути одним з: `edge`, `api`, `db`, `ui`, `collector`, `inverter`, `network` (або `unknown` для нерозпарсених записів normalizer).

## Timestamp та часові зони

Усі timestamps у **UTC** та використовують формат ISO-8601 з суфіксом `Z`: `YYYY-MM-DDTHH:MM:SSZ`.

Emulator завжди генерує UTC timestamps. Normalizer конвертує локальні timestamps джерела в UTC через прапорець `--timezone` (за замовчуванням: `UTC`). Syslog-формат timestamps, що не містить року, використовує поле `year_default` з профілю маппінгу (за замовчуванням: 2026).

## API серіалізації

Dataclass `Event` надає:

- `Event.csv_header()` -- повертає рядок CSV-заголовку.
- `event.to_csv_row()` -- повертає один рядок CSV (без кінцевого переносу).
- `event.to_json()` -- повертає компактний JSON-рядок.
