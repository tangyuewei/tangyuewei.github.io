---
title: "CLAUDE.md 和 AGENTS.md，别维护两份"
author: 唐悦玮
date: 2026-12-07 08:16:00 +0800
categories: [AI编程, 工程实践]
tags: [AI编程, Claude Code, AGENTS.md, 上下文工程, 团队协作]
pin: false
comments: true
keyword: CLAUDE.md, AGENTS.md, Claude Code, 规则文件, 软链接, 上下文工程, 团队规范
---

> **摘要**：见过太多团队把同一套规则抄进 CLAUDE.md 和 AGENTS.md，改一处没改另一处。其实一份文件就能喂饱所有智能体，关键是搞清 Claude Code 的读取顺序，再选对那一行连接方式。

如果你在用 Claude Code 和其他AI编程工具，你项目根目录现在大概率躺着两份文件。

一份 `CLAUDE.md`，一份 `AGENTS.md`。内容八成一样，改个编译命令，改了这份忘了那份，两周后两份清单开始互相冲突。

更麻烦的是，你不确定 AI 到底读了哪一份。

## 事情没那么简单

先说一个很多人还停留在旧印象里的事实：Claude Code 从 v2.1.277 开始，已经能直接读 AGENTS.md 了。

但有个前提。官方文档写得很直白：工作目录或其上方只要有 `CLAUDE.md`，Claude 就只认它，AGENTS.md 被静默跳过。`CLAUDE.local.md` 也算数。

所以你手里那份 `AGENTS.md`，很可能从头到尾就没被 Claude 读过。你以为的两份清单，对它只有一份。

那把它删了只留 AGENTS.md 行不行？可以，但有个坑。

`~/.claude/CLAUDE.md`、组织下发的托管 CLAUDE.md、`~/.claude/rules/` 这些不算进上面那道判断，它们会和 AGENTS.md 一起加载。团队里只要有人在本地放了个人偏好文件，共享的 AGENTS.md 就会失效，连个提示都没有。

这事最容易让人踩坑的地方在于：它不报错。文件在那儿，AI 也正常工作，只是规则没生效。

整个判断过程画出来是这样：

![Claude Code 的规则文件加载顺序](/imgs/202612/2026-12-07-claude-md-agents-md-one-source-diagram-1.png)

## 一份文件怎么喂饱所有人

先看这两份文件到底是谁的地盘。

| | CLAUDE.md | AGENTS.md |
|---|---|---|
| 归属 | Anthropic，Claude Code 专用 | Agentic AI Foundation，开放标准 |
| 读取方 | Claude Code | Codex、Cursor、Copilot、Gemini CLI 等，Claude Code v2.1.277 起也支持 |
| 个人文件 | CLAUDE.local.md | AGENTS.override.md（Codex） |
| 体积建议 | 200 行以内 | Codex 默认读到 32 KiB 为止 |

AGENTS.md 是 OpenAI 当初在 Codex 里搞出来的，2025 年 12 月捐给了 Linux 基金会下面的 Agentic AI Foundation，现在六万多个开源项目在用。它本质就是给智能体看的 README：怎么装依赖、怎么跑测试、哪些目录别碰。

Claude Code 的 CLAUDE.md 干的是同一件事，只是自家格式。

于是问题变成：怎么让一套规则被两边都读到，还不用维护两份。

## 软链接能用，但有两个坑

让 `CLAUDE.md` 直接软链接到 `AGENTS.md`：

```bash
ln -s AGENTS.md CLAUDE.md
```

一条命令，从此只有一个真相源。这个方案官方文档承认可用，但紧接着列了两个坑。

第一个坑：Claude 的 Edit 和 Write 工具拒绝写穿软链接。你让它"把约定写进 CLAUDE.md"，它会把你引回 AGENTS.md。想靠 AI 自己维护规则文件，这条路走不通。

第二个坑在 Windows。Git 提交软链接之后，同事在 Windows 上检出，默认会得到一个只有路径文本的单行文件，除非开了 `core.symlinks`。那个 `CLAUDE.md` 看起来在，其实内容是 `AGENTS.md` 五个字符。

团队里有 Windows 机器，就别用软链接。

那用什么？官方给的办法更朴素，在 CLAUDE.md 里写一行导入：

```markdown
@AGENTS.md

## Claude 专属
改 src/billing/ 下的代码前先用计划模式。
```

`@路径` 会把目标文件展开进来。Claude 先读 AGENTS.md，再读下面那几行专属规则。Codex、Cursor 那些工具只认 AGENTS.md，看到的还是完整内容。两边各取所需，文件只有一份。

有个细节要说清楚：导入不省上下文。官方文档明确写了，被导入的文件和 CLAUDE.md 一起加载，该占的 token 一点没少。它解决的是"维护两份会不一致"，不是"省 context"。

如果你懒得改文件，还有个开关。在 `/config` 里把 Project instructions 设成 `claude-md-and-agents-md`，Claude 会同时读两份，顺序是 CLAUDE.md 在前。设成 `claude-md` 就只认 CLAUDE.md。

至于怎么确认到底加载了什么，交互式会话里敲 `/memory`，或者直接看启动日志。Claude 会打印一行 `no CLAUDE.md found; AGENTS.md loaded: /path/to/repo/AGENTS.md`。

## 几个容易漏掉的边角

版本是个隐藏变量。Bedrock、Vertex AI、Foundry 这些网关，或者关掉遥测的会话，v2.1.281 之前只读 CLAUDE.md。团队里版本不齐的时候，那行 `@AGENTS.md` 反而是最稳的兜底：老版本不认识 AGENTS.md，但一定认识 CLAUDE.md。

还有一类坑跟文件数量有关。Codex 从 Git 根目录往下走，每层最多取一个 AGENTS.md，加起来到 32 KiB 就停下来不再加了。离工作目录最近的那个文件排在末尾，也最容易被截断。

Claude 这边不一样，它把上级目录的文件全拼起来，子目录的 AGENTS.md 要等工作到那儿才加载。但 Anthropic 的建议是 CLAUDE.md 控制在 200 行以内，多了既费 token 又降低遵循率。

真想检查规则有没有打架，`/doctor prompt-audit` 会扫 CLAUDE.md、CLAUDE.local.md 和 AGENTS.md，把过期指令、指向不存在文件的引用、互相冲突的条款挑出来，只给建议不自动改。

## 说回那两份文件

把规则写进 AGENTS.md，CLAUDE.md 里只留一行 `@AGENTS.md` 加几条 Claude 专属约定。

如果你现在就有两份正在打架的清单，可以试试：把其中一份的内容合并到另一份，删掉多出来的那个，然后用 `/memory` 看一眼实际加载了什么。

规则文件不是写得越多越管用。它只有一份，才值得信。

## 参考资料

- Claude Code 官方文档：How Claude Code remembers your project
- agents.md 官网：`agents.md`
- Toolstile：CLAUDE.md and AGENTS.md — where each is read and how to keep one copy（2026-11-13）
- usepoly：CLAUDE.md vs AGENTS.md: which instructions file to use（2026-10-07）
