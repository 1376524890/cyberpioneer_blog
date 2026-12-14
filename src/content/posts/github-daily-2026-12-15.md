---
title: "GitHub 每日开源精选 · 2026-12-15｜脚本在本机能跑，怎么一遇到空格就歇了？"
published: 2026-12-15
draft: false
description: "用 ShellCheck 找出被拆开的文件名，再用 shfmt 整理脚本格式。附可复制的本地练习和 CI 检查方式。"
tags: [GitHub, 开源, Shell, 命令行]
category: 技术分享
lang: zh-CN
author: Cyber先锋社
series: GitHub每日精选
seriesOrder: 47
githubRepos:
  - {name: koalaman/shellcheck, id: 6731432}
  - {name: mvdan/sh, id: 49766020}
---

文件叫 `report.txt`，脚本跑得好好的。改名成 `weekly report.txt`，同一条命令突然说找不到文件，还报了两次。你回头看提交：就几行 Shell，一行都没写错语法。更麻烦的是，下一个人来修，顺手把缩进也刷了一遍，评审又得从一屏改动里把那对引号找出来。

今天这俩工具正好分工：**ShellCheck 找可疑行为，shfmt 统一代码长相**。先拿一份只读文件的小脚本试，不碰已有仓库，也不需要云服务。

## ShellCheck：引号少一对，文件多一份

[ShellCheck](https://github.com/koalaman/shellcheck) 是 Shell 脚本静态检查器。它不用执行脚本，就能从源码里指出常见的引用、变量和兼容性问题。下面在一个临时目录里造一份文件：

```bash
cd "$(mktemp -d)" || exit 1
printf '%s\n' 'weekly notes' > 'weekly report.txt'
cat > report.sh <<'SH'
#!/usr/bin/env bash
report=${1:?请传入文件名}
wc -l $report
SH

bash -n report.sh
shellcheck report.sh
```

第一条检查安安静静：脚本能被 Bash 解析。第二条会指出第 3 行的 `SC2086`。在这个命令里，未加引号的 `$report` 展开后会被拆词；文件名里那个普通空格，把一次读取变成了对 `weekly` 和 `report.txt` 的两次查找。类似写法遇到通配符，还可能匹配到当前目录里的其他文件。语法完全合法，恰好是最容易漏掉的一类错误。

![ShellCheck 原创操作示意：语法检查通过，SC2086 把问题定位到未加引号的变量](./images/github-daily-2026-12-15/shellcheck.webp)

*原创终端示意，保留关键诊断编号；[ShellCheck 项目](https://github.com/koalaman/shellcheck)采用 GPL-3.0 许可，[SC2086 说明](https://www.shellcheck.net/wiki/SC2086)有更多例子。*

把最后一行修成 `wc -l -- "$report"`，再跑 `shellcheck report.sh` 和 `bash ./report.sh 'weekly report.txt'`。这次应该显示一行。引号让路径作为一个参数传入；`--` 则结束选项解析，避免以连字符开头的名字被当作参数选项。两者解决的是不同的问题，不能相互替代。

也别见变量就套一层引号然后收工。如果脚本本来就要传多个文件，在 Bash 里用数组保存边界，再用 `"${files[@]}"` 展开；把几个文件名拼成一个长字符串，回头再拆，谁也不知道哪些空格属于文件名。这类问题改的是参数结构，检查器只负责指出可疑的那一行。修完用普通文件名、带空格的名字各跑一次，比仅看检查绿灯安心。

## shfmt：格式先单独看，再决定要不要落盘

[shfmt](https://github.com/mvdan/sh) 是 `mvdan/sh` 项目里的命令行格式化器。刚解决的是参数边界，接下来才轮到缩进。拿刚才的思路写个「非空才统计」的版本，故意让格式乱一点：

```bash
cat > count.sh <<'SH'
#!/usr/bin/env bash
report=${1:?请传入文件名}
if [[ -s "$report" ]];then
wc -l -- "$report"
fi
SH
shfmt -i 2 -d count.sh
```

`-i 2` 采用两个空格缩进，`-d` 列出格式差异，不改磁盘文件。你会看到 `then` 前补了空格，`wc` 往右移了两格。确认符合项目习惯再跑 `shfmt -i 2 -w count.sh` 写回；如果想先看看整个格式化后的文件，去掉 `-d`，也不加 `-w`，输出就走标准输出。

![shfmt 原创操作示意：只读 diff 对照 then 前空格和条件块缩进](./images/github-daily-2026-12-15/shfmt.webp)

*原创 diff 示意，基于上面的 Bash 示例。安装和各选项见 [shfmt 官方文档](https://github.com/mvdan/sh#shfmt)，项目采用 BSD-3-Clause 许可。*

刚接手一个老仓库时，我会先对本次修改的脚本跑 `-d`，不一上来对全仓库 `-w`。如果团队要统一历史文件，给它一笔单独提交。这样下次追查是哪条修改让报告少了一列，修行为的 diff 里不会混着几十处缩进变化。也要先看脚本声明的解释器：开头写的是 `#!/bin/sh`，部署就得按目标环境的 `sh` 验证；别因为本地用 Bash 执行正常，就把两者当成一回事。

## 我会怎么放进 CI

先只检查项目维护的入口脚本，不碰供应商代码或生成文件。下面以两个练习脚本为例，两步分别报错：

```bash
shellcheck report.sh count.sh
shfmt -i 2 -d report.sh count.sh
```

前一步报错，读诊断编号，找一个输入验证自己的修法；后一步报错，看 diff，不让 CI 自动回写分支。另留一条真实的冒烟命令，比如对带空格的测试文件跑一次，检查输出和退出码。ShellCheck 不会替你确认上游文件有没有生成，shfmt 也不知道一行输出对下游到底意味着什么。**三步都短，但各管一件事：读脚本、看改动、跑输入。**
