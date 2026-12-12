---
title: Spring Boot 4.2 前缀丢了
author: 唐悦玮
date: 2026-12-12 14:14:42 +0800
categories: [Java, 工程实践]
tags: [SpringBoot4, 反向代理, Forwarded头, 升级迁移, Java]
pin: false
comments: true
keyword: Spring Boot 4.2, X-Forwarded-Prefix, server.request.header.forwarded.use-prefix, 前缀丢失, 升级踩坑
---

> **摘要**：升级 Spring Boot 4.2 后，反代传来的 X-Forwarded-Prefix 默认被忽略，生成的链接丢掉 /app 前缀。本地用 4.1.3 与 4.2.0 对照实测，给出恢复配置，以及两个启动失败的属性组合。

服务挂在反代的 `/app` 下，页面里生成的链接却指向根路径。点进去是 404，日志里一行异常都没有。

升级到 Spring Boot 4.2 之后，这种事不需要你改一行代码就会发生。根因是一个默认值：4.2 不再默认读取 `X-Forwarded-Prefix`。

恢复的办法是显式打开它，但要注意，在 Tomcat 上配错位置会让应用直接起不来。下面是本地对照实测。

## 先看同一条请求的两个结果

做法很笨但有效：同一个 Controller 打成两个 jar，一个用 4.1.3，一个用 4.2.0，Java 25，内置 Tomcat。

接口返回三样东西：请求上下文路径、请求 URL、以及用 `ServletUriComponentsBuilder` 生成的链接。

请求带上反代会发的四个头：

```bash
curl -H 'X-Forwarded-Host: shop.example.com' \
     -H 'X-Forwarded-Proto: https' \
     -H 'X-Forwarded-Port: 443' \
     -H 'X-Forwarded-Prefix: /app' \
     http://127.0.0.1:18080/probe
```

| 版本与配置 | contextPath | 生成的链接 |
| --- | --- | --- |
| 4.1.3，旧属性 framework | `/app` | `https://shop.example.com/app/next` |
| 4.2.0，未开启转发处理 | 空 | `http://127.0.0.1:18080/next` |
| 4.2.0，新属性 framework | 空 | `https://shop.example.com/next` |
| 4.2.0，framework + use-prefix | `/app` | `https://shop.example.com/app/next` |

第三行是关键。Host 和 Proto 都生效了，URL 已经变成 `https://shop.example.com`，只有前缀不见了。

丢的到底是哪一步？往下看。

![同一个请求头在 4.1.3、4.2.0 和恢复配置下的三种链接结果](/imgs/202612/2026-12-12-spring-boot-4-2-forwarded-prefix-lost-diagram-1.png)

## 前缀为什么没了

4.2 把代理头属性挪到了 `server.request.header.forwarded.*` 下面。

旧的 `server.forward-headers-strategy` 换成了 `strategy`，取值从 `native` 改成 `web-server`。

另外还有 `framework` 和 `none`。

新属性多了一个 `use-prefix`，默认是 false。第 3 行就是这个默认值的结果：过滤器认了域名和协议，却把 `X-Forwarded-Prefix` 丢在一边。

那 4.1 为什么没事？4.1 的 framework 策略会把前缀叠进 `contextPath`，实测拿到的是 `/app`。

`ServletUriComponentsBuilder` 从 `contextPath` 拼链接，前缀自然就带上了。

4.2 少掉这一段以后，链接、重定向的 Location、静态资源路径都从应用根开始算。

浏览器拿到 `/next`，在反代上就成了 `https://shop.example.com/next`。

真正能访问的只有 `/app/next`。

这类故障不抛异常、不改状态码，只在用户点击的时候暴露出来。

## 恢复配置，以及两个启动陷阱

把前缀处理显式打开，配置是这样：

```yaml
server:
  request:
    header:
      forwarded:
        strategy: framework
        use-prefix: true
```

加一行 `use-prefix` 就够了吗？不够。容器和属性都有边界，我试出来两个直接启动失败的组合。

| 组合 | 启动结果 |
| --- | --- |
| 新旧 strategy 属性同时配置 | 失败：两个属性互斥 |
| web-server + use-prefix（Tomcat） | 失败：Tomcat 不支持前缀头 |

第一种情况的报错明确列出了互斥项：`server.forward-headers-strategy` 和 `server.request.header.forwarded.strategy`。

这两个属性不能同时出现。配置中心里残留旧键，再在 `application.yml` 加新键，正好踩中。

第二种情况的根因在容器层，报错原文如下：

```text
Tomcat does not support RFC 7239 or 'prefix' forwarded header
```


Jetty 也不支持 `use-prefix`。要用前缀，走 `framework` 策略，让 Spring 的过滤器处理。

还有一条容易漏：边缘代理必须清掉客户端伪造的转发头，否则你等于把生成外部链接的依据交给了请求方。

## 升级前怎么验

为什么本地跑不出这个问题？直连 18080 端口时根本没有 `X-Forwarded-*` 头。属性能观测到的输入是空的，前缀自然不会丢，也从来没被测过。

所以验证要模拟反代，而不是只跑单测。我建议按这个顺序做：

第一，抓一条线上请求，确认边缘代理发的是 `X-Forwarded-*` 还是 RFC 7239 的 `Forwarded`，两者在 4.2 里要二选一。

第二，拿预发环境跑一次带头的 curl，检查生成的绝对链接和 `Location`，看前缀在不在。

第三，搜一遍配置中心和配置类，旧属性删干净再写新的，别让两个 strategy 同时存在。

同一批发布里还有几个静默变化值得排期核对：Tomcat 的相对重定向默认打开、Redis 主从模式下 `database` 属性开始生效。

`spring-boot-starter-amqp` 也换成了新的 starter。

这几项我没有本地复现，只列出来当作检查项。

![前缀要声明、属性别混用、容器有边界](/imgs/202612/2026-12-12-spring-boot-4-2-forwarded-prefix-lost-infographic-1.jpg)

## 回顾：不报错的变化最难查

这次升级改的不是 API，是默认值。代码照编译，服务照启动，只有生成的链接少了一段。

`X-Forwarded-Prefix` 这件事上，4.1 默认替你接着，4.2 要你自己声明。要么加 `use-prefix: true`，要么接受链接从根路径生成，不能靠猜。

升级验证该验什么？编译通过和单测通过说明不了代理头的行为，得把那条带 `X-Forwarded-*` 的请求真的打进去，看它吐出来的链接。

## 参考资料

1. [Spring Boot 4.2.0 available now](https://spring.io/blog/2026/11/19/spring-boot-4-2-0-available-now)
2. [Spring Boot 4.2 Release Notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Release-Notes)
3. [Preserve X-Forwarded-Prefix handling when upgrading to Spring Boot 4.2](https://codegenomeproject.org/recipes/io.moderne.java.spring.boot4.PreserveForwardedPrefix_4_2)
