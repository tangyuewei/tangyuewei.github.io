---
title: "嵌套事务后，Hibernate 连接丢了"
author: 唐悦玮
date: 2026-12-23 07:43:00 +0800
categories: [Java, 工程实践]
tags: [Spring Framework, Hibernate, 事务传播, SessionFactory, 升级踩坑]
pin: false
comments: true
keyword: Spring 7.1.1, Hibernate Session, SUPPORTS, REQUIRED, manualDisconnect, 事务挂起, 空指针
---

> **摘要**：Spring 7.1.0 里，SUPPORTS 套 REQUIRED 事务后，外层 Hibernate Session 查询就抛空指针。实测定位到 manualDisconnect，7.1.1、7.0.12 已修复。

你在维护一个从 Spring 6 升到 7 的服务，用的是 Spring 原生 Hibernate 集成，不是 JPA 的 EntityManager。

某天一个只读的工单统计接口开始抛空指针，堆栈最底下那行是 `StatementPreparerImpl.connection()` 返回了 null。

接口本身没改过。它先在 SUPPORTS 作用域里统计一次，中间调了写操作日志的方法，那个方法自己开了 REQUIRED 事务，回来再统计一次。第一次查询没问题，第二次直接炸。

我拿 spring-orm 7.0.11、7.0.12、7.1.0、7.1.1 四个版本跑同一段代码，结果很整齐：7.0.11 和 7.1.0 必炸，7.0.12 和 7.1.1 全过。

根因是挂起事务时一次多余的 `manualDisconnect()`，官方已在 12 月 17 日发版修掉。如果你也在用 `SessionFactory.getCurrentSession()`，先查依赖树里的 `spring-orm` 版本。

## 一个只读方法，怎么就空指针了

我把官方 issue 里的复现缩成一段最小代码。外层是 `PROPAGATION_SUPPORTS` 加只读，内层 `REQUIRED` 往 H2 内存库插一条工单记录，回到外层再数一次。

```java
outer.setPropagationBehavior(PROPAGATION_SUPPORTS);
outer.setReadOnly(true);
outer.executeWithoutResult(s -> {
    long before = openCases(sf);
    nested.executeWithoutResult(n ->
        sf.getCurrentSession().persist(new HelpdeskCase("CASE-4102")));
    long after = openCases(sf);   // 7.1.0 在这里抛 NPE
});
```

配套依赖是 Hibernate ORM 7.4.18.Final、H2 2.4.240、JDK 25。只换 `spring-orm` 的版本号，其余代码一字不动。

对照组把外层改成 `PROPAGATION_REQUIRED`，同样跑一遍。

| spring-orm | 外层 REQUIRED | 外层 SUPPORTS |
| --- | --- | --- |
| 7.0.11 | before=1, after=2 | NPE |
| 7.0.12 | before=1, after=2 | before=2, after=3 |
| 7.1.0 | before=1, after=2 | NPE |
| 7.1.1 | before=1, after=2 | before=2, after=3 |

报错原文是 `java.lang.NullPointerException: Cannot invoke "java.sql.Connection.prepareStatement(String, int, int)"`，因为 `StatementPreparerImpl.connection()` 返回了 null。

为什么外层换成 REQUIRED 就没事？内层 REQUIRED 直接加入外层事务，压根没有挂起和恢复这个动作。

![挂起与恢复路径对照](/imgs/202612/2026-12-23-spring-7-1-supports-nested-required-connection-diagram-1.png)

## 挂起事务时，谁把连接抹掉了

这条链子有三步，每一步都能在源码里对上。

Spring 7.0 起，`SpringSessionContext.currentSession()` 用 `sessionFactory.withOptions().connection(DataSourceUtils.getConnection(dataSource)).openSession()` 创建 Session。

连接是 Spring 传进去的，Hibernate 这边走的是 `LogicalConnectionProvidedImpl`。

内层 REQUIRED 启动前要挂起外层同步，`SpringSessionSynchronization.suspend()` 调了 `getJdbcCoordinator().getLogicalConnection().manualDisconnect()`。对 Provided 实现来说，这一下就是把内部连接字段置空。

内层提交后，`resume()` 只把 SessionHolder 重新绑回线程，没有调 `manualReconnect(...)`。Session 还在，连接没了，下一条查询自然拿到 null。

那 JDBC 连接本身被关闭了吗？没有。`DataSourceUtils` 的 `ConnectionSynchronization` 一直握着这条连接，恢复时照常重绑。

丢的只是 Session 对它的引用，不是数据库连接。这也是报错显得蹊跷的原因：连接池里连接好好的，Hibernate 却说自己没连接。

6.2 为什么没这个问题？6.2 的 `org.springframework.orm.hibernate5.SpringSessionContext` 直接用 `sessionFactory.openSession()`，连接由 Hibernate 自己管。

挂起时即使调了 `manualDisconnect()`，下一条语句 Hibernate 会重新向数据源要一条。升到 7.0 改成外部提供连接之后，这个自愈能力就没了。

## 官方删掉了哪两行

修复提交 `f1f34d4` 的标题是 `Remove manualDisconnect calls for SpringSessionContext alignment`。

改动落在 `SpringSessionSynchronization` 的 `suspend()` 和 `beforeCompletion()`，两处 `manualDisconnect()` 调用连同相关判断一起删掉。

提交说明写得很直白：这两处是为了宽松 JTA 环境下让 JBoss 的 `on_close` 释放模式生效，而 7.0 已经有 `SpringJtaSessionContext` 接手，留着不再有用。

同一次提交补了回归测试 `withSuspendedSession()`，跑的正是 SUPPORTS 里嵌独立事务、再回外层查 Session 的序列。

删掉挂起时的清理，会不会让连接泄漏？不会。连接由 `DataSourceUtils` 的同步机制负责持有和释放，Session 只是借用方，不需要自己再断一次。

修复进了 7.1.1 和 7.0.12，两个版本都在 12 月 17 日发布。

只升 Spring Boot 版本号就够了吗？不一定。这个改动在 `spring-orm`，Boot 通过依赖管理决定它的实际版本。

升完用 `mvn dependency:tree -Dincludes=org.springframework:spring-orm` 核对解析结果，别只看 pom 里的 Boot 号。

## 你的项目要不要紧

四个条件同时满足才会踩到：

- 代码里有 `SessionFactory.getCurrentSession()`，且 import 来自 `org.springframework.orm.jpa.hibernate`；
- 外层方法跑在 `SUPPORTS` 这类没有真实事务的作用域里（默认 `SYNCHRONIZATION_ALWAYS`）；
- 中间调了会新开事务的方法；
- 回到外层后还继续用这个 Session 查询。

走 JPA `EntityManager` 的应用不受这条路径影响，官方 issue 也只报了原生 Hibernate 集成。

![四步自查清单](/imgs/202612/2026-12-23-spring-7-1-supports-nested-required-connection-infographic-1.jpg)

一时升不了级，怎么绕？把外层 `SUPPORTS` 改成 `REQUIRED`，内层事务直接加入，不触发挂起；或者把写日志那一步挪到外层作用域结束之后。

代价也明显：外层变成真事务，只读方法也会占住数据库连接，高并发下得算这笔账。

## 这类坑怎么早点发现

把现象往前推一步，共性很清楚：挂起和恢复由 Spring 管，Session 里的连接引用由 Hibernate 管，两边各维护一份状态。

7.0 改了连接的来源，却没同步改挂起时的清理动作，于是「挂起—恢复」这条平时不常走的分支断了。

这类回归靠常规单测很难拦住，因为主路径全绿：外层有事务、内层加入、查询正常，只有「无事务的同步作用域 + 嵌套新事务 + 回到外层继续用」这一格会炸。

你可以直接补一条回归测试：按开头那段序列建一个 H2 内存库，跑一次 SUPPORTS 套 REQUIRED，断言第二次查询能返回值。

升级 `spring-orm` 前后各跑一遍，比翻 release notes 踏实。

回到开头那个空指针：它不是 Hibernate 连接池出了问题，而是 Spring 7.0 把 Session 改成外部提供连接后，挂起时一次 `manualDisconnect()` 抹掉了连接引用，恢复时没人接回去。

四个版本实测对齐了官方结论，7.0.11 与 7.1.0 必现，7.0.12 与 7.1.1 已修。你手上要做的只有两件事，核对 `spring-orm` 的实际版本，给 SUPPORTS 嵌套事务补一条回归测试。

## 参考资料

1. Spring Framework Issue #37693：<https://github.com/spring-projects/spring-framework/issues/37693>
2. 修复提交 f1f34d4：<https://github.com/spring-projects/spring-framework/commit/f1f34d4>
3. Spring Framework 7.1 Release Notes：<https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.1-Release-Notes>
4. 官方 issue 附带的复现仓库：<https://github.com/Voipfuture-GmbH/spring7-SpringSessionContext-PROPAGATION_SUPPORTS-bug>
