---
title: "GitHub 每日开源精选 · 2026-12-15｜bash -n 没报错，为什么一个文件被拆成了两个？"
published: 2026-12-15
draft: false
description: "用 ShellCheck 找到被拆开的参数，再用三个真实输入验证修法。附从故障复现到 CI 回归的完整例子。"
tags: [GitHub, 开源, Shell, 命令行]
category: 技术分享
lang: zh-CN
author: Cyber先锋社
series: GitHub每日精选
seriesOrder: 47
githubRepos:
  - {name: koalaman/shellcheck, id: 6731432}
---

月报脚本一直吃 `report.txt`，直到有人上传了一份 `weekly report.txt`。奇怪的是，输出里既出现了 `weekly`，也出现了 `report.txt`，就是没有那个完整的文件名。更奇怪的是，`bash -n` 什么也没说。

这个问题值得单独写，因为第一反应往往是查权限、查工作目录，甚至把文件重命名了事。其实从这两条报错就能猜到一个方向：**在打开文件之前，参数已经被拆错了。** 用三份合成文件就能查实。

```bash
cd "$(mktemp -d)" || exit 1
printf 'one\n' > report.txt
printf 'one\ntwo\n' > 'weekly report.txt'
printf 'one\ntwo\nthree\n' > ./-report.txt
cat > count.sh <<'SH'
#!/usr/bin/env bash
report=${1:?pass a report path}
wc -l $report
SH

bash -n count.sh
bash count.sh 'weekly report.txt'
shellcheck count.sh
```

![ShellCheck 实录：语法检查退出码为 0，但运行时产生两条路径；SC2086 指向脚本内的变量](./images/github-daily-2026-12-15/shellcheck-actual.webp)

## 这次故障可能连红灯都没有

这个样例故意保留了另一份 `report.txt`。错误脚本先尝试读不存在的 `weekly`，然后真的读到 `report.txt`，在标准输出里留下一行看起来像结果的东西。假如调用方捡起输出里的第一个数字，却不看退出码，月报就会拿到 **1**，不是正确的 **2**。比单纯报错更难查的是：一份错误的结果长得很正常。

调用时，路径已经用了引号：`bash count.sh 'weekly report.txt'`。要修的是脚本内的再次展开。[ShellCheck 的 SC2086 说明](https://www.shellcheck.net/wiki/SC2086)解释了为什么：未加引号的变量在这里会经过分词，还可能被当作通配符展开。`bash -n` 只检查脚本能不能解析；这样的写法语法上完全成立。

把最后一行改成：

```bash
wc -l -- "$report"
```

引号保证路径是一个参数；`--` 告诉 `wc` 后面的内容不是选项。所以它还能读 `-report.txt`。下面这个看起来只差一点的修法，遇到连字符开头的名字时仍然有问题：

```bash
wc -l "$report"
```

如果程序一次要处理多个不同文件名，不要把它们交给一个用空格拼起来的字符串；Bash 有数组，可以用 `"${files[@]}"` 逐项传入。先弄清楚要传一个参数还是多个，再决定写法。

## 留下一条能防复发的回归

保存修好的 `count.sh` 后，把三个文件一起跑。只检查数字和退出状态，跑不同版本的 `wc` 时也不必依赖左侧空格怎么排：

```bash
set -eu
shellcheck count.sh

check_count() {
  output=$(bash count.sh "$1") || return 1
  actual=$(printf '%s\n' "$output" | awk 'NR == 1 {print $1}')
  if [ "$actual" != "$2" ]; then
    printf 'FAIL: %s expected %s, got %s\n' "$1" "$2" "$actual" >&2
    return 1
  fi
  printf 'PASS: %s -> %s\n' "$1" "$actual"
}
check_count report.txt 1
check_count 'weekly report.txt' 2
check_count '-report.txt' 3
```

![终端实录：普通文件、带空格文件、连字符开头文件分别返回 1、2、3](./images/github-daily-2026-12-15/shell-regression-actual.webp)

这三项不是随手挑的：第一项守住旧行为，第二项防止路径被拆，第三项防止路径被当成选项。如果项目需要把这个数字交给下游，接口最好只输出数字，文件名和说明留给日志；这里保留 `wc` 的原输出，是为了让错读的文件名看得见。以后脚本再出「找不到文件」，我会先问终端打印的是不是原来那个**完整**路径，再决定查权限还是查参数。
