# Контракт подій

Усі модулі обмінюються подіями через єдиний нормалізований контракт (`Event`).

## Поля події

| Поле | Тип | Обов'язкове | Опис |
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
| CSV | `data/events.csv`, `out/incidents.csv`, `out/results.csv`, `out/state.csv`, `out/actions.csv` | batch-артефакти та джерело для API/Frontend |
| JSONL | `data/live/events.jsonl`, `data/live/normalized.jsonl`, `data/live/actions.jsonl`, `data/live/actions_applied.jsonl` | live-потоки |

## UTC та відображення часу

- У файлових потоках час зберігається у UTC.
- Frontend може показувати локальний час тільки на рівні UI.

## Де використовується контракт

1. Емулятор генерує `Event`.
2. Нормалізатор парсить raw-рядки в `Event`.
3. Аналізатор читає `Event` і будує `Alert`/`Incident`.
4. API віддає дані, а Frontend відображає зведення на базі `out/*.csv`.
