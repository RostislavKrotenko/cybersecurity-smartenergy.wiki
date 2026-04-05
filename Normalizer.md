# Нормалізатор

Нормалізатор конвертує сирі логи в уніфікований Event Contract. У поточному основному Docker-профілі `live` він не є обов'язковим, але лишається корисним для експериментальних сценаріїв і валідації парсерів.

## Роль у системі

1. Читає `logs/live/*.log`.
2. Вибирає профіль парсингу по `file_pattern`.
3. Парсить рядки в Event.
4. Пише у `data/live/normalized.jsonl` (follow mode).

## Профілі мапінгу

Задаються у `config/mapping.yaml`:

- `api`
- `auth`
- `edge`
- `system`

Профіль `system` критичний для DB/Network сигналів (`service_status`, `db_error`, `port_status`).

## Follow mode

У `--follow` режимі нормалізатор:

1. трекає офсети файлів;
2. дочитує нові рядки;
3. апендить нормалізовані події;
4. працює циклічно з poll interval.

## Запуск

Приклад ручного запуску (поза стандартним Docker-профілем `live`):

```bash
python -m src.normalizer \
  --inputs "logs/live/*.log" \
  --mapping config/mapping.yaml \
  --out data/live/normalized.jsonl \
  --follow \
  --poll-interval-ms 500
```

## Типові проблеми

1. Немає інцидентів `outage`/`network_failure` у live_normalized.
Причина: потрібні події не потрапили в `normalized.jsonl`.

2. Багато `raw_log` замість конкретних `event`.
Причина: занадто загальні або невлучні regex/event_rules.

3. "Залипання" після ротації/перезапису файлів.
Потрібно перевіряти логіку offset і умови `current_size <= prev_offset`.

## Перевірка якості нормалізації

```bash
jq -r '.event' data/live/normalized.jsonl | sort | uniq -c | sort -nr | head
jq -r 'select(.component=="network" or .component=="db") | .event + "|" + (.value|tostring)' data/live/normalized.jsonl | tail -n 50
```
