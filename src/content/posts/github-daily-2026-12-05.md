---
title: GitHub 每日开源精选 · 2026-12-05
published: 2026-12-05
draft: false
description: 介绍 bitcoin、openui、openworker、Droidspaces-OSS、TradingAgents 等 5 个开源项目，讲解实际用途、使用方法与代码结构。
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
seriesOrder: 37
githubRepos:
  - {"name":"bitcoin/bitcoin","id":1181927}
  - {"name":"thesysdev/openui","id":897268988}
  - {"name":"andrewyng/openworker","id":1306128367}
  - {"name":"ravindu644/Droidspaces-OSS","id":1160885886}
  - {"name":"TauricResearch/TradingAgents","id":909213664}
---

这周挑的五个项目来自完全不同的方向：Bitcoin Core 把一个共识系统从 P2P 网络到 UTXO 落盘的全部环节摊开在 C++ 源码里；OpenUI 用一套为流式输出设计的紧凑语言，让模型直接生成带交互的界面而不是 Markdown；OpenWorker 走的是治理优先的路线，AI 代理写文件前必须经过审批卡片，每次工具调用都有记录；Droidspaces-OSS 用一个约 450KB 的静态二进制，在 root 过的手机上跑起带 systemd 的完整 Linux 发行版；TradingAgents 则在终端里组织一组专家智能体做金融研究，答案里的每个数字都带来源。它们之间没有统一的主题，但每一个都在解决一个足够具体的问题，代码也都能直接读。

## 1. bitcoin

> 从 P2P 消息到 UTXO 落盘，一条完整验证链路的开源实现

[bitcoin/bitcoin](https://github.com/bitcoin/bitcoin) · `C++` · **91,017** stars · 今日 **+49** · `MIT`

运行一个比特币全节点，你得到的不是某个 API 的查询结果，而是自己从 P2P 网络下载每一个区块、验证每一笔交易后的独立判断。Bitcoin Core 就是这件事的参考实现：bitcoind 连接对等节点网络，同步并完全验证整条区块链，同时维护本地的 UTXO 集与内存池，钱包和图形界面是可选组件。对开发者来说，这个仓库的价值在于它把一个共识系统从网络层到持久化层的所有环节都摊开在 C++ 源码里，且 MIT 许可下可以直接阅读、修改、构建。

数据的旅程从 src/net_processing.cpp 开始。这是 P2P 消息的处理中枢，文件开头一长串常量就是它的调度策略：区块下载窗口 BLOCK_DOWNLOAD_WINDOW 为 1024，单个对等节点同时可请求 16 个区块，区块停滞超时默认 2 秒、上限 64 秒。Peer 结构体为每个连接维护状态——服务标志、待广播的区块列表、交易公告用的滚动布隆过滤器，还有 BIP133 的 feefilter 值，用来过滤手续费率过低交易公告。headers-first 同步、紧凑区块中继、地址转发防洪泛，都在这一个文件里交织。

网络层收到的区块和交易会交给 src/validation.cpp，这是共识验证的心脏。它的 include 列表几乎就是核心链路的地图：consensus/merkle.h、consensus/tx_verify.h、txdb.h、txmempool.h、pow.h 全部在内。区块验证分层次进行：先做上下文无关的 CheckBlock（含 merkle 根与工作量证明），再在 ConnectBlock 阶段逐笔执行脚本并通过 CCoinsViewCache 增删 UTXO。文件里的 MemPoolAccept 类负责交易入池前的策略检查，MaybeUpdateMempoolForReorg 则在链重组时把被断开区块里的交易按逆序放回内存池，并过滤掉不再 final 或花费未成熟 coinbase 的条目。

![bitcoin/bitcoin 代码结构](./images/github-daily-2026-12-05/01-bitcoin-architecture.png)

工作量证明在 src/pow.cpp 中实现，代码短小但位置关键。GetNextWorkRequired 每 2016 个区块触发一次难度调整，CalculateNextWorkRequired 把实际出块时间跨度钳制在目标值的四分之一到四倍之间，再做乘除重定标。CheckProofOfWork 本身只有几行：从 nBits 展开目标值，与区块哈希比较。有意思的是 DeriveTarget 会拒绝负数、溢出和超出 powLimit 的目标，而 fuzz 测试路径用哈希最高位做一个简化替代，让模糊测试不必真挖矿。

连接区块时 UTXO 的实际变动落在 src/coins.cpp 的 CCoinsViewCache 上。它是一个分层的内存视图：AddCoin 和 SpendCoin 只修改缓存并把条目标记 DIRTY，被花费且此前未写入父层的 coin 标记 FRESH，这样刷新时可以直接删除而无需向底层数据库写删除操作。BatchWrite 用一个哨兵节点串起的脏条目链表遍历增量，注释里详细解释了为什么在某些情况下不能标 FRESH——那是重组场景下防止花费状态丢失的细节。Coinbase 输出允许覆写，是为处理 BIP30 之前重复 coinbase 交易的历史遗留。

缓存最终经 src/txdb.cpp 的 CCoinsViewDB 写入 LevelDB，这里的崩溃一致性协议值得单独一提。BatchWrite 分成多个批次，第一批先擦除 DB_BEST_BLOCK 并写入 DB_HEAD_BLOCKS 记录新旧 tip，中间批次逐个落盘脏条目（超过 batch_write_bytes 就切一批），最后一批再删除 HEAD_BLOCKS、写入新的 BEST_BLOCK。若进程中途崩溃，下次启动时 ReplayBlocks 能据此判断数据库停在过渡态并重放修复。代码里甚至有 simulate_crash_ratio 选项，随机在批次间直接 _Exit，专门用来测试这条恢复路径。

启动与恢复逻辑集中在 src/node/chainstate.cpp。CompleteChainstateInitialization 先 LoadBlockIndex，检查创世块是否匹配（防止拿错 datadir 的网络），再为每个 chainstate 调用 InitCoinsDB、ReplayBlocks、LoadChainTip。这里还能看到 assumeutxo 快照链的加载：LoadChainstate 会同时初始化完全验证链和快照链，快照被后台验证完成后由 MaybeValidateSnapshot 触发清理并重新初始化。多个 chainstate 共存时缓存按 0.2 的折扣系数分配，之后由 MaybeRebalanceCaches 重新平衡。

链上状态之外，src/txmempool.cpp 维护着未确认交易池。mapTx 存放条目，mapNextTx 以被花费的 outpoint 为键追踪冲突，祖先与后代关系则交给内部的 TxGraph 处理——它按 cluster_size_vbytes 和 cluster_count 限制依赖簇规模，UpdateTransactionsFromBlock 会在重组后补建依赖边并调用 Trim 强制执行簇限制。removeForBlock 在区块连接时移除已确认交易及冲突项，removeForReorg 借助 validation 传入的 final-and-mature 谓词清理失效条目。从网络接收到验证、从内存缓存到 LevelDB 落盘，这几个文件构成了一条可以逐行追踪的完整链路，也是学习大型共识系统分层设计的好教材。

## 2. openui

> 用组件库生成提示词、把模型流式输出解析成渐进渲染 UI 的 Generative UI 标准

[thesysdev/openui](https://github.com/thesysdev/openui) · `TypeScript` · **17,167** stars · 今日 **+231** · `MIT`

想象你在做一个数据分析助手：用户问“上周的销售趋势”，你希望模型直接吐出一张带筛选下拉框的图表，而不是一段 Markdown 文字，更不是一段需要 sandbox 执行的 React 代码。OpenUI（thesysdev/openui）就是为这个场景设计的——一个围绕紧凑流式语言 OpenUI Lang 构建的 Generative UI 全栈框架。官方给出的数字是 OpenUI Lang 比 JSON 少用最多 67% 的 token，语言本身就是为流式输出优化的：模型逐 token 写出声明式语句，客户端边解析边渲染。

整条链路从组件库开始。你用 `defineComponent` 声明组件：名字、Zod 定义的 props schema、一段给模型看的 description，以及真正的 React 渲染器。然后用 `createLibrary` 把它们收进一个库。这个定义在 `packages/lang-core/src/library.ts` 里：`defineComponent` 会先校验 schema 是 Zod v4 格式，再把组件名打进 schema registry，让它在提示词签名里可解析。库还支持 `extend` 派生新库——add 新组件、override 替换、remove 移除，基库保持不变，而且移除某个组件时会检查是否有父组件的 props 因此失去类型，有就直接抛错。

组件库定义好之后，`library.prompt()` 就能从组件 schema 直接生成系统提示词，这是整个项目最核心的一环。实现在 `packages/lang-core/src/parser/prompt.ts`：每个组件被压缩成一行紧凑签名，形如 `Card(children: Component[], title?: string)`，加上 description。提示词里还包含语法规则（每行一条 `identifier = Expression`、位置参数、root 是入口）、内置函数（@Count、@Sum、@Filter 等）、Query/Mutation 工具调用模式，以及流式输出的语句顺序建议——先写 root 让 UI 外壳立刻出现，再写组件定义，最后写叶子数据。这些约束直接决定了模型输出的形态。

![thesysdev/openui 代码结构](./images/github-daily-2026-12-05/02-openui-architecture.png)

模型流式返回的文本进入解析管线。第一层是 `packages/lang-core/src/parser/lexer.ts` 的 `tokenize`，一个手写词法分析器，把源码切成 token 数组。它对流式不完整输入有明确容忍：字符串没闭合就临时补一个引号交给 JSON.parse，解析失败则退化返回原始文本而不是崩溃。几个设计细节很有意思——PascalCase 单词直接切成组件类型 token，小写的是变量引用，`$name` 是状态变量，`@name` 是内置调用，词法层面就把语义区分开了。

第二层是 `packages/lang-core/src/parser/parser.ts`，负责把 token 流变成可渲染的树。`stripFences` 先把模型可能裹上的 Markdown 代码围栏剥掉，甚至能从围栏开头的行内代码里提取程序；`classifyStatement` 把每条语句分类为 query、mutation、state 或普通 value 声明。解析器还做了几件防守型工作：`findQueryCycles` 检测互相读取结果的 Query 环并报验证错误；未被任何父节点引用的变量会被标记为 orphaned；引用了未声明的 `$var` 会自动补上 null 默认值。流式期间每个 chunk 都重新解析一遍，靠 hoisting 让“先用后定义”的引用在定义流到之后自然解析成功。

解析结果还不是能直接渲染的东西，props 里可能混着表达式、状态引用和 Query 结果。`packages/lang-core/src/runtime/evaluate-tree.ts` 的 `evaluateElementProps` 带着组件库的 schema 上下文递归求值：每个 prop 对照 Zod schema 的 shape 求值，表达式、$state 绑定、三元判断在这一遍统一解决。单个 prop 求值失败不会炸掉整棵树——退回原始值并往 `errors` 里推一条带组件名、statementId 和修复提示的结构化错误。这个错误设计在渲染端也有对应。

渲染端由 `packages/react-lang` 承担。`packages/react-lang/src/library.ts` 把核心库的泛型渲染器收窄为 `React.FC<ComponentRenderProps>`，同一套 `createLibrary` 换个类型参数就能对接 React、Vue、Svelte、Angular——这正是“框架无关核心”的落点。真正的渲染器在 `Renderer.tsx`：`RenderNode` 用 `React.memo` 配合自定义比较函数 `rendersSame`，流式期间某个 chunk 没碰到的子树直接跳过重渲染，这是渐进渲染性能的关键。每个组件外面包着 `ElementErrorBoundary`，渲染出错时故意保留最后一次成功的画面而不是白屏，新内容到达后自动恢复。

Renderer 的 props 设计也值得借鉴：`toolProvider` 既可以是简单的函数映射表，也可以是任何带 `callTool` 的 MCP 客户端，内部用 ref 包一层让 QueryManager 只创建一次；`onParseResult` 回传原始解析结果供宿主做持久化；组合式 slot（Content、QueryLoading、QueryError、Retry）让你既可以用默认样式，也能围绕同一个运行时拼自己的加载与错误 UI。上手的话，`npx @openuidev/cli@latest create --name genui-chat-app` 会脚手架出一个带流式和内置组件库的完整应用，仓库还提供 react-ui、react-headless、langchain 适配等包覆盖不同接入深度。对于想把“模型输出即界面”做进产品的团队，这套“schema 同时驱动提示词与渲染”的闭环思路，比任何单个功能都更值得搬回自己的项目。

## 3. openworker

> 治理优先的开源 AI 同事，一次任务请求在权限门控与沙箱执行间走完整个代理循环

[andrewyng/openworker](https://github.com/andrewyng/openworker) · `Python` · **20,402** stars · 今日 **+297** · `MIT`

设想这样一个场景：桌面上放着一文件夹会议记录，你希望有人读完后产出一份一页纸的简报，列出关键决定、遗留问题和下一步，但原始笔记一个字都不能改。OpenWorker 的 README 给出的正是这个入门任务——在设置里接上模型密钥或指向本地 Ollama，授权一个工作目录，然后把请求贴进对话框。代理会读取笔记、起草 `brief.md`，写入前弹出审批卡片，你确认后文件才真正落盘。整个过程的工具活动都被记录，事后可以逐条查看。

这个项目由 Andrew Ng 发起，仓库分两条产品线：面向普通用户的 Desktop App，以及给开发者构建自有代理应用的 Harness SDK（TypeScript 与 Rust 引擎）。本文聚焦桌面端背后的 Python 运行时，也就是 `coworker` 包。它要解决的问题是：让一个能读写文件、执行 shell、连接 Slack 和 GitHub 的代理，在真实工作环境里可信地运行——权限不能靠提示词约束，审批不能被绕过，会话还要能跨进程恢复。

请求的入口在 `coworker/server/app.py`。这是一个 FastAPI 应用，充当所有界面（GUI、IDE、消息平台）共用的控制面：WebSocket 通道承载引擎的事件流与审批往返，REST 接口管理会话，另外还暴露了一个 OpenAI 兼容的 `/v1/chat/completions` 代理，任何支持 OpenAI 格式的客户端都能把这套运行时当后端用。一个值得注意的细节是来源门控——服务绑定 127.0.0.1 并不够，浏览器里的任意网页都能访问回环地址，所以代码里用 `_ALLOWED_ORIGIN_RE` 只放行 Tauri webview 与本地开发来源，无 Origin 头的原生客户端则直接通过。

![andrewyng/openworker 代码结构](./images/github-daily-2026-12-05/03-openworker-architecture.png)

引擎的装配发生在 `coworker/agent.py` 的 `build_engine`。这个函数的参数列表很长，因为它要决定代理拥有哪些能力：基础工具、权限模式、AGENTS.md 项目指令、记忆存储、技能目录、连接器工具、子代理探索工具，全部在这里组合成一个 `TurnEngine`。它还负责一些微妙的行为约束，比如用户关闭记忆功能时，注入的是一段“诚实告知”——告诉模型保存能力已关闭、不要假装记住了什么。注释里记录了真实观察：没有这段提示时，模型会通过 todo 列表表演一场虚假的保存。工具结果超限时溢出到 session 的 scratch 目录，工作区本身永不被写入。

核心循环在 `coworker/engine.py` 的 `TurnEngine`。一次用户回合可以横跨多轮模型与工具的迭代，直到模型不再请求工具、某条护栏触发或用户中断。执行策略有区分：低风险的读和搜索类工具并发执行，写文件和 shell 严格串行。自动批准模式下有一个审查模型放行常规动作，连续拒绝达到五次会触发断路器，把后续审批交还给人类。回合结束前，装饰器 `_summarizes_turn` 会把所有“未经询问就执行”的动作汇成一个 `TURN_SUMMARY` 事件，让用户一眼看到这一回合里有哪些状态变更绕过了自己。

模型调用经由 `coworker/providers/router.py` 的 `ProviderRouter`。设计很简洁：模型字符串带 `provider:` 前缀就分派到对应客户端，`ollama:llama3.3` 走本地，裸的 `gpt-5.5` 走默认的 OpenAI。客户端按需从 SecretStore 的配置构建并缓存，配置变更时调用 `invalidate()` 丢弃缓存，已存在的引擎无需重建就能用上新密钥。前缀剥离有个防呆：`qwen2.5-coder:32b` 里的冒号是版本标签而非提供商分隔符，代码会先确认前缀是已知提供商再剥离。

每次工具调用必经 `coworker/permissions.py`。这个模块是“治理即架构”的落地：权限引擎只做判定（allow、deny 或 needs_user），路由审批和记录由回合引擎负责。它维护一份硬性底线清单——`protected_paths()` 列出权限系统自身的配置文件，任何模式下代理都不可写；项目内的 `.git/hooks/`、`conftest.py`、`.github/workflows/` 这类“延迟执行”文件可以改但永远需要人工确认。命令解析也有讲究：`xargs`、`sudo`、`docker` 这类参数里携带另一个程序的命令永远不适用前缀自动放行，复合命令按分隔符拆开逐段核验。

通过审批的 shell 调用落到 `coworker/sandbox/executor.py` 的 `RunnerExecutor`。它实现了与本地执行器相同的接口，结果键完全一致，所以对模型来说沙箱内外没有区别。命令通过 `RunnerClient` 转发到 runner 协议执行，支持后台任务、实时输出通知和超时控制；用户按下停止时，中断请求在独立线程发出，不阻塞调用方。会话状态由 `coworker/sessions.py` 的 `SessionRecord` 承载，消息存为追加式 JSONL、SQLite 做索引，会话内授予的“始终允许”随记录持久化——注释里记着一个真实教训：早期版本每次重启都丢授权。这套从入口、装配、循环、路由、门控、隔离到持久化的分层，对任何要构建可信代理运行时的团队都是可读的参考。

## 4. Droidspaces-OSS

> 约 450KB 的单个静态二进制，在 root 过的 Android 和 Linux 上把完整发行版当容器跑

[ravindu644/Droidspaces-OSS](https://github.com/ravindu644/Droidspaces-OSS) · `Kotlin` · **3,070** stars · 今日 **+135** · `GPL-3.0`

一台 root 过的手机，点开 Android App 里的容器面板，选 Ubuntu，点 Download 再点 Install，几分钟后就能 `enter` 进一个真正的 Linux：systemd 作为 PID 1 在跑，timers、服务、容器内执行 `reboot` 全部可用。这不是 chroot，也不是 PRoot 那种系统调用拦截，更没有虚拟机——容器里的进程直接跑在手机自己的内核上，所以没有模拟开销。做到这一切的核心是一个约 450KB 的静态二进制，Android App 只是驱动它的前端。这个项目就是 ravindu644/Droidspaces-OSS，GPL-3.0 协议，同一份二进制还能在 x86_64、aarch64、armhf、x86 和 riscv64 的 Linux 主机上运行。

门槛要先说清楚：Android 侧需要 root，推荐 KernelSU，Magisk 和 APatch 也行；更关键的是内核要以特定选项编译，多数原厂内核缺这些选项，README 提供了内核配置指南和社区已验证机型列表，最低内核版本 3.10。Linux 侧只要有 root 和 3.10 以上内核，跑一句 `sudo droidspaces check` 就能确认环境是否齐备。网络方面它开箱即用：NAT 模式给每个容器分配独立地址并直通互联网，gateway 模式让流量经过 OpenWrt 之类的路由容器，macvlan 则把容器直接挂到有线局域网上。

入口在 [src/main.c](https://github.com/ravindu644/Droidspaces-OSS/blob/624c9c55c59a7187f84ec8bb6d01865d46506024/src/main.c)。`main()` 采用多遍参数解析：第一遍在 argv 里发现命令词和身份参数（`--name`、`--rootfs`、`--conf`），遇到 `run` 就停止发现，因为 `run` 之后的参数属于容器内的命令——作者注释里举了个例子，`ffmpeg -i x` 里的 `-i` 若被误解析，传到容器里会变成 `-i //x`。配置加载走统一发现：显式指定的配置文件优先，否则从 rootfs 路径旁自动探测 `container.config`，再不行就按容器名去 workspace 里找。之后第二遍把 CLI 覆盖项叠在已加载的配置之上。

![ravindu644/Droidspaces-OSS 代码结构](./images/github-daily-2026-12-05/04-droidspaces-oss-architecture.png)

分发之前还有一个细节值得看：main.c 会乐观地把命令代理给后台 daemon，`ds_client_run()` 返回 -2 表示 daemon 不可达，此时回退为直接执行；`docs`、`help`、`check` 这类免 root 命令则永远不代理。启动网络模式前，`enforce_nat_safety()` 会用 `ds_nl_probe_nat_capability()` 探测内核是否支持 bridge 和 veth，不支持就直接给出重建内核的提示，而不是让用户在半配置状态下失败。校验函数 `validate_configuration_cli()` 把错误一次性收集报告，比如同时指定了 rootfs 目录和镜像，会把两个路径都打印出来并提示用哪个参数覆盖。

配置解析在 [src/config/load.c](https://github.com/ravindu644/Droidspaces-OSS/blob/624c9c55c59a7187f84ec8bb6d01865d46506024/src/config/load.c)。`ds_config_load_file()` 逐行读 key=value，对每个值做入口校验：布尔值接受 0/1/true/false/yes/no/on/off，数值走 `parse_ll_positive()` 用 strtoll 完整检查溢出和负数，`static_nat_ip` 在加载时就被验证，注释里明说这是为了不让手改坏的配置带着垃圾 IP 启动。最有意思的是未知 key 的处理：不认识的行会原文保留在 `unknown_head` 链表里，因为 Android App 会往同一个文件写 `run_at_boot`、`use_sparse_image` 这类自己的元数据，运行时若丢弃它们，下次保存就会把 App 的设置抹掉。旧 key 如 `enable_termux_x11` 也有别名兼容。

启动流程在 [src/container/start.c](https://github.com/ravindu644/Droidspaces-OSS/blob/624c9c55c59a7187f84ec8bb6d01865d46506024/src/container/start.c) 的 `start_rootfs_locked()` 里展开。它先持生命周期锁检查名称唯一性，把 rootfs 路径解析为规范绝对路径以挡符号链接攻击，挂载镜像后验证 init 二进制存在且可执行——所有这些都在产生副作用之前完成。宿主侧网络配置放在 fork 之前，注释解释得很直白：这消除了子进程启动后、父进程还没写好 DNS 的竞态。fork 出 monitor 进程后，父子进程靠一根同步管道衔接，`wait_for_boot()` 通过管道的 EOF 加上比对 `/proc/<pid>/exe` 与自身可执行文件的 inode，精确判断容器 init 是否已 exec 成真正的 init，而不是靠猜进度。

隔离加固在 [src/security/jail.c](https://github.com/ravindu644/Droidspaces-OSS/blob/624c9c55c59a7187f84ec8bb6d01865d46506024/src/security/jail.c) 的 `ds_apply_jail_mask()`。手法是自绑定加重挂载为只读：`/proc/sysrq-trigger`、`/proc/kcore` 这类路径无条件封死，cgroup v1 的每个 `release_agent` 文件也被单独掩掉，注释点名这是 CVE-2022-0492 一类由宿主 root 执行的逃逸。对整个 `/proc/sys` 则是先整体锁只读，再在已锁的父挂载上叠 `/proc/sys/net`、`/proc/sys/kernel/hostname` 等命名空间作用域的读写洞——一处挂载覆盖所有危险 sysctl，避免逐个路径打地鼠。硬件模式下保留大部分 `/proc`、`/sys` 路径给底层工具用，这是明确的功能取舍。

网络与状态管理分别在 [src/net/netns.c](https://github.com/ravindu644/Droidspaces-OSS/blob/624c9c55c59a7187f84ec8bb6d01865d46506024/src/net/netns.c) 和 [src/container/registry.c](https://github.com/ravindu644/Droidspaces-OSS/blob/624c9c55c59a7187f84ec8bb6d01865d46506024/src/container/registry.c)。前者用 `setns` 从宿主侧伸进容器网络命名空间拉起 veth 链路，`open_container_netns()` 特意校验目标命名空间不是宿主自己的，防止 PID 复用导致在宿主上误建 eth0；`ds_net_steer_rx()` 还给接口配 RPS 把每条流哈希到固定 CPU，注释记录了乱序导致的重传问题。后者的 `is_container_running()` 在 pidfile 失效时依次回退到 monitor 查询和按 rootfs inode 匹配 init，且明说不信任容器内 root 可伪造的任何标记，只信宿主自己的进程树。README 也提醒这是特权运行时，别在容器里跑不受信的代码。对想做系统级工具的开发者，这个代码库里几乎每条注释都在解释一个真实的坑。

## 5. TradingAgents

> 终端里跑的多智能体金融研究引擎，每个数字都带来源、每次会话都能恢复

[TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) · `TypeScript` · **125,087** stars · 今日 **+215** · `Apache-2.0`

在终端里输入「英伟达的估值相对同行是否偏高，未来两个季度的盈利风险在哪里」，按下回车，主智能体先拆解问题，调用财报、行情与新闻工具拉数据，再向 Equity Research 和 Risk Analysis 两个专家智能体各发一份简报，等它们的报告回来后综合成一份带编号来源列表的答案。这就是 TradingAgents 的日常使用方式：用 `npm i -g @tauric/tradingagents` 装好，配一个 Tauric 或 OpenAI、Anthropic 等厂商的 API key，输入 `tradingagents` 即可开始。它只做研究与回答，不下单交易。

整个系统的骨架在 `src/engine/engine.ts` 的 `Engine` 类。一次提问对应一个 turn：`ask()` 建立事件队列与中止控制器，把主智能体的 system prompt 与代理列表、技能列表、日历上下文拼接起来，历史消息太长时先做压缩，然后调用 `runAgent` 跑主智能体。引擎承诺每个 agent 运行、每个 turn 恰好发出一个终止事件，事件按序号封装成信封，终端 UI 读事件流渲染进度，只要结果的调用方等 `outcome` 即可。答案出来后，引擎用 `citationsOf` 把正文里的引用 id 解析成编号来源列表，找不到对应记录的 id 单独归入 missingCitations，让人一眼看出哪些引用悬空。

真正驱动模型的是 [`src/agents/loop.ts`](https://github.com/TauricResearch/TradingAgents/blob/647ae8b7dde9571767a466cae08fe4290ef58f22/src/agents/loop.ts) 里的 `runAgent`。主智能体和所有子智能体共用这一个循环，只是 spec 不同。循环里每一步请求模型、执行工具调用，直到模型写出不带工具的最终回答。设计上最有意思的是上限的处理：步数、令牌、时间三种 cap 到达时并不直接掐断，而是停止手头的工作、用一次无工具的最后步骤收尾作答。时间上限像一堵墙，`reserveMs` 默认预留 120 秒或总时长的四分之一给最终答案；时间紧时切换到 `hurriedSampling` 跳过思考，把剩余时间全留给文本输出。

![TauricResearch/TradingAgents 代码结构](./images/github-daily-2026-12-05/05-tradingagents-architecture.png)

工具调用的必经之路是 [`src/tools/registry.ts`](https://github.com/TauricResearch/TradingAgents/blob/647ae8b7dde9571767a466cae08fe4290ef58f22/src/tools/registry.ts) 的 `ToolRegistry.execute`。它先用 zod schema 校验参数，compute 类工具的参数若含证据引用（如 `e12`），先通过 `resolveReferences` 把之前记录的结果代入。执行结果按 `resultChars` 预算裁剪，超出部分注明被截断的字符数。这个方法从不抛异常：未知工具、参数错误、取消、数据失败，全部转成模型能读懂并据以行动的文本。数据失败还分门别类，`no_data`、`invalid`、`rate_limited`、`quota` 各有措辞，`dataFailure` 特意保证服务不可达永远不会被说成没有数据，这对金融场景的严谨性很关键。

数据从哪来？[`src/data/router.ts`](https://github.com/TauricResearch/TradingAgents/blob/647ae8b7dde9571767a466cae08fe4290ef58f22/src/data/router.ts) 按路由表为每种能力（行情、财报、SEC 文件、新闻、宏观序列、预测市场等）构建提供方调用链。调用先走链上第一个提供方，只有当失败原因与市场无关，比如不覆盖该请求、不可达、限流、配额用尽、密钥被拒——才轮到下一个；任何提供方给出的答案，哪怕为空或部分，都原样返回。答案里的来源可追溯就是在这里落地的：每个结果都带 `source`、`after`（回退前试过谁）和说明性 notes，批量行情接口 `quotes.many` 还会对单个答不上来的 instrument 向链上后续提供方逐段补查。

深度研究靠委派。[`src/engine/delegation.ts`](https://github.com/TauricResearch/TradingAgents/blob/647ae8b7dde9571767a466cae08fe4290ef58f22/src/engine/delegation.ts) 的 `TurnRuntime` 给主智能体装配 `run_agent`、`use_skill`、`update_plan` 等控制工具。主智能体调用 `run_agent` 时给出 agent 名、给旁观者看的标题、完整简报，以及可选的证据 id 列表，这些记录会按原工具的写法整体渲染后随简报交给子智能体，报告因此可以在代理之间传递。子智能体在独立上下文里运行，名额在任何 await 之前就被占用，防止并行调用突破 `subagentsPerQuestion` 上限；所有数据类工具被包进一个共享信号量，委派再深也不会放大对数据源的负载。子智能体的时间上限还被刻意设为比主智能体的收尾预留再早四分之一，确保报告能赶回主智能体手里。

会话如何落地看 `src/engine/session.ts`。每个会话一个追加式 jsonl 文件，存事件信封、模型切换记录、证据行，turn 结束时写一条 commit 条目记录对话如何变化。`resume` 只从 commit 重建对话，所以崩溃时那个没结束的 turn 会被回放显示但不会续写进上下文。切换模型时，旧模型附带的 replay 数据会被 `withoutReplay` 剥离，不送给新模型；写盘失败只报告一次然后停止记录，会话照常运行。引擎、委派、工具、数据路由、持久化之间靠事件流和明确的数据契约解耦，每个失败都有语义出口。这套上限收尾、来源必标、失败可读的工程约束，是任何想认真做 agent 系统的团队都值得借鉴的设计。

这五个项目放在一起看，有意思的地方在于各自处理“信任”的方式：Bitcoin Core 让你自己验证一切而不依赖第三方；OpenWorker 把审批环节嵌进代理的动作序列里；TradingAgents 给每个结论挂上可追溯的来源；Droidspaces 干脆让容器进程直接跑在你的内核上，没有中间层。OpenUI 则是另一类问题——怎样让模型的输出格式既紧凑又能在流中渲染。如果你近期在做相关方向，这几个仓库的源码和文档都值得花时间翻一遍，尤其是各自 README 里的设计取舍说明，比很多二手介绍写得清楚。
