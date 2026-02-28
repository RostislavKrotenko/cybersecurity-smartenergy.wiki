# Метрики

Модуль метрик (`src/analyzer/metrics.py`) обчислює агреговані показники кіберстійкості для кожної політики на основі списку інцидентів.

## Формули

### Availability (%)

```
availability_pct = (1 - total_downtime / horizon) * 100
```

- `horizon` -- загальний горизонт аналізу в секундах (визначається з часового діапазону подій або через `--horizon-days`, мінімум 1 година).
- `total_downtime` -- сумарна тривалість інцидентів з severity >= high (зі злиттям інтервалів, що перетинаються).

### Total Downtime (год)

```
total_downtime_hr = total_downtime_sec / 3600
```

Downtime враховує лише інциденти з severity `high` або `critical`. Перетинаючі часові інтервали зливаються, щоб уникнути подвійного рахування.

### Mean Time To Detect (MTTD)

```
mean_mttd_min = avg(mttd_sec для всіх інцидентів) / 60
```

Де для кожного інциденту:

```
mttd_sec = detect_ts - start_ts
```

- `start_ts` -- timestamp першої зловмисної події.
- `detect_ts` -- timestamp, коли було піднято алерт (= start_ts + MTTD).

### Mean Time To Recover (MTTR)

```
mean_mttr_min = avg(mttr_sec для всіх інцидентів) / 60
```

Де для кожного інциденту:

```
mttr_sec = recover_ts - detect_ts
```

- `detect_ts` -- момент детекції.
- `recover_ts` -- момент відновлення (= detect_ts + MTTR).

### Impact Score

```
impact_score = severity_weight * confidence * impact_multiplier
```

Ваги severity:

| Severity | Вага |
|----------|------|
| low | 0.2 |
| medium | 0.4 |
| high | 0.7 |
| critical | 1.0 |

`impact_multiplier` береться з активної політики (div. Policies).

## Визначення downtime

Downtime визначається через інциденти з severity `high` або `critical`:

1. Для кожного такого інциденту будується інтервал `[start_ts, recover_ts]`.
2. Інтервали сортуються за `start_ts`.
3. Інтервали, що перетинаються, зливаються (merge overlapping intervals).
4. Сумарний downtime = сума тривалостей об'єднаних інтервалів.

Це гарантує, що одночасні інциденти на різних компонентах не подвоюють рахунок downtime.

## Як читати results.csv

Файл `out/results.csv` містить один рядок на політику. Колонки:

```
policy,availability_pct,total_downtime_hr,mean_mttd_min,mean_mttr_min,incidents_total,incidents_critical,incidents_high,incidents_medium,incidents_low,by_credential_attack,by_availability_attack,by_integrity_attack,by_outage
```

Приклад:

```csv
policy,availability_pct,total_downtime_hr,mean_mttd_min,mean_mttr_min,incidents_total,incidents_critical,incidents_high,incidents_medium,incidents_low,by_credential_attack,by_availability_attack,by_integrity_attack,by_outage
minimal,96.50,1.2600,3.25,12.50,8,3,2,2,1,2,2,2,2
baseline,98.75,0.4500,1.00,4.20,6,2,2,1,1,1,2,2,1
standard,99.85,0.0540,0.30,1.30,5,1,1,2,1,1,1,2,1
```

Інтерпретація:
- `availability_pct` ближче до 100 = менше downtime.
- `mean_mttd_min` менше = швидша детекція.
- `mean_mttr_min` менше = швидше відновлення.
- `incidents_critical` + `incidents_high` = найбільш впливові інциденти.

## Як читати incidents.csv

Файл `out/incidents.csv` містить усі інциденти по всіх політиках. Колонки:

```
incident_id,policy,threat_type,severity,component,event_count,start_ts,detect_ts,recover_ts,mttd_sec,mttr_sec,impact_score,description,response_action
```

Ключові поля:

| Колонка | Опис |
|---------|------|
| `incident_id` | Унікальний ID, напр. `INC-001`. |
| `policy` | Яка політика була застосована. |
| `threat_type` | Тип загрози (credential_attack, availability_attack, integrity_attack, outage). |
| `severity` | Ескальований severity. |
| `component` | Уражений компонент(и), через крапку з комою. |
| `start_ts` | Початок (перша зловмисна подія). |
| `detect_ts` | Момент детекції. |
| `recover_ts` | Момент відновлення. |
| `mttd_sec` | MTTD у секундах. |
| `mttr_sec` | MTTR у секундах. |
| `impact_score` | 0.0--1.0, обчислений з severity, confidence та policy multiplier. |
| `response_action` | Рекомендована дія. |

## Агрегація по PolicyMetrics

Dataclass `PolicyMetrics` також підраховує:

- `incidents_by_severity` -- dict severity -> кількість.
- `incidents_by_threat` -- dict threat_type -> кількість.

Ці дані використовуються для стовпчикових діаграм у Dashboard та у текстовому звіті.
