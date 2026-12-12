---
title: "GitHub 每日开源精选 · 2026-12-12｜日志里写了 500，这次到底是哪个接口报错？"
published: 2026-12-12
draft: false
description: "用 ripgrep 从代码里找到错误的出处，再用 jq 从 JSON 日志里筛出真正失败的请求。附四行可以直接复现的样例。"
tags: [GitHub, 开源, 命令行, 日志]
category: 技术分享
lang: zh-CN
author: Cyber先锋社
series: GitHub每日精选
seriesOrder: 44
githubRepos:
  - {name: BurntSushi/ripgrep, id: 53631945}
  - {name: jqlang/jq, id: 5101141}
---

同事甩过来一截日志：「接口好像报 500 了。」打开一看，`500` 出现了三回：一次是 HTTP 状态，一次是耗时，一次还躲在备注里。用文本编辑器挨个点过去，确实能找出来。等日志换成十万行，这份耐心就有了新的计量单位。

今天这两个工具放在一起，不是因为它们都能在终端里跑。它们解决的是两个不同的问题：**错误在哪段代码产生？哪些请求真的失败？** 第一个去代码里找字符串，第二个按日志字段算。两步都做对，才不会顺着一条看起来像证据的备注查半天。

## ripgrep：先找到真正写下那句错误的地方

[ripgrep](https://github.com/BurntSushi/ripgrep) 的命令叫 `rg`。你从项目根目录递归搜索时，它默认会遵守 Git 忽略规则，并跳过隐藏文件和二进制文件。通常不必先剔除依赖目录和构建产物，但默认值也不是万能的：如果错误来自另一个仓库，搜遍眼前这个目录也不会有答案。

假设返回体给了一个稳定的业务错误码 `UPSTREAM_TIMEOUT`。在一个空目录创建两处示例：

```bash
mkdir -p src docs
printf '%s\n' '  throw new Error("UPSTREAM_TIMEOUT")' > src/requests.ts
printf '%s\n' 'Example: UPSTREAM_TIMEOUT means the request timed out.' > docs/errors.md

rg -n -F -t ts 'UPSTREAM_TIMEOUT' .
```

`-F` 把搜索项当作字面文本，`-n` 显示行号，`-t ts` 把范围缩到 TypeScript 文件。这次能看到 `src/requests.ts:1`。去掉 `-t ts`，说明文档也会出现。文档那条匹配并没有错，只是同一个字符串在两个地方扮演了不同角色。报错如果可能来自配置或别的语言，反过来就该有意识地放宽文件类型。

![ripgrep 命令对照：全文搜索命中文档和源码，限定 TypeScript 后只保留源码位置](./images/github-daily-2026-12-12/rg-source.webp)

*原创终端示意，基于上面的两份示例文件。安装与搜索规则见 [ripgrep 官方说明](https://github.com/BurntSushi/ripgrep#installation)；项目提供 MIT 或 Unlicense 许可选项。*

遇到「明明文件就在那却搜不到」，先用 `rg --files` 看目标文件是否进入了搜索范围。若需要调试生成目录，就明确指定路径；若只是需要包含隐藏文件，用 `--hidden`。我会先确认漏掉的是哪份文件，不会一上来就关闭全部过滤。上来就扫整个目录，往往会把真正关心的一行埋得更深。

代码搜到以后，我会多看两行上下文。给命令再加一个 `-C 2`，可以看到命中行前后各两行。有时命中的是错误码定义，真正把它写进响应的却是另一处；有时看到的是测试断言，顺着函数名再搜一次，才找到生产代码。看到匹配并不等于找到根因。它的用处是把下一步缩到几个值得打开的文件，而不是替你读完仓库。

## jq：这条看起来像 500，实际上没有失败

[jq](https://github.com/jqlang/jq) 直接读 JSON，能分辨哪个 `500` 在 `status` 上，哪个只是耗时。下例是 NDJSON，每行一个独立的 JSON 对象，把四行存成 `requests.ndjson`：

```json
{"route":"/api/search","status":200,"elapsed_ms":500}
{"route":"/api/files","status":502,"elapsed_ms":230}
{"route":"/api/search","status":503,"elapsed_ms":120}
{"route":"/api/health","note":"last run returned 500"}
```

现在只看状态为数字、且落在 500 到 599 的请求：

```bash
jq -r '
  select(.status | type == "number")
  | select(.status >= 500 and .status < 600)
  | [.route, .status, .elapsed_ms] | @tsv
' requests.ndjson
```

结果应只有两行：`/api/files` 的 `502`，和 `/api/search` 的 `503`。第一条搜索请求的 **500 毫秒** 和健康检查备注中的 **500** 都被排除了。加上类型判断还有一个好处：缺失状态或字符串格式的状态不会被误当数字；如果生产确实混用了数字和字符串，先核对采集口径，再决定要不要转换，别默默把它们当成同一种输入。

![jq 按状态字段筛选的前后对照：四条日志里只有两条是 HTTP 5xx](./images/github-daily-2026-12-12/jq-filter.webp)

*原创终端示意，结果来自上面的四行合成日志。语法见 [jq 官方手册](https://jqlang.org/manual/)，许可见[项目 LICENSE](https://github.com/jqlang/jq/blob/master/COPYING)。*

注意这两行只能证明样本里有两次 5xx，不能说明哪个接口更不稳定：要算失败率，还得计入各自的总请求数，明确时间窗口，并说明缺失状态的记录算不算分母。文件特别大时，上面的命令可以逐条输出，不需要先把所有对象攒成数组；别为了图省事顺手加 `-s`，那个选项会把输入读进一个数组。如果日志还有时间戳前缀或混入非 JSON 文本，先让应用导出纯结构化日志，别把解析错误当成零条故障。

第一次用真实日志，我建议先挑一个小时间段，保留能把一次请求串起来的请求 ID，同时只在终端输出这次排查需要的字段。接口路径、状态码和耗时通常够用；完整请求体、令牌和用户内容不必跟着贴进群里。等确认结果和日志平台上的那几条对得上，再扩大范围。遇到一条也筛不出来时，先看 jq 的报错，再抽样瞄一眼 `status` 是数字、字符串还是根本不在这一层。零行输出不是健康证明，只是这份筛选没有匹配。

两个命令也不用硬接成一根管道。**查字面的去代码里搜，查字段的对日志做筛选。** 先用 jq 确定要看的接口或错误码，再去 ripgrep 找生成它的代码。以后有人问「500 出现了几次」，你可以先反问一句：哪一种 500？
