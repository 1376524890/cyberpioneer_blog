---
title: "GitHub 每日开源精选 · 2026-12-14｜「只改了一行」，为什么 diff 红了半屏？"
published: 2026-12-14
draft: false
description: "用 bat 对上报错行，再用 delta 并排核对改动。拿一份六行配置练手，分清工作区、暂存区和真正会提交的内容。"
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

发布前，同事说把超时改到了 3 秒。你打开 diff，一屏红、一屏绿，里面还夹着格式化工具刚刷过的缩进。仔细找了半天，真正值得问的是一行：代码原来等 800 毫秒，现在要等 3 秒。更巧的是，重试次数也从 2 改成了 4，这一行没有人提。

这类改动最容易在两个地方看漏。一个是别人贴给你的「第 4 行」，你的编辑器打开的却是另一份配置。另一个是你看完工作区，顺手以为那就是下一次提交的内容。今天用一份六行配置串一下：先让 bat 把行号和上下文钉准，再用 delta 把改前和改后并排摆开，最后查一眼暂存区。

## bat：先把别人说的「第 4 行」找准

[bat](https://github.com/sharkdp/bat) 是一个带语法高亮的文件查看器。它能按文件类型着色、显示行号，也能在 Git 工作区里标注改动。最实用的场景是你已经知道文件和行号，只想在终端看上下几行，不想把一份长配置从头滚一遍。

先在一个**新的临时目录**里建一个练习仓库。这里的提交只存在本地，不涉及远程仓库：

```bash
git init -q
cat > app.yaml <<'YAML'
service: reports
upstream:
  endpoint: /api/report
  timeout_ms: 800
  max_retries: 2
  cache: false
YAML
git add app.yaml
git -c user.name=Demo -c user.email=demo@example.invalid commit -qm baseline
bat --paging=never --style=numbers,changes --line-range 2:6 app.yaml
```

现在只会看到第 2 至 6 行，左侧仍显示源文件行号。第 4 行的值是 800，单位看字段名就知道。要把这段贴进工单，保留行号方便复核；要把内容交给下一个程序，去掉这些装饰，用 `cat` 或 bat 的纯文本模式。Ubuntu 或 Debian 的一些包会把可执行命令装成 `batcat`，遇到命令找不到，先看[官方安装说明](https://github.com/sharkdp/bat#installation)。

![bat 原创操作示意：六行 YAML 只显示第 2 至 6 行，仍保留源行号](./images/github-daily-2026-12-14/bat-lines.webp)

*原创终端示意，字段和值来自上面的 YAML。项目提供 MIT 或 Apache-2.0 许可选项，详见 [bat 源码仓库](https://github.com/sharkdp/bat)。*

行号还有个坑：它只对当前这一版文件有意义。要复盘昨天的提交，我会先确认报错对应哪个版本，再看那一版的行。比如试用 `git show HEAD:app.yaml | bat -l yaml` 直接看已提交内容；显式指定 YAML 是因为管道输入没有文件名可供识别。这样不需要先切走正在修改的分支。

## delta：让两组数值站在同一行

[delta](https://github.com/dandavison/delta) 负责给 Git diff 做高亮和排版。并排模式尤其适合比较参数：左边是旧值，右边是新值，行号就在旁边。先别改全局 Git 配置，直接在这个练习仓库把前面两处值改掉：

```bash
python3 - <<'PY'
from pathlib import Path
p = Path("app.yaml")
p.write_text(p.read_text().replace("timeout_ms: 800", "timeout_ms: 3000")
             .replace("max_retries: 2", "max_retries: 4"))
PY
git -c core.pager='delta --side-by-side --line-numbers' diff -- app.yaml
```

第 4 行应该是 `800 → 3000`，第 5 行是 `2 → 4`。把它们放在一起看，就知道为什么值得追问：如果超时是每次尝试的上限，重试又会增加尝试次数，两项变更叠加后，最慢的一次请求可能等得更久。具体上限还要看实现怎么定义重试次数，是否有全局截止时间，以及退避等待是否计入。diff 把问题指出来了，答案还得回代码里找。

![delta 原创操作示意：左右并排核对超时从 800 到 3000 毫秒，重试从 2 到 4](./images/github-daily-2026-12-14/delta-review.webp)

*原创终端示意，基于上面的相同配置；不是官方截图。配置细节见 [delta 官方手册](https://dandavison.github.io/delta/side-by-side-view.html)，项目采用 [MIT 许可](https://github.com/dandavison/delta/blob/main/LICENSE)。*

窄终端上，两列各分一半，恰好会把长 URL 或 SQL 折成好几行。此时把 `--side-by-side` 去掉，只留行号和配色，通常更舒服。命令放进 CI 或脚本时，我会用 `git --no-pager diff` 输出普通补丁；CI 要消费的是数据，不需要终端里的左右两列。

## 半屏红绿里，怎么区分格式变化

前面的例子故意只动了两个值。遇到实际仓库里那种又改参数又跑格式化的提交，可以先用 `git diff --ignore-space-at-eol -- app.yaml` 排掉行尾空格带来的干扰。它不会把前导缩进一起忽略，这对 YAML 很重要：一个字段往右移两个空格，可能换了所属层级，视觉上只是一点空白，程序读到的却是另一份结构。先用默认 diff 看结构调整，再用忽略行尾空格的视图缩小核对范围。

如果一次改动连文件路径也换了，我会先跑 `git status --short`，确认有几个文件、有没有尚未跟踪的新文件。只看 `git diff -- app.yaml` 时，新文件不会自己冒出来。再回头用 bat 分别打开生效配置和示例配置，按实际启动参数确认服务读哪一份。把这一步留到上线后补做，往往就会得到一个熟悉的结论：「代码是改了，但改的不是这台机器用的那份。」

## 最后十秒：看看究竟会提交哪一份

刚才的 `git diff` 比较的是工作区和暂存区。现在执行 `git add app.yaml`，再跑同一条 diff，应该没有输出。那两处修改并没有消失，已经进入暂存区。用下面这条就能重新看到它们：

```bash
git -c core.pager='delta --side-by-side --line-numbers' diff --cached -- app.yaml
```

如果你在 `git add` 后又把重试改成 3，普通 diff 会显示 `4 → 3`，但暂存区比当前提交仍是 `2 → 4`。这也是为什么我会把第二条命令留到按下提交键之前跑。代码审查不用每次都摆出两列，**但要确认你看的，确实是接下来要交出去的那一版。**
