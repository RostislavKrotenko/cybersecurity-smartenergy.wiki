# Сценарії

Emulator працює у high-rate режимі з фоновим шумом і періодичними attack-burst.

## Основні сценарії атак

1. `brute_force`
- Події `auth_failure`.
- Мета: згенерувати `credential_attack`.

2. `ddos_abuse`
- Події `rate_exceeded` + `service_status`.
- Мета: `availability_attack`.

3. `telemetry_spoofing`
- Аномальні `telemetry_read`.
- Мета: `integrity_attack`.

4. `unauthorized_command`
- Події `cmd_exec` від неавторизованих actor.
- Мета: `integrity_attack`.

5. `outage_db_corruption`
- `db_error` + `service_status` (db).
- Мета: `outage`.

6. `network_failure`
- `service_status` (degraded/down/packet_loss) + `port_status`.
- Мета: `network_failure` і частково `outage`.

## Фоновий трафік

Генеруються "здорові" події:

- `telemetry_read`
- `http_request`
- `auth_success`
- `service_status=healthy`

## High-rate параметри (типово)

- `live_interval_ms`: 250
- `attack_every_sec`: 10
- `background_events_per_tick`: 20

## Closed-loop ефект

Emulator також застосовує частину actions до world state:

- `enable_rate_limit`
- `isolate_component`
- `block_actor`
- `degrade_network` / `reset_network`
- `backup_db` / `restore_db`

Це дозволяє моделювати зворотній вплив дій на подальший потік подій.

## Швидка перевірка сценаріїв

```bash
cut -d, -f3 out/incidents.csv | sort | uniq -c
jq -r '.action' data/live/actions.jsonl | sort | uniq -c
```

Очікувано у live мають з'являтися як мінімум:

- `credential_attack`
- `availability_attack`
- `integrity_attack`
- `outage`
- `network_failure`
