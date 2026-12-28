---
title: pgx 没配根证书，主机名就不验了
author: 唐悦玮
date: 2026-12-29 09:35:00 +0800
categories: [数据库, 安全]
tags: [pgx, PostgreSQL, TLS, 证书校验, CVE-2026-160082]
pin: false
comments: true
keyword: pgx, verify-ca, verify-full, 根证书, TLS 主机名校验, CVE-2026-160082
---

> **摘要**：pgx 的 sslmode=verify-ca 没配根证书时，会拿系统根证书验链却跳过主机名校验，伪造服务器能骗走明文密码。本地对照 v5.13.0 与 v5.14.0 五种配置，给出该改的连接串与升级边界。

连接串里写着 `sslmode=verify-ca`，你多半觉得证书链验过了，数据库身份就靠谱了。

把同一条连接串指向另一台机器：证书上写的是 `attacker.example`，目标主机名却是 `db.corp.example`。

pgx 5.13.0 照样完成 TLS 握手，还把明文密码发了过去。

我在本地把这条链路跑了一遍，又对照测了 5.14.0 的修复行为。

结论很直接：没配根证书时，`verify-ca` 只验「这张证是不是系统信任的 CA 签的」，不验「是不是你要连的那台库」。

那 libpq 遇到同样的配置会怎么做？

## verify-ca 本来该保证什么

`verify-ca` 和 `verify-full` 的差别，PostgreSQL 官方文档写得很清楚：前者验证书链，后者在链之外再验主机名。

这有个前提：你指定的根证书得是自己的。

libpq 因此拒绝「`verify-ca` 却没配根证书文件」，默认报 `root certificate file "~/.postgresql/root.crt" does not exist`。

这句报错直接把缺口摆到台面上。

显式写 `sslrootcert=system` 时，它又强制升级成 `verify-full`。

原因是系统信任库里躺着几百个公开 CA，任何人都能给自己控制的域名办一张受信任的证书。拿这种信任库验链却不核对主机名，等于没验身份。

pgx 是怎么走偏的？看 `pgconn/config.go` 的 `configTLS`。

它只在 `sslrootcert` 非空时设置 `RootCAs`；`verify-ca` 分支打开 `InsecureSkipVerify`，改用自定义回调验链（简化自 v5.13.0）：

```go
case "verify-ca":
    tlsConfig.InsecureSkipVerify = true
    opts := x509.VerifyOptions{Roots: tlsConfig.RootCAs}
    // Roots 为 nil 时走系统根证书，且没有传 DNSName
    _, err := certs[0].Verify(opts)
```

`RootCAs` 为 `nil` 时，`crypto/x509` 回落到系统根证书；回调里没传 `DNSName`，主机名校验就消失了。

更麻烦的是，pgx v5.0.0 到 v5.10.0 的官方文档示例 DSN 恰恰没配根证书，只写了 `sslmode=verify-ca`。

所以问题不是「少验一个主机名」这么简单。你连的是公司内网数据库，pgx 接受的却是互联网上任意 CA 签发给任意域名的证书。

## 在本地搭一台假数据库

光看代码容易觉得绕，我直接搭了个中间人环境验证。

实验在 Linux 容器里跑：把一张自建的 `Lab Public Root CA` 装进系统信任库。

再用它分别签 `db.corp.example`（真库）和 `attacker.example`（伪造端）两张证书，模拟「公开 CA 给攻击者签了张合法证书」。

接着用 `/etc/hosts` 把 `db.corp.example` 指向本机，起一个假 PostgreSQL 服务端，应答 SSLRequest 后完成 TLS 握手，随后发 `AuthenticationCleartextPassword` 索要密码。

客户端用 `PGPASSWORD` 传合成口令，避免把凭据写进 DSN。

怎么确认它不只是握手成功，而是连密码都交了出去？

![验证证书链与主机名的三条路径](/imgs/202612/2026-12-29-pgx-5-14-verify-ca-hostname-skip-diagram-1.png)

伪造端捕获密码的核心就几行：

```go
be.Send(&pgproto3.AuthenticationCleartextPassword{})
be.Flush()
be.SetAuthType(pgproto3.AuthTypeCleartextPassword)
msg, _ := be.Receive()
log.Printf("CAPTURED user=%q password=%q",
    params["user"], msg.(*pgproto3.PasswordMessage).Password)
```

同一套环境、同一张伪造证书，切换 pgx 版本和连接参数跑了五组。结果如下（合成口令记为 `CanaryPass123`）：

| 连接参数 | v5.13.0 | v5.14.0 |
| --- | --- | --- |
| verify-ca（无根证书） | 握手通过，密码被捕获 | 报主机名不匹配 |
| verify-full | 报主机名不匹配 | 报主机名不匹配 |
| verify-ca&sslrootcert=system | 报主机名不匹配 | 报主机名不匹配 |
| verify-ca&sslrootcert=ca.crt | 握手通过 | 握手通过 |
| verify-full&sslrootcert=ca.crt | 报主机名不匹配 | 报主机名不匹配 |

v5.13.0 的伪造端日志里，TLS 握手行是 `sni=db.corp.example, cert=attacker.example`。

下一行紧跟着 `CAPTURED user="app" database="appdb" password="CanaryPass123"`。

客户端直到伪造端主动断开才报 `FATAL: probe stop after capture`，握手阶段没有任何异常。

那换成 `verify-full` 呢？同样一张证书立刻被拒。

报错是 `x509: certificate is valid for attacker.example, not db.corp.example`，密码压根没发出去。

## 5.14.0 改的是主机名校验

这事由上游公告 GHSA-w722-7wvf-5whx 在 2026 年 12 月 25 日披露，同日发布 v5.14.0；次日 VulnCheck 分配 CVE-2026-160082。

上游自评 CVSS 3.1 为 7.4（High），VulnCheck 按 CVSS 4.0 评 9.1，两个分数口径不同，别混着引用。

受影响范围是 `github.com/jackc/pgx/v5` v5.0.0 至 v5.13.0。上游说同一段代码也存在于 pgx v4 依赖的 `pgconn`，但没测 v4。

公告的「建议修复」写的是：没有根证书时直接报错，跟 libpq 对齐。5.14.0 实际选了什么办法？

提交 `a36ab5c8` 没报错，而是补上了主机名校验，无根证书时等价于自动升级成 `verify-full`：

```go
if opts.Roots == nil {
    opts.DNSName = tlsConfig.ServerName
    if opts.DNSName == "" {
        opts.DNSName = host
    }
}
```

我实测到的报错也印证了这一点，开头是 `sslmode=verify-ca without a root certificate uses the system roots and verifies the host name`。

后面跟着 `x509: certificate is valid for attacker.example, not db.corp.example`。

这里有个代价：原先靠系统根证书、且服务器证书主机名与连接地址不一致的存量连接，升级到 5.14.0 会直接连不上。

CHANGELOG 也写明了这点，需要显式配置服务端根证书才能保留旧的 `verify-ca` 行为。

## 配上根证书，就没事了吗

看上面那张结果表，第四行可能让人皱眉：配了 `sslrootcert=ca.crt` 之后，`verify-ca` 在两个版本里都放过了 `attacker.example` 证书。

那为什么补了根证书还能连上假库？

这不是漏洞没修完，而是 `verify-ca` 的定义本来就不验主机名。配根证书改变的是**信任范围**：从「系统信任的几百个公开 CA」收窄到「你明确放进去的这一个 CA」。

我的实验里故意让同一个 CA 签了伪造端证书，才复现出放行；真实环境若用私有 CA 且只给自家数据库签发证书，攻击者拿不到这个 CA 的签名，链路就断了。

反过来，把 `sslrootcert` 指到系统的 `ca-certificates.crt`，或者只写 `verify-ca` 指望它自动变安全，都没有真正收窄信任范围。

跨语言也有同样的坑。PostgreSQL 官方 JDBC 驱动的 `sslmode` 默认 `prefer`，不做证书和主机名校验；`verify-ca` 同样只验链，`verify-full` 才验主机名，而 `ssl=true` 等价于 `verify-full`。

Go 侧养成的 `verify-ca` 习惯别直接搬到 Java 连接串里。

还有个常被提起的兜底：`require_auth=scram-sha-256` 配合 `channel_binding=require` 能挡住明文密码捕获，因为 SCRAM 通道绑定把认证绑到了 TLS 通道上。

但上游公告说得很清楚，它挡不住中间人冒充数据库继续读写会话。伪造端仍可转发认证、查看或篡改查询结果。

## 现在该核对哪几处

![数据库 TLS 连接串自查清单](/imgs/202612/2026-12-29-pgx-5-14-verify-ca-hostname-skip-infographic-2.jpg)

现在该核对哪几处？把动作落到具体位置，就三条：

第一，全仓搜 `sslmode=verify-ca`，看有没有同时配 `sslrootcert`、`PGSSLROOTCERT` 或 `~/.postgresql/root.crt`。三者皆空的就是这次的受影响配置。

第二，能升 `github.com/jackc/pgx/v5` 到 5.14.0 就升。这个版本还一并修了简单协议下的 SQL 注入（GHSA-xj8m-whmx-jxhc）和 `CopyFrom` 的 int32 长度截断（GHSA-6h54-xp68-7vc5），不只这一处 TLS 问题。

第三，连接串尽量写 `sslmode=verify-full`，或者用私有 CA 签发数据库证书并显式配 `sslrootcert`；同时核对证书 SAN 里是否包含连接地址。升级后如果连不上，先看报错里是不是主机名对不上，别急着退回 `require`。

回头看，这类问题最难防的地方不在密码学，而在「安全参数被静默降级」：名字叫 `verify-ca`，实际退化成「拿系统信任库验了个链」。把默认值和回落路径写进测试，比事后追 CVE 省力得多。

## 参考资料

- [GHSA-w722-7wvf-5whx：sslmode=verify-ca without a root certificate file accepts any publicly trusted certificate for any host name](https://github.com/jackc/pgx/security/advisories/GHSA-w722-7wvf-5whx)
- [pgx 修复提交 a36ab5c8：pgconn: verify the host name for verify-ca without a root certificate](https://github.com/jackc/pgx/commit/a36ab5c8e14b78c4b63a4c43a560de7733415504)
- [VulnCheck：CVE-2026-160082](https://www.vulncheck.com/advisories/jackc-pgx-5-0-0-before-5-14-0-improper-certificate-host-validation-via-sslmode-verify-ca)
- [pgx v5.14.0 Release Notes](https://github.com/jackc/pgx/releases/tag/v5.14.0)
- [pgJDBC Documentation: Initializing the Driver（SSL 参数表）](https://jdbc.postgresql.org/documentation/use/)
