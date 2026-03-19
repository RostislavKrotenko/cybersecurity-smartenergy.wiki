# Політики

У проєкті є три політики безпеки, які порівнюються між собою під однаковим потоком подій:

- `minimal`
- `baseline`
- `standard`

## Як політики впливають на результат

Політики не інтегруються напряму з IAM/firewall у цьому прототипі. Замість цього вони змінюють параметри детекції й відновлення через мультиплікатори в `config/policies.yaml`.

Ключові мультиплікатори:

- `mttd_multiplier`
- `mttr_multiplier`
- `threshold_multiplier`
- `window_multiplier`
- `impact_multiplier`
- `prob_multiplier`

Це впливає на:

1. Чутливість правил детекції
2. Час виявлення (MTTD)
3. Час відновлення (MTTR)
4. Підсумкову доступність (Availability)

## Реакції (playbook) у поточному коді

Аналізатор після кореляції інцидентів емітить дії за `threat_type`:

1. `credential_attack`
- `block_actor` (`auth`)

2. `availability_attack`
- `enable_rate_limit` (`gateway`)
- `isolate_component` (`api`) для `critical`

3. `integrity_attack`
- `isolate_component` (`collector`)

4. `outage`
- `backup_db` (`db`)
- `restore_db` (`db`)

5. `network_failure`
- `degrade_network` (`network`)

## Захист від шторму дій

У watch-пайплайні працюють два запобіжники:

1. Cooldown для дублюючих actions (щоб не заспамити виконавці)
2. Restore lock: новий `restore_db` не емітиться, доки попередній `restore_db` unresolved

Це критично для стабільного live-контруру DB/Network.

## Примітка щодо production

Логіка рішень уже є. Для повноцінного продакшн-впровадження потрібні реальні адаптери/екзек’ютори (SOAR, IAM, firewall, network controller).
