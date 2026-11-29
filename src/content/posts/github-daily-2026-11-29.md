---
title: GitHub 每日开源精选 · 2026-11-29
published: 2026-11-29
draft: false
description: 介绍 plugins 等 1 个开源项目，讲解实际用途、使用方法与代码结构。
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
seriesOrder: 31
githubRepos:
  - {"name":"cursor/plugins","id":1140229822}
---

把一个跨越十几处调用点的大型重构交给单个 AI 代理，常见的结果是上下文很快被塞满，改到后半段时前半段的细节已经模糊。Cursor 官方的 plugins 仓库里的 orchestrate 插件走的是另一条路：任务先被拆成 plan.json 里的一组条目，每个条目对应一个 worker、subplanner 或 verifier，分发到并行的云端代理上执行，完成后通过结构化的 handoff 文件把结果回收汇总。这种做法把任务拆分从提示词里的一句口头约定变成了机器可读的文件，任务边界、依赖关系和验收标准都写在 plan 里。这个仓库还收录了几十个其他插件，但 orchestrate 是最值得拆开细看的一个，因为它本质上是一个迷你的分布式任务调度器，只是执行单元换成了云端代理。

## 1. plugins

> Orchestrate 插件用 plan.json 把大任务拆给并行云端代理，靠结构化 handoff 回收结果

[cursor/plugins](https://github.com/cursor/plugins) · `TypeScript` · **20,193** stars · 今日 **+215**

设想这样一个场景：你要把一个跨越十几处调用点的大型重构交给 AI 代理去做。单线程地一个代理从头改到尾，上下文很快就会被塞满，改到后半段时前半段的细节已经模糊。Cursor 官方的 plugins 仓库里的 orchestrate 插件走的是另一条路——把大任务拆成 plan.json 里的一组任务，每个任务是一个 worker、subplanner 或 verifier，分发到并行的云端代理上执行，最后通过结构化的 handoff 文件把结果收回来。整个仓库还收录了几十个其他插件（完整列表见 [README](https://github.com/cursor/plugins/blob/b7b93c36be9bcc36a74db438e0fd385d660bc559/README.md)），但 orchestrate 是其中最值得拆开看的一个，因为它本质上是一个迷你的分布式任务调度器。

入口在 [cli/index.ts](https://github.com/cursor/plugins/blob/b7b93c36be9bcc36a74db438e0fd385d660bc559/orchestrate/skills/orchestrate/scripts/cli/index.ts)。它用 commander 注册了五组子命令：任务操作、工作区检查、评论投递、andon（紧急停机）和 forensics（事后取证），然后进入 `main()` 解析参数。真正的心脏是 core 目录下的 [loop.ts](https://github.com/cursor/plugins/blob/b7b93c36be9bcc36a74db438e0fd385d660bc559/orchestrate/skills/orchestrate/scripts/core/loop.ts) 里的 `runOrchestrateLoop`：启动时先对每个 status 为 running 的任务调用 `recoverRunning`，把上一轮进程退出时失联的云端运行重新挂上；之后进入扫描循环，每十秒一轮，先派发依赖已满足的 pending 任务，再打印一行心跳，最后判断是否还有推进可能。

这个循环的退出策略有不少讲究。`canMakeProgress` 会沿着依赖图递归检查：只要还有任务在运行，或者某个 pending 任务的依赖链最终都能变成 handed-off，循环就继续。它用 memo 和路径集合处理环，避免依赖图成环时死循环。默认最长运行一小时，超时后走 `plannedCheckpointRestart`——先把 state 同步进 git，再以退出码 100 结束，提示你重新执行 `bun cli.ts run` 续跑，因为下一轮的 `recoverRunning` 会接上还在飞的 worker。如果某轮出现新的 error 任务，默认立刻以退出码 1 结束，把决策权交回 planner，除非你用 `--exit-on-all-done` 选择旧的排空语义。

![cursor/plugins 代码结构](./images/github-daily-2026-11-29/01-plugins-architecture.png)

任务的派发和回收集中在 [agent-manager.ts](https://github.com/cursor/plugins/blob/b7b93c36be9bcc36a74db438e0fd385d660bc559/orchestrate/skills/orchestrate/scripts/core/agent-manager.ts) 的 `AgentManager`。它懒加载 `@cursor/sdk`，`spawnTask` 最多重试三次、间隔两秒，然后 `waitAndHandoff` 轮询运行状态。这里有一个很实用的看门狗设计：SSE 流或工具调用空闲超过五分钟只写内部调试日志，超过三十分钟才升级为用户可见的 stuck 标记并同步到 Slack 徽章，阈值还可以用 `ORCHESTRATE_TOOL_CALL_IDLE_MS` 覆盖。对并行代理这种长尾任务来说，区分「还没动静」和「真卡死了」直接影响你敢不敢撒手。

代理拿到的输入由 [prompts.ts](https://github.com/cursor/plugins/blob/b7b93c36be9bcc36a74db438e0fd385d660bc559/orchestrate/skills/orchestrate/scripts/core/prompts.ts) 渲染。worker 提示词里塞进了允许和禁止触碰的路径清单、验收条目、验证计划，以及一段 merge 纪律。最有意思的是 `buildUpstreamHandoffsSection`：因为每个 worker 在自己的分支上干活，看不到兄弟分支，所以它把所有依赖任务的 handoff 正文直接粘进提示词，让 `dependsOn` 不只表达调度顺序，还承载上下文传递。渲染完成后还会扫描残留的 `{{占位符}}`，有未填的直接抛 `PlanValidationError`——宁可失败也不给代理发一份残缺的任务书。

结果的回收靠 [handoff.ts](https://github.com/cursor/plugins/blob/b7b93c36be9bcc36a74db438e0fd385d660bc559/orchestrate/skills/orchestrate/scripts/core/handoff.ts)。`writeHandoff` 先写 `.tmp` 再 `renameSync`，保证循环另一侧读到的永远是完整文件。写入的 markdown 带一段 HTML 注释头，记录 branch、agentId、runId 和 resultStatus；如果运行不是正常结束，正文顶部会加一条横幅说明这是失败前的原始输出，避免下游按结构化模板误解析。解析侧同样细致：`resolveRunBranch` 对 SDK 返回空分支名的情况做了兜底，以 handoff 正文里的 `## Branch` 为准；`parseHandoffVerification` 还兼容旧的 `## Verdict pass/fail/inconclusive` 格式，把历史值映射到更保守的新枚举。

对外的状态通道是 adapters/slack 下的 [SlackApiAdapter](https://github.com/cursor/plugins/blob/b7b93c36be9bcc36a74db438e0fd385d660bc559/orchestrate/skills/orchestrate/scripts/adapters/slack/index.ts)。它把 WebClient 收窄成只含 chat、conversations、files 等五个能力的 Pick 类型，方便测试替身。加表情时会吞掉 already_reacted 这类良性错误；发消息带 client_msg_id 做幂等。配合根 planner 的 AndonPoller，你可以直接在 Slack 里对 kickoff 消息加表情来拉响安灯暂停派发，这个开关在循环每轮扫描前都会被检查。整条链路——git 状态同步、退出码、attention.log、Slack 徽章——都是可观测、可恢复的，即便编排进程本身崩掉，重跑一遍就能接上，这套为「代理可能随时失联」而设计的容错思路，比任何单个功能都更值得借鉴。

orchestrate 给出的思路并不复杂：把任务拆分写成结构化文件，让多个代理各管一段，用 handoff 回收结果。但复杂度恰恰藏在这些细节里——任务粒度怎么切、依赖怎么表达、结果如何验证，plan.json 的格式设计基本回答了这几个问题。如果你的工作里也经常遇到单个代理撑不住的大任务，直接去读 cursor/plugins 仓库里 orchestrate 的 plan 和 handoff 约定，比从零设计一套调度方案省事得多；即便不直接用这个插件，这套文件协议也可以搬到自己的多代理脚本里。
