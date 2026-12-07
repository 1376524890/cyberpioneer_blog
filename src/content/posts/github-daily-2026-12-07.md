---
title: GitHub 每日开源精选 · 2026-12-07
published: 2026-12-07
draft: false
description: 介绍 icm-architect、Decepticon 等 2 个开源项目，讲解实际用途、使用方法与代码结构。
image: ""
tags:
  - GitHub
  - 开源
  - 每日热门
  - 源码阅读
category: 技术分享
lang: zh-CN
author: Cyber先锋社
series: GitHub每日精选
seriesOrder: 39
githubRepos:
  - {"name":"RinDig/icm-architect","id":1304957651}
  - {"name":"BitterSecurity/Decepticon","id":997390194}
---

给 Agent 派活容易，让它按顺序、按范围把活干对，才是编排里真正费心的部分。icm-architect 的答案是让文件夹结构替框架说话：编号目录表示先后，层级表示上下文范围，纯 markdown 记录状态，Agent 读到正确的文件就等于拿到了正确的指令。Decepticon 面对的场景更硬——授权渗透测试，它用角色槽位装配中间件、在沙箱内执行命令，最后把每一步操作封进带 HMAC 的哈希链清单。两个项目领域不同，但都在回答同一个工程问题：怎样让 Agent 的行为可约束、可回看。下面分别展开它们的结构、用法和值得借鉴的设计。

## 1. icm-architect

> 把文件夹结构变成 Agent 架构的技能，附四个纯标准库校验脚本

[RinDig/icm-architect](https://github.com/RinDig/icm-architect) · `Python` · **7,266** stars · 今日 **+2,723** · `MIT`

假设你让 Agent 跑一条多步流程：先调研、再整理、再成稿。常见做法是写一套编排代码，或者搭多 Agent 框架。icm-architect 给出另一条路：用编号文件夹表达先后顺序，用层级表达上下文范围，用纯 markdown 文件记录状态，一个 Agent 在正确的时刻读到正确的文件，就能完成原本需要框架完成的事。项目遵循开放的 Agent Skills 格式，任何能读 SKILL.md 的工具（Codex、Claude Code、Gemini CLI、Cursor、Copilot 等）都能加载。README 里写得很直白：一个人打开任何文件夹，就能看到系统当前处于什么状态。

它有两种模式。Build 模式从你对工作的描述里抽出已有结构——阶段、检查点、哪些稳定哪些每次运行才变——然后搭出承载这套结构的最小工作区。Restructure 模式面向存量文件夹、仓库或 vault：审计每个文件，分成 catalog、contract、factory、product、dead 五类，找出谁指向谁，给出迁移图供人批准，然后执行迁移并验证。安装也很简单，把 `icm-architect/` 文件夹放进对应 Agent 的 skills 目录即可，比如 Codex 的 `~/.agents/skills/` 或 Claude Code 的 `.claude/skills/`。

所有 ICM 工作区都由三种原语构成：sequence（编号步骤，上一步输出即下一步输入）、shelf（同形文件的文件夹）和 catalog（向下指向的小文件）。Pipeline、Record library、Knowledge bundle、Context map、System map 这些形态都是原语之上的配方，还可以互相嵌套。每一步都终止于一个 check——一个人、一个脚本或一个小模型——让错误在下一步放大之前被截住。整套结果要用 walk test 验收：一个没有记忆的 Agent 只靠文件就能定位、行动并汇报状态。

![RinDig/icm-architect 代码结构](./images/github-daily-2026-12-07/01-icm-architect-architecture.png)

有意思的是，仓库里的 `scripts/` 目录把这些理念做成了可运行的检查工具，全部是纯标准库的 Python 3 单文件脚本，供工作区复制进 `_tools/` 使用。先看 [scripts/links.py](https://github.com/RinDig/icm-architect/blob/8bc2f5610d3843b3ffa31a142effe6b6337fef3c/scripts/links.py)：它遍历工作区所有 .md 文件，解析 markdown 链接、frontmatter 里 `consumes:` / `produces:` 指向的路径、`@AGENTS.md` 这类 import 行，以及 Inputs 标题下列表项里反引号包住的路径，逐一检查能否解析，有断链就 exit 1。web 链接、锚点、模板占位符和 wikilink 被明确跳过，围栏代码块也不检查。这实际上是 walk test 的自动化：Agent 靠文件指针定位上下文，指针断了等于失忆。

links.py 对输入路径的处理有个值得注意的区分：标注为 reference（每次运行都需要）的输入必须已存在，其他输入只要所在文件夹存在就放行，因为本次运行的输出可能还没生成。加上 `--graph FILE` 参数后，同一次遍历会把结果写成 JSON Lines：第一行是 root，之后每个文件的路径、type、title、description、tags 各一行，文件之间的链接边再各一行。这份 graph.jsonl 是下游可视化的直接数据源。

[scripts/viz.py](https://github.com/RinDig/icm-architect/blob/8bc2f5610d3843b3ffa31a142effe6b6337fef3c/scripts/viz.py) 消费这份输出，可以一次读入多个 graph 文件，把多个工作区画进同一张图，工作区之间的链接自然成为跨图边。AGENTS.md、_index.md、log.md 这类指向一切的 catalog 被排除在节点之外，否则图会糊成一团。节点颜色按 frontmatter 的 type 分配，出现最多的类型用第一种颜色；节点大小按度数计算，度数最高的最显眼，起始节点也选度数最高的那个。生成物是一个单文件 viz.html，页面从 jsDelivr 加载 cytoscape 和 marked 来绘图并渲染 markdown 正文，所以查看时需要联网。ICM 强调「人可以直接查看系统状态」，这个脚本把可解释性落到了一个能点开节点的页面上。

[scripts/index.py](https://github.com/RinDig/icm-architect/blob/8bc2f5610d3843b3ffa31a142effe6b6337fef3c/scripts/index.py) 是 catalog 原语的生成器：给一个或多个文件夹，为其中的 .md 笔记和带 CONTEXT.md 的子目录（即 record）各生成一行，格式是 `- [title](file) - description (status)`。标题回落顺序是 frontmatter 的 title、正文第一个一级标题、文件名；description 和 status 只在 frontmatter 有它们时出现。写出的 _index.md 顶部带「do not edit」标记，改动笔记后重跑即可。它产出的链接又会被 links.py 校验，两个脚本形成闭环。

面向知识型工作区的检查由 [scripts/quotes.py](https://github.com/RinDig/icm-architect/blob/8bc2f5610d3843b3ffa31a142effe6b6337fef3c/scripts/quotes.py) 承担。它要求每条引文写成 `"原句" (来源键 位置)` 的形式，来源键对应 sources/raw/ 下的文件，位置可以是转录稿的时间戳或文档的页码。脚本按来源类型分三种策略：timed 来源用 `bisect` 定位到所引时段附近、允许跨一个段落；paged 来源按 `Page N` 行切页后核对引用页码范围；plain 来源全文匹配。引文里的 `...` 省略被拆成片段按序匹配，若某个 cut 丢掉的内容里含否定词——not、never、without 之类——直接报错，防止断章取义反转原意。`_meta/keep-out.txt` 里的短语一旦出现在 raw 与 _meta 之外，包括 frontmatter 在内，同样失败。这四个脚本互相配合的方式本身就是 ICM 哲学的注脚：links.py 保证指针不断，index.py 保证目录可导航，quotes.py 保证引用可溯源，viz.py 让人一眼看懂全貌。它们作为各步骤收尾的 check 存在，失败即阻断下一步——没有守护进程，没有依赖，Agent 没有 shell 也可以跳过它们，退回到人工检查。仓库同时给出了论文《Interpretable Context Methodology: Folder Structure as Agent Architecture》和社区入口，MIT 协议，对想理解「结构即编排」的团队，这是一份可以从头读完的实现样本。

## 2. Decepticon

> 按角色槽位装配中间件、在沙箱内执行并带哈希链证据封存的自主红队智能体

[BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) · `Python` · **7,792** stars · 今日 **+73** · `Apache-2.0`

凌晨两点，一次授权渗透测试刚拿到第一个 shell。值班的人要同时盯扫描输出、记录每一步操作、把截图和抓包归档，稍不留神证据就散落在各处。Decepticon 想把这条链路交给智能体跑：你在终端 CLI 里用 `/mode red` 切进红队模式，智能体在授权交战（engagement）范围内自主侦察、执行命令，产出最终被封进一份带 HMAC 的哈希链监管清单。安装只要 Docker Compose，`decepticon onboard` 走一遍模型和 API key 配置即可，BloodHound、Sliver C2 这类重型服务按需启动，默认只拉起 LiteLLM、PostgreSQL、Neo4j 和沙箱这些核心组件。

项目正在整体迁往 Rust，核心运行时在 `runtime/quantum-agent` 目录下。入口是 [agent.rs](https://github.com/BitterSecurity/Decepticon/blob/43ef085f0292b5c496e0e0d8c58a4ca89207d924/runtime/quantum-agent/src/agent.rs) 里的 `build_agent_named`：它先从 `slots::builtin_slot_contract()` 取出该角色的槽位列表，再逐个槽位往中间件向量里塞东西。比如 `engagement-context` 槽位挂上交战上下文中间件，`event-log` 槽位挂事件日志，`opplan` 槽位则注册一组作战计划工具并附带状态与守卫中间件。角色名决定槽位集合，`soundwave` 是规划角色，`decepticon` 主控还会额外获得子智能体转录中间件，被委派的专家则只回传本次调用的转录，避免父级 checkpoint 把旧条目重复追加。

授权边界怎么强制？靠 [engagement.rs](https://github.com/BitterSecurity/Decepticon/blob/43ef085f0292b5c496e0e0d8c58a4ca89207d924/runtime/quantum-agent/src/engagement.rs) 的 `EngagementContextMiddleware`。它在图启动前把交战名、工作区路径、目标类型、`authorization_confirmed` 等十二个通道从配置里注水进状态，更重要的是实现了三处钩子：`before_agent`、`wrap_model_call` 和 `tool_wrapper`，每一处都先调 `binding::assert_runtime_binding` 校验状态与配置确实绑定到同一次交战，不匹配直接报错。也就是说模型调用和每一次工具执行都被这道闸门包着，交战上下文还会渲染成文本块追加进系统提示，模型始终知道自己打的是哪个目标、授权到哪一步。

![BitterSecurity/Decepticon 代码结构](./images/github-daily-2026-12-07/02-decepticon-architecture.png)

真正干活的是沙箱工具。[bash.rs](https://github.com/BitterSecurity/Decepticon/blob/43ef085f0292b5c496e0e0d8c58a4ca89207d924/runtime/quantum-agent/src/bash.rs) 提供四个工具：`bash`、`bash_output`、`bash_kill`、`bash_status`，全部通过 `SandboxDaemonClient` 在已 admit 的 OpenShell 沙箱 tmux 会话里执行。这里有不少工程细节：输出先经 `sanitize` 去掉 ANSI 转义并折叠重复行；超过 15000 字符的结果截头留尾，全文用 `upload_files` 写进工作区的 `.scratch` 目录供后续 grep；被动轮询连续三次拿到相同输出会返回 `[STALE]` 提示，直接建议模型去读日志文件或换攻击向量，防止它陷入空转。退出码 127 会附带安装提示，137 会提示可能是 OOM。

[web.rs](https://github.com/BitterSecurity/Decepticon/blob/43ef085f0292b5c496e0e0d8c58a4ca89207d924/runtime/quantum-agent/src/web.rs) 走同一条沙箱通道，只是把搜索和抓取翻译成 `python3 -I -m decepticon_sandbox.web` 的命令行，同样经 `SandboxDaemonClient` 执行，超时分别设 60 和 90 秒。它定义了一组安全前缀：`roe_out_of_scope`、`roe_redirect_blocked`、`ssrf_blocked` 等，结果里出现这些标记时工具层把拒绝原因原样透传给模型，模型知道这是交战规则拦截，而非网络故障。shell 参数经过 `shell_quote` 处理，工作区路径拒绝 `.`、`..` 分量，注入和越径的口子都提前堵上。

运行留痕由 [event_log.rs](https://github.com/BitterSecurity/Decepticon/blob/43ef085f0292b5c496e0e0d8c58a4ca89207d924/runtime/quantum-agent/src/event_log.rs) 的 `EventLogMiddleware` 完成。它包装模型调用与工具调用，把 `llm.call`、`llm.response`、`tool.call`、`tool.result` 追加到工作区的 `events.jsonl`。参数默认只记摘要——字符串记长度、列表记元素数，`password`、`token`、`private_key` 等敏感键名直接替换为 `***REDACTED***`，测试里 `sshpass -p hunter2` 这样的命令在日志里只剩 `<str:18>`。写入用 `openat` 加 `NOFOLLOW`，并检查硬链接数，软链接和硬链接都无法把事件重定向到工作区外；文件锁加 `sync_data` 保证多写者并发时每行 JSON 完整。

闭环在 [evidence.rs](https://github.com/BitterSecurity/Decepticon/blob/43ef085f0292b5c496e0e0d8c58a4ca89207d924/runtime/quantum-agent/src/evidence.rs)。`seal_evidence` 工具遍历工作区 `evidence/` 目录，对每个文件算 SHA-256，写入 `chain-of-custody.jsonl`，每条记录带 `prev_hash`、`hash` 和可选密钥的 HMAC，形成只追加的哈希链；`verify_evidence` 重放链条并比对当前文件哈希与大小，分别报告 drift、missing 和 chain_errors。需要注意封存只覆盖 `evidence/` 目录，`events.jsonl` 不在其中，所以执行留痕与产出封存是两条并行记录，交战结束时把需要固化的材料放进 evidence 目录再封存。对做智能体运行时的开发者来说，这套槽位装配、逐调用绑定校验、输出清洗和防篡改日志的组合，是把“让 LLM 自主执行危险操作”做得可审计的一个完整参考。

如果你正在做 Agent 编排，icm-architect 最值得拿走的是那套“结构即协议”的思路：把顺序、范围、状态都落进人能直接打开看的文件里，再配几个零依赖的校验脚本兜底，复杂度比维护一套编排框架低得多。做安全自动化的团队则可以看看 Decepticon 的角色槽位装配和证据封存链——命令执行与存证绑定在同一条流水线里，事后争议会少很多。两个仓库都还在演进期，读源码时留意提交记录比只看 README 更能跟上变化。
