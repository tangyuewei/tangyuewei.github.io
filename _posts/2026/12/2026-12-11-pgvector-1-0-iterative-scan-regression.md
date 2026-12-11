---
title: pgvector 1.0 让一条查询慢百倍
author: 唐悦玮
date: 2026-12-11 09:38:00 +0800
categories: [数据库, 性能调优]
tags: [pgvector, HNSW, PostgreSQL, 向量检索, 性能调优]
pin: false
comments: true
keyword: pgvector 1.0, HNSW 迭代扫描, hnsw.iterative_scan, 向量检索变慢, IVFFlat probes, PostgreSQL 向量索引
---

> **摘要**：pgvector 1.0 把 HNSW 迭代扫描设成了默认。带距离过滤的查询凑不满 LIMIT 时，会一路扫到两万条：本地实测 1.1 毫秒变 145.7 毫秒，返回行数一条没多。升级前先跑一遍再改。

「取最近的十条，距离还得小于某个阈值」这条 SQL，做 RAG 的人手里基本都有一条。pgvector 升到 1.0.0 以后，它可能在你没改一行代码的情况下慢一百多倍，返回的行数一条没多。

结论先放这儿：1.0 把 HNSW 的迭代扫描设成了默认。距离过滤凑不满 LIMIT 的时候，索引会一路往下扫，扫到两万条的上限才停。

下面是我在本地复现的过程，和两个能直接用的改法。

## 先看一个数量级的变化

先说我怎么量的。Docker 起 pgvector/pgvector:pg17，扩展版本 1.0.0，Postgres 17.12。造 12 万行 256 维向量，分量在 [-1,1) 里均匀取，每行随机分到 10 个 team_id 之一。

HNSW 索引用 vector_cosine_ops，m 和 ef_construction 都取默认的 16 和 64，索引占 156MB。查询向量单独放一张小表，不参与建索引。

每组查询跑两次，缓存热了取第二次，用 EXPLAIN (ANALYZE, BUFFERS) 看耗时和共享缓冲页。慢的那条，形状就是下面这样：

```sql
SELECT id FROM items
WHERE embedding <=> :q < 0.77
ORDER BY embedding <=> :q
LIMIT 10;
```

同一份数据，只改一个开关：

| hnsw.iterative_scan | 耗时 | 共享缓冲页 | 返回行数 |
| --- | --- | --- | --- |
| off（0.8 的默认） | 1.1 ms | 1443 | 6 |
| strict_order（1.0 的默认） | 145.7 ms | 约 4.0 万 | 6 |

一百二十多倍，返回的还是 6 行。全表满足 distance < 0.77 的本来就只有 6 条，扫得再远也扫不出第 7 条。

那 145 毫秒花在哪了？

![一次凑不满 LIMIT 的查询：候选 40 条、过滤剩 6 条，索引继续扩圈直到两万条上限](/imgs/202612/2026-12-11-pgvector-1-0-iterative-scan-regression-diagram-1.png)

## 迭代扫描为什么一路扫下去

HNSW 查询先从一个候选列表起步，默认 hnsw.ef_search = 40，取 40 个候选，顺着图往下走。

过滤条件不进索引，是 Postgres 执行器拿到候选以后才逐条比对，距离过滤也一样。

40 个候选里只有 6 个过筛，离 LIMIT 要的 10 条差 4 条。0.8 的做法是就这么返回 6 条，1.0 的做法是没凑够就接着扩。

扩到哪儿停，两个参数管着。hnsw.max_scan_tuples 默认 20000，hnsw.scan_mem_multiplier 默认 1。

后面这个的意思是「work_mem 的 1 倍」。我这次的执行计划里有 10934 个 dirty 页，说明扫到后面内存不够，落到了临时缓冲。

它没法知道「这条查询根本没有第 7 条」，只知道还差 4 条。它为什么不停？因为扫到一半时，它看不出再扫下去是不是白费。于是一直找，找到两万条上限才收手。

结果还是 6 行，代价是四万页 I/O。那直接关掉行不行？看数据。

## 同一份数据，过滤强度决定代价

是不是所有带过滤的查询都变慢了？不是。分界线在于能不能凑满 LIMIT。

| 过滤条件 | off：耗时 / 行数 | 默认：耗时 / 行数 |
| --- | --- | --- |
| 距离 < 0.79（能凑满 10 条） | 1.1 ms / 10 | 1.1 ms / 10 |
| 距离 < 0.77（全表只有 6 条） | 1.1 ms / 6 | 145.7 ms / 6 |
| team_id = 7（命中 10%） | 1.4 ms / 4 | 4.1 ms / 10 |
| id % 100 = 0（命中 1%） | 1.8 ms / 1 | 37.9 ms / 10 |
| id % 1000 = 0（命中 0.1%） | 1.4 ms / 0 | 59.6 ms / 10 |

这张表里有两种情形值得分开看。第一处是 0.79 那一行：过滤条件能凑满 10 条时，开关没有任何影响，两次都是 1.1 毫秒，页数也一样。

原因不难想，过滤和排序用的是同一个距离，最近的十条天然满足阈值，迭代扫描扩不出去。

第二处是后面三行。命中 10%、1%、0.1% 时，关掉迭代扫描，返回的是 4 条、1 条、0 条。业务侧看到的是「搜出来是空的」，SQL 不报错，日志里也没有痕迹。

四万页那次是距离过滤，两万多页那次是属性过滤，形状不一样，机理是同一个：凑不满就一直扫。

那 IVFFlat 呢？1.0 动的不止 HNSW 一个默认值。ivfflat.probes 从 1 改成了 sqrt(lists)，README 里写成 -1，含义是「列表数的平方根」。

官方给的理由是，没显式设置的时候召回会更好。代价落在扫描一侧，lists = 120 时，probes = 1 扫 171 页、0.27 毫秒。

用默认值（约 11 个 probes）扫 1598 页、2.27 毫秒。页数九倍。

召回数字我不报。数据集是均匀噪声，HNSW 和 IVFFlat 在这种数据上召回本来就差，测出来的百分比没有参考价值。

上面所有数字只用来说明扫描代价，不代表你的真实向量能拿到同样的比例。

![升级前的三件事：凑不满就扫到底、两个默认值都变了、先量再改](/imgs/202612/2026-12-11-pgvector-1-0-iterative-scan-regression-infographic-1.jpg)

## 升级前要做的两件事

一，把带距离过滤的查询改成物化 CTE，让过滤落在外层。官方升级说明给的模板是这样：

```sql
WITH nearest_items AS MATERIALIZED (
  SELECT id, embedding <=> :q AS distance
  FROM items ORDER BY distance LIMIT 10
)
SELECT id FROM nearest_items
WHERE distance < 0.77
ORDER BY distance;
```

内层排序取前 10，外层再筛。迭代扫描没有继续扩的理由，因为 LIMIT 在内层就已经满足。

同一份数据上，这条改写把 145.7 毫秒压回 2.3 毫秒，页数从四万降到 1418。

二，这类查询占比很低、改不动的话，在库级别把默认值改回去：

```sql
ALTER DATABASE your_db SET hnsw.iterative_scan = off;
ALTER DATABASE your_db SET ivfflat.probes = 1;
```

这两种改法选哪个？看占比。带距离过滤的查询散落在十几个接口里、一时改不完，先关默认值止血；只有两三处，改成 CTE 更干净，别让一个全库设置替所有查询做决定。

改完怎么确认改对了？量，而且别只盯耗时。耗时在缓存冷热之间能差一倍：同一个查询我第一次跑 6.6 毫秒，第二次 1.1 毫秒，差别全在磁盘读。

共享缓冲页稳定得多，看它更靠谱。

还有一件容易漏的。1.0 不再支持 Postgres 13 和 14，CHANGELOG 的原句是 Dropped support for Postgres 13 and 14。

这两个版本只能停在 0.8.7。升级前先确认主库版本，别装到一半发现扩展编不过。

## 回顾：默认值替你做的那个决定

1.0 改的这两个默认值，做的是同一件事：替你保证结果，代价是扫描量。

0.8 选的是快，代价是静默少给行。命中 1% 时你要 10 条、它给 1 条，这种问题比慢更难查。1.0 选的是给够，代价是凑不满的时候一路扫到两万条上限。

所以升级前该做的不是装新版本，而是把自己的近邻查询抓出来跑一遍 EXPLAIN (ANALYZE, BUFFERS)，分清哪一类凑得满、哪一类凑不满。

凑得满的不用动；凑不满的，改查询，或者在库级别关掉默认值。

大版本改默认值这种事，pgvector 不是第一家，也不会是最后一家。

升级前翻一遍 upgrade notes，把每条改动对着自己的查询过一遍，比升级完再回头排查便宜得多。

## 参考资料

1. [pgvector CHANGELOG 1.0.0](https://github.com/pgvector/pgvector/blob/master/CHANGELOG.md)
2. [pgvector README：Upgrade Notes / 1.0](https://github.com/pgvector/pgvector#10)
