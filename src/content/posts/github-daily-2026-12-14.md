---
title: "GitHub 每日开源精选 · 2026-12-14｜本地明明改成 2.5 秒，怎么提交的还是 250 毫秒？"
published: 2026-12-14
draft: false
description: "一份七行配置、三个不同版本。用 bat 和 delta 核对已暂存的改动，再对即将提交的内容跑校验。"
tags: [GitHub, 开源, Git, 命令行]
category: 技术分享
lang: zh-CN
author: Cyber先锋社
series: GitHub每日精选
seriesOrder: 46
githubRepos:
  - {name: sharkdp/bat, id: 130464961}
  - {name: dandavison/delta, id: 193526915}
---

评审留言：「第 4 行的重试窗口是 250 毫秒，比一次请求的超时还短。」你打开编辑器，第 4 行明明是 `2500`。先别回「我这儿不是」。他可能在看你上一次 `git add` 的快照，而你在看最后一次保存的文件。

拿一个临时仓库复现。示例只是周报配置，不会启动任务、发邮件或推送远端：

```bash
cd "$(mktemp -d)" || exit 1
git init -q
cat > report.json <<'JSON'
{
  "job": "weekly-report",
  "request_timeout_ms": 800,
  "retry_window_ms": 1500,
  "send_email": true,
  "timezone": "Asia/Shanghai"
}
JSON
git add report.json
git -c user.name=Demo -c user.email=demo@example.invalid commit -qm baseline
sed -i.bak -e 's/: 1500/: 250/' -e 's/: true/: false/' report.json
git add report.json
sed -i.bak 's/: 250,/: 2500,/' report.json
rm report.json.bak
```

## 第 4 行没变，变的是它的来源

[bat](https://github.com/sharkdp/bat#installation) 可以让两份内容按同一套行号对照。第一条读磁盘文件；第二条用 `git show :report.json` 取暂存区快照。管道没有文件名，所以显式指定 JSON。有的 Debian 包把命令叫 `batcat`。

```bash
bat --paging=never --style=numbers --line-range 2:7 report.json
git show :report.json |
  bat --paging=never --style=numbers -l json --line-range 2:7
```

![bat 终端实录：工作区第 4 行是 2500，暂存区第 4 行还是 250](./images/github-daily-2026-12-14/bat-actual.webp)

别漏看第 5 行：两边都是 `false`，所以普通 `git diff` 不会再告诉你「邮件发送已关闭」。要是这笔提交并不打算关邮件，只修第 4 行还不够。两份文件的差别解释了为什么会看走眼，接下来还要看这笔提交相对原来的行为改了什么。

## 两份 diff 回答两个问题

[delta](https://dandavison.github.io/delta/side-by-side-view.html) 只负责让差异好读，比较哪份文件还是 Git 说了算。不用改全局 Git 配置：

```bash
git --no-pager diff --cached -- report.json |
  delta --side-by-side --line-numbers --width 100
git --no-pager diff -- report.json |
  delta --side-by-side --line-numbers --width 100
```

![delta 终端实录：上半比较已提交与已暂存，下半只显示尚未暂存的修正](./images/github-daily-2026-12-14/delta-actual.webp)

上半是 `1500 → 250`，还改了邮件开关；下半只剩 `250 → 2500`。如果你正在看「马上要提交什么」，用上半段；如果你正在找「哪行还没加进去」，用下半段。终端不够宽时，去掉 `--side-by-side --width 100` 就好，别为了并排让键名全折到下一行。

## 修正要在即将提交的版本上验收

这个例子的业务约束是假设重试窗口至少能容纳一次完整请求。把约束写成检查，先跑一遍，再重新暂存并复跑：

```bash
git show :report.json | python3 -c '
import json, sys
p = json.load(sys.stdin)
if p["retry_window_ms"] < p["request_timeout_ms"]:
    sys.exit("重试窗口小于单次请求超时")
print("OK: retry window covers one request")
'
```

第一次会失败，哪怕编辑器里已经是 `2500`。确认邮件开关也符合本次需求后，再 `git add report.json` 并重跑；此时检查通过，`git diff --cached` 里应是 `1500 → 2500`。真实服务的重试窗口如果有其他定义，检查条件也跟着变。能复用的不是这条毫秒限制，而是**提交前查暂存区，CI 查已提交文件**。两边检查同一条规则，但要喂对输入。
