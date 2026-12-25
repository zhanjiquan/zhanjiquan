# 一笔订单，两次回调，该算几笔？

订单 A 在午夜前付款成功，支付平台在午夜后重试了同一条通知。两天的报表各算一单，合计就多出了一单。即使每天都用了 `COUNT(DISTINCT order_id)`，这个错误也会发生。

**口径**　每笔订单只在首次支付成功的 UTC 自然日计入一次。后续退款不冲减这个指标。支付失败不计入。样例中的订单号全局唯一，时间统一为 UTC，数据全部为虚构。

先把成功事件归到订单，再按日汇总。以下查询可直接在 SQLite 中执行。

```sql
WITH events(order_id, occurred_at, event_type) AS (
  VALUES
    ('A', '2026-01-01T23:59:00Z', 'paid'),
    ('A', '2026-01-02T00:01:00Z', 'paid'),
    ('B', '2026-01-02T08:00:00Z', 'failed'),
    ('C', '2026-01-02T10:00:00Z', 'paid'),
    ('C', '2026-01-02T11:00:00Z', 'refunded')
),
first_payment AS (
  SELECT order_id, MIN(occurred_at) AS paid_at
  FROM events
  WHERE event_type = 'paid'
  GROUP BY order_id
)
SELECT substr(paid_at, 1, 10) AS day_utc, COUNT(*) AS paid_orders
FROM first_payment
GROUP BY day_utc
ORDER BY day_utc;
```

| 日期 · UTC day | 订单 · Orders | 正确结果 · Count | 每日独立去重 · Daily distinct |
| --- | --- | ---: | ---: |
| 2026-01-01 | A | 1 | 1 |
| 2026-01-02 | C | 1 | 2 |

**上线前的检查**　任意追加一条更晚的成功回调，结果应保持不变。如果补到一条更早的成功事件，就要重新计算原日期和新日期。只扫描当天分区会丢失判断首次支付所需的历史。

## English

Order A paid just before midnight. A second callback arrived the next day. Counting distinct orders within each day still counts A twice across the two days.

Count an order once on the UTC day of its first successful payment. Failed payments do not count. A later refund does not change this gross count. The example uses synthetic events, globally unique order IDs and fixed-width UTC timestamps.

The query first reduces successful events to one row per order. It then counts orders by day. The expected result is one order on each day. A useful regression test adds a later callback and verifies that neither total changes. An earlier event arriving late can move an order between days, so both days need to be recomputed.
