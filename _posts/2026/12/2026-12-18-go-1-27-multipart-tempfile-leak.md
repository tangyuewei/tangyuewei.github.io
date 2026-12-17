---
title: Go 1.27 上传文件，临时文件删不掉
author: 唐悦玮
date: 2026-12-18 10:41:00 +0800
categories: [后端, 工程实践]
tags: [Go1.27, HTTP/2, multipart, 临时文件, 升级踩坑]
pin: false
comments: true
keyword: Go 1.27,HTTP/2,multipart,ParseMultipartForm,临时文件,RemoveAll,内存泄漏,OOM
---

> **摘要**：升级到 Go 1.27 后，一次 HTTP/2 大文件上传就会在磁盘留下临时文件，再也不删。内存盘上的容器会被它一点点吃到 OOM。这篇用最小复现定位根因，给出双版本对照数据和一行现在就能加的规避代码。

你把一个老服务从 Go 1.26 升到 1.27，代码一行没改。跑了两周，容器内存一天涨一点，最后被 OOM killer 干掉。日志里没有 panic，GC 也正常。翻遍监控，才在临时目录里发现一堆 `multipart-*` 文件。每次上传大文件留下一个，从来不消失。

这就是 Go 1.27 的一个回归：HTTP/2 请求里的 multipart 临时文件，处理完不会删。这篇文章给你三样东西：一个 20 行的最小复现、一份双版本对照数据，还有一段现在就能加的规避代码。

## 同一个上传，换个协议就两个结果

我把 handler 写成最常见的方式：`r.ParseMultipartForm(32 << 10)`，上传一个 512KB 的文件。文件超过 32KB 内存阈值，Go 会把超出部分写到临时文件。请求处理完，数一下临时目录里还剩几个 `multipart-*`。

在 Go 1.27.5 上，结果是这样：HTTP/1.1 请求处理完，剩 0 个；HTTP/2 请求处理完，剩 1 个。同一个 handler、同一份请求体，只换了协议，结果就分叉了。

你可能会想，临时文件不是请求结束就该没了吗？标准库里确实有清理逻辑，`serverConn.runHandler` 会在请求结束时调用 `RemoveAll`。问题是，它看的对象不对。

那会不会是我这台机器的环境问题？同样的 HTTP/2 请求，在 Go 1.26.12 上剩 0 个。不是环境，是升级带出来的回归。

![HTTP/1.1 与 HTTP/2 请求对象传递路径对照](/imgs/202612/2026-12-18-go-1-27-multipart-tempfile-leak-diagram-1.png)

## 那个文件到底去哪了

官方 issue #83911 把根因写得清楚。HTTP/2 走的是 `http2Handler.ServeHTTP`，它在调用你的 handler 之前，会新建一个 `*http.Request`，把原请求的部分字段拷过去。

关键就在这一步：它拷贝 `MultipartForm` 的时候，这个字段还是 nil。你的 handler 调 `ParseMultipartForm`，把解析结果写到了那个新建的 Request 上——不是它拷贝时用的那个 `ServerRequest`。

请求结束，`runHandler` 检查的是 `ServerRequest.MultipartForm`。它始终是 nil，`RemoveAll` 就永远不会被调用。临时文件就留在磁盘上了。

HTTP/1.1 没这个毛病：它从头到尾传的是同一个 `*Request`，handler 和 cleanup 看到的是同一个对象，字段写得进去，也读得回来。

那是不是你的代码写错了？不是。handler 里老老实实调了 `ParseMultipartForm`，写法完全标准。是标准库自己把请求对象换了一次，却没把结果同步回去。

## 哪些版本在漏，修了没有

issue 作者把 1.27.0 到 1.27.5 全测了一遍，每个版本都漏；1.26 和开发分支正常。我的实测和这个口径一致：1.27.5 漏，1.26.12 不漏。

这里有个生产上最危险的细节。issue 作者就是在容器平台发现的：临时目录挂的是内存盘，大文件上传一次涨一块，涨到容器被 OOM kill，才顺着查到这些临时文件。

那它到底能吃掉多少内存？这取决于你的部署方式。临时目录在普通磁盘上，是磁盘被慢慢占满；挂在内存盘上，是直接吃容器内存限额，症状来得又快又突然。

官方修了吗？修了，但在 master 上。CL 812820 把 HTTP/1.1 和 HTTP/2 的 multipart 清理逻辑合并了，还重新打开了 HTTP/2 的 `TestParseFormCleanup` 测试。这个 CL 没有进 `release-branch.go1.27`。

截至今天，Go 发布页上 1.27 系列的最新版还是 12 月 8 日的 1.27.5，1.27.6 尚未发布。眼下能装到的版本，都还在漏。

## 现在能做的三件事

最稳的一招，是在 handler 里自己收尾。我在 1.27.5 上验证过，加上这几行，HTTP/2 请求的临时文件残留从 1 变成 0：

```go
if err := r.ParseMultipartForm(32 << 10); err != nil {
    http.Error(w, err.Error(), 400)
    return
}
if r.MultipartForm != nil {
    r.MultipartForm.RemoveAll()
}
```

这段代码的代价很小：`RemoveAll` 放在你用完表单之后，不会提前删掉还在读的文件。别在解析完立刻调，那时候业务逻辑可能还要读文件。

暂时不想改代码，还有两个选择。一是等 1.27.6，但它在 issue 的 milestone 里，什么时候发没人保证。二是让上传请求走 HTTP/1.1，绕开出问题的 HTTP/2 adapter，代价是丢掉 HTTP/2 的多路复用。

![改代码、换版本、等发版：三种应对办法](/imgs/202612/2026-12-18-go-1-27-multipart-tempfile-leak-infographic-1.jpg)

三招怎么选？改 handler 最可控，几行代码，不依赖发布时间表；等业务能停的时候，再升到带修复的版本。靠降级协议绕开能应急，但别当成长期方案。

## 收尾

把这次排查收成三句话。

第一，Go 1.27.0 到 1.27.5 的 HTTP/2 上传会留下 multipart 临时文件，HTTP/1.1 不受影响。

第二，根因是 adapter 新建了 Request，清理逻辑检查的是旧对象，`RemoveAll` 从没被调用。

第三，修复已经进了开发分支，还没发版；现在能用的是在 handler 里手动 `RemoveAll`。

开头那个被 OOM 干掉的容器，问题不在你的上传代码，也不在 Kubernetes 的内存限制。它在标准库换 Request 时丢掉的那次同步。升级前花十分钟跑一遍最小复现，比事后翻内存 dump 省事得多。

### 参考资料

- [Go issue #83911：HTTP/2 请求的 multipart 临时文件未被删除](https://go.dev/issue/83911)
- [CL 812820：统一各 HTTP 版本的 multipart 临时文件清理](https://go.dev/cl/812820)
- [Go 1.27.5 发布说明](https://go.dev/doc/devel/release#go1.275)
