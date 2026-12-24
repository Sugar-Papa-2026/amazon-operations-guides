# 功能 8：SP / SB / SD 组合触达

## ① 返回什么数据

每一行 = 一种广告组合，例如「只看过 SP」「SP + SB」「SP + SB + SD」：

| 列 | 意思 |
|---|---|
| ad_mix | 这批人看过哪几种广告 |
| users | 人数 |
| buyers | 其中通过广告买了的人数 |
| buy_rate_pct | 购买率（%） |

## ② 能解决什么问题

很多卖家只开 SP，觉得 SB、SD「看不到效果」，因为后台每种广告各算各的。AMC 能按**人**合起来看：同一个人既看了 SP 又看了 SB，他的购买率比只看 SP 的人高多少。

用来回答：**SB、SD 值不值得开、要不要加预算**。

## ③ 需要你给我什么

- 必填：无（你的账户里至少要同时在跑两种广告，否则只有一行，没意义）。

## ④ SQL

```sql
/* yx-amazon-amc 功能 8：SP / SB / SD 组合触达 */
WITH e AS (
  SELECT user_id,
         MAX(CASE WHEN ad_product_type = 'sponsored_products' THEN 1 ELSE 0 END) AS saw_sp,
         MAX(CASE WHEN ad_product_type = 'sponsored_brands' THEN 1 ELSE 0 END) AS saw_sb,
         MAX(CASE WHEN ad_product_type = 'sponsored_display' THEN 1 ELSE 0 END) AS saw_sd
  FROM sponsored_ads_traffic
  WHERE user_id IS NOT NULL AND impressions > 0
  GROUP BY 1
),
p AS (
  SELECT user_id, SUM(purchases) AS orders
  FROM amazon_attributed_events_by_traffic_time
  WHERE user_id IS NOT NULL
  GROUP BY 1
)
SELECT CONCAT(CASE WHEN e.saw_sp = 1 THEN 'SP ' ELSE '' END,
              CASE WHEN e.saw_sb = 1 THEN 'SB ' ELSE '' END,
              CASE WHEN e.saw_sd = 1 THEN 'SD' ELSE '' END) AS ad_mix,
       COUNT(DISTINCT e.user_id) AS users,
       SUM(CASE WHEN p.orders > 0 THEN 1 ELSE 0 END) AS buyers,
       ROUND(SUM(CASE WHEN p.orders > 0 THEN 1 ELSE 0 END) * 100.0 / COUNT(DISTINCT e.user_id), 3) AS buy_rate_pct
FROM e
LEFT JOIN p ON e.user_id = p.user_id
GROUP BY 1
ORDER BY 2 DESC
```

## ⑤ 去哪里粘贴

按 `入口-在后台哪里粘贴.md`。时间窗口：结束日 14 天前，往前 30~60 天。人数多，跑 5~10 分钟正常。

## ⑥ 结果怎么看

把「只看过 SP」那一行当基准，其他组合的购买率除以它，得到倍数。

## ⑦ 怎么分析

**先打预防针**：和功能 7 一样，看过多种广告的人，往往是反复搜索、意向更强的人，购买率高一部分是因为「他本来就想买」。所以倍数**偏大**，不能直接当成「开 SB 让购买率翻了 N 倍」。

能放心得出的结论：

1. **组合触达的人里，买家占了多少**：如果「SP + 其他」的人数只占 10%，买家却占了 40% 以上【 】，说明 SB / SD 触达到了高意向人群，至少不是在白花钱；
2. **只看过 SB 或只看过 SD 的人**购买率接近 0：说明 SB / SD 单独拉新的能力弱，它们的价值在「配合 SP」，不在单独引流；
3. 「SP + SD」购买率明显高于「SP + SB」：SD（尤其是浏览再营销）在你的账户里比 SB 更值，预算优先给 SD；反过来也一样。

## ⑧ 回后台改什么

- 想证明 SB / SD 真有增量，做一次**前后对比**：给 SD 再营销单独加 30%【 】预算跑 4 周，再跑一次这个功能，看「SP + SD」人数和总买家数有没有一起涨；
- 只开了 SP 的账户：先开一个小预算的 SD 浏览再营销（对看过你详情页没买的人），4 周后用这个功能看效果；
- SB 只单独引流、不配合 SP 的（只看过 SB 的人多、购买率低）：把 SB 的投放词收窄到你 SP 已经在打的核心词上。

## ⑨ 常见坑

- 购买（buyers）算的是所有广告归因的订单，不区分最后是哪种广告带来的。
- 没开 SB / SD 的账户，结果只有一行，没法比。
- 这里只有「被广告触达过的人」，没被任何广告触达、纯自然下单的人不在里面。
