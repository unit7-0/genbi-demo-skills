---
name: postgres-semantic-layer
description: Справочник бизнес-метрик и семантики схемы transactions для прямого SQL-доступа (GMV, статусы, конвертация валют).
---

# Метрики и семантика схемы `transactions` (для прямого SQL-доступа)

Справочник для модели, работающей с «сырой» схемой PostgreSQL напрямую (без семантического слоя). Описывает неочевидные правила домена card-платежей, которые не выводятся из одних только названий колонок.

## Типы и статусы операций
- `transaction_types.code`: `PURCHASE` (покупка), `REFUND` (возврат), `WITHDRAWAL` (снятие наличных), `P2P` (перевод).
- `transaction_statuses.code`: `SUCCESS`, `DECLINED`, `PENDING`.
- **GMV = только `PURCHASE` + `SUCCESS`.** Возвраты, снятия, P2P, DECLINED и PENDING в GMV не входят.
- `amount` **всегда положителен** (`CHECK amount > 0`), в том числе у `REFUND`. Возврат не нужно умножать на `-1` — его вычитают отдельным агрегатом: `net_gmv = SUM(amount WHERE PURCHASE) - SUM(amount WHERE REFUND)`.

## Валюты и конвертация в рубли
- `amount` хранится в валюте самой транзакции (`currency_id → currencies.iso_code`).
- **Нельзя суммировать `amount` по строкам с разными валютами** — либо группировать по `currency_id`, либо конвертировать.
- `currency_rates.rate_to_rub` — фиксированный курс к RUB (для RUB = 1). `gmv_rub = amount * rate_to_rub`.

## «Активная карта» / «активное устройство»
Если в вопросе указан период (месяц, квартал и т.п.) — по умолчанию используется **поведенческое** определение:
- активная карта = карта с ≥1 успешной `PURCHASE` **в этом периоде**;
- активное устройство = `device_id` с ≥1 успешной `PURCHASE` **в этом периоде**.

Колонки `cards.status` (`ACTIVE`/`BLOCKED`/`EXPIRED`) и `devices.status` (`ACTIVE`/`MAINTENANCE`/`DECOMMISSIONED`) — это **административные флаги без даты**, они отражают состояние на текущий момент, а не историю использования. Их стоит использовать только если период явно не указан («сейчас», «на сегодня»).

## `card_id` vs `cardholder_id`
- `card_id` — конкретная карта, `cardholder_id` — клиент (держатель).
- У одного `cardholder_id` может быть несколько `card_id`. «Количество клиентов» = `COUNT(DISTINCT cardholder_id)` через `cards`, а не `COUNT(DISTINCT card_id)`.

## `device_id IS NULL` = онлайн-платёж
- `NULL` в `device_id` означает операцию без физического терминала (интернет-эквайринг).
- Такие строки не должны попадать в `COUNT(DISTINCT device_id)`.
- Канал: `CASE WHEN device_id IS NULL THEN 'ONLINE' ELSE 'TERMINAL' END`.

## `transaction_date` vs `created_at`
- `transaction_date` — фактическое время операции (бизнес-дата), **использовать для фильтрации за период**.
- `created_at` — техническая дата записи в БД; обычно совпадает, но не гарантированно (бэкфилл, миграции).

## `approval_rate` / `decline_rate`
- Считаются только по типам, инициированным держателем карты: `PURCHASE`, `WITHDRAWAL`, `P2P`. `REFUND` не участвует.
- Знаменатель = `SUCCESS + DECLINED`. `PENDING` исключается (операция ещё не завершена).
- Всегда защищать от деления на 0 (`NULLIF(..., 0)`).

## Средний чек — считать как transaction-level `AVG`
- `AVG(amount)` по уже отфильтрованным строкам (`PURCHASE`, `SUCCESS`, нужная валюта/период).
- Нельзя сначала усреднять по дню/продавцу/карте, а затем усреднять полученные средние — исказит результат при разном числе операций в группах.

## Динамика и рост оборота (MoM)
- **GMV за предыдущий месяц (`gmv_rub_prior_month`):** Сумма `gmv_rub` за календарный месяц, предшествующий целевому (по `transaction_date`).
- **Рост GMV к предыдущему месяцу (`gmv_rub_mom_growth`):** Процентный рост оборота по сравнению с прошлым месяцем. Рассчитывается строго после агрегации обоих месяцев на уровне целевого измерения по формуле:
  `(gmv_rub - gmv_rub_prior_month) / NULLIF(gmv_rub_prior_month, 0)`
- **Применение:** Используется для вопросов про динамику и процентный рост оборота (MoM, месяц к месяцу).

## Мини-схема (ключевые таблицы и связи)
```
transactions
  card_id       -> cards.card_id
  device_id     -> devices.device_id   (NULL = онлайн-платёж)
  seller_id     -> sellers.seller_id
  type_id       -> transaction_types.type_id   (code: PURCHASE/REFUND/WITHDRAWAL/P2P)
  status_id     -> transaction_statuses.status_id (code: SUCCESS/DECLINED/PENDING)
  currency_id   -> currencies.currency_id
  amount        numeric(15,2), всегда > 0
  transaction_date  -- бизнес-дата (фильтровать по ней)
  created_at        -- техническая дата записи

cards            (card_id, cardholder_id, card_type, status[ACTIVE/BLOCKED/EXPIRED])
cardholders      (cardholder_id, country_id, city_id, ...)
devices          (device_id, seller_id, device_type_id, status[ACTIVE/MAINTENANCE/DECOMMISSIONED])
sellers          (seller_id, category_id -> seller_categories.mcc_code, country_id, city_id)
currency_rates   (currency_id, rate_to_rub)
```
