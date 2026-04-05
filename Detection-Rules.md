# Правила детекції

Правила задаються у `config/rules.yaml` і виконуються в `src/analyzer/detector.py`.

## Основні `threat_type`

- `credential_attack`
- `availability_attack`
- `integrity_attack`
- `outage`
- `network_failure`

## Базові логіки

1. Brute-force (`auth_failure`) -> `credential_attack`
2. Flood/rate exceed (`rate_exceeded`) -> `availability_attack`
3. Telemetry/cmd anomalies -> `integrity_attack`
4. Service degradation/down (`service_status`) + DB errors -> `outage`
5. Network degraded/port failures (`service_status`, `port_status`) -> `network_failure`

## Параметри правила

Типові параметри у YAML:

- `id`, `name`, `enabled`
- `threat_type`
- `match` (event/key/value)
- `group_by`
- `window_sec`
- `threshold`
- `severity`
- `confidence`
- `response_hint`
- `sub_rules` (ескалації)

## Вплив політик

`policy_engine` масштабує правила через мультиплікатори:

- `threshold_multiplier`
- `window_multiplier`

Тобто ефективні пороги/вікна залежать від `minimal|baseline|standard`.

## Вихід детектора

На спрацювання генерується `Alert`, далі `Correlator` об'єднує алерти в `Incident`.

## Практична примітка

Якщо ви використовуєте normalizer-режим, важливо, щоб потрібні типи подій реально потрапляли в `normalized.jsonl` (зокрема `service_status`, `db_error`, `port_status`), інакше частина правил не спрацьовуватиме.
