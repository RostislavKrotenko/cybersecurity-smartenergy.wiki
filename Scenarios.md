# Сценарії

Emulator генерує п'ять сценаріїв атак/відмов поверх безперервного фонового трафіку. Усі сценарії визначені у `config/scenarios.yaml` та реалізовані як класи у `src/emulator/scenarios/`.

## Фоновий трафік

Фонові генератори працюють протягом усієї симуляції та генерують нормальні операційні події:

| Генератор | Тип події | Джерела | Інтервал |
|-----------|----------|---------|----------|
| Telemetry | `telemetry_read` | meter-17, meter-22, inverter-01..03, collector-01..02 | 5--15 с |
| Access | `http_request` | api-gw-01, ui-web-01 | 2--10 с |
| Auth | `auth_success` | api-gw-01, gateway-01 | 30--120 с |
| System health | `service_status` | db-primary, db-replica, switch-core-01, firewall-01 | 30--60 с |

## Сценарій 1: Brute Force

**Файл:** `src/emulator/scenarios/brute_force.py`
**Тип загрози:** `credential_attack`
**Цілі:** gateway-01, scada-hmi-01 (edge, api)

**Розклад:** починається на 5--10 хвилині симуляції, триває 1--3 хв.

**Генеровані події:**

- Фаза 1: 15--50 подій `auth_failure` з IP 192.168.8.55, 192.168.8.56, 10.99.0.1. Імена: admin, root, operator, test, guest. Severity зростає з medium до high після 10 спроб. Інтервал: 200--1500 мс.
- Фаза 2 (ймовірність 30%): 1 подія `auth_success` з actor=unknown, method=password, severity=critical. Представляє успішний компроміс облікових даних.

**Детекція:** RULE-BF-001 (5+ auth_failure з одного IP за 60 с), RULE-BF-002 (auth_success після серії невдач).

```yaml
brute_force:
  enabled: true
  threat_type: credential_attack
  target_sources: [gateway-01, scada-hmi-01]
  schedule:
    start_offset_sec: [300, 600]
    duration_sec: [60, 180]
  injection:
    - event: auth_failure
      ip_pool: ["192.168.8.55", "192.168.8.56", "10.99.0.1"]
      count: [15, 50]
      severity_progression:
        - { threshold: 0, severity: medium }
        - { threshold: 10, severity: high }
    - event: auth_success
      probability: 0.3
      severity: critical
  correlation_prefix: "COR-BF"
```

## Сценарій 2: DDoS / API Abuse

**Файл:** `src/emulator/scenarios/ddos_abuse.py`
**Тип загрози:** `availability_attack`
**Цілі:** api-gw-01 (api)

**Розклад:** починається на 15--20 хв, триває 2--5 хв.

**Генеровані події:**

- Фаза 1: 100--500 подій `rate_exceeded` з 7 зовнішніх IP. Значення: 800--5000 req/s. Severity зростає з high до critical після 50 подій. Інтервал: 50--500 мс.
- Фаза 2: 1--3 подій `service_status` зі status=degraded або down. Затримка 10--30 с після фази 1.

**Детекція:** RULE-DDOS-001 (10+ rate_exceeded за 30 с), RULE-DDOS-002 (деградація сервісу після флуду).

```yaml
ddos_abuse:
  enabled: true
  threat_type: availability_attack
  target_sources: [api-gw-01]
  schedule:
    start_offset_sec: [900, 1200]
    duration_sec: [120, 300]
  injection:
    - event: rate_exceeded
      ip_pool: ["203.0.113.10", "203.0.113.11", "203.0.113.12", ...]
      count: [100, 500]
      severity_progression:
        - { threshold: 0, severity: high }
        - { threshold: 50, severity: critical }
    - event: service_status
      keys:
        - { key: status, values: [degraded, degraded, down] }
  correlation_prefix: "COR-DDOS"
```

## Сценарій 3: Telemetry Spoofing

**Файл:** `src/emulator/scenarios/telemetry_spoof.py`
**Тип загрози:** `integrity_attack`
**Цілі:** meter-17, inverter-03 (edge, inverter)

**Розклад:** починається на 25--30 хв, триває 1--2 хв.

**Генеровані події:**

- 10--30 подій `telemetry_read` з фізично неможливими значеннями: напруга 500--1200 В (норма 220--240), потужність -800 до -200 кВт, частота 30--45 Гц (норма 49.8--50.2). Severity встановлено на `low` для маскування під легітимну телеметрію. Теги: `telemetry;periodic`.

**Детекція:** RULE-SPOOF-001 (3+ зчитувань за межами за 60 с), RULE-SPOOF-002 (тривалий спуфінг, 5+ аномалій).

```yaml
telemetry_spoofing:
  enabled: true
  threat_type: integrity_attack
  target_sources: [meter-17, inverter-03]
  schedule:
    start_offset_sec: [1500, 1800]
    duration_sec: [60, 120]
  injection:
    - event: telemetry_read
      actor: system
      keys:
        - { key: voltage, range: [500.0, 1200.0], unit: V }
        - { key: power_kw, range: [-800.0, -200.0], unit: kW }
        - { key: frequency_hz, range: [30.0, 45.0], unit: Hz }
      count: [10, 30]
      severity: low
  correlation_prefix: "COR-SPOOF"
```

## Сценарій 4: Unauthorized Command

**Файл:** `src/emulator/scenarios/unauthorized_cmd.py`
**Тип загрози:** `integrity_attack`
**Цілі:** scada-hmi-01 (api)

**Розклад:** починається на 35--40 хв, триває 15--45 с.

**Генеровані події:**

- 2--8 подій `cmd_exec` від акторів з недостатніми правами (readonly, unknown, guest). Команди: breaker_open, breaker_close, set_voltage, emergency_shutdown, firmware_update. Severity: critical. Інтервал: 2--10 с.

**Детекція:** RULE-UCMD-001 (будь-яка cmd_exec від неавторизованого актора), RULE-UCMD-002 (3+ несанкціонованих команд = ймовірна APT).

```yaml
unauthorized_command:
  enabled: true
  threat_type: integrity_attack
  target_sources: [scada-hmi-01]
  schedule:
    start_offset_sec: [2100, 2400]
    duration_sec: [15, 45]
  injection:
    - event: cmd_exec
      actor_pool: [readonly, unknown, guest]
      keys:
        - { key: command, values: [breaker_open, breaker_close, set_voltage, emergency_shutdown, firmware_update] }
      count: [2, 8]
      severity: critical
  correlation_prefix: "COR-UCMD"
```

## Сценарій 5: Outage / DB Corruption

**Файл:** `src/emulator/scenarios/outage.py`
**Тип загрози:** `outage`
**Цілі:** db-primary, api-gw-01, collector-01 (db, api, collector)

**Розклад:** починається на 45--50 хв, триває 2--5 хв.

**Генеровані події:**

- Фаза 1: 3--8 подій `db_error` на db-primary. Типи помилок: integrity_violation, checksum_mismatch, wal_corruption. Severity зростає з high до critical.
- Фаза 2: 3--6 подій `service_status` зі status=degraded/down по db-primary, api-gw-01, collector-01. Затримка 5--15 с після фази 1 (каскадна відмова).
- Фаза 3: 2 подій `service_status` (recovering, healthy) від db-primary. Затримка 30--120 с після фази 2 (відновлення залежить від налаштувань backup у політиці).

**Детекція:** RULE-OUT-001 (service down/degraded), RULE-OUT-002 (2+ db_error за 120 с), RULE-OUT-003 (каскад: DB corruption + service outage).

```yaml
outage_db_corruption:
  enabled: true
  threat_type: outage
  target_sources: [db-primary, api-gw-01, collector-01]
  schedule:
    start_offset_sec: [2700, 3000]
    duration_sec: [120, 300]
  injection:
    - event: db_error
      source: db-primary
      keys:
        - { key: error_type, values: [integrity_violation, checksum_mismatch, wal_corruption] }
      count: [3, 8]
    - event: service_status
      source_pool: [db-primary, api-gw-01, collector-01]
      keys:
        - { key: status, values: [degraded, down] }
    - event: service_status
      source: db-primary
      keys:
        - { key: status, values: [recovering, healthy] }
  correlation_prefix: "COR-OUT"
```

## Додавання нового сценарію

1. Створити новий файл у `src/emulator/scenarios/`, що реалізує базовий інтерфейс з `src/emulator/scenarios/base.py`.
2. Додати конфігурацію сценарію до `config/scenarios.yaml` у секцію `attacks:`.
3. Зареєструвати клас у `src/emulator/engine.py` у словнику `SCENARIO_REGISTRY`.
4. Додати відповідне правило детекції у `config/rules.yaml` та обробник у `src/analyzer/detector.py`.
