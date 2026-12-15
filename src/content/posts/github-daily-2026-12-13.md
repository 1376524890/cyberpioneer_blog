---
title: "GitHub 每日开源精选 · 2026-12-13｜导入显示成功，负责人那一列哪去了？"
published: 2026-12-13
draft: false
description: "四份同名 CSV，只有两份属于导入目录。用 fd 和 fzf 缩小范围，再用真实批次证据确认导入读的是哪一份。"
tags: [GitHub, 开源, 命令行, 开发工具]
category: 技术分享
lang: zh-CN
author: Cyber先锋社
series: GitHub每日精选
seriesOrder: 45
githubRepos:
  - {name: sharkdp/fd, id: 90793418}
  - {name: junegunn/fzf, id: 13807606}
---

导入界面显示「成功」，活动列表里的负责人却全是空白。群里有人贴了一份 `activities.csv`，表头明明有 `owner`。麻烦是，仓库里还有三份同名文件。继续翻导入器代码之前，先把一个更便宜的问题查清：**大家看的到底是不是同一份文件？**

下面用四份合成 CSV 复现。归档、导入目录和生成目录各有文件，内容有意做得很像：

```bash
lab=$(mktemp -d)
cd "$lab" || exit 1
git init -q
mkdir -p 'imports/spring batch' 'imports/fall batch' archive/2025 generated
printf 'id,title,owner\n1,Welcome,Office\n' > 'imports/spring batch/activities.csv'
printf 'id,title\n1,Welcome\n' > 'imports/fall batch/activities.csv'
cp 'imports/spring batch/activities.csv' archive/2025/activities.csv
cp 'imports/fall batch/activities.csv' generated/activities.csv
printf '/generated/\n' > .gitignore
```

## 先把搜索范围缩到真正会导入的目录

上来就搜 `activities.csv`，确实能找到文件；但归档里那份恰好是完整的，它也是最容易让调查走偏的一份。用 [fd](https://github.com/sharkdp/fd#hidden-and-ignored-files) 分别在仓库根目录和导入目录查一次：

```bash
fd -t f -g 'activities.csv' | sort
fd -t f -g 'activities.csv' imports | sort
```

![fd 终端实录：根目录查到三份同名 CSV，导入目录只剩两份](./images/github-daily-2026-12-13/fd-actual.webp)

图里少了两份东西，原因不同：第一条也找不到 `generated`，因为 `.gitignore` 排除了它；第二条才排除归档，因为搜索起点变成 `imports`。如果任务日志实际指向生成目录，应该去那个目录单独查，例如 `fd --no-ignore -t f -g 'activities.csv' generated`，而不是把忽略规则全关了再从全仓开始猜。Debian 系有些包把命令装成 `fdfind`，参数一样。

## 同名文件用内容分辨

两条路径都叫 `activities.csv`，把名字再输入一遍不会帮你做选择。我会用 [fzf 的预览窗](https://github.com/junegunn/fzf#preview-window) 直接看每个候选的第一屏：

```bash
fd -t f -g 'activities.csv' imports |
  fzf --preview 'sed -n "1,5p" -- {}' \
      --preview-window=right:55% --prompt='fixture> '
```

![fzf 终端实录：左侧选中秋季表，右侧表头只有 id 和 title](./images/github-daily-2026-12-13/fzf-actual.webp)

选到 `fall batch`，右边是 `id,title`；切到 `spring batch`，才多出 `owner`。这个差别肉眼一眼就能看出来。也正因为路径里有空格，不要把结果塞进 `for file in $(...)`：文件内容还没看，就先把路径拆坏了。这个预览只读前五个物理行；字段里有引号或换行时，要用 CSV 解析器，不能拿终端里显示的列数当正式校验。

## 还缺一张能结案的证据

秋季表少一列，说明它能解释现象，**没证明导入任务用的就是它**。下一步去任务详情对文件名、批次号；后台如果保存了原文件，再核对它的表头。只记了文件名就无法区分同名文件，导入记录里值得补一个文件摘要或上传批次 ID。

拿这两个样例给导入器做一条回归也足够：同一个模板，春季表入库，秋季表缺 `owner` 就报告「缺少必需列」，不要导完再生成一列空值。以后再遇到「导入成功但字段为空」，先从任务日志拿到实际文件，而不是从群聊里找一份长得像的。
