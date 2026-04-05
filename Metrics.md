# Метрики

Метрики кіберстійкості обчислюються для кожної політики окремо на базі списку інцидентів.

## Основні метрики

1. `availability_pct`
2. `total_downtime_hr`
3. `mean_mttd_min`
4. `mean_mttr_min`
5. `incidents_total`

## Формули

| Метрика | Формула |
|---|---|
| Availability | `(1 - total_downtime / horizon) * 100` |
| Total Downtime | сума тривалостей downtime-інтервалів після merge перекриттів |
| Mean MTTD | `avg(mttd_sec) / 60` |
| Mean MTTR | `avg(mttr_sec) / 60` |
| Incidents total | кількість інцидентів |

## Як рахується downtime

У поточному коді downtime формується з інцидентних часових інтервалів і не рахується "вручну" з UI-станів.

Ключові принципи:

1. Для severity >= high downtime-інтервал береться як `detect_ts -> recover_ts` (MTTD не входить у downtime)
2. Перекриття інтервалів зливаються (щоб не було подвійного обліку)
3. Результат нормується на горизонт `horizon_sec`

## Часові мітки інциденту

Для кожного інциденту використовуються:

- `start_ts`
- `detect_ts`
- `recover_ts`
- `mttd_sec`
- `mttr_sec`

Політика впливає на MTTD/MTTR через мультиплікатори.

## Horizon

`horizon_sec`:

1. або задається явно (`--horizon-days`)
2. або обчислюється з вікна подій у watch/batch

Від горизонту напряму залежить Availability.

## Про timezone

- Усі дані зберігаються в UTC.
- Конвертація timezone у Frontend потрібна лише для відображення графіків/таблиць.
- На обчислення метрик timezone не впливає.
