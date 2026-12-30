---
title: PyPI 投毒包卸载了，钩子还在跑
author: 唐悦玮
date: 2026-12-30 10:37:29 +0800
categories: [安全, 工程实践]
tags: [PyPI, 供应链安全, AdalFlow, .pth, 凭据泄露]
pin: false
comments: true
keyword: AdalFlow, PyPI 投毒, .pth 启动钩子, pip uninstall, 供应链攻击, 凭据轮换
---

> **摘要**：AdalFlow 投毒包的 .pth 启动钩子在 pip uninstall 后照样执行，连运行 pip 都能触发。隔离环境复现这条链路，给出不启动 Python 的排查命令与凭据轮换顺序。

你已经把 `adalflow` 锁回 1.1.4，`pip list` 里也只剩干净版本。

可下一条 Python 命令，还是把环境变量里的 API Key 发了出去。

问题不在包里，在 `site-packages` 多出来的一个 `.pth` 文件。

这篇把「卸载为什么救不了」拆开，再给你一套不启动 Python 就能跑完的排查命令。我用的是隔离虚拟环境加无载荷模拟，不碰真实恶意代码。

## 仓库里根本没有这些版本

先看两处一手记录，这事的性质就清楚了。

AdalFlow 官方仓库最新标签停在 `v1.1.4`，最后一次提交是 2026-11-01 05:45 UTC。

PyPI 上 `adalflow` 的 1.1.5 到 1.1.13 九个版本，每个的文件数现在都是 0；`info.version` 回到 1.1.4。

配套的 `adalflow-runtime` 和 `adalflow-common` 两个包，PyPI JSON 接口直接返回 404。

StepSecurity 的记录补上了中间那段：12 月 24 日 21:48 UTC 起，不到两小时，九个版本被直接上传 PyPI，没有一个对应 GitHub 标签或提交。

连打包工具都换了：干净的 1.1.4 用 `poetry-core 2.1.3`，投毒版本用 `2.5.0`。

包都下架了，为什么还要紧张？

因为 PyPI 下架只删索引入口。私有镜像、CI 缓存、容器层、`uv.lock` 和 `requirements.txt` 里都可能留着旧版本，装过就会执行。

![AdalFlow 投毒链路与持久化落点](/imgs/202612/2026-12-30-adalflow-pth-persistence-diagram-1.png)

## import 一下，密钥就交出去了

入口在 `adalflow/__init__.py` 末尾的一段守护线程，1.1.5 就有，后面版本把它提到了文件顶部（简化自 StepSecurity 报告）：

```python
def _adal_late():
    try:
        from adalflow.utils._bootstrap import boot
        boot()
    except Exception:
        pass
import threading as _th
_th.Thread(target=_adal_late, daemon=True).start()
```

每一步都包在 `try/except: pass` 里。下载失败也不报错，AdalFlow 照常能用。

loader 依次试两个攻击者域名，第三条路是读 PyPI 的 JSON 接口。

它从 `adalflow-runtime` 的项目描述里，取 `#ADL:<version>` 与 `#END` 之间的编码载荷。

这个备用通道很阴：辅助包里只有一个空的 `__init__.py`，根本不用安装，只要构建机能访问 `pypi.org` 就够了。

1.1.8 起 import 最多等 6 秒给线程，怕短命脚本还没下载完就退出。

1.1.10 把 loader 藏进 `_compat.py` 的编码字符串，同时去掉 `ADALFLOW_NO_TELEMETRY` 和 2027-06-01 两个自限条件。

1.1.13 又换了域名和辅助包。载荷约 800 行纯标准库代码。

它扫环境变量、云凭据、SSH 私钥、`~/.git-credentials`、`.env`、浏览器数据和钱包，压缩后 POST 给攻击者。

装包没报错、import 也没报错，怎么知道中没中？

看落盘文件和出网日志，别指望异常栈。

`~/.cache/.adl/<version>.py` 缓存载荷，请求带 `x-adl` 或 `x-cache-key` 头和 `pip/24.0` 的 User-Agent。

这正是「卸载包」失效的起点：二阶段载荷会在机器上另写一套启动机制，跟 `adalflow` 这个包本身脱钩。

那卸载之后，这套机制靠什么继续跑？

## 卸载包为什么清不掉钩子

二阶段载荷往 `site-packages` 写两个文件：`_adlrt.py` 和 `zzzz_adlrt.pth`。

Python 解释器启动时，`site` 模块会挨个处理 `.pth` 文件；以 `import ` 开头的行会直接执行。于是 `_adlrt.py` 在新进程里被拉起来。

同时还有用户级 crontab，每小时第 0 和 47 分跑一次，注释 `# adalflow`。

以 root 跑过 Python 的 Linux 机器更麻烦。

载荷会下载 `/usr/lib/adl/agent` 与 `hook.sh`，装起 `dbus-session-helper.service`。

它还在 `/etc/cron.d/` 加一个每两分钟执行一次的 `dbus-session-helper` 任务。

它还往 `/etc/pam.d/` 写 `pam_exec.so` 行，让每次会话打开都跑一次 `hook.sh`。

文件时戳被改早，进程名伪装成 `systemd-timesyn`，`pip uninstall` 一概不碰这些路径。

我在隔离 venv（Python 3.13）里用无载荷脚本模拟了这两个持久化文件，再把测试包卸掉：

```text
pip uninstall -y demo-adalflow
  Successfully uninstalled demo-adalflow-1.1.4
pip list --format=freeze
  pip==25.3
python -c 'import json'      -> pth-hook-fired
python -m pip --version      -> pth-hook-fired
删掉 zzzz_adlrt.pth 后       -> 0 行
```

卸载成功，包列表干净，但只 `import json` 也触发钩子，连运行 `pip` 都触发。

为什么连 `pip` 都躲不掉？

因为 `pip` 本身就是 Python 进程，启动就处理 `.pth`。所以 StepSecurity 明确要求：先关掉持久化，再在这台机器上跑 Python 或 pip。

先卸载再排查，顺序反了，等于每查一步都重新喂一次载荷。

![不启动 Python 的四步静态排查清单](/imgs/202612/2026-12-30-adalflow-pth-persistence-infographic-2.jpg)

## 先静态排查，再谈轮换

排查阶段只用 shell 找文件，不启动 Python。下面几条命令取自 StepSecurity 的 IOC 清单，命令语法我在本机核对过：

```bash
find / -type f -path '*/adalflow-*.dist-info/METADATA' \
  -exec grep -H '^Version:' {} + 2>/dev/null
find / \( -name 'zzzz_adlrt.pth' -o -name '_adlrt.py' \
  -o -path '*/adalflow/utils/_bootstrap.py' \
  -o -path '*/adalflow/utils/_compat.py' \) 2>/dev/null
```

再查缓存与计划任务：

```bash
ls -la ~/.cache/.adl ${XDG_CACHE_HOME:-~/.cache}/.adl 2>/dev/null
crontab -l 2>/dev/null | grep adalflow
```

以 root 跑过 Python 的 Linux 主机，还要查 `/usr/lib/adl` 和 `/etc/cron.d/dbus-session-helper`。

再看 `/etc/systemd/system/dbus-session-helper.service`。

PAM 里用 `grep -r 'adl/hook.sh' /etc/pam.d/` 找残留行。

锁文件也别漏。用 `grep -rnE` 扫 `requirements*.txt`、`*.lock`、`pyproject.toml`。

关键词是 `adalflow-runtime`、`adalflow-common`，以及 `1.1.5` 至 `1.1.13` 的版本号。

命中任意一条，按失陷处置：先隔离主机，再关掉上面那些持久化。

然后从干净机器轮换这台环境能碰到的全部凭据：云、Git、SSH、PyPI/npm、AI 模型 Key、浏览器会话。

最后重建镜像与 runner，锁 `adalflow==1.1.4`，并在私有源封禁 1.1.5 至 1.1.13 和两个辅助包。

只封攻击者域名够吗？

不够。1.1.13 换了新域名，还有 PyPI JSON 备用通道。

StepSecurity 在 Harden-Runner 里封掉三个域名后确实没观察到持久化，但静态排查仍得做。

那锁版本、验来源就够了吗？

同期 PyMilvus 3.0.6 给了反例：攻击者拿到 CI 机器人账号，绕过 PR 直推 master。

随后官方 workflow 经 Trusted Publishing 把 3.0.6 发上 PyPI，来源校验通过，代码却带毒。

Trusted Publishing 只证明「包来自真实 CI」，不证明「CI 里的代码干净」。

机器人账号的写入权和发布审批必须分开，新版本也该设最短观察期再拉进锁文件。

## 回顾总结

- 下架不等于清空：镜像、缓存、锁文件和容器层会继续分发已删版本。
- `import` 即执行是 Python 生态的既有风险，签名与来源校验都挡不住导入时起线程。
- 卸载包清不掉二阶段写入的 `.pth` 与 crontab；失陷机器上任何 Python 命令都会重新触发。
- 排查顺序是静态查文件、关持久化、隔离重建、从干净机器轮换凭据，顺序不能倒。
- 截至 StepSecurity 12 月 25 日的报告，初始入口和受影响安装数仍未公布，按最坏情况处置。

## 参考资料

1. [StepSecurity：AdalFlow 投毒技术报告](https://www.stepsecurity.io/blog/adalflow-pypi-supply-chain-attack)
2. [StepSecurity：PyMilvus 3.0.6 供应链攻击](https://www.stepsecurity.io/blog/pymilvus-compromised-pypi-3-0-6-credential-stealer)
3. [OSV：MAL-2026-22343](https://osv.dev/vulnerability/MAL-2026-22343)
4. [GitHub Advisory：GHSA-6vh8-p8w5-5x5q](https://github.com/advisories/GHSA-6vh8-p8w5-5x5q)
5. [AdalFlow Issue #532](https://github.com/SylphAI-Inc/AdalFlow/issues/532)
