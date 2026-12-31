---
title: REPACK 在线重整，旧快照读到空表
author: 唐悦玮
date: 2027-01-01 10:02:01 +0800
categories: [数据库, 工程实践]
tags: [PostgreSQL 19, REPACK, MVCC, 表膨胀]
pin: false
comments: true
keyword: PostgreSQL 19, REPACK CONCURRENTLY, MVCC 安全, VACUUM FULL, 表膨胀
---

> **摘要**：PostgreSQL 19 的 REPACK (CONCURRENTLY) 能在线收紧膨胀表，但官方明写它不保证 MVCC 安全。实测 67 MB 缩到 31 MB、写入没断，旧快照却读到 0 行，长事务还会挡住最终交换锁。

一张 16 万行的订单表占了 67 MB。你跑完 `VACUUM`，死元组清零，文件一寸没缩。

过去只有两条路：`VACUUM FULL` 全程锁表，或者额外装 `pg_repack`。PostgreSQL 19 把重写收进内核，命令叫 `REPACK`，并发模式写成 `REPACK (CONCURRENTLY)`。

我在本机 `postgres:19` 容器里复现了一遍。20 万行更新 15 万行，改的是有索引的 `status` 列，禁掉 HOT 更新；再删 4 万行、`VACUUM`。

并发重整期间另一会话持续插入 100 行，0.638 秒跑完：堆从 67 MB 降到 31 MB，空闲比例从 54.6% 降到 1.6%，写入一行没断。

可官方文档在同一页写了一句很重的警告：带 `CONCURRENTLY` 的 `REPACK` 不是 MVCC 安全的。旧快照读到多少行？我测出来是 0。

## VACUUM 清干净了，文件为什么不缩

`VACUUM` 把死元组标记为可复用，空出来的位置留给后续插入，通常不把文件还给操作系统。

一次全表 backfill、一次批量删除之后，表文件就可能大半是洞。54.6% 空闲、0.0% 死元组，正是这种状态。

为什么 `VACUUM` 清干净了，文件还是不缩？它本来就不负责缩文件。

`REPACK` 干的是另一件事：把活元组整张写进新文件，重建全部索引，再交换文件。普通 `REPACK` 一开始就拿 `ACCESS EXCLUSIVE`。

它等价于以前的 `VACUUM FULL` 和 `CLUSTER`。这两个老命令留着兼容，新代码直接用 `REPACK` 就行。

```sql
CREATE TABLE orders (id int PRIMARY KEY, status int, payload text);
CREATE INDEX orders_status_idx ON orders(status);
INSERT INTO orders SELECT g, g % 7, md5(g::text) || repeat('x', 120)
  FROM generate_series(1, 200000) g;
UPDATE orders SET status = status + 10 WHERE id <= 150000;
DELETE FROM orders WHERE id % 5 = 0;
VACUUM (ANALYZE) orders;
```

并发模式不同。大部分阶段只持 `SHARE UPDATE EXCLUSIVE`，读写照常；重整期间的新增与修改由逻辑解码捕获回放。

收尾时才短暂要一次 `ACCESS EXCLUSIVE` 做文件交换。听起来很适合在线做，对吧？

等等，这个「短暂」是有条件的。

## 在线重整跑完，旧快照为什么读到空表

文档原话是：`REPACK` with the `CONCURRENTLY` option is not MVCC-safe. 提交后，用开始前获取的快照读这张表的并发事务，会看到表是空的。

我第一次读到这行也愣了一下，干脆亲手复现。会话 A 开 `REPEATABLE READ`，先查另一张小表 `tiny` 定住快照，故意不碰 `orders`。

不碰 `orders` 是为了不持锁挡住交换。随后跑 `REPACK (CONCURRENTLY, VERBOSE) orders`，提交后让 A 再查 `orders`。

结果是 A 读到 0 行，同一时刻新事务读到 160100 行。你如果有跑十几分钟的 `REPEATABLE READ` 报表任务，恰好卡在这个窗口里，就会拿到一张空表。

为什么旧快照会读到空表？新文件另起炉灶写，旧快照看不到里面的元组，而旧文件在交换后已经被删掉。

这是文件交换机制本身的代价，不是配置能绕过去的。

![REPACK 并发模式锁与旧快照时序](/imgs/202701/2027-01-01-pg19-repack-concurrently-mvcc-unsafe-diagram-1.png)

## 长事务和磁盘，是另外两道坎

那长事务会不会把在线重整卡住？会。我让会话 B 先 `BEGIN` 并查 `orders`，持着 `ACCESS SHARE` 不提交。

另一个会话带 `lock_timeout = '2s'` 执行并发 `REPACK`：

```sql
-- 会话 B
BEGIN; SELECT count(*) FROM orders;
-- 会话 C
SET lock_timeout = '2s'; REPACK (CONCURRENTLY) orders;
```

报错原文是 `ERROR: canceling statement due to lock timeout`，上下文指向 `waiting for AccessExclusiveLock`。

收尾那把排他锁看着短，前面只要有一个长事务占位，它就得等。等待期间累积的变更越多，回放和最终持锁时间越长。

跑之前先设 `lock_timeout`，比在业务高峰里干等要稳。

磁盘也要提前算。文档要求空闲空间至少等于「表 + 索引」，因为 `REPACK` 要建立整张表和全部索引的临时副本。

`USING INDEX` 若走顺序扫描加排序，还得再留一份表大小的排序文件；临时 `SET enable_sort = off` 可以避开这条路。

并发模式还要占一个复制槽，默认 `max_repack_replication_slots` 为 5。并发更新或删除超过约 1.04 亿行，命令直接失败。

| 指标 | REPACK 前 | REPACK 后 |
| --- | --- | --- |
| 堆文件大小 | 67 MB | 31 MB |
| 表总大小（含索引） | 76 MB | 35 MB |
| `approx_free_percent` | 54.6% | 1.6% |
| 行数 | 160000 | 160100（含并发插入 100） |

## 这几类表，并发模式直接用不了

这些限制是文档吓唬人，还是真会报错？我在容器里逐条跑了，全部实打实。

事务块里报 `REPACK (CONCURRENTLY) cannot run inside a transaction block`；`UNLOGGED` 表报 `only supported for permanent relations`。

没有主键或索引式 replica identity 报 `has no identity index`；分区表报 `not supported for partitioned tables`，得逐个分区单独执行。

物化视图、系统表、TOAST 表、非 heap 访问方法同样不支持。表上有无效索引时 `REPACK` 直接拒绝，得先删掉或重建。

权限也收窄了，执行者需要表的 `MAINTAIN` 权限。`ANALYZE` 只支持单张非分区表，不能放在事务块或函数里。

![REPACK 上线前自查要点](/imgs/202701/2027-01-01-pg19-repack-concurrently-mvcc-unsafe-infographic-1.jpg)

## 上线前照这几条排

要不要拿它替代日常 `VACUUM`？文档明确不建议。

表膨胀才用 `REPACK`，事务 ID 回卷用 `VACUUM`，必要时配合 `vacuum_failsafe_age` 和 `INDEX CLEANUP OFF`。它也不取代 autovacuum 的日常工作。

真要排一次并发重整，先用 `pgstattuple_approx` 找出空闲比例高的表，确认磁盘放得下「表 + 索引」两份副本。

再查有没有长时间运行的 `REPEATABLE READ` 事务和持锁会话。

然后设 `lock_timeout`，低峰手动执行，别塞进 cron。执行期间可以用 `pg_stat_progress_repack` 看进度。

回头看这次实测，能带走的就三句。`REPACK (CONCURRENTLY)` 确实把 67 MB 的膨胀表在线收到 31 MB，写入不用停。

它的「不阻塞」只覆盖主体阶段，收尾的 `ACCESS EXCLUSIVE` 遇上长事务照样超时；最容易漏的一条是旧快照可能读到空表。

下一步你可以在预发库造一张膨胀表，跑一遍 `REPACK (CONCURRENTLY, VERBOSE)`，再配一个 `REPEATABLE READ` 会话亲眼看看那个 0 行。

## 参考资料
1. PostgreSQL 19 官方文档 · REPACK：https://www.postgresql.org/docs/19/sql-repack.html
2. PostgreSQL 19 发布公告（2026-11-19）：https://www.postgresql.org/about/press/presskit19/zh
3. PostgreSQL 19 发行说明：https://www.postgresql.org/docs/19/release-19.html
4. PostgreSQL 19 进度报告 · pg_stat_progress_repack：https://www.postgresql.org/docs/19/progress-reporting.html#REPACK-PROGRESS-REPORTING
