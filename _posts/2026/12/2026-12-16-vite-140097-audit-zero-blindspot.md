---
title: "Vite 补丁一个月，audit 还报零"
author: 唐悦玮
date: 2026-12-16 09:50:00 +0800
categories: [安全, 工程实践]
tags: [Vite, CVE-2026-140097, npm audit, 开发服务器, 漏洞复现]
pin: false
comments: true
keyword: Vite 7.3.7, CVE-2026-140097, GHSA-p4f5-76q4-ffq7, npm audit, 虚拟模块注入
---

> **摘要**：Vite 开发服务器的远程代码执行漏洞，补丁 11 月发了，12 月遭在野利用。npm audit 对受影响版本照样报零。我在本地复现 7.3.7 的读取，用 7.3.8 验证修复，文末给出排查清单。

## 一条请求，把项目外的文件读了出来

你在本机起了一个 Vite 开发服务器，为了方便手机调试，加了 `--host`。管理员把一份密钥放在项目目录外面，比如 `/tmp/decoy-secret.txt`。

你先试探一下能不能直接读：

```
GET /@fs/private/tmp/decoy-secret.txt  →  403 Restricted
```

Vite 挡住了，说这个路径不在允许列表里。到这儿都正常。

那攻击者是怎么读到的？他发的不是这条请求。他把一段代码塞进请求路径，Vite 生成的一个虚拟模块就把这段代码当成了自己的代码。你再发一次同样的读取：

```
GET /@fs/private/tmp/decoy-secret.txt  →  200
CANARY-SECRET-not-valid-js
```

文件出来了。你大概会想：我明明配了 `server.fs` 白名单啊？

白名单还在。这次读取被塞进了模块图，而模块引用的文件，Vite 是放行的。这就是 CVE-2026-140097，CVSS 9.1。

## npm audit 报零，但这事是真的

这里有个更绕的地方。我装了受影响的 7.3.7，跑了一遍 `npm audit`：

```
added 13 packages
found 0 vulnerabilities
```

零漏洞。我一开始也以为是没装上，又 `npm ls vite` 确认了一遍，确实是 7.3.7。

你把补丁升到 7.3.8，再跑一次 audit，还是零。也就是说，你没法靠 audit 判断自己在不在射程内。

为什么会这样？Vite 11 月 9 日就发了修复版本，公告 11 月 10 日上线，CVE 编号 11 月 30 日才进 NVD。CISA 到 12 月 11 日把它列进已知利用漏洞目录，联邦机构 12 月 14 日前必须修完。

audit 的数据库跟不上这个节奏，不奇怪。该记住的是那句老话的反面：audit 报零，不等于没有漏洞，只等于这个漏洞还没进它的库。我把 7.3.7 和 7.3.8 都跑了一遍 audit，两次都是零。

## 反引号没转义，请求就变成了代码

那攻击者到底塞了什么？得从 Vite 的两个虚拟模块说起。

客户端 import Node 内置模块时，Vite 不报错，而是给一个桩模块，叫 `__vite-browser-external:<suffix>`。

缺一个可选依赖时，给的是 `__vite-optional-peer-dep:<suffix>`。

`suffix` 从哪来？它直接来自请求 URL。Vite 把它拼进模板字符串时没转义。看一眼修复前的代码就明白：

```js
throw new Error(`Module "${id}" has been externalized...`)
```

`id` 是请求带进来的。里面放一个反引号，就把模板字符串闭合了；跟一个换行，后面就变成新的语句。于是请求内容成了模块顶层的代码。

![虚拟模块注入如何把请求变成可执行代码](/imgs/202612/2026-12-16-vite-140097-audit-zero-blindspot-diagram-1.png)

拿到代码执行，能干的事就不止读文件了。Vite 处理 `import.meta.glob` 和 `new Worker` 时，会用 `new Function` 解析参数。

它屏蔽了 `process`、`require` 这些名字，但官方公告明说这不是安全边界。用 `globalThis.process.getBuiltinModule` 就能绕过去，拿到 `node:child_process`。

所以这个漏洞从读文件升级成了在开发者机器上执行命令。前提只有一个：开发服务器暴露到了网络上。绑定在 localhost 的默认配置不受影响，生产环境的静态构建也不受影响。

## 本地复现：403 是怎么变成 200 的

我把官方公告里的 PoC 跑了一遍，环境是本机 Node 22.23.4。

第一步，放一个诱饵文件到项目目录外，内容是 `CANARY-SECRET-not-valid-js`。直接请求，403。

第二步，发注入请求。关键是把后缀里的换行和空格做百分号编码，否则 URL 里带控制字符，客户端直接拒绝发送：

```
GET /@id/__vite-browser-external:`);}});
import '/@fs/private/tmp/decoy-secret.txt';
var z=new Proxy({}, {get(_, key) {throw new Error(`?import
```

同一串 payload 打到两个版本上，生成的模块不一样。7.3.7 返回的模块里多了一行：

```
import "/@fs/private/tmp/decoy-secret.txt?import";
```

第三步，去掉 `?import` 再请求那个路径，返回的正是诱饵内容，HTTP 200。

我换 7.3.8 重跑同一串 payload，生成的模块变了样：

```js
const path = "`);}});\nimport '/@fs/private/tmp/...";
throw new Error(`Module "${path}" ...`);
```

后缀被当成字符串存进变量，反引号不再闭合模板。再请求那个文件，还是 403。

Vite 6 和 7 的修复很轻：把 id 过一遍 `JSON.stringify`，再放进模板。引号、反斜杠、换行全被转义，后缀只能当数据。Vite 8 的那段代码编进了 Rolldown 的二进制，修在依赖里，升级 Vite 版本即可。

## 排查清单：别只盯着 npm audit

在野利用已经不是理论。Unit 42 12 月 10 日报告，有人用这个漏洞装 Havoc 木马，载荷藏在伪装成电池化学数据的表格里。

VulnCheck 说攻击来自 700 多个 IP，目标包括 Claude Code、Codex、Gemini CLI 的登录凭据。Lupovis 在 12 月 12 日七小时内看到三个不同的植入版本。

那先查什么？照这个顺序走一遍：

| 要做的 | 怎么查 / 怎么做 |
| --- | --- |
| 找版本 | `npm ls vite vite-plus --all`，也查 pnpm、yarn 的锁文件 |
| 找暴露面 | 搜 `--host`、`server.host`、`0.0.0.0`，以及反向代理 |
| 升级 | 升到 6.4.6 / 7.3.8 / 8.1.7 / 8.2.6 / 8.3.7 |
| 兜底 | 暴露过的机器，轮换它能读到的所有密钥 |

![Vite 开发服务器排查与升级清单](/imgs/202612/2026-12-16-vite-140097-audit-zero-blindspot-infographic-1.jpg)

有个坑得单独说。官方公告和 NVD 都把 8.2.5 写成 8.2 线的修复版本，但 npm 上根本没有 8.2.5，registry 从 8.2.4 直接跳到 8.2.6。你按公告去装 8.2.5，只会装不上。装 8.2.6。

还有一条更省事的判断：官方只修到 6.4.6，4.x 和 5.x 至今没有发布修补版本，只能升大版本。项目要是锁在这些版本上，先把 `--host` 去掉，比什么都快。

说回开头那次 403。它挡住的是直接请求，挡不住被注入进模块图的请求。白名单判断的是路径在不在允许列表，不是这段代码该不该被执行。把开发服务器收回到 localhost，再谈升级，顺序别反了。

## 参考资料

- [GitHub 官方安全公告 GHSA-p4f5-76q4-ffq7](https://github.com/vitejs/vite/security/advisories/GHSA-p4f5-76q4-ffq7)
- [NVD: CVE-2026-140097](https://nvd.nist.gov/vuln/detail/CVE-2026-140097)
- [Corgea 技术分析与时间线](https://corgea.com/research/cve-2026-140097-vite-dev-server-virtual-module-injection-exploited-december-2026)
- [Unit 42: 在野利用报告](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-10-in-the-wild-exploitation-of-CVE-2026-140097.txt)
- [SyntaxRadar: npm audit 对受影响版本报零](https://syntaxradar.com/radar/vite-cve-2026-140097-npm-audit-misses)
