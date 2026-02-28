# Політики

Система постачається з трьома рівнями безпекових політик, визначених у `config/policies.yaml`. Кожна політика описує, які засоби захисту увімкнені, та надає мультиплікатори по threat_type, які Analyzer використовує для коригування порогів детекції, вікон, MTTD, MTTR та impact scoring.

## Порівняння політик

| Аспект | minimal | baseline | standard |
|--------|---------|----------|----------|
| MFA | вимкнено | увімкнено (макс. 5 спроб, lockout 120 с) | увімкнено (макс. 3 спроби, lockout 600 с) |
| RBAC | вимкнено | увімкнено (м'який режим) | увімкнено (строгий режим, блокування при порушенні) |
| Rate limiting | вимкнено | увімкнено (500 req/s, лише логування) | увімкнено (100 req/s, автоблокування IP) |
| Затримка моніторингу | 30 с | 10 с | 2 с (near-realtime) |
| Audit trail | ні | так (30 днів) | так (90 днів, tamper-proof) |
| Backup | вимкнено | кожні 2 год, rollback за 180 с | кожні 15 хв, rollback за 30 с |
| Сегментація мережі | вимкнено (flat) | 2 зони (scada, corporate) | 3 зони + мікросегментація |

## Як працюють мультиплікатори

PolicyEngine застосовує шість мультиплікаторів по кожному threat type:

| Мультиплікатор | Ефект |
|----------------|-------|
| `threshold_multiplier` | Масштабує поріг правила детекції. Вище значення = менш чутливе правило. |
| `window_multiplier` | Масштабує вікно детекції. Менше значення = вужче вікно агрегації. |
| `mttd_multiplier` | Масштабує Mean-Time-To-Detect. Вище = повільніша детекція. |
| `mttr_multiplier` | Масштабує Mean-Time-To-Recover. Вище = повільніше відновлення. |
| `prob_multiplier` | Масштабує ймовірність успіху атаки. |
| `impact_multiplier` | Масштабує impact score інцидентів. |

Псевдокод:

```
effective_threshold = rule.threshold * mod.threshold_multiplier
effective_window    = rule.window_sec * mod.window_multiplier
effective_mttd      = base_mttd * mod.mttd_multiplier
effective_mttr      = base_mttr * mod.mttr_multiplier
impact_score        = severity_weight * confidence * mod.impact_multiplier
```

## Значення мультиплікаторів по threat type

### minimal

```yaml
credential_attack:
  prob_multiplier: 1.5
  impact_multiplier: 1.3
  mttd_multiplier: 2.5
  mttr_multiplier: 3.0
  threshold_multiplier: 2.0
  window_multiplier: 0.5

availability_attack:
  prob_multiplier: 1.8
  impact_multiplier: 1.5
  mttd_multiplier: 2.0
  mttr_multiplier: 2.5
  threshold_multiplier: 2.0
  window_multiplier: 0.5

integrity_attack:
  prob_multiplier: 1.4
  impact_multiplier: 1.6
  mttd_multiplier: 3.0
  mttr_multiplier: 2.0
  threshold_multiplier: 1.5
  window_multiplier: 0.8

outage:
  prob_multiplier: 1.2
  impact_multiplier: 2.0
  mttd_multiplier: 1.5
  mttr_multiplier: 5.0
  threshold_multiplier: 1.0
  window_multiplier: 1.0
```

### baseline

Усі мультиплікатори дорівнюють `1.0` (референсна точка).

### standard

```yaml
credential_attack:
  prob_multiplier: 0.3
  impact_multiplier: 0.5
  mttd_multiplier: 0.3
  mttr_multiplier: 0.4
  threshold_multiplier: 0.6
  window_multiplier: 1.5

availability_attack:
  prob_multiplier: 0.2
  impact_multiplier: 0.3
  mttd_multiplier: 0.4
  mttr_multiplier: 0.3
  threshold_multiplier: 0.5
  window_multiplier: 2.0

integrity_attack:
  prob_multiplier: 0.4
  impact_multiplier: 0.4
  mttd_multiplier: 0.5
  mttr_multiplier: 0.5
  threshold_multiplier: 0.7
  window_multiplier: 1.5

outage:
  prob_multiplier: 0.5
  impact_multiplier: 0.3
  mttd_multiplier: 0.4
  mttr_multiplier: 0.2
  threshold_multiplier: 0.8
  window_multiplier: 1.2
```

## Вплив на метрики

- **minimal**: пороги подвоєні (менш чутливі правила), вікна вдвічі менші (менше контексту для агрегації), MTTD та MTTR помножені на 1.5--5.0x. Результат: нижча availability, довший downtime, більш значущі інциденти.
- **baseline**: усі мультиплікатори 1.0. Правила спрацьовують на своїх стандартних порогах та вікнах.
- **standard**: пороги зменшені (0.5--0.8x, чутливіші), вікна ширші (1.2--2.0x, більше контексту), MTTD та MTTR зменшені (0.2--0.5x). Результат: вища availability, коротший downtime, нижчі impact scores.

## Додавання нової політики

1. Відкрити `config/policies.yaml`.
2. Додати новий ключ під `policies:` (напр. `hardened`).
3. Визначити секції `name`, `description`, `controls` та `modifiers` за зразком існуючих.
4. Запустити аналізатор з `--policies hardened` або `--policies all`.
