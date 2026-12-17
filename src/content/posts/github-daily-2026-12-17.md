---
title: "GitHub 每日开源精选 · 2026-12-17｜12 个提交之后，哪一次让手机页面横向溢出了？"
published: 2026-12-17
draft: false
description: "用 Git 自带的 bisect 和一条能重复运行的检查定位回归。"
tags: [GitHub, 开源, Git, 调试, 前端]
category: 技术分享
lang: zh-CN
author: Cyber先锋社
series: GitHub每日精选
seriesOrder: 49
githubRepos:
  - {name: git/git, id: 36502}
---

前一版在 360px 的手机屏幕上能正常打开，新版却多出一条横向滚动条。中间合了 12 个提交，有人改过卡片宽度，也有人动过容器。挨个挑看起来可疑的提交，通常会先找错人。更省事的问题是：**哪个提交第一次让同一项检查从通过变成失败？**

今天看的是 [Git](https://github.com/git/git) 自带的 `bisect`。下面用一个本地合成仓库实跑：已知正常版的卡片最小宽度是 320px，当前版是 420px。为了让例子不用装浏览器，检查的是配置值能不能放进 360px，**不把它当成真实页面测试**。

## 先检查两端，别急着折半

下面的脚本在空目录里建一个独立仓库：初始提交有 `known-good` 标签，随后 12 个提交里只有第 7 个改宽度。保存为 `make-demo.sh` 并执行 `sh make-demo.sh`：


```sh
#!/bin/sh
set -eu
git init -q -b main layout-demo
cd layout-demo
git config user.name Demo
git config user.email demo@example.invalid
printf 'card_min=320\n' > layout.conf
git add layout.conf
git commit -qm 'baseline: fit a 360px viewport'
git tag known-good
for n in 1 2 3 4 5 6 7 8 9 10 11 12; do
  if [ "$n" = 7 ]; then
    printf 'card_min=420\n' > layout.conf
    git commit -qam 'increase minimum width to 420px'
  else
    git commit --allow-empty -qm "change $n"
  fi
done
```


在 `layout-demo` 的上一级保存 `check-width.sh`。放在仓库外，是为了让 Git 切换到较早的提交时，检查脚本还在原处。


```sh
#!/bin/sh
[ -r layout.conf ] || exit 125
width=$(sed -n 's/^card_min=//p' layout.conf) || exit 125
case "$width" in ''|*[!0-9]*) exit 125 ;; esac
if [ "$width" -le 360 ]; then
  printf 'PASS: %s <= 360\n' "$width"
  exit 0
fi
printf 'FAIL: %s > 360\n' "$width"
exit 1
```


进入 `layout-demo`，跑 `sh ../check-width.sh`。新版输出 `FAIL: 420 > 360`；用 `git show known-good:layout.conf` 核对旧版是 320。拿到真实项目后，建议在两个版本都跑同一条回归检查，不要单靠记忆标记「上周还好好的」。

![合成仓库终端实录：当前卡片宽度 420，已知正常版 320](./images/github-daily-2026-12-17/endpoints.webp)

## 让 Git 找边界，人只看那一次改动


```sh
git bisect start HEAD known-good
git bisect run sh ../check-width.sh
```


这次实际检查了 4 个中间版本：第 6 个通过，第 9、8、7 个失败。最后 Git 给出 `first 'bad' commit`，正是把最小宽度改为 420px 的提交。别只抄那个哈希：用 `git show <提交哈希> -- layout.conf` 看变量从 320 变成 420，确认它解释得通，再用 `git bisect reset` 回到原分支。下面是本次输出，省去重复的进度行；你自己复跑时哈希不同，不影响结论。

![合成仓库终端输出节选：第 6 个提交通过，逐步定位到第 7 个](./images/github-daily-2026-12-17/bisect.webp)

## 测不到和测失败，是两回事

[Git 官方手册](https://git-scm.com/docs/git-bisect)里，`0` 代表通过，`1` 可以代表检查命中故障，`125` 代表这个版本无法判断。旧版缺配置、构建环境不兼容、测试窗口没打开，都不是「确认发生横向溢出」。把它们也当成失败，你最后定位到的可能是第一次更换构建工具，而不是第一次变宽。挨着边界的版本如果都测不了，Git 也可能只给出几个候选。

迁移到真实前端时，换成一条固定条件的浏览器检查。例如锁定同一路由、同一份测试数据和 360px 视口，等目标卡片渲染完，检查根页面是否超宽；如果问题只出在会话容器，就量那个容器。假如故障在这段历史里修过又复发，先缩小到一次明确的「正常 → 失败」区间，否则找到的未必是最早那次。

定位回归的诀窍不是多翻几次提交，而是先写出一句每个版本都能回答的「这一次到底坏没坏」。
