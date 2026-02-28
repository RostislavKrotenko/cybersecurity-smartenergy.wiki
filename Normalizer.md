# Normalizer

Normalizer конвертує гетерогенні сирі лог-файли у уніфікований формат Event Contract CSV. Це опціональний модуль -- Emulator вже генерує події у правильному форматі, тому Normalizer потрібен лише при обробці реальних або сторонніх лог-файлів.

## Призначення

- Парсити сирі рядки логів з різних джерел (API gateway, syslog/auth, edge/IoT-пристрої) у канонічні об'єкти `Event`.
- Витягувати поля (timestamp, source, severity, event type, component, IP, actor, key-value пари).
- Дедуплікувати майже ідентичні події у конфігурованому часовому вікні.
- Відправляти нерозпарсені рядки у карантин для подальшого аналізу.

## Підтримувані формати логів

Три профілі постачаються у `config/mapping.yaml`:

| Профіль | Патерн файлу | Формат логу | Приклад |
|---------|-------------|-------------|---------|
| `api` | імена файлів з `api` | `YYYY-MM-DD HH:MM:SS LEVEL host message` | `2026-09-10 12:31:02 INFO api-gw-01 GET /api/v1/telemetry 200` |
| `auth` | імена файлів з `auth` | Syslog: `Mon DD HH:MM:SS host prog[pid]: message` | `Sep 10 12:31:02 gateway-01 sshd[4821]: Failed password ...` |
| `edge` | імена файлів з `edge` | ISO-T: `YYYY-MM-DDTHH:MM:SSZ host LEVEL key=val ...` | `2026-09-10T12:31:02Z meter-17 TELEMETRY voltage=231.4V` |

Вибір профілю автоматичний на основі збігу імені вхідного файлу з `file_pattern` (regex, case-insensitive).

## Структура mapping.yaml

```yaml
defaults:
  source: "unknown"
  component: "unknown"
  event: "raw_log"
  severity: "low"
  actor: ""
  ip: ""
  key: "message"
  value: ""
  unit: ""
  tags: ""
  correlation_id: ""

normalizer:
  dedup:
    enabled: true
    window_sec: 2

profiles:
  api:
    file_pattern: "api"
    line_regex: '^(?P<ts>...)\s+(?P<level>\w+)\s+(?P<host>\S+)\s+(?P<msg>.+)$'
    timestamp_format: iso_space       # "YYYY-MM-DD HH:MM:SS"
    source_field: host
    level_field: level
    message_field: msg

    severity_map:
      info: low
      warn: medium
      error: high
      critical: critical

    ip_regex: '(?:from |src[= ]|client[= ])(\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3})'
    actor_regex: 'user[= ](\S+)'

    event_rules:
      - pattern: '(?:GET|POST|PUT|DELETE)\s+/'
        event: http_request
        tags: "api,http"
      - pattern: '(?i)rate.?limit|throttl'
        event: rate_exceeded
        tags: "api,flood"
      - pattern: '.*'
        event: raw_log
        tags: "api"

    component_rules:
      - pattern: 'api|hmi'
        component: api
      - pattern: 'gateway|gw|meter'
        component: edge
```

### Пояснення ключових полів

| Поле | Опис |
|------|------|
| `file_pattern` | Regex, що зіставляється з іменем вхідного файлу для вибору цього профілю. |
| `line_regex` | Regex з іменованими групами для парсингу кожного рядка. |
| `timestamp_format` | Один з `iso_space`, `iso_t`, `syslog`. Визначає формат strptime. |
| `year_default` | (лише syslog) Рік, що додається до timestamp, оскільки syslog його не містить. |
| `source_field` | Іменована група, що маппиться на `Event.source`. |
| `level_field` | Іменована група для severity через `severity_map`. Встановити `null`, якщо формат логу не має рівня. |
| `message_field` | Іменована група, що містить тіло повідомлення. |
| `severity_map` | Маппить рядки рівнів на значення severity enum. |
| `severity_from_message` | Альтернатива: визначає severity з підрядків повідомлення (коли `level_field` = null). |
| `event_rules` | Впорядкований список `{pattern, event, tags}`. Перший збіг виграє. |
| `component_rules` | Впорядкований список `{pattern, component}`. Перший збіг виграє. |
| `ip_regex` | Regex з group(1) для витягування IP-адреси з повідомлення. |
| `actor_regex` | Regex з group(1) для витягування actor/username з повідомлення. |
| `kv_regex` | Regex з 2 групами (key, value), що застосовується findall для витягування key-value пар. |

## Карантин

Рядки, що не збіглися з `line_regex` жодного профілю, записуються у карантинний CSV-файл (за замовчуванням: `out/quarantine.csv`). Кожен запис карантину містить оригінальний рядок, ім'я файлу-джерела та причину відмови. Це дозволяє переглядати та покращувати профілі парсингу.

## Дедуплікація

Коли `normalizer.dedup.enabled` встановлено у `true`, події з ідентичними кортежами `(source, event, key, value)`, чиї timestamps відрізняються не більше ніж на `window_sec` секунд, згортаються в одну. Це відбувається після парсингу, але перед записом вихідного файлу.

## Запуск Normalizer

```bash
# Локально
python -m src.normalizer \
  --inputs "logs/*.log" \
  --mapping config/mapping.yaml \
  --out data/events.csv \
  --quarantine out/quarantine.csv \
  --timezone UTC

# Docker
docker compose run --rm normalizer
```

## Вихідні файли

| Файл | Опис |
|------|------|
| `data/events.csv` | Нормалізовані події у форматі Event Contract CSV. |
| `out/quarantine.csv` | Рядки, що не вдалося розпарсити. |
| `out/normalize_stats.json` | Статистика: загальна кількість рядків, кількість розпарсених, кількість у карантині, розбивка по source. |

## Додавання нового профілю

1. Відкрити `config/mapping.yaml`.
2. Додати новий ключ під `profiles:` (напр. `firewall`).
3. Визначити `file_pattern`, `line_regex` з іменованими групами, `timestamp_format`, маппінги полів та правила витягування.
4. Покласти зразки лог-файлів у `logs/` з іменами, що збігаються з `file_pattern`.
5. Запустити normalizer і перевірити `out/quarantine.csv` на наявність нерозпарсених рядків.
