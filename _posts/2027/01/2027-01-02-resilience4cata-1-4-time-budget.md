---
title: Java 重试的耗时上限，编译器说了算
author: 唐悦玮
date: 2027-01-02 10:46:15 +0800
categories: [Java]
tags: [Java, resilience4cata, 重试, 超时预算, 编译期校验]
pin: false
comments: true
keyword: Java, resilience4cata, TimeBudget, 重试, 超时, 注解处理器
---

> **摘要**：重试三次、每次超时一秒，加上退避等待最坏 3.6 秒。resilience4cata 1.4.0 用 @TimeBudget 在编译期算清上限，注解和配置两次校验，超了直接拦下，不等线上告警。

你给一个外部报价接口加了三层保护：重试三次、每次超时一秒、调用方只肯等三秒。配置看着挺稳妥。真跑起来，最坏一次要等 3.6 秒，比调用方的耐心多出 600 毫秒。

这笔账以前得靠人算，或者等线上告警才回头翻注解。resilience4cata 1.4.0 在 2027 年 1 月 1 日加进 `@TimeBudget`，编译期就把最坏耗时逐项加好，超了直接中断构建。

我在本机用 Maven 3.8.1 和 JDK 25 跑了四组对照，把报错原文和边界一起贴出来。

## 三秒预算怎么算出三点六秒

先看这段看着没毛病的接口声明。

```java
public interface QuoteApi {
    @TimeBudget("3s")
    @Retry(maxAttempts = 3, delay = "200ms")
    @Timeout("1s")
    String quote(String symbol);
}
```

`@Timeout("1s")` 管的是单次尝试，三次最多 3 秒。重试之间的等待按指数退避加全抖动，两次间隔的上限分别是 200ms 和 400ms。

合起来 3 × 1s + 200ms + 400ms = 3.6s。

等一下，退避带随机抖动，实际等待通常更短，凭什么按最大值算？因为预算要证明的是「绝不会超过」，抖动只能让实际值变小，不能拿来当上限。

那把超时降到 800ms 呢？3 × 800ms + 200ms + 400ms 正好 3s，压着预算线，编译通过。这个例子就来自官方策略文档，我本地编译的结果和文档一致。

## 编译不过时，报错把每一项列出来

把 `@Timeout` 改回 `"1s"`，`mvn compile` 直接失败，错误码 `R4C-BUD-001`。

```text
[R4C-BUD-001] quote has @TimeBudget("3s"), but ... a call can take 3.6s:
    the method: no bound of its own
    Timeout: at most 1s = 1s
    Retry: 3 attempts × 1s + waits 200ms + 400ms = 3.6s
```

报错从方法本身往外一层层列，每一项算式都摊开，不用你去猜哪层超了。

我第一次看到时反而有点不适应：错误在编译期就拦住了，根本没机会进测试环境。

生成的 `QuoteApi$Resilient.java` 里，构造函数还调用 `WorstCase.check`，第二个参数就是 3 秒对应的 `3000000000L` 纳秒。这说明它不止查注解。

这不等于把参数写死在注解里了吗？不是。编译期用注解值和没写的属性的内置默认值算一遍；实例创建时，再用配置解析后的实际值算一遍。两条路径都守着同一条预算。

## 漏了超时，连编译都过不去

我把 `@Timeout` 整行删掉，只留 `@TimeBudget("3s")` 和 `@Retry`，得到 `R4C-BUD-002`：

```text
[R4C-BUD-002] quote has @TimeBudget("3s"), but nothing bounds a call:
    the method: no bound of its own
    Retry: 3 attempts × no bound + waits 200ms + 400ms = no bound
```

没有超时，只是少一层保护，为什么连编译都不让过？因为预算是一句硬承诺。

没有东西给单次尝试封顶，重试理论上能无限拉长，编译器没法证明三秒成立，索性拒绝生成。

![编译期与实例创建期的两道时间预算校验](/imgs/202701/2027-01-02-resilience4cata-1-4-time-budget-diagram-1.png)

那加上 `@TimeBudget` 就万事大吉了？还有三个口径要记牢：fallback 自己的执行时间不算在内；超时触发晚到（最多约两个定时器 tick）不算。

同步代码要是忽略中断，预算也拦不住。

另外，返回 `Flux` 的方法不能用 `@TimeBudget`（`R4C-BUD-003`），它的超时按每个元素重启，总耗时没有单一上限。

## 想靠配置文件偷偷放宽，也会在启动时被拦

编译期查注解，那只管得住代码仓库。线上急的时候，运维改一行配置就能把超时放开吧？我在 `resilience4cata.properties` 里加了这一行：

```properties
instances."com.example.QuoteApi#quote(java.lang.String)"\
.timeout.value=1s
```

程序用 `ResilienceConfig.load()` 加载配置，再调 `Resilient.of(QuoteApi.class, impl, registry)`，还没发任何请求就抛了 `R4C-REG-010`：

```text
[R4C-REG-010] ... has @TimeBudget("3s"),
but with its policies as configured a call can take 3.6s:
    Timeout: at most 1s = 1s
    Retry: 3 attempts × 1s + waits 200ms + 400ms = 3.6s
```

两次检查算出的是同一个 3.6s。

这里我踩了个小坑：第一次跑完输出 `ok-AAPL`，差点以为配置不生效。

回头才发现改完 properties 没重新执行 `mvn compile`，文件没拷进 `target/classes`。补上一次编译，报错如约出现。

既然注解和配置都查，调用时是不是又多了一次算账？没有。`WorstCase.check` 只在生成的构造函数里跑一次，调用路径仍是直线代码。

1.4.0 这一批新特性也都默认关着，不打开就不付代价。

## 什么时候该把预算交给编译器

![时间预算上线前的四条核对要点](/imgs/202701/2027-01-02-resilience4cata-1-4-time-budget-infographic-2.jpg)

对调用方给了明确 SLA 的接口，比如企业工单系统的外部审批回调、报表服务里的第三方数据拉取，这套校验很实在。

预算写进接口声明，谁调高重试次数或超时，构建先拦一下。

它的边界也得说清。`@TimeBudget` 算的是策略允许的最坏耗时，不是业务代码的实际耗时。

`@Timeout(total = "3s")` 才是给整次调用（含重试和等待）再加一道总闸门，1.4.0 才引入，且不支持 `Mono` 和 `Flux`。

老项目满是 Resilience4j 的运行时装饰器，能直接换吗？换不了。

resilience4cata 用注解处理器生成 `QuoteApi$Resilient` 子类，构建链要多配 `annotationProcessorPaths`，运行时不再套代理。

好在 1.x 内部保持兼容，1.3.0 生成的代码在 1.4.0 上照常跑，可以新接口先试。

回过头看，3.6 秒这个数并不难算，难的是每次改注解、改配置时都有人愿意重新算一遍。把这笔账交给编译器，省的是那次「以为三秒其实三点六秒」的线上排查。

你可以先从一条对超时最敏感的接口开始，给 `@TimeBudget` 配一个刚好压线的 `@Timeout`，看看构建会不会替你把关。

## 参考资料

1. [resilience4cata v1.4.0 Release Notes](https://github.com/fabiangftech/resilience4cata/releases/tag/v1.4.0)
2. [Policies · Time budget](https://resilience4cata.dev/en/policies/README.md#time-budget)
3. [Error codes · R4C-BUD / R4C-REG](https://resilience4cata.dev/en/errors.md)
4. [Configuration guide](https://resilience4cata.dev/en/guides/configuration.md)
