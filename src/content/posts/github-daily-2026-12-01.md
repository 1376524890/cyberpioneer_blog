---
title: GitHub 每日开源精选 · 2026-12-01
published: 2026-12-01
draft: false
description: 介绍 CLI-Anything、firecrawl 等 2 个开源项目，讲解实际用途、使用方法与代码结构。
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
seriesOrder: 33
githubRepos:
  - {"name":"HKUDS/CLI-Anything","id":1176011916}
  - {"name":"firecrawl/firecrawl","id":787076358}
---

让 Agent 操作 Blender，常规路径是生成一大段 bpy 脚本丢给后台执行，出错只能靠报错猜原因；给模型喂网页内容，curl 回来的 HTML 混着导航栏、弹窗和广告位，token 烧掉一堆正文却看不清。这两个看似不相干的问题，最近两个开源项目各自给出了一套结构化的解法。CLI-Anything 为每款软件生成原生命令行封装，让 Agent 像调普通 shell 工具那样一条条命令地建模、设材质、看预览；Firecrawl 则把任意 URL 变成干净的 Markdown 或结构化 JSON，多引擎回退加可插拔的后处理管线。这篇文章分别拆开看看它们的内部设计，以及哪些做法可以搬到自己的项目里。

## 1. CLI-Anything

> 把任意软件变成 Agent 可驱动的命令行，Blender harness 展示了从建模到预览回环的完整闭环

[HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) · `Python` · **68,808** stars · 今日 **+724** · `Apache-2.0`

想象这样一个场景：你让 AI Agent 帮你搭一个 3D 场景并渲染出图。传统做法是让 Agent 生成一大段 bpy 脚本扔给 Blender 后台执行，出错了只能看报错猜原因。CLI-Anything 换了个思路——为每款软件生成一个原生命令行封装（他们称之为 CLI harness），Agent 像调用普通 shell 工具一样，一条条命令地建模、设材质、调渲染、看预览。仓库里的 Blender harness 就是这套理念的完整实现，覆盖从建场景到视觉回环迭代的整条链路。

项目本身不止 Blender 一个 harness，仓库树里能看到 FreeCAD、GIMP、Krita、Godot、Inkscape、OBS、lldb 等数十款软件的封装，每个都遵循相同的组织方式：`<software>/agent-harness/cli_anything/<software>/core/` 下按职责拆分核心模块。官方还提供 CLI-Hub，用 `pip install cli-anything-hub` 之后执行 `cli-hub install <name>` 即可安装社区构建的任意 CLI。对开发者来说，真正值得读的是单个 harness 内部的设计——Blender 的 core 目录结构最完整，本文就以它为线索。

一切的起点是会话管理。`core/session.py` 中的 `Session` 类持有项目状态（一个纯 JSON dict），维护最多 50 层的 undo/redo 快照栈。每次修改前调用 `snapshot()` 深拷贝当前状态入栈，undo 时把当前状态推入 redo 栈再恢复历史版本。持久化由 `_locked_save_json` 完成：用 `fcntl.flock` 加排它锁后 truncate 并重写整个文件，避免并发写入损坏状态。这个设计很朴素，但对 Agent 场景极其重要——Agent 会频繁试错，任何一步都能安全回退，且文件永远处于完整状态。

![HKUDS/CLI-Anything 代码结构](./images/github-daily-2026-12-01/01-cli-anything-architecture.png)

场景的建立由 `scene.py` 负责。`create_scene()` 接受 name、profile 和一堆渲染参数，构造出包含 scene、render、world、objects、materials、cameras、lights、collections 的完整项目 JSON。有意思的是 `PROFILES` 字典预置了十种常见配置：`preview` 用 EEVEE 16 采样出 960x540 小图，`product_render` 用 Cycles 512 采样出 2048 方图，甚至有 `print_a4_300dpi` 和 `youtube_short`。对 Agent 来说，记一个 profile 名字远比记住分辨率、引擎、采样率的组合更可靠，这种把专家经验固化成预设的做法贯穿了整个 harness。所有参数都有显式校验，engine 不在 CYCLES/EEVEE/WORKBENCH 之内、分辨率非正、帧尾早于帧头，都会抛出带具体数值的错误信息——错误信息本身就是给 Agent 读的提示。

建模操作集中在 `objects.py`。`add_object()` 支持 cube、sphere、cylinder、torus 甚至 Blender 经典的 monkey 等八种图元，每种在 `MESH_PRIMITIVES` 中声明默认参数，传入未知参数会列出合法键名。命名冲突时 `_unique_name()` 自动生成 Blender 风格的 `Cube.001` 后缀；对象会同时登记到 collection 的 id 列表里，删除时同步清理引用。`transform_object()` 对平移做加法、对缩放做乘法、对旋转做角度累加，语义与 Blender 交互式操作对齐。所有函数都只是在这个 JSON dict 上增删改，没有任何 bpy 依赖——状态与执行彻底分离。

材质子系统在 `materials.py`，结构同样是“规格表加校验”。`MATERIAL_PROPS` 为每个属性声明类型和取值范围：metallic、roughness 限定在 0 到 1，specular 允许到 2，emission_strength 上限 1000。`set_material_property()` 按规格表逐项验证后才写入，颜色支持逗号分隔的字符串解析。`assign_material()` 把材质 id 写到对象的 material 字段完成绑定。这套模式说明了一个 harness 的核心功夫：把软件里动辄几十个参数的复杂面板，压缩成 Agent 一眼能理解、错了能自纠的命令面。

状态要变成真实产物，靠的是 `render.py`。它没有直接依赖 Blender 的 Python 环境，`render_scene()` 的做法是生成一个完整的 bpy 脚本写入输出目录，返回的命令是 `blender --background --python _render_script.py`——harness 本体可以在任何 Python ≥3.10 环境运行，渲染这一步才需要真正的 Blender 安装。渲染配置同样走 preset 加覆盖的路线，`cycles_high`、`eevee_preview`、`workbench` 等七个预置先应用、再被显式参数逐项覆盖，`get_render_settings()` 还会算出考虑 resolution_percentage 之后的实际分辨率，方便 Agent 判断预览图是否够用。

最体现“为 Agent 设计”的是 `preview.py`。`capture()` 先对当前项目状态计算指纹，指纹命中缓存就直接返回旧 bundle，否则深拷贝项目、在缺相机缺灯时自动注入 PreviewCamera 和 PreviewSun，用 EEVEE 渲一张主图、Workbench 渲一张结构图，连同对象数量、分辨率等指标和 next_actions 建议一起写入 manifest。live 模式更进一步：按项目路径和 recipe 派生出会话目录，轮询项目文件指纹变化自动触发重渲，把每次发布追加进 trajectory 轨迹文件。Agent 因此可以看图、改参数、再看图，形成完整的视觉反馈闭环。这套“JSON 状态加受校验命令加脚本生成执行加预览回环”的模式，几乎可以照搬到任何有脚本接口的桌面软件上，是仓库里最值得借鉴的工程范式。

## 2. firecrawl

> 把任意网页变成干净 Markdown 的抓取引擎，多引擎回退与可插拔后处理管线都值得细读

[firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) · `TypeScript` · **213,752** stars · 今日 **+796** · `AGPL-3.0`

给模型喂网页内容的人迟早会遇到同一类问题：直接 curl 拿回来的 HTML 混着导航栏、cookie 弹窗、广告位和几十个 script 标签，转成文本后 token 花了一堆，正文却淹没在噪声里。Firecrawl 做的就是这件事——把任意 URL 变成干净的 Markdown、结构化 JSON、链接、截图，供 AI 代理直接消费。仓库里有三种用法：本地单二进制、云端 API、以及从 `apps/api` 自托管完整服务，SDK 覆盖 Python、JS、Go、Rust、Java、Ruby 等语言。README 给的入口极低：`npx -y firecrawl-cli@latest scrape https://firecrawl.dev` 不需要注册或 API key，Python 侧则是 `app = Firecrawl(api_key="fc-YOUR_API_KEY"); app.scrape('firecrawl.dev')`。仓库根目录附有 LICENSE 文件，自托管前值得先读一遍条款。

顺着一次 `POST /v2/scrape` 请求往下看，入口在 [`apps/api/src/controllers/v2/scrape.ts`](https://github.com/firecrawl/firecrawl/blob/df77e458c86c98749f42b3c728054496ce67e581/apps/api/src/controllers/v2/scrape.ts) 的 `scrapeController`。请求先过 zod 校验，随后构建 `RequestContext`，再调用 `service.modules.billing.authorize` 做计费预留——预留失败会带着拒绝头直接返回。有意思的是并发控制：控制器用 `AbortController` 给信号量留出超时预算的三分之二去获取锁，剩下的时间留给真正的抓取。锁来自 `teamConcurrencySemaphore.withSemaphore`，按 team 隔离并发，agent 互操作请求还能拿到三倍的并发加成。

拿到锁之后，控制器并不自己抓页面，而是构造一个 `NuQJob` 并调用 `processJobInternal` 走统一的任务处理路径——同步请求和后台队列共用同一条执行链。任务携带 `scrapeOptions` 和 `internalOptions`，后者把 teamId、计费状态、zeroDataRetention 等内部信息与用户可见选项分开，避免内部字段污染对外 API。抓取结束后控制器调用 `settleBilling` 结算，并按 `formats` 参数裁剪响应字段：没请求 `rawHtml` 就把它从文档里删掉，省流量也省序列化开销。错误路径同样分层：超时返回 408 并可携带 `Retry-After` 头，提示大 PDF 仍在服务端继续处理，重试能直接取回结果。

![firecrawl/firecrawl 代码结构](./images/github-daily-2026-12-01/02-firecrawl-architecture.png)

任务内部的中枢是 [`scraper/scrapeURL/index.ts`](https://github.com/firecrawl/firecrawl/blob/df77e458c86c98749f42b3c728054496ce67e581/apps/api/src/scraper/scrapeURL/index.ts)。它先检查 robots.txt，再通过 `buildMetaObject` 组装一个几乎不可变的 `Meta` 对象——源码注释里明确写了这个设计意图：把抓取所需的一切信息（URL、选项、特性标志、日志器、中止管理器）装进一个按不可变对待的对象，既保留了旧版 OOP 设计的可追溯性，又避免了状态在函数间散落。`buildFeatureFlags` 会根据请求选项推导特性集合：请求了截图就加 `screenshot`，URL 以 `.pdf` 结尾就加 `pdf`，配了 stealth 代理就加 `stealthProxy`。这些标志后面直接决定选哪些引擎。

引擎选择是这套代码里最有味道的部分，实现在 [`engines/index.ts`](https://github.com/firecrawl/firecrawl/blob/df77e458c86c98749f42b3c728054496ce67e581/apps/api/src/scraper/scrapeURL/engines/index.ts)。内置引擎有五个：fetch、playwright、pdf、document、wikipedia，每个都注册了自己的启用条件、抓取函数和 `maxReasonableTime`。`selectFallbackList` 给每个引擎算一个支持分：请求的特性标志各有优先级权重，引擎支持多少就累加多少，总分过半的引擎才进入候选；如果存在非缓存的高质量引擎，纯缓存引擎会被过滤掉，保证活页面优先真抓。`lockdown` 模式则反过来只允许缓存引擎，绝不发出网络请求。最后按支持分和 quality 排序，形成一条回退链——fetch 失败可以换 playwright 再试。

最常见的执行路径是 fetch 引擎（[`engines/fetch/index.ts`](https://github.com/firecrawl/firecrawl/blob/df77e458c86c98749f42b3c728054496ce67e581/apps/api/src/scraper/scrapeURL/engines/fetch/index.ts)），用 undici 直接发 GET，最长 15 秒。它的 `decodeHtmlBuffer` 值得抄进自己的项目：先从 content-type 头里找 charset，头里的编码不受支持就退回 HTML meta 标签里声明的编码，两步都失败再退回 UTF-8，每一步的解码错误都记日志但不中断。安全方面用了 `getSecureDispatcher` 处理 SSRF 防护，TLS 证书错误被归一化成 `SSLError` 抛出，调用方不需要去猜 undici 底层的错误码。同一份代码还支持 mock 模式——按 URL 和 method 匹配预录的响应，让整条管线可以在没有网络的环境下测试。

抓回来的 rawHtml 要经过 [`transformers/index.ts`](https://github.com/firecrawl/firecrawl/blob/df77e458c86c98749f42b3c728054496ce67e581/apps/api/src/scraper/scrapeURL/transformers/index.ts) 的管线才变成最终文档。`transformerStack` 是一个有序数组：先派生 html，再派生 markdown，剥离 NUL 字符，注入防护检查，提取 links、images、metadata，然后是 LLM 抽取、摘要、提问，最后 `coerceFieldsToFormats` 按 formats 裁剪字段。每一步都是同签名的函数，栈里还插了四个 hook 位点（如 `scrape.document.markdown`、`scrape.document.final`），自托管方可以注册自己的变换挂进管线。顺序错误会被显式检查抓住——缺少上游字段时直接抛出 "this transformer is being called out of order"，而不是静默产出残缺文档。

输出质量的关键藏在 [`lib/removeUnwantedElements.ts`](https://github.com/firecrawl/firecrawl/blob/df77e458c86c98749f42b3c728054496ce67e581/apps/api/src/scraper/scrapeURL/lib/removeUnwantedElements.ts)。`htmlTransform` 主路径调用 Rust 实现的 `@mendable/firecrawl-rs`，失败时降级到 cheerio 版本，两条路径行为对齐。`onlyMainContent` 开启时会移除 header、nav、sidebar、cookie 弹窗、广告和各路验证码 iframe，但有一份 `forceIncludeMainTags` 白名单保护特殊站点的主内容不被误删。还有两个实用细节：带 srcset 的图片永远选最大尺寸的那个 URL，所有相对链接和图片地址都被绝对化——这两点对下游模型理解页面结构帮助很大。整体读下来，Firecrawl 给开发者最可迁移的经验是：把'选引擎'做成可评分的策略函数，把'清洗输出'做成可插拔的有序管线，两者都通过显式契约而不是隐式约定来保证正确性。

两个项目放在一起读有个共同的启发：把混乱的输入输出收敛成稳定的接口，Agent 和模型的消费体验会好一大截。CLI-Anything 的做法是给 GUI 软件套一层命令行语义，Firecrawl 的做法是把 HTML 收敛成干净的 Markdown。如果你的工作流里也有类似“脏接口”要交给模型处理，不妨从这两个仓库的实现细节里找找可直接复用的部分。
