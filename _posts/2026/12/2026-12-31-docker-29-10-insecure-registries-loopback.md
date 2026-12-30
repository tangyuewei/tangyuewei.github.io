---
title: Docker 显式配私库，本地仓库断了
author: 唐悦玮
date: 2026-12-31 10:41:00 +0800
categories: [工程实践]
tags: [Docker, 容器镜像, insecure-registries, 升级踩坑, 云原生]
pin: false
comments: true
keyword: Docker 29.10, insecure-registries, 本地仓库, 回环地址, containerd, 升级踩坑
---

> **摘要**：本地 HTTP 仓库突然报 HTTPS 错误：Docker 29.10 起显式配置 insecure-registries 会取消回环默认放行。五组对照实测定位根因，给出诊断命令与三种修法。

## 报错从哪冒出来的

CI 里一条跑了半年的命令突然失败：

```
Error response from daemon: failed to resolve reference
"127.0.0.1:5000/probe/hello:latest": failed to do request:
Head "https://127.0.0.1:5000/v2/probe/hello/manifests/latest":
http: server gave HTTP response to HTTPS client
```

（报错按窄屏折行，原文未改。）

你没动本地仓库，也没改这条命令。改动只是把 Docker Engine 升到 29.10.x，而 `daemon.json` 里早先为了公司内网私库加了一行 `insecure-registries`。

本地回环地址，为什么 Docker 非要走 HTTPS？根因在 29.10.0：`127.0.0.0/8` 和 `::1/128` 只在**完全没配置** `insecure-registries` 时才自动放行。你显式写了任何一个地址，回环的默认豁免就没了。

连空数组 `[]` 也算显式配置。这份豁免一消失，回环仓库就按 HTTPS 访问。

那为什么以前一直没事？29.9.2 之前，引擎无条件把两个回环网段追加到列表末尾，配置别的私库只是多加一条，不是替换默认。

## 五组实测定位触发条件

我用 `docker:29.9.2-dind` 和 `docker:29.10.1-dind` 各起独立守护进程，在守护进程内部跑一个监听 `127.0.0.1:5000` 的 `registry:2`，再推、拉同一个 `hello-world` 镜像。

| 引擎与 daemon.json | InsecureRegistryCIDRs | push / pull |
| --- | --- | --- |
| 29.9.2 + 外部私库 | 127.0.0.0/8, ::1/128 | 成功 |
| 29.10.1 + 外部私库 | null | 报 HTTPS 错误 |
| 29.10.1 + 省略键 | 127.0.0.0/8, ::1/128 | 成功 |
| 29.10.1 + `[]` | null | 报 HTTPS 错误 |
| 29.10.1 + 显式 127.0.0.1:5000 | null | 成功 |

有两处容易看漏。第一，29.10.1 显式补上 `127.0.0.1:5000` 时，`InsecureRegistryCIDRs` 仍是 `null`，但 `IndexConfigs` 里多出 `127.0.0.1:5000` 且 `Secure: false`。

只盯前一个字段会误判。空数组 `[]` 到底算没配还是全关？在 29.9 里等于没配，到 29.10 成了关掉所有默认不安全仓库的开关。

等等，这样不会有问题吗？如果 CI 脚本里还跑着 `localhost:5000`，而现有配置不为它开白名单，升级当天就会卡在推送那一步。

![Docker 29.9.2 与 29.10.1 回环仓库判定路径对照](/imgs/202612/2026-12-31-docker-29-10-insecure-registries-loopback-diagram-1.png)

## 源码改了两处

PR #53868 的改动不大，但两处配合才解释得通上面全部现象。

第一处在 `daemon/pkg/registry/config.go` 的 `loadInsecureRegistries`。旧版无条件追加 `::1/128` 和 `127.0.0.0/8`；新版收进 `if registries == nil`。

注释写明只在未配置时设默认值，空切片用来关闭默认。这里藏着一个 Go 的细节：JSON 里写 `"insecure-registries": []`，解码得到非 nil 空切片，和省略键得到的 `nil` 不是一回事。

命令行 `--insecure-registry` 不接受空值，想彻底关掉默认回环放行，只能在 `daemon.json` 里写 `[]`。

那 containerd 这边会不会又偷偷走回 HTTP？第二处 `daemon/hosts.go` 正是堵这个口子：containerd 镜像存储会按主机名或回环 IP 隐式回退 HTTP。

PR 在 `configureRegistryHosts` 里补了判断，Docker 判定为安全仓库时把 `DefaultScheme` 显式设为 `https`。

默认值从永远兜底改成显式接管。你原来写的那条内网私库配置，顺带把回环的默认行为一起接管了。

## 怎么确认与修复

先在出问题的机器上查最终生效的配置：

```
$ docker info --format '{{json .RegistryConfig}}'
```

看两个字段：`InsecureRegistryCIDRs` 里有没有 `127.0.0.0/8`，以及 `IndexConfigs` 里目标仓库的 `Secure` 是不是 `false`。两处都找不到回环地址，就对上了这次变更。

怎么修，代价有多大？三条路可以选：

1. 把本地仓库补进现有列表，例如 `{"insecure-registries":["reg.example.internal:5000","127.0.0.1:5000"]}`。改动最小，代价是以后每多一个本地 HTTP 仓库都要手工补。
2. 给本地仓库配可信 TLS 证书，放进 `/etc/docker/certs.d/<host>/`。一劳永逸，但要维护证书签发与轮换。
3. 确实只想放行内网私库、不想要回环豁免，就保留原配置或显式写 `[]`，这是 29.10 才真正生效的收紧策略。

还有一种容易误诊的情况：如果 `daemon.json` 里压根没有 `insecure-registries`，回环仍默认不安全。那报 HTTPS 错误就是另一回事，得查仓库是不是只监听了 TLS 端口。

![自查清单：定位回环私库放行失效](/imgs/202612/2026-12-31-docker-29-10-insecure-registries-loopback-infographic-1.jpg)

## 回顾总结

这次升级给出的结论很具体：

- `insecure-registries` 从 29.10.0 起不再追加默认回环网段，显式配置即接管全部策略。
- 空数组 `[]` 现在能真正关掉所有默认不安全仓库，不能再当成没写。
- 排查要同时看 `InsecureRegistryCIDRs` 和 `IndexConfigs`，显式主机条目不会出现在前者里。

如果你们的 CI 里跑着本地 registry，升到 29.10.x 之前先按上面的命令过一遍配置，比重跑失败流水线省事得多。

## 参考资料

1. [moby/moby PR #53868: daemon: do not append defaults if insecure-registries are configured](https://github.com/moby/moby/pull/53868)
2. [Docker Engine v29.10.0 release notes](https://github.com/moby/moby/discussions/54208)
3. [Docker Engine 29 release notes](https://docs.docker.com/engine/release-notes/29.md)
