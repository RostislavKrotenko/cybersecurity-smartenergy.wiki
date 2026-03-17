# Політики безпеки

Політики безпеки визначені у `config/policies.yaml`. Кожна політика представляє різний рівень захисту і оцінюється незалежно аналізатором для порівняння результатів стійкості.

## Доступні політики

| Політика | Опис |
|----------|------|
| `minimal` | Лише логування та базовий моніторинг. Без MFA, rate limiting, сегментації чи backup. Найгірший сценарій. |
| `baseline` | Помірний захист: MFA увімкнено (м'які пороги), частковий rate limiting, базовий RBAC, нечасті backup, двозонна сегментація. |
| `standard` | Повний захист: строгий MFA, строгий RBAC, автоматичний rate limiting з блокуванням IP, моніторинг в реальному часі, часті backup зі швидким rollback, тризонна сегментація з мікросегментацією. |

## Примітка щодо моделювання

Усі безпекові контролі, перелічені у політиках — включаючи MFA, RBAC, rate limiting, network segmentation та backup — **моделюються через числові параметри** (мультиплікатори та коефіцієнти). Прототип не інтегрується з реальним IAM-провайдером, MFA-сервісом чи файрволом. Натомість присутність або відсутність кожного контролю коригує наступні мультиплікатори по типу загрози:

| Мультиплікатор | Ефект |
|----------------|-------|
| `mttd_multiplier` | Масштабує базовий Mean-Time-To-Detect. Менше значення = швидша детекція. |
| `mttr_multiplier` | Масштабує базовий Mean-Time-To-Recover. Менше значення = швидше відновлення. |
| `prob_multiplier` | Масштабує ймовірність успішної атаки. Менше значення = складніше експлуатувати. |
| `impact_multiplier` | Масштабує blast radius / оцінку шкоди. Менше значення = менше шкоди при успіху. |
| `threshold_multiplier` | Масштабує пороги правил детекції. Менше значення = чутливіші правила. |
| `window_multiplier` | Масштабує часові вікна правил детекції. Більше значення = ширша агрегація подій. |

Наприклад, у політиці `minimal` `credential_attack.mttd_multiplier` дорівнює `2.5`, тобто детекція brute-force займає у 2.5 рази більше часу ніж baseline. У політиці `standard` той самий мультиплікатор дорівнює `0.3`, що відображає детекцію в реальному часі завдяки строгому MFA та алертингу.

## Структура політики

Кожен запис політики у `policies.yaml` містить три секції:

### controls

Словник іменованих контролів з прапорцем `enabled` та опціональними параметрами. Вони описують **що** активно у політиці. Аналізатор не застосовує контролі безпосередньо; вони слугують документацією та вхідними даними для значень мультиплікаторів.

Приклад (standard):

```yaml
mfa:
  enabled: true
  max_attempts: 3
  lockout_sec: 600
rbac:
  enabled: true
  roles: [operator, admin, readonly]
rate_limiting:
  enabled: true
  requests_per_sec: 100
  auto_block: true
monitoring:
  enabled: true
  alert_latency_sec: 2
backup:
  enabled: true
  interval_sec: 300
  auto_rollback: true
segmentation:
  enabled: true
  zones: [scada, corporate, dmz]
  micro_segmentation: true
```

### modifiers

Словник з ключами по `threat_type` (`credential_attack`, `availability_attack`, `integrity_attack`, `outage`). Кожен запис містить шість мультиплікаторів, перелічених вище.

Приклад (standard для credential_attack):

```yaml
credential_attack:
  prob_multiplier: 0.3
  impact_multiplier: 0.5
  mttd_multiplier: 0.3
  mttr_multiplier: 0.4
  threshold_multiplier: 0.6
  window_multiplier: 1.5
```

### Як аналізатор використовує modifiers

`PolicyEngine` (`src/analyzer/policy_engine.py`) завантажує активну політику та передає її мультиплікатори корелятору та детектору:

1. Правила детекції мають свої `threshold` та `window`, масштабовані мультиплікаторами політики.
2. Корелятор обчислює тайминг інциденту: `MTTD = base_mttd * mttd_multiplier` та `MTTR = base_mttr * mttr_multiplier`.
3. Оцінка впливу масштабується: `impact = base_impact * avg_confidence * impact_multiplier`.

Дивись [[Metrics]] для того, як ці значення впливають на розрахунки availability та downtime.

## Порівняння політик

| Політика | MTTD mult | MTTR mult | Опис |
|----------|-----------|-----------|------|
| `minimal` | 1.5-3.0x | 2.0-5.0x | Повільна детекція, довге відновлення |
| `baseline` | 1.0x | 1.0x | Базовий рівень (референс) |
| `standard` | 0.3-0.5x | 0.2-0.5x | Швидка детекція, автоматичне відновлення |

## Ранжування

`policy_engine.rank_controls()` ранжує політики за показником ефективності:

```
effectiveness = 1 - (avg_mttd_multiplier + avg_mttr_multiplier) / 2
```

Вища ефективність означає, що політика більш агресивно скорочує час детекції та відновлення. Звіт (`docs/examples/report.txt`) включає секцію "Top 3 Most Effective Control Sets" на основі цього ранжування.
