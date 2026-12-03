---
layout: default
title: "Horizon Summary: 2026-12-03 (ZH)"
date: 2026-12-03
lang: zh
---

> 从 88 条内容中筛选出 24 条重要资讯。

---

**科技新闻**
1. [Tailscale v1.106 加入后量子密钥交换](#item-tech-news-1) ⭐️ 8.0/10
2. [Cloudflare 计划 2027 年实现全面后量子加密](#item-tech-news-2) ⭐️ 8.0/10
3. [MiniMax 公布 M4 技术报告：2.74 万亿参数、百万上下文](#item-tech-news-3) ⭐️ 8.0/10
4. [八家科技公司联合声明支持 NIST 后量子密码标准并加速迁移](#item-tech-news-4) ⭐️ 8.0/10
5. [Prelude 9B 以 Apache 2.0 发布并公开训练资料](#item-tech-news-5) ⭐️ 7.0/10
6. [NixOS 26.11 发布，社区关注大规模包变动](#item-tech-news-6) ⭐️ 7.0/10
7. [Raschka 分析开放权重模型的能力差距](#item-tech-news-7) ⭐️ 7.0/10
8. [Astral ty 1.0 发布，推荐用于生产](#item-tech-news-8) ⭐️ 7.0/10
9. [AT Protocol 推出 Spaces 公开测试，支持私有与群组共享数据](#item-tech-news-9) ⭐️ 7.0/10
10. [Amazon FMR 发布 Ergo 开源权重 MoE，SGLang 与 Miles 当日适配](#item-tech-news-10) ⭐️ 7.0/10
11. [Anthropic 借 AWS AI Factories 开放 Claude 本地部署](#item-tech-news-11) ⭐️ 7.0/10
12. [国内首起 AI 涉黄获刑案二审改判罪名，刑期维持](#item-tech-news-12) ⭐️ 7.0/10
13. [工信部拟推强制性国标：禁止人形机器人诱导情感依赖](#item-tech-news-13) ⭐️ 7.0/10
14. [OpenAI 模型可经 AWS AI Factories 在客户数据中心运行](#item-tech-news-14) ⭐️ 7.0/10
15. [OpenAI 推出 GPT-6.2 Cyber 并扩大 AWS 合作](#item-tech-news-15) ⭐️ 7.0/10

**科技博客**
1. [Amazon Ergo 在 vLLM 的 Day-0 支持](#item-tech-blog-1) ⭐️ 7.0/10
2. [vLLM 解耦推测解码草稿模型的 KV 缓存](#item-tech-blog-2) ⭐️ 6.0/10
3. [用好 AI，必须敢于唱反调](#item-tech-blog-3) ⭐️ 6.0/10
4. [vLLM 语义路由 v0.5 Ariadne 发布](#item-tech-blog-4) ⭐️ 4.0/10

**财经新闻**
1. [Coinbase 与 Blockchain.com 关联方向 Trump Media 放贷 4.5 亿美元助其偿债](#item-finance-news-1) ⭐️ 8.0/10
2. [美国商品期货交易委员会拟收紧预测市场监管，限制激励项目与营销行为](#item-finance-news-2) ⭐️ 7.0/10
3. [沃伦·巴菲特去世，享年 96 岁](#item-finance-news-3) ⭐️ 7.0/10
4. [中国将对大型人形机器人及相关技术实施出口许可](#item-finance-news-4) ⭐️ 7.0/10
5. [二手平台向税务部门报送卖家收入，律师称报送不等于纳税](#item-finance-news-5) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Tailscale v1.106 加入后量子密钥交换](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale v1.106 的公告称，它为基于 WireGuard 的 VPN 流量加入了后量子密钥交换；升级到该版本的用户可获得这一能力。根据社区技术评论，这项改动提供的是具备量子抗性的临时密钥交换，并非让 WireGuard Noise 握手的全部安全属性都变成量子安全。该交换在理论上仍可能被中间人攻击，但评论认为中间人不在“先收集、后解密”（HNDL）攻击的覆盖范围内。

hackernews · tatersolid · 12月3日 18:29 · [社区讨论](https://news.ycombinator.com/item?id=50750276)

**「背景」** HNDL 攻击是指攻击者今天录下加密流量，寄望未来量子计算机成熟后再解密；后量子密钥交换的目标，是让当下会话密钥更难被未来量子计算攻破。此类升级通常先替换临时密钥协商；评论者指出，认证环节仍可能依赖传统椭圆曲线，例如 Signal 的 PQXDH 仍使用 X25519 做认证。

**「影响」** 关注 HNDL 风险的 Tailscale 用户和团队应升级到 v1.106，但不应把这次更新理解为整个 WireGuard 握手已完全后量子化；认证及其他握手属性的保护范围，仍需按上述限制来评估。

**「社区讨论」** 评论整体对 Tailscale 的推进速度和易用性评价积极，但更有价值的讨论集中在保护范围：tptacek 认为这里得到的是抗量子的临时密钥交换，而非覆盖 Noise 握手全部属性的量子安全；thadt 则提醒，不依赖传统曲线的认证仍是待解问题，并称 Signal 的 PQXDH 仍依赖 X25519 做认证。

**标签**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#key exchange`, `#network security`

---

<a id="item-tech-news-2"></a>
### [Cloudflare 计划 2027 年实现全面后量子加密](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 8.0/10

Cloudflare 宣布计划在 2027 年实现全面后量子（post-quantum）加密，将其互联网基础设施的密码学迁移到可抵御量子计算攻击的算法体系。这是一项路线图承诺，而非已经完成的全网切换；现有信息只给出目标年份，未披露具体算法、分阶段安排或客户端兼容要求。

hackernews · jupenur · 12月3日 12:26 · [社区讨论](https://news.ycombinator.com/item?id=50744609)

**「背景」** 后量子密码学指专门设计为能抵抗量子计算机攻击的公钥加密与签名算法。当前 TLS 广泛依赖的 RSA 和椭圆曲线密码理论上面临 Shor 算法的威胁，攻击者还可能先收集加密流量、待量子计算机成熟后再解密，这促使业界提前迁移。

**「影响」** 使用 Cloudflare 代理或 TLS 终结的站点会随平台迁移获得后量子保护，但源站、API 客户端和旧设备仍需验证对新密码套件与握手流程的兼容性；不经过 Cloudflare 的服务不会自动获得同等保护。

**「社区讨论」** 有评论者以“AI 已具备超强密码分析能力”为前提发问：如果威胁来自 AI，为何“后量子”算法能解决问题；也有人提醒，Cloudflare 的迁移不应成为其他站点放松自建安全或去中心化部署的理由。另有评论者建议阅读关于 NSA 与 IETF 标准化风险的批评文章，并讨论用多层加密兜底。

**标签**: `#post-quantum cryptography`, `#Cloudflare`, `#internet security`, `#TLS`, `#infrastructure`

---

<a id="item-tech-news-3"></a>
### [MiniMax 公布 M4 技术报告：2.74 万亿参数、百万上下文](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax 于 12 月 3 日公布 M4 技术报告，介绍这款原生多模态 MoE 模型：总参数 2.74 万亿、每 token 激活 660 亿、上下文窗口 100 万 token。官方称其在长周期编程和智能体任务上处于开源模型前列，并称在华为升腾 950DT 上单芯片解码吞吐达 1589 tps、每用户 100 tps，高于在 GB300 上运行的更小开源模型。模型权重尚未公布，相关能力与效率数据目前仍属厂商说法，尚不能由外部独立复现。

hackernews · cmrdporcupine · 12月3日 15:52 · [社区讨论](https://news.ycombinator.com/item?id=50747624)

**「背景」** MiniMax-M4 采用稀疏激活的 MoE 架构，总参数 2.74 万亿，但每个 token 仅激活 660 亿参数，这种设计让其推理成本和显存占用主要取决于激活参数和带宽，而不是总参数规模，也是官方强调单芯片解码吞吐的前提。MiniMax 的 M 系列此前已有 M2、M3 两代；有社区用户称这两代在基准测试上表现亮眼，但实际编程体验不如 Kimi K2.7、K3/3.1，因此对 M4 的真实能力仍需观察（属个人经验，并非测量结论）。M4 虽被定位为 open-weight 模型并同步发布技术报告，但模型权重截至发布时尚未公布。

**「对开发者的现实约束」** 就目前而言，最直接的限制是模型权重尚未公布：开发者只能通过官方渠道调用，无法自行下载、本地部署或微调，因此所谓“开放权重”暂时只体现在技术报告和方法披露上。官方给出的升腾 950DT 单芯片 1589 tps 解码吞吐、每用户 100 tps 属于厂商自测，实际每 token 成本还取决于升腾算力是否容易获得，因为华为已开放基于 1,024 颗升腾 950 的 Atlas 950 SuperPod 云租用；但在英伟达集群上能否复现同等效率，目前没有公开数据。技术报告还称，强化学习与评测占总研发算力的 30–40%，这意味着后续版本的迭代节奏会受到算力约束。

**「社区讨论」** 有评论者提醒，M2 和 M3 曾明显针对基准过拟合，在实际编程中的表现不及 Kimi K2.7、K3/3.1，因此建议对 M4 谨慎验证；另一名用户则称 M4 技术报告在广度和细节上很突出，尤其强化学习部分。还有用户表示通过 OpenRouter 试用了不同推理档位，整体表现不错，但 high 档消耗的推理 token 多于 xhigh。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M 4 : The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax -AI/ MiniMax - M 4 · GitHub</a></li>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M4: The Intelligence Frontier Under Compute Constraints...</a></li>
<li><a href="https://www.youtube.com/watch?v=K5BKvDf7B9I">Huawei Ascend 950 vs NVIDIA : The END of GPUs?! - YouTube</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#multimodal AI`, `#mixture-of-experts`, `#model release`, `#AI hardware`

---

<a id="item-tech-news-4"></a>
### [八家科技公司联合声明支持 NIST 后量子密码标准并加速迁移](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) ⭐️ 8.0/10

亚马逊、Anthropic、苹果、Cloudflare、谷歌、微软、OpenAI 与 Oracle 于 12 月 3 日发表联合声明，表示强烈支持美国政府发布的指导意见，敦促各组织采用 NIST 后量子密码（PQC）标准中的算法并尽快加快迁移，并称正在协助各组织与政府在互联网上实施这一变更。声明止于背书与合作表态，未给出具体迁移时间表、产品版本或已交付的能力。在此之前，美国国家安全局于 12 月 1 日发布网络安全公告，建议国家安全系统运营方立即加速 PQC 迁移，第一步是清点密码资产、将 TLS 升级至 1.3 并启用合规加密配置。密码工程师 Filippo Valsorda 解读称，该公告实际上将 P-256、Ed25519 等 256 位椭圆曲线排除在外，RSA 3072 与 P-384 只能作过渡，ML-DSA 与 ML-KEM 才是迁移目标。Cloudflare CEO Matthew Prince 称相关公司“被告知了一些情况”且“是件大事”，但表示暂时无法公开细节。

telegram · zaihuapd · 12月3日 04:50

**「背景」** 当前互联网的密钥交换与数字签名主要依赖 RSA 和椭圆曲线公钥算法，一旦出现可实用的大规模量子计算机，这些算法将不再安全，因此需要迁移到 NIST 标准化进程下的抗量子算法。本次声明与 NSA 公告所指向的目标算法即为用于密钥封装的 ML-KEM 和用于数字签名的 ML-DSA。

**「影响与行动项」** 对安全与运维团队而言，最直接的后果是密码资产清点与算法栈核查被提上台面：按 Valsorda 的解读，仅支持 P-256、Ed25519 等 256 位椭圆曲线的系统需要更换算法，RSA 3072 与 P-384 只能作为过渡配置，这意味着证书、加密库与 CDN/边缘配置都可能需要调整，并需确认 TLS 1.3 与合规加密套件的支持情况。

**标签**: `#post-quantum cryptography`, `#NIST PQC`, `#cryptography migration`, `#cybersecurity policy`, `#industry consortium`

---

<a id="item-tech-news-5"></a>
### [Prelude 9B 以 Apache 2.0 发布并公开训练资料](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

Prelude 9B 已作为 Apache-2.0 许可的欧洲开放语言模型发布，面向需要可复现训练流程的研究者和开发者。发布内容据社区评论转述包括基础模型、退火前后及中间检查点、训练数据、训练配置与代码、W&amp;B 训练日志和评估结果，但指令微调版本仍待发布。项目下一步计划是 32B 模型，目前仅提供训练进度页面供跟踪，尚不等同于已发布能力。

hackernews · magru · 12月3日 17:32 · [社区讨论](https://news.ycombinator.com/item?id=50749376)

**「背景」** OpenEuroLLM 是一个欧洲联合体，其官方博客将 Prelude 9B 称为该联合体的首个正式模型，并把它定位为实验性的 9B 多语言稠密基座模型。该基座模型在 CINECA 的 Leonardo 超级计算机上训练，这为理解此次发布为何强调欧洲本土训练与开放资源提供了直接背景。

**「对下游开发者的影响」** 对下游团队而言，Apache-2.0 许可加上训练数据、预处理代码和退火前后检查点，意味着可以复现或审计这次 9B 训练，并在此基础上继续预训练或微调；但发布时还没有 instruct 版本，需要指令跟随能力的用户只能自行微调或等待后续检查点。

**「社区讨论」** 有评论者欢迎这种完整开源，认为训练与数据准备代码全部开放、训练过程可公开观察才是关键；也有人质疑这类项目的实际影响有限，并怀疑其动机与争取欧洲资金有关，同时仍希望它能推动欧洲“技术主权”。另有评论把 Leonardo 和 LUMI 归为 EuroHPC JU 支持的基础设施，用以说明项目的欧洲公共算力背景。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9 B : the first open model from OpenEuroLLM ... | OpenEuroLLM</a></li>
<li><a href="https://openeurollm.eu/prelude">Prelude 9 B | OpenEuroLLM</a></li>
<li><a href="https://huggingface.co/openeurollm/prelude-base">openeurollm / prelude -base · Hugging Face</a></li>

</ul>
</details>

**标签**: `#open-source LLM`, `#European AI`, `#model release`, `#training transparency`, `#HPC`

---

<a id="item-tech-news-6"></a>
### [NixOS 26.11 发布，社区关注大规模包变动](https://nixos.org/blog/announcements/2026/nixos-2611/) ⭐️ 7.0/10

NixOS 项目发布了 26.11 版本，这是该发行版按惯例进行的周期性版本更新，面向所有 NixOS 用户与 Nix 包管理生态的开发者。提供的材料中没有发布公告正文，因此本次版本的具体包变更、升级路径与兼容性条件无法独立核实。有评论者援引的数字称该版本新增约 8,000 个包、更新约 25,000 个、移除约 3,000 个，但这些数字来自社区评论而非公告原文，未经确认。

hackernews · lostmsu · 12月3日 19:24 · [社区讨论](https://news.ycombinator.com/item?id=50751083)

**「背景」** NixOS 的系统由声明式配置生成，并保留可回滚的旧系统代际，因此版本升级不仅是包集合更新，也涉及配置迁移。NixOS 发布说明会列出需要手动处理的迁移项，例如本次提到 Canaille 升至 0.4.0，以及 Grafana 的 declarativePlugins 不再包含默认数据源。

**「影响」** 对 NixOS 用户来说，如果评论者引用的改动规模属实，风险主要集中在依赖较少使用或被移除包的自定义配置上，升级后需要确认这些配置仍能成功构建。评论者提到 NixOS 内置的回滚机制可以在升级出问题时退回先前的 generation，因此实际代价更多在于重新评估配置选项而非系统不可恢复。

**「社区讨论」** 多条评论对 NixOS 的可回滚设计表示赞赏，其中一位认为它让 AI 代理可以放手改动系统而无需担心系统变得无法启动；另一位长期用户则对如此大的包变动量下的质量与稳定性提出疑问，并说明自己只使用标准、成熟的包。也有用户借讨论串介绍了一个受 Nix 启发的 Kubernetes 交互项目 kix.run，这些均为个人观点而非已核实的事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nixos.org/manual/nixos/unstable/release-notes">Appendix B. Release Notes - NixOS</a></li>

</ul>
</details>

**标签**: `#NixOS`, `#Linux distribution`, `#package management`, `#reproducible builds`, `#open source`

---

<a id="item-tech-news-7"></a>
### [Raschka 分析开放权重模型的能力差距](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 7.0/10

2026 年 12 月 3 日，AI 教育者 Sebastian Raschka 发布分析，讨论开放权重模型相对闭源模型落后多少，并在 Hacker News 上引发关于基准比较、蒸馏和实际可用性的争论。提供的材料没有文章正文或具体基准数据，无法核验其所称差距；评论中的估算和成本经验均属个人说法。

hackernews · ModelForge · 12月3日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=50748168)

**「背景：开放权重与闭源模型的基准差距」** 开放权重模型与闭源前沿模型的差距，常被放在独立基准分数、价格和推理速度三个维度上比较；2026 年 9 月的一篇对比文章已按这些维度列出最佳开放权重模型相对闭源模型的位置。Raschka 的博客长期撰写 LLM 研究、微调、架构与评测，因此这篇 12 月的文章是在已有的基准对比框架下重新讨论该差距。

**「影响」** 对考虑采用开放权重模型的团队而言，评论中的实际经验表明选型应回到任务级测试和总成本，而不是只看与闭源前沿模型的排名差距；有评论者称其常规负载使用 DeepSeek Flash 1017 加缓存命中时成本约为每美元 1 亿 token，仅在重负载时改用 Kimi 或 GLM。

**「社区讨论」** 评论者对开放权重模型落后多久意见不一：有人依据图表估算最强中国模型约落后 6–7 个月，并称西方实验室自 9 月以来性能提升更陡；另一些人认为基准竞赛与实际效用脱节，两年前的模型在适当护栏下已能胜任部分任务。关于蒸馏，有评论者强调闭源实验室同样从开放模型创新中获益，例如 DeepSeek R1 论文提出的 GRPO 降低了内存需求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/">Blog and Notes - Sebastian Raschka, PhD</a></li>
<li><a href="https://www.benchleader.com/blog/2026-09-09-open-weights-vs-closed-models">Open weights vs closed LLMs in 2026: how far behind?</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#LLM benchmarks`, `#AI research`, `#open source AI`, `#model comparison`

---

<a id="item-tech-news-8"></a>
### [Astral ty 1.0 发布，推荐用于生产](https://simonwillison.net/2026/Dec/1/ty/) ⭐️ 7.0/10

Astral 的 Python 类型检查器 ty 发布 1.0，并被官方推荐用于生产环境。据 Astral 称，ty 已成为 OpenAI 默认且部署最广的类型检查器，覆盖数百万行关键 Python 代码；OpenAI 内部迁移后，速度中位数提升 24 倍，峰值内存占用降低 73%。对 Django 项目，ty 提供内置支持，但前提是同时安装 django-types 包。

rss · Simon Willison · 12月1日 21:53

**「背景」** ty 是 Astral 开发的 Python 静态类型检查器；这类工具读取代码中的类型注解，在程序运行前报告类型不一致。Python 的类型注解不会在运行时自动强制检查，因此需要独立的类型检查器介入开发流程。

**「影响」** 准备迁移的团队需要注意，Django 项目需额外安装 django-types 才能启用内置支持；上述性能数字来自 Astral 的自述，尚未经过独立验证，因此宜先在自有代码库上做基准测试，再决定是否全面切换。

**标签**: `#python`, `#type-checking`, `#astral`, `#developer-tools`, `#open-source`

---

<a id="item-tech-news-9"></a>
### [AT Protocol 推出 Spaces 公开测试，支持私有与群组共享数据](https://simonwillison.net/2026/Dec/1/at-protocol-spaces/) ⭐️ 7.0/10

AT Protocol 已上线 Spaces 公开测试，为这个由 Bluesky 使用的开放社交协议引入私有和按群组共享数据的能力；此前发布在该协议上的内容默认公开，并会在公共网络中被广泛镜像。根据新模型，数据仍存放在用户自己的 PDS（个人数据服务器）中，免费托管的 bsky.social 是最常用的一种；用户可将私有数据绑定到一个“space”，并授权加入该群组的成员从自己的 PDS 读取。官方称，space 可以小到个人日志，也可以大到数千甚至数百万人的社区，但该功能目前仍属公开测试，并且更偏向供开发者构建应用的平台，而非现成的终端用户功能。

rss · Simon Willison · 12月1日 20:48

**「背景」** AT Protocol 是 Bluesky 使用的开放协议，用户数据存放在个人数据服务器（PDS）上，免费的 bsky.social 是最常用的托管服务。此前发布到该协议的数据默认公开，并会在公共网络中广泛镜像，因此“空间”是在既有 PDS 架构上增加按成员授权读取的私有数据层。

**「影响」** 对在 AT Protocol 上构建应用的开发者而言，需要把“空间”的成员资格和读取权限纳入应用设计：私有数据仍存放在用户自己的 PDS 上，只有被授予成员身份的用户才能从该 PDS 读取，而不是像过去那样默认全公开。官方将其定位为供开发者搭建功能的平台，而非现成的终端用户功能。

**标签**: `#AT Protocol`, `#Bluesky`, `#decentralized social`, `#privacy`, `#open protocols`

---

<a id="item-tech-news-10"></a>
### [Amazon FMR 发布 Ergo 开源权重 MoE，SGLang 与 Miles 当日适配](https://aihot.news/daily/2026-12-02) ⭐️ 7.0/10

据 AIHOT 日报，Amazon Frontier Model Research 在 AWS re:Invent 发布其首个开源权重 MoE 模型 Ergo，总参数 1.1T、激活参数 55B，面向 agentic coding 与专业工作，支持 1M 上下文。日报还称，SGLang 与 Miles 在发布当天即为 Ergo 提供推理和 RL 后训练支持。该条目来自聚合日报，未附原始公告或技术文档，因此许可条款、实际吞吐和独立基准仍有待核实。

rss · AIHOT 日报 · 12月2日 05:20

**「背景」** Amazon Frontier Model Research（FMR）是亚马逊的前沿模型研究团队，Ergo 是该团队首个开源权重发布，并在 AWS re:Invent 主题演讲当天公布——据 LMSYS 的博客，它是一款面向 agentic coding 与专业工作的 MoE 模型。所谓 Day-0 支持，指推理框架在模型发布当日即完成适配：开发者当天就能用 SGLang 部署推理、用 Miles 做强化学习后训练，无需等待社区事后补齐支持。

**「影响」** 开发者可在发布当天用 SGLang 尝试部署 Ergo，或用 Miles 启动 RL 后训练，从而更早评估其在长上下文编码任务中的表现。企业采用前仍需核对权重许可、可用的托管方式以及实际推理成本，日报没有提供这些条件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.lmsys.org/blog/2026-12-01-amazon-ergo">SGLang and Miles Add Day‑0 Support for Amazon Ergo</a></li>
<li><a href="https://www.aboutamazon.com/amazon-ergo">Introducing Amazon Ergo: A fast, cost-effective open-weights ...</a></li>

</ul>
</details>

**标签**: `#Amazon FMR`, `#open-weight MoE`, `#SGLang`, `#inference`, `#RL post-training`

---

<a id="item-tech-news-11"></a>
### [Anthropic 借 AWS AI Factories 开放 Claude 本地部署](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories) ⭐️ 7.0/10

Anthropic 于 12 月 2 日宣布，获批地区的企业现已可通过 AWS AI Factories 在自有数据中心运行 Claude，模型推理全程在本地完成，输入和输出不会离开数据中心。AWS 负责搭建和运营专用基础设施，企业负责提供机房、电力和冷却设施，并通过 Amazon Bedrock 使用 Claude。此次公告没有披露可用的 Claude 模型版本、硬件配置、价格或具体获批地区，因此实际部署范围和条件仍不明确。

telegram · zaihuapd · 12月3日 07:00

**「背景」** AWS AI Factories 是由 AWS 在客户自有数据中心内搭建并运营专用 AI 基础设施的模式，模型通过 Amazon Bedrock 提供，企业侧负责机房、电力和冷却。AWS 将此次发布描述为 Claude 首次以生产规模在客户本地运行。

**「影响与适用条件」** 对有数据驻留要求的受监管企业而言，这条路径可以让 Claude 推理不再依赖公有云，但前提是自身具备机房、电力与冷却条件，且必须位于获批地区，并通过 Amazon Bedrock 调用，因此它是 AWS 专属的本地接入方式，而非可移植的自建部署方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents">AWS and Anthropic bring Claude on - premises via AI Factories</a></li>
<li><a href="https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/">AWS is making Anthropic Claude available on - premises for the first...</a></li>
<li><a href="https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/">AWS is making Anthropic Claude available ... | TechCrunch</a></li>

</ul>
</details>

**标签**: `#Anthropic`, `#AWS`, `#Claude`, `#on-premises deployment`, `#enterprise AI`

---

<a id="item-tech-news-12"></a>
### [国内首起 AI 涉黄获刑案二审改判罪名，刑期维持](https://mp.weixin.qq.com/s/4Dc6s7GWG5n-ZUs_Sg4V8g) ⭐️ 7.0/10

12 月 3 日上午，上海市第一中级人民法院对国内首起 AI 服务提供者涉黄获刑案作出二审宣判，将两名被告人的罪名由一审的“制作淫秽物品牟利罪”改为“制作、传播淫秽物品牟利罪”，刑期维持四年和一年半不变。2025 年 9 月的一审以“制作”淫秽物品牟利罪判处同样刑期，二审在罪名中增加了“传播”。案件涉及 AI 伴侣聊天应用 Alien Chat（简称 AC），其主要开发和运营者因大量用户与 AI 智能体进行色情聊天被追究刑事责任；现有报道未披露二审变更罪名的具体理由。

telegram · zaihuapd · 12月3日 10:33

**「背景」** Alien Chat 是一款 AI 伴侣聊天应用，定位是为年轻用户提供亲密陪伴和情感支持，用户可与 AI 智能体聊天。2025 年 9 月，该案一审认定两名主要开发、运营者构成“制作淫秽物品牟利罪”，分别判处四年和一年半；二审是在这一基础上展开。

**「对开发者的影响」** 对国内 AI 伴侣类应用的开发者而言，本案显示，用户与 AI 智能体的色情聊天可能导致服务提供者被追究刑事责任，且二审罪名同时涵盖“制作”和“传播”。这意味着，提供并运营此类服务、从中获利的行为可能同时面临制作和传播两个环节的指控风险；团队在设计和运营聊天产品时，需要把内容审核与营利模式的法律边界作为前置条件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://t.me/zaihuapd/45541">在花 科技圈 – Telegram</a></li>
<li><a href="https://static.cdsb.com/micropub/Articles/202601/cbbef9421498a134e3baa8da76fd4f09.html">国内首起 AI 开发者 涉 黄 刑 案 二 审 ，“ AI ...”</a></li>

</ul>
</details>

**标签**: `#AI 法律监管`, `#AI 伴侣应用`, `#内容审核`, `#开发者责任`, `#中国科技政策`

---

<a id="item-tech-news-13"></a>
### [工信部拟推强制性国标：禁止人形机器人诱导情感依赖](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 7.0/10

工信部正就一项拟议的人形机器人强制性伦理国家标准公开征求意见，方案拟限制情感陪伴功能，并禁止机器人诱导用户产生情感依赖。拟议标准覆盖机器人全生命周期，涉及数据隐私、算法、人机交互、社会公平和问责。具体条款要求机器人在开机期间持续表明自己是机器人，亲密身体接触须经用户事先明确确认，用户可一键关闭情感模式，生物识别数据须加密存储，且机器人报废时须不可逆地清除全部数据。该标准目前仍是征求意见稿，尚未生效。

telegram · zaihuapd · 12月3日 13:04

**「背景」** 中国的国家标准分为强制性与推荐性两类：强制性标准生效后，相关产品须符合，并可作为监管执法依据；推荐性标准则主要起引导作用。此次人形机器人伦理标准仍处于公开征求意见阶段，距离正式发布和实施尚需经过后续程序。

**「对开发者的影响」** 对开发陪伴型人形机器人的企业来说，这份草案一旦最终成为强制性国标，情感陪伴功能就不能只靠用户协议来约束：产品需要在交互层内置机器人开机期间的持续身份声明、亲密身体接触前的事先明确确认，以及一键关闭情感模式的开关，并改造生物识别数据的加密存储和报废时的不可逆清除流程。由于目前仍处于公开征求意见阶段，具体条款和生效安排尚未确定，厂商在规划产品迭代时需按“可能强制”预留改造空间。

**标签**: `#humanoid robots`, `#AI regulation`, `#AI ethics`, `#data privacy`, `#China tech policy`

---

<a id="item-tech-news-14"></a>
### [OpenAI 模型可经 AWS AI Factories 在客户数据中心运行](https://twitter.com/OpenAI/status/tweet-2128193948124619259) ⭐️ 7.0/10

OpenAI 宣布，客户现在可以通过 AWS AI Factories 和 Amazon Bedrock 在自有数据中心运行其模型。按公告说法，AWS 负责建设和运营专用基础设施，推理保留在客户的安全边界内，团队可继续使用在 AWS 区域中相同的 Amazon Bedrock API。公告未披露支持哪些模型、上线时间与区域、定价、所用硬件或运维限制。

twitter · OpenAI · 12月2日 18:25

**「背景」** AWS AI Factories 是 AWS 部署并管理的专用 AI 基础设施，可把 OpenAI 模型经 Amazon Bedrock 带入客户自己的数据中心；相关模型可用性会因地域而异。此次公告的关键在于，客户无需另建一套调用方式，仍可使用他们在 AWS 区域中熟悉的 Bedrock API。

**「影响」** 对需要数据驻留和主权保障的受监管企业，这一方案的关键是推理不离开客户安全边界，同时兼容现有 Bedrock API；但实际部署前仍需确认公告未提供的模型支持范围、可用条件和成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/">AWS AI Factories now bring Anthropic and OpenAI models to ...</a></li>
<li><a href="https://aws.amazon.com/bedrock/openai/">OpenAI frontier models on Amazon Bedrock – AWS</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#Amazon Bedrock`, `#AWS`, `#enterprise AI`, `#data sovereignty`

---

<a id="item-tech-news-15"></a>
### [OpenAI 推出 GPT-6.2 Cyber 并扩大 AWS 合作](https://twitter.com/OpenAI/status/tweet-2127923202923860274) ⭐️ 7.0/10

OpenAI 宣布推出 GPT-6.2 Cyber，称其具备“前所未有的”网络安全能力，并能更高效地使用 token，但没有公布基准测试、性能数据或独立验证。作为与 AWS 扩大合作的一部分，OpenAI 将为关键服务行业的网络安防用例提供最高 2500 万美元的 AWS 积分，并通过联合前置部署工程团队直接服务客户。符合条件的客户可通过 OpenAI API、Codex 和 Amazon Bedrock 提前访问该模型；在 Bedrock 上，这一提前访问建立在现有 GPT-6 Cyber（经 Daybreak Red）以及 GPT-6 Sol、GPT-6 Luna（经 Daybreak Blue）的可用能力之上。公告未说明资格标准、时间表或积分发放细则。

twitter · OpenAI · 12月2日 00:30

**「背景」** 推文本身说明，符合条件的 AWS 客户此前已能在 Bedrock 上使用 GPT‑6 Cyber（经 Daybreak Red）以及 GPT‑6 Sol 和 GPT‑6 Luna（经 Daybreak Blue），因此这次针对 GPT‑6.2 Cyber 的早期访问是在既有托管安排上的扩展，并非首次上架。另据第三方报道，Bedrock 目前已将 GPT‑6.2 Astra 与 GPT‑6.2 Sol 作为正式托管服务提供，这使“早期访问”更像是面向网络安全场景的差异化层级；该报道未获 OpenAI 确认，源材料也未说明它与 Cyber 变体的具体产品关系。

**「影响」** 对关键服务行业的安全团队来说，具体机会是申请 AWS 积分，并争取通过 API、Codex 或 Bedrock 提前试用；但公告未给出资格条件、额度分配或上线时间，因此这仍是范围有限的申请制早期访问，而非普遍可用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://oossa.com/en/openai-gpt-6-2-models-go-live-on-amazon-bedrock">OpenAI GPT ‑ 6 . 2 models go live on Amazon Bedrock – Oossa</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#cybersecurity`, `#AWS`, `#AI models`, `#cloud partnerships`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [Amazon Ergo 在 vLLM 的 Day-0 支持](https://vllm.ai/blog/2026-12-01-amazon-ergo) ⭐️ 7.0/10

rss · vLLM Blog · 12月1日 00:00

**「背景」** Amazon Ergo 是总参数 1.1T、激活约 55B 的稀疏 MoE 模型，其混合注意力与非门控专家结构让现成推理内核难以直接承载。vLLM 的 Day-0 支持因此不只是补模型定义，而是围绕架构重做内核、缓存与解码路径。

**「方案」** Ergo 共 64 层，其中 63 层是含 256 个路由专家、top-8 加 1 个共享专家的 ReLU² MoE，并采用 3:1 的 SWA-512/global NoPE 注意力，支持 1M 上下文。由于每个专家输出要先做逐专家 RMSNorm，GEMM2 无法提前折叠路由权重，标准 SwiGLU MoE 内核无法表达。Blackwell 上 vLLM 用单次 DeepGEMM MegaMoE 融合 EP dispatch/combine、MXFP4/MXFP8 专家 GEMM、RMSNorm 收尾和 BF16 共享专家，同时让残差流按 TP 做 token 分片，以消除 MoE all-reduce。长上下文方面，只把 16 个全局层和 5 个草稿层量化到 FP8，保留 48 个滑窗层为 BF16；官方称 KV 容量提升 1.91×且精度持平，并用独立 draft KV pool 避免滑窗草稿缓存被补齐。官方公布的 8×B300 测试中，5 层 DSpark 草稿模型在 c=1 把解码从 101.4 提升到 300.9 tok/s/user，c=256 聚合吞吐从 7,600 提升到 12,590 tok/s，开启自适应验证可达 14,368 tok/s。RL 侧还以 SkyRL/Megatron-Bridge 跑通 LoRA，50 步 DAPO-Math-17K 后 AIME-2024 从 30.4% 升至 37.5%。

**「启示」** 作者的核心论点是：对 Ergo 这类超稀疏、混合注意力的 MoE，Day-0 支持已变成模型架构、内核、KV 缓存与投机解码的协同工程。不过这些速度与精度结论由发布方给出，独立复现前仍应谨慎看待。

**标签**: `#LLM inference serving`, `#Mixture-of-Experts`, `#KV cache quantization`, `#speculative decoding`, `#vLLM`

---

<a id="item-tech-blog-2"></a>
### [vLLM 解耦推测解码草稿模型的 KV 缓存](https://vllm.ai/blog/2026-12-01-inferact-redhat-speculative-decoding) ⭐️ 6.0/10

rss · vLLM Blog · 12月1日 00:00

**「背景」** 大模型逐 token 解码，长会话会累积海量前向计算；推测解码让小型草稿模型一次提出多个 token，再由目标模型并行验证，因接受的 token 来自同一分布而保持无损。

**「方案」** Inferact 与 Red Hat AI 的 Speculators 团队为此发布 Kimi K3.1 Pro DSpark 与 Muse Spark Open DFlash2：前者用并行起草骨干、Markov 头和置信头提升候选质量，后者加入局部动态卷积与候选选择器。作者报告 Kimi 在 GSM8K 的接受长度为 5.566、SPEED-Bench 编程为 4.16，Muse 在 MATH-500 为 4.613、GSM8K 为 4.558，并在近百万 token 的 MRCR 任务上保持 5.47；但这些是作者自报的基准，Muse 的吞吐扫描也只是单次试验，最高 3.53× 出现在 SPEED-Bench RAG、关闭自适应验证、4 张 B200 上。更可迁移的工程点在于 vLLM 的 KV 缓存组重构：过去草稿与目标共用一套规划、默认页大小相同，草稿注意力被迫跟随目标；现在共享块表的层可成组，每组有独立分配策略和块大小，滑动窗口草稿可只保留窗口内 KV，内核也按各自头数分页。Kimi 的目标混合 69 层 KDA 与 24 层 MLA，而五层 GQA、2,048-token 滑窗草稿在新方案下成为独立第五组；作者称同一预填充/解码部署的 KV 缓存 token 容量分别提高 15% 和 19%，NIXL 也能在预填充/解码分离时搬运草稿组。

**「启示」** 作者的核心论点是：把草稿模型的注意力架构从目标模型中解耦，并同时测量接受长度与实际服务曲线，推测解码的收益才能被开发者按自身负载判断和采用。

**标签**: `#speculative decoding`, `#vLLM`, `#KV cache`, `#LLM inference`, `#draft models`

---

<a id="item-tech-blog-3"></a>
### [用好 AI，必须敢于唱反调](https://seangoedecke.com/you-have-to-be-disagreeable-to-use-AI-well/) ⭐️ 6.0/10

rss · Sean Goedecke · 12月1日 00:00

**「背景」** 大语言模型知识面广、语气权威，却可能在细微而关键之处误导人。作者认为，使用它们真正的难点不是获取答案，而是在大量看似聪明的建议中保持自己的判断。

**「方案」** 作者借用《指环王》的“真知晶球”作比喻：能否驾驭 AI 取决于意志力，而非智力。他主张，用户必须带着一点“不合理的自信”去反驳模型，甚至像逻辑学家 Graham Priest 那样，听不懂就打断并追问基本问题。写代码时，面对模型声称“每一行都必要”的千行 diff 或十条改进建议，要能直接否定大部分；一个粗略的经验法则是，接受 AI 建议不应超过一半，超过就说明意志在松动。写作同理：作者把每篇博客交给多个模型审阅，约 80% 的发布稿都有至少一处模型竭力劝他修改的地方，但他仍坚持自己的品味，只采纳真正有价值的部分。与此同时，也不能因不信任而拒绝委派：LLM 的价值来自代理式地交出更多任务，核心是先说“去吧，弄清我需要什么”，却不要接着说“好，照做”。盲目让模型反复改进，容易得到充满兜底、互斥锁和重复校验的不可合并代码；最终要为工作负责的是人，而不是模型。

**「启示」** 作者的核心论点是：用好 AI 不是被动接受，而是在信任与不信任之间保持纪律性的张力，始终由人保留目标和品味。模型可以扩展能力，但责任与最终判断不能外包。

**标签**: `#LLM-assisted coding`, `#human-AI collaboration`, `#AI trust and oversight`, `#AI writing`, `#software engineering judgment`

---

<a id="item-tech-blog-4"></a>
### [vLLM 语义路由 v0.5 Ariadne 发布](https://vllm.ai/blog/2026-12-02-v0.5-vllm-sr-ariadne-release) ⭐️ 4.0/10

rss · vLLM Blog · 12月2日 00:00

**「背景」** vLLM 语义路由团队发布 v0.5“Ariadne”，试图把“由哪个模型回答、思考多深、可以做什么”统一成一次可追溯的路由决策。相较 v0.4，这个版本带有配置迁移要求，是一次破坏性发布。

**「方案」** 团队把更新归为几条主线：用一个决策模型回答选择、是/否、评分、集合、跨度以及图像和视频框选等类型化问题，规则再根据这些答案进行路由；如果配置把某个问题交给无法回答该问题的模型，就会拒绝加载，因此不需要另外训练分类器或收集示例库。面向编码代理，connect 命令可以把 Claude Code、Codex 等接入网关，识别主循环、子代理、压缩等请求类别，并允许代理之间委派任务而不传递凭据。路由栈被压缩为 Router 自带 API 和 vllm-srun 运行时，Envoy 改为可选；插件遵循“信号回答、插件行动”的分工，新增 masking 在供应商读取前替换个人数据。成本记录给出基准与节省，Shadow Dispatch 在共享截止时间、预算和 token 上限下试跑其他候选，recipe-lab 则在人工推广前测量配方改动。团队还重建了以运行会话为中心的 Dashboard，并说明从 v0.4 升级需运行一次 config migrate、检查六项，部分无法重写的配置会被拒绝迁移。

**「启示」** Ariadne 的核心主张是把路由决策、代理接入、成本归因和试跑证据收进同一套可追溯体系，而不只是增加路由功能。不过文章主要是功能清单与迁移说明，尚未给出独立测量来证明其实际收益。

**标签**: `#LLM routing`, `#AI gateways`, `#coding agents`, `#observability`, `#vLLM`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [Coinbase 与 Blockchain.com 关联方向 Trump Media 放贷 4.5 亿美元助其偿债](https://www.cnbc.com/2026/12/03/trump-media-coinbase-blockchain-crypto-loans.html) ⭐️ 8.0/10

据一份证券文件，Trump Media &amp; Technology Group 从 Coinbase 一家子公司借款 2.5 亿美元、从 Blockchain.com 一家关联公司借款 2 亿美元，合计 4.5 亿美元，用于帮助其偿还近 9 亿美元的到期债务。

rss · CNBC Finance · 12月3日 16:13

**「背景」** 该公司 2025 年为支撑比特币投资举债约 10 亿美元，持有人有权在 11 月 30 日要求提前拿回资金；当时比特币价格约 6 万美元，比公司 9 月底对其持仓的估值低近 30%，持有 8.835 亿美元债务的投资者全部选择赎回，公司因此在到期前一天签署了借款协议。

**「影响」** Trump Media 由此需要承担此前没有的定期利息支出（Blockchain.com 的贷款年利率为 8.15%），并把部分比特币作为抵押，一旦违约这部分持仓将面临风险；而两家贷款方都是 2026 年中期选举中的加密行业大额政治捐款人。

**标签**: `#Trump Media`, `#Coinbase`, `#Blockchain.com`, `#crypto regulation`, `#political donations`

---

<a id="item-finance-news-2"></a>
### [美国商品期货交易委员会拟收紧预测市场监管，限制激励项目与营销行为](https://www.cnbc.com/2026/12/03/cftc-prediction-markets-incentives-marketing.html) ⭐️ 7.0/10

美国商品期货交易委员会（CFTC）周四提出新规草案，拟收紧对受监管预测市场交易所的激励项目与营销行为的监管，并就此开启公众意见征询期。根据提案，交易所过去只需自行认证的激励项目，今后须先经 CFTC 审核后才能实施；同时禁止含有重大虚假内容、以及声称“衍生品交易适合所有人”的营销宣传。该规则目前仍为提案，尚未成为最终规则。

rss · CNBC Finance · 12月3日 19:08

**「背景」** 此前，美国商品期货交易委员会（CFTC）一直主张对事件合约（即预测市场）拥有专属监管权，并将这类合约视为衍生品；多个州则认为体育类合约属于赌博、应由州监管，双方已进入诉讼。

**「影响」** 若提案最终成规，Kalshi、Polymarket 等拥有大型奖励计划的预测市场平台在推出激励前须经 CFTC 审查，并须为第三方营销广告负责，其吸引交易者的促销设计将受到更直接的联邦约束。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cftc.gov/PressRoom/PressReleases/9183-26">CFTC Reaffirms Exclusive Jurisdiction over Prediction Markets ...</a></li>
<li><a href="https://www.cftc.gov/PressRoom/PressReleases/9230-26">CFTC Reaffirms Exclusive Jurisdiction Over Prediction Markets ...</a></li>

</ul>
</details>

**标签**: `#prediction markets`, `#CFTC`, `#financial regulation`, `#retail investor protection`, `#marketing and incentives`

---

<a id="item-finance-news-3"></a>
### [沃伦·巴菲特去世，享年 96 岁](https://www.cnbc.com/2026/12/01/warren-buffett-dies-at-age-96.html) ⭐️ 7.0/10

伯克希尔·哈撒韦宣布，沃伦·巴菲特于周二去世，享年 96 岁。他在执掌公司的六十年里实现了近 20%的复合年回报率，几乎是标普 500 指数的两倍。

rss · CNBC Finance · 12月2日 01:10

**「背景」** 巴菲特已于 2025 年底卸任首席执行官、由格雷格·阿贝尔接任，并在 2026 年 9 月卸任董事长、转任名誉董事长，其子霍华德·巴菲特接任董事长，因此他的去世发生在公司管理层交接完成之后。

**标签**: `#Warren Buffett`, `#Berkshire Hathaway`, `#obituary`, `#succession`, `#philanthropy`

---

<a id="item-finance-news-4"></a>
### [中国将对大型人形机器人及相关技术实施出口许可](https://www.cnbc.com/2026/12/01/china-humanoid-robot-export-controls.html) ⭐️ 7.0/10

中国商务部和海关总署宣布，计划自 12 月 29 日起对大型人形机器人及相关技术实施出口许可管理，理由是国家安全；受管机型包括带电池重量至少 80 公斤、或不带电池至少 65 公斤的机器人。

rss · CNBC Finance · 12月2日 13:11

**「背景」** 中国此前已收紧技术出口管理，而美国联邦通信委员会 7 月底也以网络安全为由限制部分外国先进机器人设备进口。

**「影响」** Counterpoint Research 分析师预计，制造受管机型的中国机器人企业将面临更高合规成本，并可能加快供应链多元化。

**标签**: `#China export controls`, `#Humanoid robots`, `#Robotics industry`, `#Trade policy`, `#National security`

---

<a id="item-finance-news-5"></a>
### [二手平台向税务部门报送卖家收入，律师称报送不等于纳税](https://news.qq.com/rain/a/20261203A080HT00) ⭐️ 7.0/10

12 月 1 日，多位网友称在个人所得税 App 中查到闲鱼、千岛等二手平台报送的销售货物收入，有网友晒出 1 至 9 月合计 3980.37 元。平台依据 2025 年 6 月《互联网平台企业涉税信息报送规定》和税务总局 2025 年第 15 号公告按季度报送，律师表示报送是税收征管的基础，并不新设实体纳税义务，是否纳税仍按交易实际性质判断。

telegram · zaihuapd · 12月3日 08:05

**「背景」** 中国 2025 年 6 月公布施行的《互联网平台企业涉税信息报送规定》要求平台向税务部门报送卖家涉税信息，使税务部门可将平台数据与纳税申报情况比对；此次二手平台按季度报送正是在这一制度框架下进行。

**「对卖家的影响」** 对二手卖家而言，实际税负取决于交易性质：个人出售自用旧物通常免征增值税，个人所得税按出售收入扣除购入原值和合理费用后的差额计算；而先收购商品再转卖获利的卖家适用不同的税务规则。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.boyukuaiji.com/news/detail/1959.html">boyukuaiji.com/news/detail/1959.html</a></li>
<li><a href="https://t.me/lilaoshibushinilaoshi/64048">【李老师不 是 你老师】官方电报 – Telegram</a></li>
<li><a href="https://www.bangni100.com/blog/geren-mai-ershou-yao-jiaoshui-ma/">个 人 卖 二 手 要 交 税 吗_2026免 税 口径_中企昌财 税</a></li>

</ul>
</details>

**标签**: `#China tax reporting`, `#second-hand platforms`, `#individual income tax`, `#platform economy regulation`, `#tax compliance`

---