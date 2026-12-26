---
title: "GitHub 每日开源精选 · 2026-12-26｜别再拿 Excel 打开数据库，三个开源工具各有绝活"
published: 2026-12-26
draft: false
description: "DB Browser for SQLite 直接翻看本地数据库文件，Beekeeper Studio 让日常查询更顺手，DBeaver 则能把陌生数据库的表关系画出来。"
tags: [GitHub, 开源, 数据库, SQL]
category: 技术分享
lang: zh-CN
author: Cyber先锋社
series: GitHub每日精选
seriesOrder: 56
githubRepos:
  - {name: sqlitebrowser/sqlitebrowser, id: 19416551}
  - {name: beekeeper-studio/beekeeper-studio, id: 198484780}
  - {name: dbeaver/dbeaver, id: 44662669}
---

做一个本地小项目，数据存进了 `app.db`。过几天想看看里面到底有什么，才发现它既不是 Excel，也不能用文本编辑器打开。写个脚本当然行，但每想检查一个字段就改一次代码，属实没必要。

数据库客户端也不必一步到位装个又大又全的 IDE。今天这三个项目分别适合翻文件、写查询和摸清数据库结构。配图使用同一套虚构的订单数据，展示对应操作效果，不是软件运行截图。

## 01｜双击一个数据库文件，像翻表格一样检查：DB Browser for SQLite

![本地 SQLite 数据浏览示意：订单 104 的待处理状态与空付款时间一目了然](./images/github-daily-2026-12-26/01.svg)

*原创操作示意：对本地样例进行状态筛选，定位尚未付款的两笔订单。*

如果你在 Python、移动端或者桌面应用开发中遇到 SQLite 文件，DB Browser for SQLite 值得收藏。它把本来需要敲命令才能完成的事情拆成几个常用视图：浏览表结构、查看数据、执行 SQL、导入和导出数据。

比如订单列表明明显示四笔订单，程序却只统计了两笔。先用它打开自己的数据库副本，在 Browse Data 中选择订单表，检查 `status` 字段，再筛选待处理记录。示例里的两笔订单并未支付，付款时间为空；这比看着一个总数猜测程序哪里写错了直观得多。还可以在 Execute SQL 中验证自己的查询条件，甚至直接导出查询结果供别人核对。

它也很适合接手别人留下的实验数据：先看有哪些表、每张表有哪些字段，再决定要不要写脚本处理，而不是拿着一个几百 MB 的文件直接盲猜结构。软件里的编辑、删除和写入是真实的数据库操作。碰到正在被应用使用的数据库，建议先使用应用提供的备份，而不是随意复制或修改正在写入的文件；特别是启用了 WAL 的 SQLite，单独复制主文件不一定是完整快照。

这个项目专注于 SQLite 和 SQLCipher，不是 PostgreSQL 或 MySQL 的通用客户端。如果数据已经迁到了服务器，就该换下一类工具了。

项目：[DB Browser for SQLite](https://github.com/sqlitebrowser/sqlitebrowser)（MPL-2.0 / GPL-3.0-or-later 双许可） · [官方下载](https://sqlitebrowser.org/)

## 02｜每天写 SQL，界面越清爽越好：Beekeeper Studio

![SQL 编辑示意：按照订单状态进行分组，结果分别为 paid 2 条、pending 2 条](./images/github-daily-2026-12-26/02.svg)

*原创操作示意：上方保存日常查询，下方直接阅读聚合后的结果。*

Beekeeper Studio 比较像是给经常写查询的人准备的工作台。它的社区版支持 MySQL、PostgreSQL、SQLite 等常见数据库，提供语法高亮、自动补全、查询历史和数据表浏览。重点不是让你少写一句 SQL，而是把连接、查询和结果放在同一个容易理解的界面里。

比如每天要核对付费订单数、待处理订单数。可以先把这类查询整理成可反复使用的 SQL，在编辑器中运行，并从结果表格直接查看两组计数。临时需要查某个订单时，另开一个查询标签即可，不必把原来那段写了一半的 SQL 改掉。需要找之前执行过的语句，还可以利用查询历史。

它适合日常数据排查、简单报表和后端开发。如果不想让检查工作意外变成修改数据，给客户端使用一个只有读取权限的数据库账号，比在界面里小心翼翼地躲开编辑按钮更可靠。

注意 Beekeeper Studio 并非所有功能都免费开源：社区版采用 GPL-3.0，商业功能有独立许可。准备接入不常见的数据库引擎之前，先看官方 README 的数据库支持表，确认免费版本是否覆盖所需功能。

项目：[Beekeeper Studio](https://github.com/beekeeper-studio/beekeeper-studio) · [官网](https://www.beekeeperstudio.io/)

## 03｜拿到一堆陌生的表，先让它画张关系图：DBeaver

![关系图示意：customers、orders 与 order_items 通过主外键关联，能追踪订单及其明细](./images/github-daily-2026-12-26/03.svg)

*原创结构示意：通过外键识别订单所属客户和订单包含的商品，而不是凭字段名称猜关系。*

第一次接手一个完整的业务系统，真正难的往往不是连上数据库，而是弄清几十张表分别负责什么。

DBeaver Community 的优势就在这里。它支持多种主流数据库，可以在导航器内查看表、索引、约束和视图，也可以通过 Diagram 视图观察数据库已有的表关系。拿订单系统举例，看到 customers 的主键被 orders 引用，再看到订单明细引用订单主键，便能理解为什么一条订单可能包含多种商品，以及直接连接明细表时为什么可能把一笔订单统计成多笔。

再进一步，写出的 SQL 很慢时，还可以利用受支持数据库的执行计划，看数据库实际采用了哪些访问路径。这类工具在处理复杂查询、迁移结构或理解陌生项目时，比单纯的数据表浏览器多出不少发挥空间。不过图里能自动显示的外键关系取决于数据库实际声明的约束；没有声明外键的旧系统，仍需要结合业务代码核实。DBeaver 也有独立的商业版本，并非所有高级功能都包含在社区版中。

项目：[DBeaver Community](https://github.com/dbeaver/dbeaver)（Apache-2.0） · [关系图文档](https://dbeaver.com/docs/dbeaver/ER-Diagrams/) · [执行计划文档](https://dbeaver.com/docs/dbeaver/Query-Execution-Plan/)

---

如果平时只是检查本地 `.db` 文件，装第一个已经够用了；经常面对 SQL 查询窗口，可以试试第二个；需要从零理解一套陌生业务系统，第三个更值得留在工具箱里。

工具不必三个都装。先解决手里的那个问题，才是开源工具真正省时间的地方。
