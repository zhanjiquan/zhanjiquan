# 数据架构师 · Data Architect

我关注一个问题：同一个业务问题，能否让不同团队用不同工具算出相同的答案？

I work on a practical question in data architecture. Can two teams using different tools arrive at the same answer to the same business question?

| 关注方向 · Focus | 设计时先问的问题 · Design questions |
| --- | --- |
| 数据建模 · Data modeling | 一行代表什么？什么让它唯一？<br>What does one row represent, and what makes it unique? |
| 指标定义 · Metrics | 退款、重试和迟到数据怎样改变结果？<br>How do refunds, retries and late events affect the result? |
| 数据质量 · Data quality | 哪个测试能在报表发布前发现错误？<br>Which test would catch the error before a dashboard ships? |

### 架构笔记 · Field notes

[一笔订单，两次回调，该算几笔？](https://github.com/zhanjiquan/zhanjiquan/blob/main/notes/paid-orders.md)<br>
[One order, two callbacks. How many sales?](https://github.com/zhanjiquan/zhanjiquan/blob/main/notes/paid-orders.md#english)

用一组可复算的样例说明如何定义支付订单数，以及为什么要先确定订单粒度再按天汇总。<br>
A worked SQL example on counting paid orders and choosing the right grain before daily aggregation.

[协作指南 · Contributing](https://github.com/zhanjiquan/.github/blob/main/CONTRIBUTING.md)
