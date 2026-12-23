---
title: 突发大对象下，JDK 25 慢了 5 倍
author: 唐悦玮
date: 2026-12-24 09:15:00 +0800
categories: [Java, 工程实践]
tags: [JDK25, SerialGC, ParallelGC, 堆伸缩, 性能调优]
pin: false
comments: true
keyword: JDK 25, SerialGC, ParallelGC, 堆伸缩, System.gc, MaxHeapFreeRatio, 性能回归, JDK-8398934
---

> **摘要**：同一段代码在 JDK 25 上慢 5 倍，GC 暂停却几乎没变。本机交错实测 21、25、26，定位到堆在 247M 与 3959M 间反复扩缩，并给出三条能立刻用的参数和修复进度。

你在把服务从 JDK 21 升到 25 LTS。压测跑完，吞吐掉了，第一反应是 GC 又拖慢了。

翻 GC 日志却怪得很：每次暂停还是一毫秒上下，Full GC 次数甚至比 21 少。时间没花在 STW 上，那去了哪里？

我用 OpenJDK 官方 issue 里的复现程序，在本机交错跑了三个版本。

21.0.13.1、25.0.5.1、26.0.2.1 的中位耗时分别是 1.822 秒、9.751 秒、1.670 秒。JDK 25 慢了 5.35 倍，多出来的几乎全是 sys 时间。

## 慢的不是 GC 停顿

先把账摊开。三组命令完全一样：

`-Xms256m -Xmx4g -XX:+UseSerialGC -XX:ActiveProcessorCount=3`

负载跑 600 轮哈希扩容，每轮分配约 132MB 随即死亡的大对象，每 100 轮调一次 `System.gc()`。每组交错跑 5 轮取中位数。

| 版本 | 中位耗时 | sys 时间 | 堆容量 |
| --- | --- | --- | --- |
| 21.0.13.1 | 1.822 s | 0.02 s | 247M 恒定 |
| 25.0.5.1+2 | 9.751 s | 4.70 s | 247M–3959M |
| 26.0.2.1 | 1.670 s | 0.06 s | 247M–633M |

GC 次数也值得看一眼：21 是 264 次 Young、270 次 Full，25 只剩 172 次 Young、13 次 Full，26 是 266 次 Young、6 次 Full。慢的版本 Full GC 反而最少。

这些数是本机 Intel Mac 上的结果，和 issue 里的 Ubuntu、macOS 数字不完全相同。报告里 21 是 515ms、25 是 1248ms、26 是 435ms，差了 2.4 倍。

机器不同，绝对耗时不能横比。堆容量跳变和 GC 次数却几乎一一对上。

GC 停顿没变，为什么整个程序慢了这么多？sys 时间从 0.02 秒涨到 4.70 秒，page reclaims 从 4.3 万涨到 505 万。

JDK 25 每轮都在跟操作系统要新的物理页，内核忙着提交和清零内存。

`Pause Full` 的单次耗时没变，官方报告的合计停顿是 171ms → 181ms。你盯着暂停时间调优，自然找不到线索。

![三版本堆容量变化对照](/imgs/202612/2026-12-24-jdk25-gc-heap-thrash-diagram-1.png)

## 堆为什么来回扩缩

根子在 Serial GC 从 JDK 23 开始改的堆组织与自适应伸缩策略，JDK-8399608 的标题就写明了「因内存抖动导致约 3 倍墙钟时间回归」。

那段负载每次 rehash 会造一个 128MB 数组加一个 4MB 数组。

对象太大进不了 TLAB，直接落在老年代。老年代不够，堆就按 128MB 一档往上扩，从 247M 一路顶到 3959M。

每 100 轮有一次 `System.gc()`。Full GC 结束时存活对象只有 1MB 左右。

`MaxHeapFreeRatio` 默认 70，策略便把堆缩回 `-Xms` 的 247M。下一波 132MB 突发分配来了，再从头扩一遍。

为什么 JDK 21 没这现象？21 的堆容量钉在 247M，大对象直接走 Full GC 的路子，两代都不必反复改尺寸。

JDK 26 则允许 eden 扩张，让这批短命大对象在年轻代里死掉，峰值只到 633M。

PR #34434 把机制拆得更细。扩容时没预留这一次待分配对象所需的老年代空间，于是「先缩、马上再扩」。

`satisfy_failed_allocation()` 还会激进地把 eden 扩到刚好塞下大对象，紧接着一次年轻 GC 又把它晋升到老年代，连带老年代继续扩。

所以这不是「JDK 25 的 Serial GC 坏了」，而是新伸缩策略碰上周期性大对象突发时的放大效应。

你的服务会不会也中招？如果对象都小于几十 KB、堆也固定，大概率遇不到。

## 三条绕行参数怎么选

急不着升版本时，参数能先止血。我在 25.0.5.1 上把官方 issue 列的 workaround 实测了一遍。

三条路各自要付什么代价？

| 参数 | 中位耗时 | 代价 |
| --- | --- | --- |
| `-Xms4g -Xmx4g` | 1.950 s | 常驻 4GB 内存 |
| `-XX:MaxHeapFreeRatio=100` | 3.190 s | 只禁缩，仍慢 1.7 倍 |
| `-XX:+UseParallelGC -XX:-UseAdaptiveSizePolicy` | 2.753 s | 关掉自适应，仅 Parallel 可用 |

固定堆最干净：耗时回到 1.95 秒，基本与 21 持平，堆容量始终 3959M。代价也直白，容器得真给它 4GB 内存，内存吃紧的小服务用不起。

`-XX:MaxHeapFreeRatio=100` 不让 Full GC 缩堆，听起来最省事，实测只从 9.75 秒降到 3.19 秒。

堆仍有 22 个容量档在变动，因为激进扩容那一段没被拦住。

换 ParallelGC 再关掉自适应策略，能降到 2.75 秒。注意 `-XX:-UseAdaptiveSizePolicy` 只对 ParallelGC 有意义。

和 `-XX:+UseSerialGC` 一起开，启动会报「Multiple garbage collectors selected」。

同样这批代码在 ParallelGC 下，JDK 25 中位 13.934 秒，JDK 21 是 2.155 秒，JDK 26 是 1.615 秒。

两个收集器都中招，说明问题出在共用的堆伸缩思路上。

![现场排查清单](/imgs/202612/2026-12-24-jdk25-gc-heap-thrash-infographic-1.jpg)

## 修复到哪一步了

现在到底该升版本，还是先改参数？先看版本，再算内存账。

Parallel 那一半已在 JDK 26 修掉，对应 JDK-8338977「Improve heap resizing heuristics」，本地 26.0.2.1 实测回到 1.670 秒。

Serial 那一半从 JDK-8398934 拆成 JDK-8399608。修复 PR #34434 在 12 月 16 日提交，截至 12 月 22 日仍是 open，目标版本填的是 28。

也就是说，今天跑 JDK 25 LTS 的 SerialGC，官方还没有已发布的补丁。

PR 里的对照数据倒是给了信心：同一复现程序，改前 3.696 秒、峰值 497MiB，改后 1.251 秒、峰值 200.5MiB。

排查顺序可以固定成三步。先看 GC 日志括号里的堆容量是不是反复跳，再对比 `real` 与 `sys` 确认瓶颈在内核提交内存。

最后按容器内存上限选固定堆、禁缩参数，或者升到 26+。

回头看这次升级，最容易误判的地方是把「变慢」归给 GC 暂停。暂停时间没动，动的是堆容量抖动带来的系统态开销。

## 参考资料

- [JDK-8398934: Serial/Parallel GC wall-time regression](https://bugs.openjdk.org/browse/JDK-8398934)
- [JDK-8399608: Serial ~3x wall-time regression due to memory thrashing](https://bugs.openjdk.org/browse/JDK-8399608)
- [openjdk/jdk PR #34434: Serial sizing fix](https://github.com/openjdk/jdk/pull/34434)
- [JDK-8338977: Parallel Improve heap resizing heuristics](https://bugs.openjdk.org/browse/JDK-8338977)
