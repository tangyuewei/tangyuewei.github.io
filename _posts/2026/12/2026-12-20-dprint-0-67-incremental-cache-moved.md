---
title: "dprint 升级后，缓存文件不见了"
author: 唐悦玮
date: 2026-12-20 07:25:42 +0800
categories: [工程实践]
tags: [dprint, 增量缓存, 工具链, 升级踩坑]
pin: false
comments: true
keyword: dprint, 增量缓存, node_modules, 二进制缓存, dprint 0.66, 升级踩坑, DPRINT_NODE_MODULES_CACHE
---

> **摘要**：升级 dprint 到 0.66 后，增量缓存从家目录搬进 node_modules，格式从 JSON 换成二进制。我用 0.64.3 和 0.67.1 实测，给出缓存落点、切回旧位置的开关，以及升级前要核对的三处配置。

升级 dprint 到 0.66 之后，`dprint check` 明显快了。可如果你写过脚本读它的增量缓存，从那天起脚本会突然找不到文件。缓存没被删，只是搬了家，还换了格式。

我拿 0.64.3 和 0.67.1 各跑了一遍，把落点和格式都对照出来。结论先给你：缓存从家目录挪进项目的 `node_modules/.cache/dprint`，一个环境变量能切回旧位置。

那这事跟你有什么关系？只要你的 CI 清缓存、写过格式化脚本，或者升级后发现第一次格式化特别慢，就绕不开它。

## 缓存到底搬去了哪

旧版把缓存放在用户目录。macOS 上我实测 0.64.3 写到这里：

```
~/Library/Caches/dprint/cache/incremental/10253046827921835124
```

文件名是一串纯数字。打开来是 JSON，能直接读懂：

```json
{"pluginsHash":5645892668854812786,"fileHashes":[4527661657671844368]}
```

新版换了地方。0.67.1 在项目里建出 `node_modules` 后，缓存落在：

```
node_modules/.cache/dprint/incremental-17241709254077376921-v2-stats
```

那串数字是什么？它是配置目录相对于 `node_modules` 的路径哈希。官方这么设计，是为了让 monorepo 里每份配置各存一份，目录搬到别的机器上名字也不变。

那如果项目里根本没有 `node_modules`？我删掉那个目录又跑一次，dprint 没报错，悄悄退回旧位置。同一套配置，两个项目可能落在两个地方，这是最容易踩的。

![dprint 两个版本的缓存落点对照](/imgs/202612/2026-12-20-dprint-0-67-incremental-cache-moved-diagram-1.png)

## 格式为什么从 JSON 变成二进制

新版那个文件只有 32 字节，用 xxd 打开是一堆字节，不再是 JSON。

为什么要改？官方在 PR #1473 里给了理由：二进制更小、读得更快，还避开 JSON 的一个隐患——哈希值超过 2^53 时，JS 工具读会丢精度。

同一份数据要得到同样的字节，所以文件哈希先排过序；格式版本号写进文件名，不同版本互不误读；长度不对的文件记一条告警，当成没缓存。

那格式版本为什么要写进文件名？因为 `-v2-stats` 里的 v2 就是格式号。官方 PR 写的是 `-v1`，我实测 0.67.1 已经到了 v2。代价是升级后旧缓存一律不读，每个项目都会全量格式化一次。

旧的 JSON 文件不会自动消失，官方留到 `dprint clear-cache` 才清。所以你会在家目录同时看到老 JSON 和新二进制，别以为升级失败了。

## 一个开关切回旧位置

如果你的 CI 把 `node_modules` 整个忽略，或者清理脚本只认家目录那个路径，缓存搬家会让增量效果失效。

不想跟着搬，设这个环境变量：

```bash
DPRINT_NODE_MODULES_CACHE=0 dprint fmt
```

我实测设了之后，缓存重新写回家目录，文件名变成 `17034691391840528889-v2-stats`。

那设了之后格式会变回 JSON 吗？不会。这个开关只管位置，不管格式。

## 升级前核对这三件事

缓存变化只是 0.66 的一部分。同一版还动了几个会影响现有配置的地方。

`editor.trustedDomains` 改名成 `editor.autoDownloadDomains`。旧名字还能用，但两种名字的匹配规则都变了：以前写 `example.com` 会连子域一起匹配，现在只匹配精确主机，子域得写成 `*.example.com`。

还有别的坑吗？有。0.65 起，没显式写 `includes` 时，光靠插件 association 派生的路径不再覆盖 `.gitignore`。你原本指望被忽略的 `.env` 也格式化，升级后它可能就不动了。

`dprint upgrade` 也改成从 npm 下载，并且只装带 provenance 的版本。内网走私有 registry 的，提前确认这个源能不能通。

升级的收益也实打实。官方 0.66 的性能表里，macOS 热缓存格式化 5000 个文件从 66ms 降到 18ms，Windows 从 69ms 到 33ms。这些是官方中位数据，不是我测的。

![升级 dprint 前的三处核对](/imgs/202612/2026-12-20-dprint-0-67-incremental-cache-moved-infographic-1.jpg)

## 总结

缓存搬家本身不复杂，麻烦在它静默发生：check 照常通过，只是文件换了地方、换了格式。

如果你从没写过读缓存的脚本，这次变更对你几乎无感，唯一要留意的是升级后第一次全量格式化。

记住三条就够。缓存默认进 `node_modules/.cache/dprint`，没有 `node_modules` 就退回家目录；格式是二进制，版本写在文件名里；想留在旧位置，设 `DPRINT_NODE_MODULES_CACHE=0`。

升级完先跑一次 `dprint check`，看有没有平时被忽略的文件跳出来。有，就说明那几条 breaking change 碰到了你。

## 参考资料

- https://github.com/dprint/dprint/releases/tag/0.66.0
- https://github.com/dprint/dprint/pull/1473
- https://github.com/dprint/dprint/pull/1393
- https://dprint.dev/cli/
