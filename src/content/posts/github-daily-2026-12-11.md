---
title: "GitHub 每日开源精选 · 2026-12-11｜改一行就能跑，何必在三个终端里找命令？"
published: 2026-12-11
draft: false
description: "用 Just 给日常命令起名，用 Watchexec 只重跑真正受影响的检查。附一份从空目录起步的 Python 小例子。"
tags: [GitHub, 开源, 命令行, Python]
category: 技术分享
lang: zh-CN
author: Cyber先锋社
series: GitHub每日精选
seriesOrder: 43
githubRepos:
  - {name: casey/just, id: 61349723}
  - {name: watchexec/watchexec, id: 68546136}
---

接手一个小项目，README 上写着「运行测试」；到底是在仓库根目录跑，还是先去 `backend/`，得再翻一次群聊。终于找对命令，改两行代码，又要切回终端按 ↑。要是上一条是全量构建，恭喜，接下来可以去倒杯水。

这种项目不一定缺一个更复杂的构建系统。有时只差两件事：把常用命令放在一个大家都找得到的地方，再让文件改动触发那条足够快的检查。今天这两个工具刚好各管一件。

## Just：仓库里应该有一份能运行的菜单

[Just](https://github.com/casey/just) 是命令运行器。把常用命令写进仓库根目录的 `justfile`，同事用 [`just --list`](https://just.systems/man/en/listing-available-recipes.html) 看有哪些入口，不必先读完安装指南才知道测试命令叫什么。命令的参数和工作目录也由项目写下来，不用靠每个人的 shell 历史补齐。

从一个可手算的小例子开始。在空目录下建 `tests/test_total.py`，写一个两行订单的测试。然后把下面的 `justfile` 放在根目录。示例沿用 `python`，本机如果只有 `python3`，只改这一处即可。

```python
import unittest

class TestTotal(unittest.TestCase):
    def test_two_items(self):
        self.assertEqual(sum([19, 25]), 44)
```

```makefile
# 跑本地快速测试
test:
    python -m unittest discover -s tests -v

# 只检查测试目录的 Python 文件能否编译
syntax:
    python -m compileall -q tests
```

![同一项目里，just --list 列出 test 与 syntax，just test 执行两行订单合计用例](./images/github-daily-2026-12-11/just-recipes.webp)

*原创终端示意，展示命令与预期结果，不是项目官方截图。完整参数见 [Just 手册](https://just.systems/man/en/)。*

这个分层有个实用好处：以后测试切到别的框架，只要 `just test` 仍然表示「跑本地快速测试」，文档、编辑器快捷键和监听器都不用跟着重配。如果项目已经用 Make 根据文件时间戳重编译目标，留着 Make；别为了换一套菜单把增量编译也重写一遍。Just 不会帮忙装 Python，也不会自动同步大家的依赖版本。

小团队可以从两个入口开始：`just test` 跑常用用例，`just syntax` 只做语法检查。后者跑得更快，但通过只代表文件能编译，连那条订单断言都不会执行。在 README 里把两者的区别写成一句话，比取名 `check1`、`check2` 有用。还有一个容易踩到的点：这里的 `discover -s tests` 是以 `tests/` 为起点找用例；真项目若有额外的导入路径或环境变量，就把设置写进配方或调用的项目脚本，别要求新人照着截图手动导出一串变量。

## Watchexec：监视器只需要知道什么时候跑

[Watchexec](https://github.com/watchexec/watchexec) 监听文件变化，再执行你给它的命令。刚才的例子不看整个仓库，只看 `tests/` 里的 Python 文件。在根目录开一个终端：

```bash
watchexec --watch tests --exts py --debounce 300ms -- just test
```

默认启动时会先跑一遍。然后把测试的期望值从 `44` 改成 `45`，存一次，预期会看到 `44 != 45`；改回来再存，应该恢复为 `OK`。另开终端在根目录修改 README，不应该触发同一条测试。三个动作分别验了启动、重跑和监听范围，比盯着屏幕问「它活着没」更有用。

![Watchexec 只看 tests 下的 Python 文件，保存后先显示 44 不等于 45，改回后测试通过](./images/github-daily-2026-12-11/watchexec-test-loop.webp)

*原创操作示意，结果对应上面的合成用例。过滤、合并文件事件和进程处理见 [Watchexec 命令手册](https://github.com/watchexec/watchexec/blob/main/doc/watchexec.1.md)。*

`--debounce 300ms` 给编辑器一小段时间把一次保存产生的多个文件事件合在一起，不是让测试固定每 300 毫秒重跑。如果检查很慢，命令仍在运行时又发生变更，默认不会每次都排一个新进程。先把检查缩到能在几秒内给反馈，再决定是否需要排队；可以查手册里的 `--on-busy-update queue`。我不会给测试随手加上 `--restart`：有人在运行较慢的检查时连按三次保存，结果可能是每次都在中间被打断。那比按 ↑ 更令人困惑。

真正搬进项目时，监听路径要跟代码放置方式一起改，比如另外加上 `--watch src`。但别图省事直接盯全仓库、全后缀又把生成物写回监听目录；否则一次更新可能让输出再触发下一次更新。发布、数据库迁移和会写共享环境的动作也别接到保存事件上。快速反馈和正式执行不是一个按钮。

还有一种情况，改了代码却一次都没重跑：刚才那个命令只监听 `tests/`，留在根目录的业务模块不在范围内。排查时，我会先手动跑 `just test`，确认不是测试命令本身出错；再保存一个明确命中过滤条件的 `test_total.py`，确认监听是否触发。两个动作能把「命令跑不通」和「命令根本没跑」分开。远程挂载目录也可能收不到原生事件，再考虑 [`--poll`](https://github.com/watchexec/watchexec/blob/main/doc/watchexec.1.md)，不必一上来把监听范围扩大到整个仓库。

如果只能先装一个，我会先选 Just：先让「这个仓库怎么跑」有一个确定答案。等 `just test` 已经快到愿意每天跑十几次，再交给 Watchexec。全量回归还是留在提交前或 CI；编辑器旁的终端，只负责告诉你刚才那一下改坏了没有。
