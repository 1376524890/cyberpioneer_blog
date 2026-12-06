---
title: GitHub 每日开源精选 · 2026-12-06
published: 2026-12-06
draft: false
description: 介绍 free-claude-code、wacrm 等 2 个开源项目，讲解实际用途、使用方法与代码结构。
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
seriesOrder: 38
githubRepos:
  - {"name":"Alishahryar1/free-claude-code","id":1144520675}
  - {"name":"ArnasDon/wacrm","id":1212568469}
---

这周看两个方向完全不同的项目。一个是终端里的工具链：free-claude-code（FCC）是一个跑在本地的代理服务器，夹在 Claude Code、Codex、Aider 这类编码代理和模型供应商之间，把请求转发到 NVIDIA NIM 等提供免费额度的服务上，官方列出 61 家供应商、12 种代理，装好 fcc-server 后在 Admin UI 贴一个 key 就能切换后端模型。另一个是业务侧的模板：wacrm 是一个 MIT 协议的 WhatsApp CRM，Fork 之后部署到自己的 Supabase 项目，靠一条 webhook 串起共享收件箱、销售管道和可视化自动化，坐席不限量，数据留在自己手里。两个项目都很年轻，但各自针对的痛点很具体——模型账单和 SaaS 订阅费。

## 1. free-claude-code

> 本地代理让 Claude Code 等 12 种编码代理接入 61 家供应商的免费模型

[Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code) · `Python` · **77,253** stars · 今日 **+397**

在终端里敲下 claude，请求却发往 NVIDIA NIM 的 nemotron 模型——这就是 Free Claude Code（FCC）的日常使用方式。它是一个跑在本地的代理服务器，夹在编码代理和模型供应商之间。README 列出了 12 种支持的代理：Claude Code、Codex、OpenCode、Cline、Aider、Antigravity CLI 等，供应商一侧则有 61 家，汇总每月超过 13 亿免费 token。安装只需一条 curl 命令拉起 `scripts/install.sh`，或者 Windows 下的 PowerShell 等价命令，装完运行 `fcc-server` 即可，随后在 Admin UI 里贴一个 API key 就能开始用。

它解决的核心问题有两层。表面上是把 Anthropic Messages 协议的请求翻译成各家供应商听得懂的格式；深层是可靠性——免费供应商限流多、密钥易失效、中途断流是常态。FCC 的做法是把重试、限流、模型回退和多密钥回退全部内置到请求管线里，让编码代理感知不到底层的动荡。代价是它锁定 Python 3.14.10，依赖清单里还有 openai SDK、grpcio、sqlalchemy 等，环境要求偏新。

请求的旅程从 [api/routes.py](https://github.com/Alishahryar1/free-claude-code/blob/88a00ba0388e7658b4bfe4bb36ac66418dd5ce62/src/free_claude_code/api/routes.py) 开始。/v1/messages 端点先用 ModelRouter 解析模型名，再用 supports_native_messages 判断目标供应商是否支持原生直通：支持就构造 NativeMessagesRequest 原样转发，不支持才走协议转换。每条路由都遵循同一个模式——先 `services.requests.acquire()` 拿到一份运行时租约（lease），失败就 release，成功则用 bind_response_lifetime 把释放时机绑定到响应流结束。租约对象同时携带 settings 快照和 generation_id，保证一次请求在处理中途不受配置热更新的干扰。

![Alishahryar1/free-claude-code 代码结构](./images/github-daily-2026-12-06/01-free-claude-code-architecture.png)

拿到租约后，编排工作交给 [handlers/messages.py](https://github.com/Alishahryar1/free-claude-code/blob/88a00ba0388e7658b4bfe4bb36ac66418dd5ce62/src/free_claude_code/api/handlers/messages.py) 里的 MessagesHandler。它的 create 方法做四件事：校验非空消息、调用 ModelRouter 解析路由、套用消息级策略、把请求交给 ProviderExecutor 产出 StreamOutput 流。有意思的是 `_apply_message_routing_policies`：它能识别出 Claude Code 内部安全分类器调用特有的 stop sequence，对这类调用自动关闭 reasoning 并移除该 stop sequence。非流式客户端也有专门照顾——内部管线永远是 SSE，_to_public_response 会把帧聚合回完整 JSON，注释里写明直接吐 SSE 会破坏客户端 SDK 的解析。

路由决策集中在 [application/routing.py](https://github.com/Alishahryar1/free-claude-code/blob/88a00ba0388e7658b4bfe4bb36ac66418dd5ce62/src/free_claude_code/application/routing.py) 的 ModelRouter。它支持三种模型名写法：Claude 惯用名（sonnet、opus 等，按 _ROUTE_SETTINGS 表映射到各自配置项）、provider/model 直写、以及 Claude Desktop 编码的网关 ID。每次解析都产出 ResolvedModelRoute，包含主目标、按序回退元组和 reasoning 偏好；回退列表来自 settings.model_fallbacks，主目标会从中剔除自身避免重复。原生直通路径还有一道过滤：route_native_messages 只保留同样支持原生直通的回退候选，防止故障切换时协议形态突变。

整个项目最值得细读的是 [attempt_loop/loop.py](https://github.com/Alishahryar1/free-claude-code/blob/88a00ba0388e7658b4bfe4bb36ac66418dd5ce62/src/free_claude_code/providers/attempt_loop/loop.py) 里的 run_attempts。它是所有流式传输共享的重试壳，决策顺序在模块文档里被明确固定：先修复（刷新凭证或纠正请求体），再问准入控制器，然后干净重启，再尝试已交付内容的公开恢复，最后才是终态失败。_Shell.resolve 把这套规则落成代码——凭证每请求最多刷新一次，被上游拒绝的请求体可由 RequestCorrector 纠正后重发，内容已经推给客户端的失败则走 public_recovery 拼接续写请求。纯规则与执行壳分开，让重试语义可测试、可追踪。

协议转换由 [core/anthropic/conversion.py](https://github.com/Alishahryar1/free-claude-code/blob/88a00ba0388e7658b4bfe4bb36ac66418dd5ce62/src/free_claude_code/core/anthropic/conversion.py) 承担。难点在工具调用历史：OpenAI chat 要求 tool_use 后紧跟全部 tool_result，而 Anthropic 的块顺序更自由。代码用 _OpenAIChatHistoryLedger 段式组装——按 tool_use 切段、缓存 tool_result、等依赖凑齐再冲刷输出，缺失的 tool_result 会在 finish 时直接抛错而非静默丢弃。供应商流式响应则经 [sse.py](https://github.com/Alishahryar1/free-claude-code/blob/88a00ba0388e7658b4bfe4bb36ac66418dd5ce62/src/free_claude_code/core/anthropic/sse.py) 的 parse_sse_lines 解析为结构化 SSEEvent，聚合后重新编码回 Anthropic 流。发送侧的 [openai_client.py](https://github.com/Alishahryar1/free-claude-code/blob/88a00ba0388e7658b4bfe4bb36ac66418dd5ce62/src/free_claude_code/providers/openai_client.py) 同样讲究：for_endpoint 借用底层 SDK 客户端但隔离 headers 与凭证，清空 cookies、关闭重定向、把 max_retries 设为 0，因为重试权已完全收归 attempt loop。

对做代理类基础设施的开发者，这个仓库的可借鉴之处有三点：用运行时租约把配置快照、并发配额和请求生命周期绑成一个对象；把重试决策写成可枚举的纯函数（repairs、next_step）再由外层壳执行副作用；转换器宁可抛 OpenAIConversionError 也绝不静默丢数据。它还支持从手机经 Discord、Telegram 调用，语音消息可用本地 Whisper 转写，这些入口最终都汇入同一条 /v1/messages 管线——协议适配做得足够干净时，入口再多也只是薄薄一层。

## 2. wacrm

> 可 fork 自托管的 WhatsApp CRM 模板，一条 webhook 串起共享收件箱、自动化与对话流程

[ArnasDon/wacrm](https://github.com/ArnasDon/wacrm) · `TypeScript` · **3,263** stars · 今日 **+167** · `MIT`

设想一个小型电商团队共用一个 WhatsApp 商业号码：客服 A 在接单，客服 B 在处理售后，老板想在新客户发来"price"时自动报价，还想把流失的客户拉回一个三步问卷。市面上多数 WhatsApp CRM 按坐席收订阅费，数据放在厂商云里。wacrm 走另一条路——它是一个 MIT 协议的完整 CRM 模板，Fork 之后部署到自己的 Supabase 项目上，坐席不限量，代码随便改。仓库里已经有共享收件箱、联系人与标签、销售管道、广播营销和可视化自动化，README 直言这是"模板而非产品"，Fork 即拥有全部。

快速上手只需要 Node 22.12 以上加一个 Supabase 项目：克隆自己的 fork，`npm install`，把 `.env.local.example` 复制为 `.env.local` 填入 Supabase 与 Meta 凭据，`npm run dev` 后打开 localhost:3000 即可。WhatsApp 连接走官方 Business API（Cloud API），还需要配置 Meta 应用的 App Secret 用于 webhook 校验。界面内置英语、韩语、巴西葡语和西班牙语，通过 `NEXT_PUBLIC_APP_LOCALE` 切换；不喜欢容器化部署的话，仓库也提供 Dockerfile 与 Compose 方案。

整套系统的起点是 Meta 推送进来的事件。[webhook 路由](https://github.com/ArnasDon/wacrm/blob/97f74e0313d2ba6ec81d12f33058e614c6b11377/src/app/api/whatsapp/webhook/route.ts)承担了全部入站流量：消息、送达/已读回执、模板审核状态都打在同一个端点上。路由先读原始 body 做签名校验，再把工作交给 Next.js 的 `after()` 回调，保证在 Meta 约 20 秒超时内先返回 200 确认，同时让函数存活到处理完成。注释里记录了一个真实教训：早期用游离 promise 处理，在 serverless 环境下响应一发出函数就可能被冻结，导致会话建好了而消息插入丢失（issue #301）。

![ArnasDon/wacrm 代码结构](./images/github-daily-2026-12-06/02-wacrm-architecture.png)

安全前提建立在校验环节。[webhook-signature.ts](https://github.com/ArnasDon/wacrm/blob/97f74e0313d2ba6ec81d12f33058e614c6b11377/src/lib/whatsapp/webhook-signature.ts) 用 HMAC-SHA256 校验 `x-hub-signature-256`，逐个候选用 `crypto.timingSafeEqual` 常量时间比较。值得借鉴的是它的 fail-closed 策略：`META_APP_SECRET` 未配置时拒绝一切请求——早期版本会放行并打警告，作者认为对公开模板来说，忘了配环境变量的部署者不该运行一个可被任意伪造的 webhook。它还支持逗号分隔多个 App Secret，一套部署可以同时接收不同 Meta 应用下多个 WABA 的回调。

校验通过后，消息会扇出到两个引擎。[自动化引擎](https://github.com/ArnasDon/wacrm/blob/97f74e0313d2ba6ec81d12f33058e614c6b11377/src/lib/automations/engine.ts)的入口 `runAutomationsForTrigger` 以 fire-and-forget 方式被调用，契约是绝不抛错。它先做两道租户防护：contact_id 和 conversation_id 都来自调用方输入，而所有步骤走的是绕过 RLS 的 service-role 客户端，所以执行前必须验证这些 ID 确实属于当前 account——被拒绝时静默退出，不返回区分性错误，避免泄露某个 UUID 是否存在。之后按 trigger 类型拉取活跃自动化，逐一匹配并执行，失败写入 automation_logs。

另一个引擎是 Flows。[flows/engine.ts](https://github.com/ArnasDon/wacrm/blob/97f74e0313d2ba6ec81d12f33058e614c6b11377/src/lib/flows/engine.ts) 的 `dispatchInboundToFlows` 判断入站消息该推进某个活跃 run，还是命中某条流程的入口触发器新开一个 run。运行器带着客户走一张存于数据库的节点图，只在需要客户输入的节点挂起，每次按钮点击或文字回复把它唤醒。并发控制做得很细：按 `meta_message_id` 幂等防止 Meta 重试造成重复推进；`current_node_key` 作为乐观锁前置条件，同一 run 的两次并发点击在数据库层碰撞，第二次成为空操作；部分唯一索引保证每个联系人只有一条活跃 run。

客户答非所问时怎么办？[fallback.ts](https://github.com/ArnasDon/wacrm/blob/97f74e0313d2ba6ec81d12f33058e614c6b11377/src/lib/flows/fallback.ts) 给出纯函数式的答案：`decideFallback` 按 `flows.fallback_policy` 决定重发提示（reprompt，有次数上限）、直接交还人工（handoff，把会话置为 pending 回到共享收件箱）或结束。`resolveFallbackPolicy` 会把数据库里残缺的 JSONB 与默认值合并，老数据不会让运行器崩溃。这段决策逻辑被刻意从引擎中抽出，为的是不依赖 Supabase 和 Meta 的 mock 就能单测——文件里 `matchReplyId`、`matchesKeywordTrigger` 等纯函数都是同样的用意。

所有对外发送最终收口到发送层。[flows/meta-send.ts](https://github.com/ArnasDon/wacrm/blob/97f74e0313d2ba6ec81d12f33058e614c6b11377/src/lib/flows/meta-send.ts) 与 [automations/meta-send.ts](https://github.com/ArnasDon/wacrm/blob/97f74e0313d2ba6ec81d12f33058e614c6b11377/src/lib/automations/meta-send.ts) 结构几乎一致：按 account_id 校验联系人与会话归属，从 `whatsapp_config` 解密 access token（AES-256-GCM），逐个尝试电话号码变体——带或不带前置 0 的号码在 Meta 那边行为不同，哪个变体发送成功就回写到联系人记录。发送后消息以 `sender_type='bot'` 落库并更新会话预览，交互消息还会持久化 `interactive_payload`，让收件箱能原样重渲染按钮。自动化引擎的交互发送直接委托给 Flows 侧实现，避免两份代码漂移。这套"纯决策可单测、发送统一出口、状态回写走同一 webhook"的分层，是任何要做消息自动化的团队都能直接抄的作业。

这两个项目放在一起看，其实都在把原本按人头或按 token 收费的服务，变成一份可以自己掌控的代码：FCC 管住模型调用这一侧，wacrm 管住客户数据这一侧。如果你正在给编码代理找免费后端，或者团队需要一个不按坐席收费的 WhatsApp 客服方案，两个仓库的 README 都值得通读一遍。Fork 之前建议先看清各自的部署要求，再决定是否把它纳入自己的工作流。
