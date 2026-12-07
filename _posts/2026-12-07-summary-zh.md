---
layout: default
title: "Horizon Summary: 2026-12-07 (ZH)"
date: 2026-12-07
lang: zh
---

> 从 55 条内容中筛选出 16 条重要资讯。

---

**科技新闻**
1. [Clay 认可 Anthropic 黎曼猜想形式化证明，但暂不发千禧年奖](#item-tech-news-1) ⭐️ 9.0/10
2. [SGLang 发布 v1.0.0：收紧兼容规则并引入 Rust 服务栈](#item-tech-news-2) ⭐️ 8.0/10
3. [匿名 Lean 项目声称解决奇点消解问题](#item-tech-news-3) ⭐️ 8.0/10
4. [腾讯称 Hy4 与 HyProver 解出 65/140 道开放数学题](#item-tech-news-4) ⭐️ 8.0/10
5. [亚马逊发布 Trainium3SR，并计划对外销售 Trainium3](#item-tech-news-5) ⭐️ 8.0/10
6. [Agent 记忆的“苦涩教训”](#item-tech-news-6) ⭐️ 7.0/10
7. [本地模型够用论引发 HN 讨论](#item-tech-news-7) ⭐️ 7.0/10
8. [Datasette Apps：在 Datasette 内构建沙箱化 HTML+JS 数据应用](#item-tech-news-8) ⭐️ 7.0/10
9. [Anthropic 与 OpenAI：未发布模型测试中发现互联网密码学弱点](#item-tech-news-9) ⭐️ 7.0/10
10. [千问 Qwen4-35B-A3B 上架 Hugging Face：多模态 MoE 与 1M 上下文](#item-tech-news-10) ⭐️ 7.0/10
11. [公安部网安局：2026 年超六成备案大模型企业训练数据存问题](#item-tech-news-11) ⭐️ 7.0/10
12. [闫俊杰称 MiniMax M4 或为国内最佳，内部评分仅 50 分](#item-tech-news-12) ⭐️ 7.0/10
13. [DeepMind 开源 Formal Papers：近 2.8 万篇论文的 Lean 4 形式化](#item-tech-news-13) ⭐️ 7.0/10
14. [NSA 拟限制 AI 密码学研究，谷歌 OpenAI Anthropic 暂停](#item-tech-news-14) ⭐️ 7.0/10

**财经新闻**
1. [特朗普签署 BAAJA 法案，加快能源项目联邦审批](#item-finance-news-1) ⭐️ 9.0/10
2. [奔驰与劳方达成初步协议：保留德国工厂并增加每周工时](#item-finance-news-2) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Clay 认可 Anthropic 黎曼猜想形式化证明，但暂不发千禧年奖](https://aihot.news/daily/2026-12-07) ⭐️ 9.0/10

据 AIHOT 2026 年 12 月 7 日日报汇总，Clay 数学研究所称 Anthropic 数学家 Levent Alpöge 对黎曼猜想的形式化验证证明具有巨大历史意义，但暂不因此发放 100 万美元千禧年大奖。Clay 表示，仅靠形式化验证不足以获奖，还需数学家真正理解该证明并获广泛接受。该报道来自聚合日报，未提供 Clay 的一手声明或独立验证细节，证明本身及评奖状态仍应谨慎看待。

rss · AIHOT 日报 · 12月7日 00:00

**「背景：黎曼猜想与千禧年奖」** 黎曼猜想由 Bernhard Riemann 于 1859 年提出，是克雷数学研究所（Clay）七道千禧年大奖难题之一，悬赏金额为 100 万美元。据外部资料记载，Anthropic 数学家 Levent Alpöge 于 2026 年 11 月 20 日公布了一份在 Lean 证明助手中形式化的证明；该证明包含约 175,187 个文件、约 1700 万行，并称由 Claude 的内部版本协助得出。克里研究所本次的表态针对的正是这份证明能否获得百万美元奖金。

**「对形式化验证团队的实际约束」** 对开展形式化验证的团队而言，这一案例的关键约束在于：Clay 数学研究所不接受直接提交的解答，仅有形式化验证也不足以进入千禧年大奖的评审，证明仍需被数学界理解并经过同行评审接受。这意味着把 Lean 等形式化证明当作最终交付成果的项目，需要同时准备可读的数学论证，并走完常规的发表与评审流程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Alp%C3%B6ge&#x27;s_proof_of_the_Riemann_hypothesis">Alpöge&#x27;s proof of the Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/">Alpöge/Claude proof of the Generalized Riemann Hypothesis</a></li>
<li><a href="https://scimonitors.com/en/alpoge-riemann-proof-memo-lean-verification/">Riemann Hypothesis Proof: Alpöge&#x27;s 4-Page Memo and MIT Lean ...</a></li>
<li>Millennium Prize Problems - Wikipedia</li>
<li>Millennium Prize Problems -- from Wolfram MathWorld</li>

</ul>
</details>

**标签**: `#Riemann hypothesis`, `#formal verification`, `#AI for mathematics`, `#Anthropic`, `#research policy`

---

<a id="item-tech-news-2"></a>
### [SGLang 发布 v1.0.0：收紧兼容规则并引入 Rust 服务栈](https://github.com/sgl-project/sglang/releases/tag/v1.0.0) ⭐️ 8.0/10

SGLang 发布 v1.0.0，正式进入 1.x 系列并收紧兼容规则：在 0.5 中被调整或忽略的无效设置，现在会在启动时或请求入口以 4xx 报错；已弃用的启动参数、选项值与环境变量被移除；管理路由必须使用 --admin-api-key，不能再仅靠 --api-key 访问。新版本用 sgl-router 0.1.0 取代 sgl-model-gateway，并提供默认关闭的实验性 Rust 前端服务器，设置 SGLANG\_RUST\_SERVER=1 即可启用，发布说明称其已覆盖 Python 服务器几乎全部 HTTP API。发布说明还声称，DeepSeek-V4.1-Flash PD 在 GB300 上每 GPU 吞吐最高提升 59%，长共享前缀下首 token 快 36%–49%。此外，该版本新增 Kimi-K3.1-Pro、ERNIE-5.5-Flash 等 12 个模型，并加入 Cambricon MLU 初始支持。

github · Fridge003 · 12月4日 22:25

**「背景」** SGLang 的 0.5 系列曾对无法兑现的配置采取调整或忽略并给出警告的做法，并将部分选项标记为弃用。1.0 将这些行为改为启动或请求阶段的明确报错，同时开始执行 1.x 的兼容与弃用规则。

**「影响」** 从 0.5 升级的用户需要检查启动命令：使用已移除的弃用参数或环境变量会导致启动失败，并提示替代项；仅配置 --api-key 也不再能访问管理路由，必须额外提供 --admin-api-key。

**标签**: `#LLM serving`, `#SGLang`, `#open-source infrastructure`, `#inference performance`, `#release engineering`

---

<a id="item-tech-news-3"></a>
### [匿名 Lean 项目声称解决奇点消解问题](https://www.math.ias.edu/~bhatt/resolutions/index.html) ⭐️ 8.0/10

一个匿名发布的 Lean 形式化项目声称解决了代数几何中的奇点消解问题；相关页面位于 math.ias.edu 域名下，但没有署名作者，也未见同行评审或独立验证。因此，目前能确认的是这一“声称”及其在 Lean 社区引发的讨论，而不是证明已被数学界接受。部分评论者以 Hironaka 因证明该问题的受限版本获得菲尔兹奖、相关问题已悬置约 60 年作为参照，但同时强调匿名来源使结论仍需核查。

hackernews · fireflysentinel · 12月7日 01:58 · [社区讨论](https://news.ycombinator.com/item?id=50790089)

**「背景」** Lean 是一种基于构造演算的证明助手，可用于把数学证明写成机器可检查的形式。奇点消解是代数几何中的长期问题；讨论中提到，Hironaka 曾因证明其受限版本获得 Fields 奖，而一般情形据称已开放约 60 年。此次材料是一份匿名 Lean 形式化声明，因此其内容仍需经过复核，不能仅凭声明视为已确立的定理。

**「影响与待核查项」** 对 Lean 与形式验证社区而言，直接的后果是审查负担：需要检查该形式化是否完整、定义是否与标准数学陈述一致、是否依赖额外公理或未证明假设，才能判断它是否真的把奇点消解变成内核可验证的定理。在完成这类审查之前，数学界不宜把它当作已确立的证明，相关讨论也只能停留在待验证的声明层面。

**「社区讨论」** 部分评论者强调其潜在分量，以 Hironaka 的菲尔兹奖工作作参照；也有人把焦点放在匿名性上，追问如果这类证明需要数百万美元推理成本，投入者是谁。另有评论者贴出 Lean Prover Zulip 的讨论链接，并询问该结果是否适用于广义相对论与量子力学结合时出现的奇点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Lean_%28proof_assistant%29">Lean ( proof assistant) - Wikipedia</a></li>

</ul>
</details>

**标签**: `#Lean`, `#formal verification`, `#theorem proving`, `#algebraic geometry`, `#AI-assisted mathematics`

---

<a id="item-tech-news-4"></a>
### [腾讯称 Hy4 与 HyProver 解出 65/140 道开放数学题](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

腾讯研究页面称，其开源模型 Hy4（800B 参数、50B 激活）在 140 道开放数学基准题中直接解出 52 道，接入多智能体定理证明系统 HyProver 后又多解出 13 道，合计 65 道。该结果强调 Lean 形式化反馈与多智能体编排在数学问题求解中的作用。上述数字来自厂商自述，尚缺独立复现。

hackernews · iamjs · 12月6日 16:04 · [社区讨论](https://news.ycombinator.com/item?id=50784883)

**「背景」** Lean 是交互式定理证明器，证明可由机器逐步检查，因此常被用作自动定理证明系统的反馈信号。腾讯在 Hugging Face 等平台发布了 Hy4-preview 的开放权重，提供 Transformers 调用方式，并同步在 ModelScope、GitCode 和 CNB 分发。

**「对选型的影响」** 若团队要据此选型，应把 Lean 工具链、证明搜索预算和多智能体编排与模型分数一起评估；当前 52 道与额外 13 道的分解仍需独立复现，不能仅凭厂商页面认定开源模型已可稳定充当数学研究助手。

**「社区讨论」** 有评论认为，这批结果更像是 Lean 试错反馈循环加充足 token/时间预算的产物，真正关键的是 Lean 而非模型本身；也有人对开源模型解决开放数学问题的能力持怀疑，建议先用更便宜的 Claude Haiku 验证。另有评论者报告，在 AutoFormBench 的同一 74 题子集上 Hy4-Flash 得 32%，低于 Astra 6.2 的 74%，但高于其列出的多个模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/tencent/Hy4-preview">tencent / Hy 4 -preview · Hugging Face</a></li>

</ul>
</details>

**标签**: `#AI for mathematics`, `#theorem proving`, `#open-source LLMs`, `#Lean`, `#multi-agent systems`

---

<a id="item-tech-news-5"></a>
### [亚马逊发布 Trainium3SR，并计划对外销售 Trainium3](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 8.0/10

在 Re:Invent 2026 上，亚马逊把自研 AI 芯片推向对外商用：SemiAnalysis 称 Trainium3 已登陆 InferenceX，并在每美元性能上优于 Nvidia GB300；SemiAnalysis 的微基准测试也支持 Annapurna 针对 ML 负载设计 Trainium 微架构的判断。亚马逊同时发布基于 SRAM、面向低延迟解码的 Trainium3SR，加入 Cerebras 与 Groq 等所在的快速推理阵营；Amazon FMR 还发布 1.1 万亿参数、55B 激活的开放权重 MoE 模型 Amazon Ergo。亚马逊 CEO Andy Jassy 在 2026 年第三季度财报电话会上表示，Trainium3 将在接下来一年对外销售；此前 Annapurna 已于 2025 年 12 月重组为由 Peter DeSantis 领导、直接向 Jassy 汇报并拥有独立损益的机构。上述性能比较来自 SemiAnalysis 的基准与分析，而非亚马逊公布的独立结果，且外部销售的定价、供货与软件支持细节尚未披露。

rss · Semianalysis · 12月4日 04:01

**「背景：Annapurna 独立与对外销售计划」** Annapurna Labs 是亚马逊 2015 年收购的芯片设计子公司，长期为亚马逊自研芯片，包括 Trainium AI 加速器和 Graviton CPU。2025 年 12 月，亚马逊将 Annapurna 及 AI 模型、定制芯片等业务划入 Peter DeSantis 领导的新组织，直接向 CEO Andy Jassy 汇报，而不是向 AWS CEO 汇报，并让该组织拥有独立于 AWS 的损益。随后在 2026 年第三季度财报电话会上，Jassy 表示 Trainium3 将从 2027 年开始对外销售，这为 SemiAnalysis 讨论的商用芯片路线提供了直接背景。

**「影响」** 对自建或采购 AI 推理集群的团队而言，Trainium3 若能在生产负载上复现 SemiAnalysis 的每美元性能结果，将提供一个非 Nvidia 的降本选项；但在定价、供货、软件支持和外部销售的具体时间公布前，迁移成本与兼容性仍是采购决策的硬约束。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aboutamazon.com/news/company-news/andy-jassy-peter-desantis-amazon-leadership-update">Peter DeSantis to lead Amazon&#x27;s AI models, silicon, and ...</a></li>
<li><a href="https://cryptobriefing.com/amazon-annapurna-trainium3-external-chip-sales/">Amazon prepares to sell Annapurna’s Trainium chips to outside ...</a></li>

</ul>
</details>

**标签**: `#Amazon Trainium`, `#AI accelerators`, `#custom silicon`, `#cloud hardware`, `#semiconductor analysis`

---

<a id="item-tech-news-6"></a>
### [Agent 记忆的“苦涩教训”](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) ⭐️ 7.0/10

一篇面向 AI agent 开发者的文章把“苦涩教训”套用到记忆架构，主张用通用的不确定性削减方法设计记忆，而不是继续堆叠手工设计的记忆复杂度；该文在 Hacker News 引发约 180 条评论的技术争论。文章作者在讨论中进一步把记忆定义为减少未来不确定性的信息，即在运行经历中更新模型冻结的世界表征，包括对用户及其偏好的表征。由于条目未提供原文内容，文章的具体论证、实验依据和适用范围无法从现有材料核实。

hackernews · tosh · 12月6日 00:06 · [社区讨论](https://news.ycombinator.com/item?id=50779419)

**「背景」** “苦涩教训”是 AI 领域的一条设计原则：随着算力和数据增长，依赖通用学习与搜索的方法往往会胜过依赖人工设计的领域知识。此次引发讨论的文章把这一原则套用到 AI 智能体的记忆架构上，主张把记忆视为降低未来不确定性的信息，而不是预先手工搭建复杂的记忆分类与流程。

**「影响」** 对构建长期运行 agent 的团队，评论者 peterbell\_nyc 报告的具体问题是：朴素记忆系统很少区分陈述的时间性和作用域，agent 会因此错误泛化，并在后续操作时把旧陈述当作冲突约束。这使作用域标注、事实分类和冲突处理成为记忆层需要实际实现的工程环节，而不只是提示词层面的优化。

**「社区讨论」** 作者回应称，自己没料到文章会引起波澜，并强调把记忆视为“减少未来不确定性”的信息可以简化许多复杂设计。评论者则从不同方向补充或质疑：vintermann 主张在不得不丢弃前应尽量保留信息，peterbell\_nyc 认为朴素记忆系统需要事实分类、本体和人工审核管线，nfw2 则质疑“事件处理（即 dreaming）相对原始日志在大模型中没有优势”这一结论能否普遍成立。

**标签**: `#agent memory`, `#AI agents`, `#large language models`, `#machine learning`, `#software architecture`

---

<a id="item-tech-news-7"></a>
### [本地模型够用论引发 HN 讨论](https://www.potluria.com/blog/local-models-are-good-enough-now) ⭐️ 7.0/10

一篇博客文章主张，本地运行的开放权重模型如今对许多真实任务已经“够用”，并把 Qwen3.8-27B 作为代表性例子；该文在 Hacker News 获得 541 分和 428 条评论。讨论没有形成共识：有评论者提醒，文章中“减少 Claude 订阅使用”的体验并不普遍，Qwen3.8-27B 虽在同尺寸中表现突出，但在其经验里平均只与 Haiku 级模型互有胜负。多位评论者因此把判断拉回具体任务、隐私与控制需求以及自建评测；所给材料没有提供独立复现的基准结果。

hackernews · potluri · 12月6日 12:32 · [社区讨论](https://news.ycombinator.com/item?id=50783316)

**「背景」** 有评论者回忆，六个月前 Hacker News 已出现“Running local models is good now”一文，其作者把 Gemma 4 26B A4B 视为转折点；当前文章提到的 Qwen3.8-27B 约在该模型四个月后发布。两轮讨论的相似之处在于，都把“够用”当作需要按模型、任务和部署条件重新检验的判断。

**「影响」** 对正在评估本地部署的团队，具体行动是先用自己的集成测试或评测集确认目标模型能稳定通过，再把隐私、韧性和长期使用频率纳入成本模型；有评论者认为，在当前硬件价格高企、云价下降的情况下，除非有明确隐私需求或持续多年的高强度使用，仅靠节省云服务费用很难收回 GPU 成本。

**「社区讨论」** 评论中最有用的反驳来自对样本偏差的提醒：有人指出博客作者的体验并不正常，Qwen3.8-27B 在其经验中平均只与 Haiku 级模型相当。alexhans 主张用自建基准、集成测试或评测的稳定通过来定义“够用”，PaulKeeble 则认为本地部署的经济性目前主要只对隐私需求成立。

**标签**: `#local LLMs`, `#open-weight models`, `#AI inference`, `#model evaluation`, `#Hacker News discussion`

---

<a id="item-tech-news-8"></a>
### [Datasette Apps：在 Datasette 内构建沙箱化 HTML+JS 数据应用](https://simonwillison.net/2026/Dec/6/datasette-apps/) ⭐️ 7.0/10

Simon Willison 在 Datasette Advent 第 6 天的视频中介绍了 Datasette Apps：这是一种位于 Datasette 内部的 HTML+JavaScript 应用，运行在沙箱中，只能以受控方式对已附加的数据库执行查询。演示中，他用该插件基于 iNaturalist 的鹈鹕目击数据构建了一个自定义仪表盘应用。目前公开的信息主要是这段演示和指向 datasette-apps README 的链接，未披露版本号、安装方式或沙箱的具体实现细节。

rss · Simon Willison · 12月6日 21:40

**「背景」** Datasette 是 Simon Willison 开发的开源工具，用于浏览、查询和发布 SQLite 数据库，其功能主要通过插件扩展。Datasette Apps 以插件形式加入这一体系，使自定义 HTML+JavaScript 应用能够运行在 Datasette 内部，并在沙箱中受控地对已挂载的数据库执行查询。

**「权限与写入限制」** 对 Datasette 管理员来说，这个插件把应用生命周期接入权限系统：README 列出了 create-app、view-app、edit-app、delete-app、manage-app-access 和 apps-set-csp 权限，部署时要按角色分别授予。若要允许应用写入，相关报道称它依赖 Datasette 的 stored query 机制（相关能力在 1.0a31 中升级）白名单化特定的 INSERT/UPDATE 语句，因此不能把任意 SQL 写操作直接交给应用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/datasette/datasette-apps">GitHub - datasette / datasette - apps : Apps that live inside Datasette</a></li>
<li><a href="https://headlinesbriefing.com/dev/hacker-news/datasette-launches-sandboxed-html-app-plugin-a3c9dd33">Datasette launches sandboxed HTML app plugin</a></li>

</ul>
</details>

**标签**: `#datasette`, `#data-apps`, `#sandboxing`, `#sqlite`, `#open-source`

---

<a id="item-tech-news-9"></a>
### [Anthropic 与 OpenAI：未发布模型测试中发现互联网密码学弱点](https://aihot.news/daily/2026-12-06) ⭐️ 7.0/10

Anthropic 与 OpenAI 发表联合声明称，两家公司在近几个月分别测试各自未发布的模型时，独立发现了保护互联网的部分密码学存在弱点。声明指出，这些弱点的根源在于底层数学，且问题一直存在，但不影响 NIST 后量子标准，对公众也没有即时威胁。该声明未说明具体涉及哪些算法、弱点如何被模型发现，也未提供第三方验证或复现细节，因此目前只能视为两家实验室的自行披露。

rss · AIHOT 日报 · 12月6日 00:00

**「背景」** NIST 的后量子标准是其为应对量子计算对现有密码学的潜在威胁而推进的算法规范。Anthropic 与 OpenAI 在联合声明中特意说明，模型发现的弱点不影响这些标准，并将问题定位为底层数学中长期存在的缺陷，而非模型新引入的漏洞。

**「影响」** 由于这份联合声明没有点名具体算法，也没有给出可复现的攻击或测试细节，依赖相关密码组件的组织目前无法据此判断哪些系统需要修补，只能等待两家实验室或标准机构进一步披露。声明同时表示，这些弱点不影响 NIST 的后量子标准，对公众也没有即时威胁；两家实验室支持加快采用 NIST 后量子标准。因此这项工作更可能推动组织把后量子迁移和密码资产盘点提上日程，但不足以把它当作一个已确认的紧急漏洞来处置。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/joint-statement-cryptography">Joint statement from Anthropic and OpenAI on recent advances ...</a></li>
<li><a href="https://openai.com/index/joint-statement-recent-advances-cryptography/">Joint statement from OpenAI and Anthropic on recent advances ...</a></li>
<li><a href="https://www.anthropic.com/news/joint-statement-cryptography">Joint statement from Anthropic and OpenAI on recent advances ...</a></li>
<li><a href="https://openai.com/index/joint-statement-recent-advances-cryptography/">Joint statement from OpenAI and Anthropic on recent advances ...</a></li>

</ul>
</details>

**标签**: `#AI security`, `#cryptography`, `#Anthropic`, `#OpenAI`, `#post-quantum`

---

<a id="item-tech-news-10"></a>
### [千问 Qwen4-35B-A3B 上架 Hugging Face：多模态 MoE 与 1M 上下文](https://aihot.news/daily/2026-12-05) ⭐️ 7.0/10

阿里千问团队发布 Qwen4-35B-A3B，Hugging Face 提供 day-0 支持。该模型为原生多模态 MoE：约 35B 主参数、每 token 约 3.8B 激活，另有约 20.5B PLE 参数，支持文本、图像、视频输入和 1M token 上下文窗口，采用 Apache-2.0 许可。AIHOT 的 12 月 5 日日报同时收录了 Unsloth 针对该模型发布的动态 GGUF 量化版本，称 18GB 内存即可在本地运行。同期日报还提到 MiniMax M4 的实测与 Artificial Analysis 评测（Intelligence Index 47 分），以及 Comfy Agent 进入 ComfyUI Desktop 本地版等条目，但均为聚合摘要而非技术细节披露。

rss · AIHOT 日报 · 12月5日 00:00

**「背景：如何读懂这组参数与许可」** 混合专家（MoE）架构会把模型的总参数量与每个 token 实际参与计算的参数量分开，因此 Qwen4-35B-A3B 名称中的「A3B」对应每 token 约 3.8B 激活参数，约 35B 主参数之外还有约 20.5B PLE 参数。Hugging Face 的 day-0 支持意味着权重在发布当天即可在该平台获取，而 Apache-2.0 许可允许商用与再分发，这两点共同决定了模型能否被直接投入二次开发和部署。同日的 Unsloth 动态 GGUF 量化属于本地推理工具链一侧的适配，GGUF 是 llama.cpp 等本地运行方案常用的量化格式。

**「影响」** 对开发者和希望本地部署的团队来说，Apache-2.0 许可与 Hugging Face day-0 权重意味着可以直接下载、修改并用于商业场景；Unsloth 同步提供的动态 GGUF 把本地运行门槛降到约 18GB 内存。不过规划资源时需区分约 3.8B 的每 token 激活参数与 Unsloth 列出的 56B 总参数，1M 上下文能否在本地实际可用仍取决于具体推理实现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/Qwen/Qwen4-35B-A3B">Qwen/Qwen4-35B-A3B · Hugging Face</a></li>
<li><a href="https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF">unsloth/Qwen4-35B-A3B-GGUF · Hugging Face</a></li>
<li><a href="https://venturebeat.com/technology/qwen4-35b-a3b-stuns-a-small-fast-cheap-apache-2-0-open-weights-model-that-can-run-locally-on-standard-laptops">Qwen4-35B-A3B stuns: a small, fast, cheap Apache 2.0 open ...</a></li>

</ul>
</details>

**标签**: `#Qwen4`, `#multimodal models`, `#Mixture-of-Experts`, `#open-source AI`, `#AI news`

---

<a id="item-tech-news-11"></a>
### [公安部网安局：2026 年超六成备案大模型企业训练数据存问题](https://mp.weixin.qq.com/s/fdZUBgsiKn0VWarOst-XnA) ⭐️ 7.0/10

公安部网安局称，2026 年组织各地公安网安部门对已备案登记的人工智能大模型及服务开展监督检查，发现超六成企业在训练数据来源、标注、使用等环节存在问题，另有 200 余款人工智能服务未落实网络安全等级保护制度。该局同时明确，底层大模型完成备案并不意味着调用方获得合规豁免，应用层面向公众提供服务时须独立完成登记与安全评估。

telegram · zaihuapd · 12月6日 08:43

**「背景」** 在中国，面向公众提供生成式人工智能服务涉及不同环节的合规要求：底层大模型完成备案，并不自动覆盖应用层调用方在登记与安全评估上的义务，本次通报特别强调了这一区分。另一个检查基线是网络安全等级保护制度，即网络运营者需按等级落实相应的定级、备案和防护措施。

**「对应用层开发者意味着什么」** 对在中国面向公众提供大模型应用的团队来说，底层大模型完成备案并不构成合规豁免：按公安部网安局的说明，调用方须自行完成登记与安全评估，并对所用服务落实网络安全等级保护制度——此次检查中就有 200 余款人工智能服务因未落实该制度被点名。这意味着选型时不能只核查上游模型是否已备案，还需把自身的等保定级、登记和应用层安全评估纳入上线前的准备。

**标签**: `#AI regulation`, `#China`, `#training data`, `#compliance`, `#cybersecurity`

---

<a id="item-tech-news-12"></a>
### [闫俊杰称 MiniMax M4 或为国内最佳，内部评分仅 50 分](https://www.chinastarmarket.cn/detail/2554088) ⭐️ 7.0/10

在 2026 年 MiniMax 伙伴日上，创始人闫俊杰称新发布的 M4 大模型“应该是现在国内最好的模型”，但同时表示其内部评分只有 50 分、仍有提升空间；这一“国内最好”的说法目前只是公司创始人的评价，报道未给出公开基准测试结果。为在有限的国内算力条件下训练最大量级模型，MiniMax 称过去一年构建了集群、沙盒和存储等 AI 原生基础设施。针对 HBM 不足，公司采用稀疏注意力机制 MSA，把 KV 计算放到 SSD，并称已跑通异构算力，可让不同专家模型运行在不同算力上。

telegram · zaihuapd · 12月6日 12:31

**「背景」** 长上下文推理的主要瓶颈之一是 KV cache 对 HBM 的占用。MiniMax 此前已在技术材料中提出 MSA 2 降低每 token 的 KV cache 开销、MFlashKV 将 KV cache 历史放到 SSD 上以缓解显存压力（相关性能数据为厂商自报）；闫俊杰此次提到的 MSA 稀疏注意力与把 KV 计算放到 SSD，属于同一思路的延续。

**「影响」** 对受 HBM 供应限制的团队，这套做法的直接参考点是把 KV 缓存放到 SSD、以 MSA 降低 HBM 依赖，并用异构算力承载不同专家模型；但报道没有给出吞吐、延迟或成本数据，是否适合生产仍应通过实测判断。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.neoteo.com/en/what-deepseek-and-minimax-document-about-huawei-chips">DeepSeek, MiniMax and Huawei chips: what’s documented | NeoTeo</a></li>

</ul>
</details>

**标签**: `#MiniMax`, `#large language models`, `#sparse attention`, `#KV cache`, `#heterogeneous computing`

---

<a id="item-tech-news-13"></a>
### [DeepMind 开源 Formal Papers：近 2.8 万篇论文的 Lean 4 形式化](https://github.com/google-deepmind/formal-papers) ⭐️ 7.0/10

谷歌 DeepMind 在 GitHub 开源 Formal Papers，这是一个由 AI 自主生成、经 Lean 4 内核检查的数学与计算机科学论文形式化代码库，初始版本覆盖近 2.8 万篇论文，分布在 43 个仓库。项目将其中 1,109 篇论文标注为“关键结论被证伪”，但 DeepMind 预计这些标注中包含错误，相关定理表述可能偏离原论文。因此，使用这批语料时不能仅凭内核检查通过就认定原论文结论已被复现或推翻，还需核对形式化陈述与原论文。

telegram · zaihuapd · 12月7日 00:19

**「背景」** Lean 4 是交互式定理证明器，形式化后的定义与证明需通过其内核检查，才能被视为机器验证。Formal Papers 的代码建立在 PaperLib 这一共享库之上，后者集中提供可复用的定义、结构和定理，用于支撑多篇论文的形式化。

**「影响」** 对 Lean 4 研究者和开发者而言，这批代码可用于检索、复用和批量实验，但应把每个形式化视为待核验材料，优先检查被标注“关键结论被证伪”的 1,109 篇，并确认定理陈述是否忠实于原文。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/google-deepmind/formal-papers">GitHub - google - deepmind / formal - papers : Open collection of...</a></li>

</ul>
</details>

**标签**: `#formal verification`, `#Lean 4`, `#AI for mathematics`, `#DeepMind`, `#open source`

---

<a id="item-tech-news-14"></a>
### [NSA 拟限制 AI 密码学研究，谷歌 OpenAI Anthropic 暂停](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 7.0/10

据路透社援引两名知情人士，美国国家安全局（NSA）正考虑限制 AI 公司的密码学研究，措施包括要求研究人员持有安全许可，并让 NSA 优先查看 AI 在破解密码方面的重大发现。谷歌、OpenAI 和 Anthropic 已应 NSA 要求暂停相关研究。该限制仍处于考虑阶段；若安全许可要求实施，这将是自 1990 年代以来美国最严格的密码技术限制。OpenAI 和 Anthropic 周六表示，放缓正当研究无法阻止对手取得类似发现。

telegram · zaihuapd · 12月7日 01:24

**「背景」** 据 FT 报道，NSA 是在 OpenAI 和 Anthropic 披露相关研究进展后提出暂停要求的，这证实了《纽约时报》此前的消息。路透社还指出，若最终要求 AI 密码学研究人员持有安全许可，这将是 1990 年代以来美国最严格的密码技术限制。

**「影响」** 对这三家公司的密码学研究团队而言，若安全许可要求最终落地，参与此类研究需先通过审查，AI 破解密码的重大发现也须优先供 NSA 查看，研究计划和人员配置将因此纳入许可与审查流程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://theaipin.com/drama/nsa-weighs-clearances-and-first-look-rule-for-ai-cryptography-research">NSA weighs limits on AI cryptography research · The AI Pin</a></li>
<li><a href="https://www.ft.com/content/319cf763-44ce-4597-bfd6-518d73038f39?syn-25a6b1a6=1">OpenAI and Anthropic disclosures triggered US encryption warning</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#cryptography`, `#NSA`, `#AI security`, `#industry policy`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署 BAAJA 法案，加快能源项目联邦审批](https://www.cnbc.com/2026/12/05/baaja-permitting-law-energy-data-centers.html) ⭐️ 9.0/10

特朗普签署了《两党美国可负担性与就业法案》（BAAJA），旨在通过改革环境审查、限制撤销已发许可并缩短诉讼窗口来加快联邦能源和基础设施项目审批。白宫在 10 月预计，该法每年为普通家庭减少 178 至 251 美元电费，而荣鼎集团（Rhodium Group）估计到 2040 年每年仅减少 50 至 78 美元。

rss · CNBC Finance · 12月5日 16:58

**「背景」** 美国约 70%的输电线路已使用至少 25 年，同时人工智能和数据中心正推动电力需求上升，使审批速度成为能源基础设施投资的焦点。

**「影响」** 根据该法，数据中心需承担为其服务所建基础设施的全部成本。

**标签**: `#permitting reform`, `#US energy policy`, `#electricity grid`, `#critical minerals`, `#infrastructure`

---

<a id="item-finance-news-2"></a>
### [奔驰与劳方达成初步协议：保留德国工厂并增加每周工时](https://media.mercedes-benz.com/en/article/60bb540f-35c5-4ce1-9e84-b194aa1b812f) ⭐️ 8.0/10

梅赛德斯-奔驰与劳方达成初步协议，保留德国全部工厂，员工放弃每周 35 小时工作制、每周无薪多工作 2.5 小时，公司则向德国整车组装和零部件工厂投资超过 70 亿欧元（约 76 亿美元）。

telegram · zaihuapd · 12月6日 13:46

**「背景」** 过去数十年，德国车企依靠本土高成本制造、全球溢价销售和中国市场利润，维持高薪与每周 35 小时工作制；电动化竞争加剧、在华销量和利润下滑，使这一模式承压。奔驰此前警告本土制造失去竞争力，于 2026 年 11 月冻结德国新增投资，管理层还曾讨论关闭两家德国工厂。

**标签**: `#梅赛德斯-奔驰`, `#德国汽车业`, `#劳资协议`, `#工厂投资`, `#工时制度`

---