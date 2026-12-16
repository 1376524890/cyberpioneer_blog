---
title: "GitHub 每日开源精选 · 2026-12-16｜两份 CSV 都有 4 行，怎么还漏发了两单？"
published: 2026-12-16
draft: false
description: "用 DuckDB 按订单号对比两份 CSV，查出总行数掩盖的漏单、重复和意外记录。附可复跑样例。"
tags: [GitHub, 开源, SQL, DuckDB, 数据分析]
category: 技术分享
lang: zh-CN
author: Cyber先锋社
series: GitHub每日精选
seriesOrder: 48
githubRepos:
  - {name: duckdb/duckdb, id: 138754790}
---

计划发 4 单，仓库导出也有 4 条。按行数对账，今天可以下班了。偏偏有两单没出现在导出里：一单重复了一次，另外还混进一条不在计划里的记录。多的两条正好补上少的两条，合计一栏看不出任何异常。

这是一个合成例子，但复现只需要两份小文件。今天用的项目是 [DuckDB](https://github.com/duckdb/duckdb)，它能直接用 SQL 查询 CSV。值得带走的也不是哪条安装命令，而是这个对账顺序：**先确定用什么认同一笔，再比较每笔出现的次数。**

## 行数一样，先看看有几个不同的单号

在空目录准备样例：

```bash
printf 'order_id\n0017\n0018\n0019\n0020\n' > expected.csv
printf 'order_id\n0017\n0017\n0018\n0099\n' > shipped.csv
python -m pip install duckdb==1.4.3
```

下面用 Python 客户端跑 SQL，不需要启动数据库服务。保存为 `run_sql.py`：

```python
import sys
from pathlib import Path
import duckdb

duckdb.sql(Path(sys.argv[1]).read_text()).show()
```

再把这段保存为 `simple.sql`，执行 `python run_sql.py simple.sql`：

```sql
SELECT 'expected.csv' AS file, count(*) AS rows,
       count(DISTINCT order_id) AS distinct_ids
FROM read_csv('expected.csv', all_varchar=true)
UNION ALL
SELECT 'shipped.csv', count(*), count(DISTINCT order_id)
FROM read_csv('shipped.csv', all_varchar=true);
```

![DuckDB 样例实录：两份 CSV 各 4 行，但出货表只有 3 个不同单号](./images/github-daily-2026-12-16/counts.webp)

现在只知道出货表有重复，还不知道漏了谁。甚至两边的去重计数都一样，也不能放心：把计划里的 `0020` 换成不该出现的 `0099`，仍然是 4 个不同单号。**计数用来提示有问题，差异清单才是能交给人处理的东西。**

样例刻意把单号写成 `0017`。订单号是标识，不能因为长得像数字就主动去掉前导零。这里用 [`all_varchar=true`](https://duckdb.org/docs/stable/data/csv/overview.html) 按文本读。真实文件还有金额列时，可以只把单号显式设为文本，金额另按自己的类型处理。要是上游导出前已经把 `0017` 改成 `17`，读成文本也找不回那两个零。

## 把两边都按单号压成一行，再对账

不要上来就连两张明细表。假设同一个单号在左边出现 2 次、右边出现 3 次，直接按单号连接会得到 6 行；这 6 行既不是计划量也不是实际量。先把每张表聚合成「单号 → 行数」，再用 [`FULL OUTER JOIN`](https://duckdb.org/docs/stable/sql/query_syntax/from.html) 保留只在任一边出现的单号。

保存为 `reconcile.sql`，执行 `python run_sql.py reconcile.sql`：

```sql
WITH expected AS (
    SELECT order_id, count(*) AS n
    FROM read_csv('expected.csv', all_varchar=true)
    GROUP BY order_id
), shipped AS (
    SELECT order_id, count(*) AS n
    FROM read_csv('shipped.csv', all_varchar=true)
    GROUP BY order_id
)
SELECT coalesce(e.order_id, s.order_id) AS order_id,
       coalesce(e.n, 0) AS expected_rows,
       coalesce(s.n, 0) AS shipped_rows,
       coalesce(s.n, 0) - coalesce(e.n, 0) AS delta
FROM expected e FULL OUTER JOIN shipped s USING (order_id)
WHERE coalesce(e.n, 0) <> coalesce(s.n, 0)
ORDER BY order_id;
```

![DuckDB 样例实录：0017 多一行，0019 和 0020 各缺一行，0099 是额外记录](./images/github-daily-2026-12-16/differences.webp)

现在可以分派核查：问仓库为什么 `0017` 重复，追 `0019` 和 `0020` 的去向，再核对 `0099` 是否进错批次。正常的 `0018` 不出现在结果里。想验一下查询有没有筛错，把样例出货表替换成计划表再跑一次；这时应该返回零行。

## 有一种「重复」不能删

上面假设每条记录代表一个订单。如果同一订单允许分包，一个单号出现两次可能完全正常。那就按双方都具备的「订单号 + 包裹号」对账；如果两边只有商品和件数，按订单号与商品分组、比较件数，而不是硬比行数。空单号也要单列出来，不能拿空值给两条记录配对。

查询结果只能说明**这两份文件在哪里对不上**。它不能证明仓库一定没发货，也不能区分导出漏行、跨日或取消订单。实际拿到文件，先固定同一批次和截单时间，再跑差异清单。这样第二天哪怕变成四万行，仍然只用人工看对不上的那几行。
