# Правила детекції

Правила детекції визначені у `config/rules.yaml` та виконуються модулем `src/analyzer/detector.py`. Кожне правило сканує потік подій та генерує Alert при виконанні умов. Правила оцінюються незалежно одне від одного.

## Параметри правила

Кожне правило має такі поля:

| Поле | Опис |
|------|------|
| `id` | Унікальний ідентифікатор, напр. `RULE-BF-001`. |
| `name` | Людиночитабельна назва. |
| `threat_type` | Один з: `credential_attack`, `availability_attack`, `integrity_attack`, `outage`. |
| `enabled` | Boolean. Вимкнені правила пропускаються. |
| `match.event` | Тип події для матчингу (напр. `auth_failure`). |
| `match.group_by` | Поля для групування подій (напр. `[ip, source]`). |
| `window_sec` | Часове вікно в секундах для агрегації подій. |
| `threshold` | Мінімальна кількість подій у вікні для спрацьовування. |
| `severity` | Severity алерту при спрацьовуванні. |
| `confidence` | Базовий рівень впевненості (0.0--1.0). |
| `response_hint` | Рекомендована дія у відповідь. |
| `sub_rules` | Правила ескалації, що спрацьовують при виконанні попередніх умов. |

Мультиплікатори політик коригують `window_sec` та `threshold` під час виконання:

```
effective_window    = window_sec * policy.window_multiplier
effective_threshold = max(1, round(threshold * policy.threshold_multiplier))
```

## Перелік правил

### RULE-BF-001: Brute-Force Authentication

| Параметр | Значення |
|----------|----------|
| Подія | `auth_failure` |
| Групування | `ip`, `source` |
| Вікно | 60 с |
| Поріг | 5 |
| Severity | high |
| Confidence | 0.85 |
| Відповідь | `block_ip` |

Спрацьовує, коли 5 або більше подій `auth_failure` з одного IP до одного target відбуваються протягом 60 секунд.

**Підправило RULE-BF-002** (critical, confidence 0.95): спрацьовує, коли `auth_success` відбувається протягом 300 с після RULE-BF-001 для того ж IP. Вказує на успішний компроміс. Відповідь: `block_ip_and_revoke_session`.

### RULE-DDOS-001: DDoS / API Rate Flood

| Параметр | Значення |
|----------|----------|
| Подія | `rate_exceeded` |
| Групування | `source` |
| Вікно | 30 с |
| Поріг | 10 |
| Severity | critical |
| Confidence | 0.90 |
| Відповідь | `rate_limit_ip_range` |

Спрацьовує, коли 10 або більше подій `rate_exceeded` спрямовані на один сервіс протягом 30 секунд.

**Підправило RULE-DDOS-002** (critical, confidence 0.98): спрацьовує, коли `service_status` зі значенням `degraded` або `down` з'являється протягом 120 с після RULE-DDOS-001 для того ж source. Підтверджений DDoS зі впливом на сервіс. Відповідь: `activate_ddos_mitigation`.

### RULE-SPOOF-001: Telemetry Value Anomaly

| Параметр | Значення |
|----------|----------|
| Подія | `telemetry_read` |
| Групування | `source`, `key` |
| Вікно | 60 с |
| Поріг | 3 |
| Severity | medium |
| Confidence | 0.75 |
| Відповідь | `flag_for_review` |

Спрацьовує на значеннях телеметрії, що виходять за межі, або при різких стрибках (delta). Статичні межі:

| Ключ | Мін | Макс | Одиниця |
|------|-----|------|---------|
| voltage | 180.0 | 280.0 | V |
| power_kw | -10.0 | 100.0 | kW |
| frequency_hz | 47.0 | 53.0 | Hz |
| temperature_c | -20.0 | 120.0 | C |

Пороги delta (стрибок від попереднього зчитування):

| Ключ | Макс. delta |
|------|-------------|
| voltage | 50.0 V |
| power_kw | 30.0 kW |
| frequency_hz | 1.0 Hz |
| temperature_c | 15.0 C |

**Підправило RULE-SPOOF-002** (high, confidence 0.90): спрацьовує, коли кількість аномалій досягає 5 або більше протягом 120 с. Підтверджений тривалий спуфінг. Відповідь: `isolate_device`.

### RULE-UCMD-001: Unauthorized Command Execution

| Параметр | Значення |
|----------|----------|
| Подія | `cmd_exec` |
| Групування | `source`, `ip` |
| Вікно | 120 с |
| Поріг | 1 |
| Severity | critical |
| Confidence | 0.95 |
| Відповідь | `block_actor_and_alert` |

Спрацьовує на будь-якій `cmd_exec`, де актор не входить до списку дозволених (`operator`, `admin`). Навіть одна несанкціонована команда генерує алерт.

Критичні команди з підвищеним пріоритетом: `breaker_open`, `breaker_close`, `emergency_shutdown`, `firmware_update`, `set_voltage`.

**Підправило RULE-UCMD-002** (critical, confidence 0.99): 3 або більше несанкціонованих команд протягом 300 с. Ймовірна APT-активність. Відповідь: `isolate_network_segment`.

### RULE-OUT-001: Service Outage Detection

| Параметр | Значення |
|----------|----------|
| Подія | `service_status` |
| Матч | key=status, values=[degraded, down] |
| Групування | `source` |
| Вікно | 60 с |
| Поріг | 1 |
| Severity | high (переваг. до critical для value=down) |
| Confidence | 0.90 |
| Відповідь | `notify_oncall` |

### RULE-OUT-002: Database Corruption Detection

| Параметр | Значення |
|----------|----------|
| Подія | `db_error` |
| Матч | key=error_type, values=[integrity_violation, checksum_mismatch, wal_corruption] |
| Групування | `source` |
| Вікно | 120 с |
| Поріг | 2 |
| Severity | critical |
| Confidence | 0.92 |
| Відповідь | `initiate_backup_rollback` |

**Підправило RULE-OUT-003** (critical, confidence 0.98): спрацьовує, коли RULE-OUT-002 та RULE-OUT-001 тригеряться протягом 120 с. Каскадна відмова. Відповідь: `initiate_rollback_and_failover`.

## Глобальні параметри детектора

```yaml
detector_defaults:
  max_alerts_per_minute: 100
  dedup_window_sec: 10
  min_confidence: 0.5
```

## Додавання нового правила

1. Додати визначення правила до `config/rules.yaml` за зразком існуючих. Призначити унікальний `id` з розпізнаваним префіксом (напр. `RULE-XYZ-001`).
2. У `src/analyzer/detector.py` додати функцію детекції `_detect_xyz(...)`, що реалізує логіку матчингу.
3. У функції `detect()` додати гілку `elif rule_id.startswith("RULE-XYZ"):`, що викликає вашу функцію.
4. Додати відповідний сценарій атаки у `config/scenarios.yaml` та `src/emulator/scenarios/` для генерації матчингових подій для тестування.
5. Запустити тести: `python -m pytest tests/test_detector.py -v`.
