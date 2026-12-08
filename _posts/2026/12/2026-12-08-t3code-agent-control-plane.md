---
title: "t3code：把 Agent 收进控制台"
author: 唐悦玮
date: 2026-12-08 11:05:00 +0800
categories: [AI编程, 工程实践]
tags: [t3code, Coding Agent, Claude Code, 远程协作, 权限管理]
pin: false
comments: true
keyword: t3code, Agent 控制台, Claude Code, Codex, 远程控制, 权限模式, 开源工具, 控制平面
---

> **摘要**：t3code 把本机已登录的编程 Agent 收进一个控制台，桌面、网页和手机共享同一批线程。文章拆开四个场景：手机放行命令、并行 worktree、线程跨机迁移与 PR 盯梢，并交代权限边界。

你手上大概不止一个编程 Agent。Claude Code 跑着一个重构，Codex 在另一个终端改测试，OpenCode 还开着。

三个窗口，三套会话，谁卡在权限确认上，得等你想起来切过去看。

t3code 想把这些窗口收成一条列表。它自己不跑模型。

官方 FAQ 对是不是 harness 的回答是 No：harness 负责把 LLM 变成 Agent，t3code 驱动这些 Agent。

你机器上装好并登录的 Claude Code、Codex、OpenCode、Grok Build，都能被它接管。

那它到底靠什么把三个终端收成一条列表？

## 它管的不是模型，是执行现场

t3code 的定义写在 README 第一屏：The open-source control plane for coding agents。控制平面这个词用得准确。

官方架构文档把边界画得很死。执行留在拥有工作区的那台机器上，服务器进程掌握 provider 进程、终端、Git、checkpoint 和项目文件。

桌面、网页、手机只是客户端，通过认证 RPC 发指令。

![T3 Code 控制平面：执行留在主机，客户端通过认证 RPC 操作](/imgs/202612/2026-12-08-t3code-agent-control-plane-diagram-1.png)

手机遥控，代码会不会先传到 T3 的服务器上？

不会。FAQ 写明代码和 prompt 从你的机器直连所选厂商。

T3 Connect 用 Cloudflare tunnel 建链，中继只负责协调连接，不代理 HTTP 或 WebSocket 会话。

## 四个用得上的场景

下面这些场景按官方文档的操作入口和限制整理。本机没有登录的 Agent，所以没有把它写成亲测记录。

**工位开线程，手机按确认。**

![T3 Code 官方产品图（来源：t3code 仓库 README）：桌面线程列表与手机端审批卡片](/imgs/202612/2026-12-08-t3code-agent-control-plane-shot-1.png)

README 首屏那张官方图里，桌面跑着线程，手机弹出审批卡：Allow once、Allow session、Decline。

把重构留在工位机上跑，出门后靠这张卡放行命令，是它最直观的用法。

要注意默认值：新线程权限是 Full access，不会弹审批。想让手机这一步真拦住你，先把默认模式改成 Supervised 或 Auto。

配对码 10 分钟有效，30 天没用的设备要重新配对。

**并行任务各自待在 worktree。**

每条线程可以用独立 worktree，你同时开两条：一条修 flaky test，一条做依赖升级。

审 diff 时它只看本轮改动。想看相对基线的全量，得切到 branch comparison。提交、推送、开 PR 都在线程的 Git actions 里。

低于 Full access 时，内置 PR 工具推送若触发本地 Git hook，每次都会弹确认，没有始终允许这一项。

worktree 吃磁盘，记得开自动清理。

**没跑完的线程，搬到另一台机器。**

线程没跑完就下班，能搬走接着跑吗？能。

用 Continue on another machine，它连对话带未提交改动一起迁过去，那边在新 worktree 里接着跑。

限制写在文档里：线程必须 idle，目标分支不能有你这边缺少的提交。

`.env` 这类被忽略的文件不跟着走，超过 50 MB 要先 push。

Linked environments 还能让 agent 跨机委派任务，但它是 beta、单向、30 天不活跃就过期。

**让 agent 盯着 PR。**

你可以让 agent watch 一个 PR，服务器每 2 分钟轮询，检查失败、新评论、冲突或合并队列掉队时唤醒它。

连续 10 次纯评论唤醒或 8 次读取失败会自动停止。子 agent 不能 watch，得父线程来。

这个场景适合 PR 等 CI 的时间你人已经走了。

## 权限和远程，先把边界划清

t3code 有四种权限模式，按线程设置，新线程的默认值是 Full access：

| 模式 | 行为 |
|---|---|
| Supervised | 命令和文件改动都要你批准 |
| Auto-accept edits | 文件改动自动过，命令还可能再问 |
| Auto | 由 provider 的自动审查放行常规操作 |
| Full access | 命令和改动都不再弹确认 |

Full access 是不是就等于彻底放手？不是。Claude 自己的设置仍可能要求批准或拦住危险删除。

公司内网不让走外部中继怎么办？局域网和 Tailscale 都能用。只有托管网页端 app.t3.codes 需要 HTTPS 入口。

默认设置下，任何登录同一 T3 Connect 账号的设备都能接入。建议打开新设备审批，让新设备出示短码，再从已登录的设备上确认。

遥测只发 provider、模型、token 数量，不带 prompt 和文件内容。

这一项可以用 `T3CODE_TELEMETRY_ENABLED=false` 关掉。

## 装上之前算几笔账

本机是 Intel Mac，CLI 没有 darwin-x64 构建，官方给的替代是桌面 app，这里不展开。

t3code 不收钱，你付的是自己原有的模型订阅。

FAQ 提到 v0.1.7 起 Claude 的 5 小时限额消耗已与直接用 Claude Code 一致，早期的 Agent SDK 偏差修掉了。

本地模型不支持，官方 FAQ 的回答是 No。MIT 许可只覆盖源码，不覆盖 T3 Code 的名字、商标和图标。

你要 fork 对外发，得换成自己的品牌并标明非官方。

那它适合谁？同时用多个编程 Agent、又常离开工位的人，收益最直接。

只用单一编辑器写小脚本，或者公司明令禁止任何外部中继，留在本地终端更省事。

## 写在最后

t3code 把本机已有的执行能力收进一个控制台，再把桌面、网页、手机接上去。它不生产智能。

真正值钱的是那些线程级操作：手机放行一条命令、两条线程各自待在 worktree、把没跑完的线程搬到另一台机器、让 agent 盯着 PR。

门槛落在权限和远程边界上：配对码、设备审批、worktree 清理，这些不配好，便利就会变成风险。

要动手的话，先读官方的远程访问和权限模式文档，把设备审批与默认权限设好，再开第一条线程。

## 参考资料

- [t3code README](https://github.com/pingdotgg/t3code)
