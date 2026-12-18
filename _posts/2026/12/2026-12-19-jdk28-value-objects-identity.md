---
title: JDK 28：== 变了，锁直接报错
author: 唐悦玮
date: 2026-12-19 08:49:00 +0800
categories: [Java, 工程实践]
tags: [JDK28, ValueObjects, JEP401, 值对象, Java]
pin: false
comments: true
keyword: JDK 28, JEP 401, Value Objects, 值对象, Integer 相等比较, synchronized LocalDate, IdentityException
---

> **摘要**：打开预览开关，两个 Integer 用 == 比会相等，给 LocalDate 加锁直接抛异常。在 JDK 28 EA build 29 上逐条复现，给出无预览对照、两种失败方式和三条现在能做的自查。

你代码里大概率写过这种锁：拿一个日期、一个订单号当锁对象，synchronized 一把锁下去，觉得挺自然。

把这份代码拿到 JDK 28 的预览模式编译，编译器会直接给你一行 error，说这里要的是 identity class，你给的却是一个值类。

不是警告，是编译不过。这件事值得提前看一眼。

## 先把三个误解拆掉

第一，这不是「JDK 28 改了语法，老代码全废了」。不开预览，老行为原样保留，最多多几条警告。

第二，这不是「== 终于变正确了」。JEP 401 写得很克制：== 比较值对象的字段值，但两个 equals 相等的对象未必 ==。它从没打算替代 equals。

第三，也不是「只有自己写了 value 类才会碰到」。真正先撞上的，是 JDK 自带的三十个类——装箱类型、Optional 全家、java.time 全家——在你打开预览的那一刻，集体变成了值类。

三个 JDK 自带的类说变就变，凭什么？我在 JDK 28 EA build 29（28-ea+29-2360）上跑了一组对照，把行为摊开看。

![无预览与开预览的行为对照](/imgs/202612/2026-12-19-jdk28-value-objects-identity-diagram-1.png)

## 同一段代码，两种结果

我把三个最常见的「身份习惯」放一起：用 == 比两个装箱整数、用 LocalDate 加锁、把 LocalDate 塞进 WeakHashMap 当键。同一份源码编译两遍，一遍开预览，一遍不开。

| 行为 | 不开预览 | 开预览 |
|------|---------|--------|
| Integer 1000 == 1000 | false | true |
| synchronized(Object day) | 加锁成功 | 抛 IdentityException |
| WeakHashMap.put(LocalDate) | 成功（有警告） | 抛 IdentityException |
| LocalDate a == b（同值） | false | true |
| Objects.hasIdentity(LocalDate) | — | false |

先说 ==。不开预览时，1000 == 1000 是 false，因为 Integer 只缓存 -128 到 127，两个 1000 是两个对象。开了预览，它变成 true——JVM 按字段值比，不再按地址比。

equals 前后都是 true，没变。变的只有 ==。

这里有个坑：== 和 equals 从此更容易混。你自己写的值类里，两个对象字段值不同但 equals 认为可互换，== 照样是 false。所以别把 == 当成 equals 的快版。

那把日期当锁呢？这是最容易翻车的地方。

## 锁会失效，而且分两种死法

直接写 synchronized(localDate)，编译期就拦下了：

```java
LocalDate d = LocalDate.parse("2027-03-09");
synchronized (d) { ... }
// error: unexpected type
//   required: identity class
//   found:    LocalDate
```

但把日期先塞进一个 Object 变量，编译器看不出它是值类，就放你过去。运行时才炸：

```java
Object day = LocalDate.parse("2027-03-09");
synchronized (day) { ... }
// IdentityException: Cannot synchronize on an instance of
// value class java.time.LocalDate
```

为什么非要禁掉？因为你原来那把锁本来就没锁住。

LocalDate.parse 两次得到的两个日期，equals 相等，却是两个不同对象。线程 A 锁第一个，线程 B 锁第二个，两个锁互不干涉，同一天的两笔预订就这么并发进去了。值类把身份拿掉后，这种「以为锁住了其实没锁」的写法再也藏不住，直接摊开成异常。

WeakHashMap 是同一个逻辑。它靠键对象的生死决定条目去留，值对象没有独立生死，于是 put 也抛 IdentityException。

![值对象取消身份后，三条依赖身份的代码路径如何失败](/imgs/202612/2026-12-19-jdk28-value-objects-identity-infographic-1.jpg)

顺带记一个实测细节：预览下调用 System.identityHashCode(localDate)，它没有抛异常，正常返回了一个数。JEP 把通过 identityHashCode 泄露值对象数据列为要留意的风险，但当前 EA 里这个调用还能跑通。别想当然以为所有身份操作都统一报错。

## 谁现在就该动手

看到这里你可能会问：我又不做预览发布，这事跟我有关系吗？

分两种情况。

只写业务代码、生产不开预览，短期确实没事。但值得现在就把 == 比装箱数和日期、synchronized 一个传进来的值这类写法搜一遍。它们本来就是隐患，预览只是把它们照出来。

如果你是库或框架作者，事情急一点。你的用户可能自己打开预览，传进来的 Integer、LocalDate 在你内部失去了身份。

JavaFX 团队今年八月就踩过：他们自己没用值对象，但给应用传进来的对象建弱引用，预览一开测试就红。Brian Goetz 的回应是，给值建弱引用至少有几种说得通的含义，目前没一种明显正确，所以干脆直接失败。

还有一句得说清楚：性能不是这次的卖点。有人把解析库里的 record 改成值类，跑下来从 6.4 秒变成 7.2 秒，反而慢了。JEP 负责人 Dan Smith 的原话是，值对象的性能「不会在所有场景下都严格更好」。别冲着更快去改。

## 三条现在就能做的自查

回到开头那把日期锁。你有三个动作可以马上做。

第一，装箱数和日期的比较一律用 equals。== 在预览下按值比，看着更顺手，但它和 equals 的语义差别还在，混用迟早出事。

第二，永远别锁一个不是你专门为锁创建的对象。要锁就用私有的 final Object，或者每个键配一把自己的锁，别拿业务值当锁。

第三，别拿装箱数或 java.time 类型当 WeakHashMap 的键。要缓存就用带容量上限或过期时间的普通 Map。

值得补一句：值对象离生产还远。它是预览特性，目标 JDK 28 要等到 2027 年 3 月才正式发布，EA 构建里随时可能改。真正值得现在做的，是借这次机会把代码里那些「靠对象身份占位」的写法找出来——它们今天就是 bug，只是安静一点。

值对象正式落地前，你手头最该做的是哪件？工具链不会等你。先把 synchronized 后面的变量看一眼，比什么都实在。

---

## 参考资料
1. JEP 401: Value Objects (Preview)：https://openjdk.org/jeps/401
2. JDK 28 Early-Access Builds（build 29，2026-12-17）：https://jdk.java.net/28/
3. JDK 28 Release Notes：https://jdk.java.net/28/release-notes
4. Java 28 Features: JDK 28 Freezes 12 JEPs，Dmitry Protsenko：https://protsenko.dev/java-28-features
5. JDK 28 Value Classes Heads-up，OpenJDK Quality Outreach：https://inside.java/2026/12/08/quality-heads-up/
