---
title: "超长 cookie 让 curl 丢会话"
author: 唐悦玮
date: 2026-12-14 12:47:00 +0800
categories: [安全, 工程实践]
tags: [curl, Cookie, HTTP, CVE, 漏洞复现]
pin: false
comments: true
keyword: curl 8.24, CVE-2026-111481, cookie jar, 超长 cookie, 会话丢失, Curl_get_line
---

> **摘要**：服务器上多塞一条超长 cookie，curl 再读 jar 时会丢掉后面的会话 cookie；本机 8.7.1 连报错都没有。我复现了整条链路，编译 8.23 和 8.24 做对照。升级前先查脚本里的 -b 和 -c。

## 一条超长 cookie，把会话弄丢了

你用 curl 登录，服务端发回 cookie，你把 `-c jar.txt` 写进脚本。下一次带上 `-b jar.txt` 去调接口，Cookie 头是空的。

在 8.7.1 上，服务端没报错，curl 也没报错，登录态就这么没了。

我复现这条链路时，服务端只多给了一条 cookie：名字叫 `long`，值 200 个字符，请求路径 4900 个字符。这条 cookie 没写 `Path` 属性。

你大概会怀疑服务端漏发了 `session`。可这次本地服务明明发了两条，问题不在这一侧。

就这么一条，把同一份 jar 里排在后面的 `session=KEEPME` 吞掉了。为什么会这样？

## 问题出在 jar 的读法上

curl 把 cookie 写成 Netscape 格式的 jar，一行一条：域名、主机标记、路径、安全标记、过期时间、名字、值。你下次用 `-b` 读它，curl 逐行解析。

读的时候每行有缓冲上限。curl 8.7.1 的源码里是 `MAX_COOKIE_LINE`，值 5000。超过这个长度的行读不进来，后面的行也不再解析。

那条 `long` 没写 `Path`，curl 拿请求 URL 的路径当默认路径。

源码注释写得很清楚：这个路径给 cookie 取默认值，除非 cookie 自己设了。

于是 4900 个字符的路径加上 200 个字符的值，拼成一行 5132 字节的 jar 记录。

它排在 `session` 前面。cookie 写 jar 时是反创建顺序，新 cookie 在前。

读到这里，curl 停住了。后面那行 40 字节的 `session` 还在文件里，却没被加载。服务端自然收不到。

![cookie jar 的写入与读取链路，以及各版本行缓冲上限](/imgs/202612/2026-12-14-curl-8-24-cookie-jar-silent-loss-diagram-1.png)

那 8.23 不是修过一次吗？

## 8.23 补了 48 字节，还是差一点

2026 年 10 月 14 日发布的 curl 8.23.0 修过同一个问题，编号 [CVE-2026-92386](https://curl.se/docs/CVE-2026-92386.html)。当时的补丁只改了一行。

读 jar 的缓冲从 `MAX_COOKIE_LINE` 提到 `MAX_COOKIE_LINE + 48`，也就是 5048 字节。

12 月 9 日的 [CVE-2026-111481](https://curl.se/docs/CVE-2026-111481.html) 说得更直接：这个问题和上一个几乎一样，因为上一个没修干净。

公告还补了一个条件。请求路径很长时同样能触发，新 cookie 会排在旧 cookie 前面。

48 字节够不够？我这份 jar 里的长行是 5132 字节，比 5048 多 84 字节。

8.24.0 的补丁把上限换成 `DYN_APRINTF + 2`。`DYN_APRINTF` 是 curl 内部格式化字符串的上限，源码里是 8000000。

只要这行是 curl 自己写出来的，就一定读得回来。补丁还改了测试，在 test1902 里加了一条带 6000 字符路径的 cookie，验证重载后长短两条都在。

## 我在本地跑了三个版本

本机 `/usr/bin/curl` 是 8.7.1，正好在影响区间。我起了一个本地 HTTP 服务，只发两条 cookie。

我自己怎么验？把同一份 jar 分别交给三个版本读取，结果就是下面这张对照表。

| curl 版本 | 读同一份 jar 的结果 |
| --- | --- |
| 8.7.1 | Cookie 头为空，退出码 0 |
| 8.23.0 | Cookie 头为空，退出码 100 |
| 8.24.0 | 发出 `session=KEEPME` |

对照组用短路径生成 jar，三个版本都能发出两条 cookie。差别只在那一行超长 jar 记录上。

三个二进制都是我在本机编译的，关掉了 TLS 等无关特性。cookie 读写逻辑和 TLS 后端无关。

8.23 与 8.24 的报错差异以我这次编译为准，公告本身把严重级别定为 Low。

![一条超长记录挡住后续 cookie 的手绘示意](/imgs/202612/2026-12-14-curl-8-24-cookie-jar-silent-loss-infographic-1.jpg)

## 升级之前先查这两处

先升到 8.24.0。旧分支也有对应修复：8.14.4、8.16.3、8.20.3 起不受影响。

暂时升不了，就查你的脚本：有没有用 `-c` 写 jar、稍后用 `-b` 读回来，URL 路径里有没有长 ID、token 或整段被拼进路径的查询串。

升级之前怎么办？先把行长量出来：

```bash
awk -F '\t' 'length($0) > 5048 {print FNR, length($0)}' jar.txt
```

有输出，就说明这行在 8.23 那里读不进来。改法有两条：让服务端显式带一个短 `Path`，或者别把长内容放进请求路径。

回头看，curl 写这条 cookie 没写错，读回来这一步没兜住。8.23 补的 48 字节是按常见字段长度估的余量，长路径一进来就破了。

你现在该做的，是把 jar 当成一种有行长上限的文件来对待。

## 参考资料

- [CVE-2026-111481：server-set cookie still aborts cookie jar load](https://curl.se/docs/CVE-2026-111481.html)
- [CVE-2026-92386：server-set cookie aborts cookie jar load](https://curl.se/docs/CVE-2026-92386.html)
- [curl 8.24.0 changes](https://curl.se/changes.html#8_24_0)
- [修复提交 7d64440：reload complete self-generated cookie jar rows](https://github.com/curl/curl/commit/7d64440abba37e3d8039fe663d3edc84f)
- [上一次修复提交 445aa87：accept slightly longer lines in cookie jars](https://github.com/curl/curl/commit/445aa87e13f91c94bc742f5434)
