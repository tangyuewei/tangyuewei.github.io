---
title: SQLite 3.55 给 CTE 装了闸门
author: 唐悦玮
date: 2026-12-13 15:13:56 +0800
categories: [数据库, 安全]
tags: [SQLite, CTE, SQL注入, 拒绝服务, 数据库安全]
pin: false
comments: true
keyword: SQLite 3.55, SQLITE_LIMIT_CTES, sqlite3_limit, CTE 嵌套, hostile SQL, DoS
---

> **摘要**：SQLite 3.55 新增 SQLITE_LIMIT_CTES，挡住 hostile SQL 里靠嵌套 CTE 放大游标数的写法。默认上限 50000，14 层分叉 CTE 编译 420 毫秒才被拦；压到 8，0.1 毫秒拒绝。

如果你的应用会把用户拼出来的 SQL 交给 SQLite 执行，有一条新东西值得看：3.55 给 CTE 加了一个运行时上限。

它不是性能开关，是防拒绝服务的闸门。默认开得很宽，真正要用的是应用层自己把它拧紧。

我下载了 3.55 的 amalgamation 源码，编译后跑了一组对照，下面都是这次实测的结果。

## 先看一条能把编译拖慢的 SQL

构造一条分叉的 CTE 链：每一层都把上一层自己联到自己，列名叫 `x`，一路写到第 n 层。

```sql
WITH c0 AS (SELECT 1 AS x),
     c1 AS (SELECT a.x+b.x AS x FROM c0 a JOIN c0 b),
     c2 AS (SELECT a.x+b.x AS x FROM c1 a JOIN c1 b)
SELECT count(*) FROM c2;
```

慢在哪儿？同一份 SQL、同一个内存库，只改 `sqlite3_limit()` 的上限，结果差了两个数量级：

| 层数 | 默认上限 50000 | 上限压到 8 |
| --- | --- | --- |
| 8 | 2.4 ms，撞「at most 64 tables in a join」 | 0.0 ms，报 too many CTEs |
| 12 | 94.6 ms，撞 FROM 项数上限 200 | 0.0 ms，报 too many CTEs |
| 14 | 420.3 ms，撞 FROM 项数上限 200 | 0.1 ms，报 too many CTEs |
| 16 | 144.2 ms，报 too many CTEs | 0.1 ms，报 too many CTEs |
| 20 | 145.0 ms，报 too many CTEs | 0.1 ms，报 too many CTEs |

14 层那一行是关键。默认配置下，SQLite 花了 420 毫秒才用一个旧限制把它挡下来；把新上限设成 8，同样的 SQL 在 0.1 毫秒内就被拒了。

这是单次 prepare 的耗时，同机同库，看量级，别拿它当基准测试。

![分叉 CTE 的游标增长，以及 14 层链在两种上限下的编译代价](/imgs/202612/2026-12-13-sqlite-3-55-ctes-limit-diagram-1.png)

## 闸门拦的到底是什么

那它拦的是 CTE 的个数吗？不是。

官方文档写的是「单条 SQL 里允许的 CTE 最大数量」，但源码里的判断看的是解析过程用到的游标数。

当 `pParse->nTab` 达到上限，就报 `too many CTEs`。

官方给的理由是，嵌套 CTE 的连接可能让需要的游标数指数增长。分叉链正好命中这个形状：每多一层，FROM 里的项就翻一倍。

所以一个简单的线性链，500 个 CTE 也能在 10.9 毫秒内编译通过；分叉链写到 14 层，游标数就冲到了别的限制前面。

这个上限的编号是 15，运行时用 `sqlite3_limit(db, SQLITE_LIMIT_CTES, n)` 改。

我在 3.55 上读到它的默认值是 50000，和源码里的 `SQLITE_MAX_CTES` 一致。

那直接关掉行不行？文档明确写了，设成 0 会关掉限制。但上面的数据说明，关掉它并不会让慢 SQL 变快，只是让拒绝来得更晚。

## 默认值为何救不了你

默认值 50000 看着很大，实际挡不住上面那条 14 层分叉链。

最后拦下它的是「FROM 项数最多 200」这个旧限制，而且已经烧掉 420 毫秒。

攻击者不需要让查询成功。只要反复发这种半路失败的请求，让 CPU 花在编译上，服务就够难受了。

默认值为什么这么宽？SQLite 要兼容已有应用，不能替所有调用方决定上限。这个决定留给宿主程序：你最清楚自己的查询允许写多深。

在我这组实验里，把上限压到 8 后，14 层链在 0.1 毫秒就被拒，连展开 FROM 项的时间都没花。

代价是正常查询也要留够余量。上限设 5 时，连 5 个 CTE 的线性链都会报 `too many CTEs`，因为判断发生在游标数达到上限时。

## 怎么把它用起来

C 或 C++ 项目可以直接在打开连接后设置：

```c
sqlite3 *db = NULL;
sqlite3_open(":memory:", &db);
sqlite3_limit(db, SQLITE_LIMIT_CTES, 8);
```

Python 项目怎么用？先看绑定有没有把这个常量暴露出来。

我本机的 `sqlite3` 模块里没有 `SQLITE_LIMIT_CTES`，只有长度、列数、表达式深度那几个老常量，暂时得等绑定跟上，或者在上层拦住不可信 SQL。

另外提醒一句，3.55 的 CLI 还加了 `.if`、`.elseif`、`.else`、`.endif` 和 `capable(X)`，写纯脚本测试用例会更顺手。

这是同一版发布里的另一件事，跟 CTE 闸门没关系，别混着看。

升级前照例备份数据文件，别省这一步。

## 回顾：给输入划一条线

CTE 闸门解决的是一个很窄的问题：不可信 SQL 用嵌套 CTE 把编译阶段撑爆。

升级就安全了吗？默认 50000 是兼容值，不是安全值。我的实测里，14 层分叉链在默认配置下要 420 毫秒才失败，压到 8 之后 0.1 毫秒就结束。

所以升级到 3.55 不等于自动安全。真正要做的是拿自己最长的那条查询试一遍，在「正常查询能通过」和「异常查询早点死」之间找一个值，写进应用初始化代码。

![分叉会翻倍、默认太宽、自己拧紧](/imgs/202612/2026-12-13-sqlite-3-55-ctes-limit-infographic-1.jpg)

## 参考资料

1. [SQLite Release 3.55.0](https://www.sqlite.org/releaselog/3_55_0.html)
2. [SQLite 运行时限制类别](https://www.sqlite.org/c3ref/c_limit_attached.html#sqlitelimitctes)
3. [sqlite3_limit() 接口说明](https://www.sqlite.org/c3ref/limit.html)
