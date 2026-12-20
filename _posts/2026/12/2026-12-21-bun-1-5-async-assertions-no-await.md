---
title: "Bun 1.5 升级后，断言抢跑了"
author: 唐悦玮
date: 2026-12-21 07:46:00 +0800
categories: [工程实践]
tags: [Bun, bun test, 异步断言, 升级踩坑, 测试]
pin: false
comments: true
keyword: Bun 1.5, bun test, resolves, rejects, await, 异步断言, 升级踩坑, 测试框架, 44833
---

> **摘要**：升级 Bun 1.5 后，`.resolves` 断言不再等待，后续代码会抢先执行。我用 1.4 和 1.5 实测同一用例：旧版 80 毫秒通过，新版 1 毫秒失败，根因是少写一个 await。文里给出对照、修复写法和核对清单。

把 bun 从 1.4 升到 1.5，测试套件里有个用例突然挂了。报错说数组长度是 0，可那段保存逻辑明明等了 80 毫秒才往数组里塞数据。

更怪的是耗时。同一个用例，1.4 跑 80.60 毫秒，1.5 跑 1.29 毫秒。测试快了六十倍，结果却从通过变成失败。

根因就一个词：`await`。

## 一个用例，两个版本，两种结果

先看这个用例。它测的是"保存完成后应该有一行数据"：

```js
import { test, expect } from "bun:test";
const sleep = (ms) => new Promise((r) => setTimeout(r, ms));
let users = [];
const save = async () => {
  await sleep(80); users.push("u1"); return true;
};

test("保存后应有一行数据", () => {
  expect(save()).resolves.toBe(true);
  expect(users).toHaveLength(1);
});
```

注意那个 `.resolves.toBe(true)`，它后面没有 `await`。在 1.4 里这么写没事，在 1.5 里就出事。

我把同一份文件分别丢进 `oven/bun:1.4.0` 和 `oven/bun:1.5.0` 跑，结果差得很远：

| 版本 | 结果 | 耗时 | users 长度 |
| ---- | ---- | ---- | ---------- |
| 1.4.0 | 通过 | 80.60ms | 1 |
| 1.5.0 | 失败 | 1.29ms | 0 |

1.5 的报错是 `Expected length: 1, Received length: 0`。保存函数还没执行到 `push`，第二条断言就先跑了。

那第一条断言失败了吗？没有。它期望 `true`，实际也返回 `true`。问题不在断言的值，在它不再等待。

![Bun 1.4 与 1.5 断言执行时序对照](/imgs/202612/2026-12-21-bun-1-5-async-assertions-no-await-diagram-1.png)

## 断言为什么不等了

官方博客写得很直接。在 `bun test` 里，`.resolves`、`.rejects`，以及 async 函数上的 `toThrow()`，以前会阻塞到 promise 落定（settled），现在它们返回 promise。不 await，后面的代码就先执行。

这句话对应的是 issue #44833。我把它翻译成人话：以前这些断言是"等结果出来再往下走"，现在是"我排个队，你先忙"。

为了确认"后面代码先跑"不是推测，我在断言后加了一行打印：

```js
test("断言期望 true 但实际 false，不 await", () => {
  expect(loadUser()).resolves.toBe(true);
  marker = "after";
  console.log("MARKER =", marker);
});
```

1.4 的输出里没有 `MARKER`。断言阻塞，抛错，后面的代码没机会执行。

1.5 的输出里打印出了 `MARKER = after`。断言还在排队，后续代码已经跑完了。

那有人会问：断言失败的话，测试至少还能报错吧？我测了。让函数 reject，再用 `.resolves` 断言，两个版本都报 fail，错误内容一样。失败没被吞掉，只是报得更晚。

真正危险的是另一类：断言本身通过，但它后面的状态检查抢跑。这时候测试会给你一个看似合理的失败，或者在某些时序下给你一个通过。你盯着那句报错查半天，根因却在两行之外少写的 `await`。

## 怎么改

改法很朴素：测试函数加 `async`，断言前加 `await`。

```js
test("保存后应有一行数据（加 await）", async () => {
  await expect(save()).resolves.toBe(true);
  expect(users).toHaveLength(1);
});
```

我在 1.5 里重跑，用例通过，耗时回到 80.63 毫秒。跟 1.4 的 80.60 毫秒几乎一致——等待的时间又回来了。

这也给了你一个判断标准：如果升级后某些测试突然快了一个数量级，先别高兴，去看断言有没有 await。快出来的那点时间，多半是断言没等。

## 升级前核对这三类

受影响的断言是明确的三个：`.resolves`、`.rejects`，以及 async 函数上的 `toThrow()`。普通断言像 `expect(x).toBe(y)` 不受影响，它本来就是同步的。

需要改的典型长这样：

```js
expect(fetchUser()).resolves.toEqual(user);
await expect(saveOrder()).resolves.toBe(true);
```

第一行要补 `await`，第二行已经补过。你在项目里搜一遍 `.resolves`、`.rejects` 和 async 上的 `toThrow()`，逐个确认有没有漏。

还有一处值得记。Bun 1.5 同时改了 `vitest` 这个别名的行为：从 `vitest` 导入的测试，第一个参数现在是 context 而不是 `done`，mock 也会在每个测试前清空。旧测试若依赖这些，先显式从 `bun:test` 导入，把行为固定下来。

![升级 Bun 1.5 时三类异步断言的核对清单](/imgs/202612/2026-12-21-bun-1-5-async-assertions-no-await-infographic-1.jpg)

把这三件事记住就够了：断言不再阻塞，后续代码会抢跑，补一个 `await` 就回到原来的时序。升级本身没问题，问题在于你以为它还在等。

一句话收尾：测试变快不一定是优化，也可能是它不干活了。核对那三类断言，比盯着报错有用。

## 参考资料

1. Bun 1.5 官方发布说明：https://bun.sh/blog/bun-v1.5（"Async assertions need await"一节）
2. Bun issue #44833：bun test 异步断言行为变更
3. 本地实测：Docker 镜像 `oven/bun:1.4.0` 与 `oven/bun:1.5.0`，同一组用例双版本对照
