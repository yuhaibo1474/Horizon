---
layout: default
title: "Horizon Summary: 2026-12-07 (EN)"
date: 2026-12-07
lang: en
---

> From 55 items, 16 important content pieces were selected

---

**Technology News**
1. [Clay Institute Reportedly Hails Anthropic Riemann Proof, Withholds $1M Prize](#item-tech-news-1) ⭐️ 9.0/10
2. [SGLang v1.0.0 adds Rust serving stack and stricter compatibility](#item-tech-news-2) ⭐️ 8.0/10
3. [Anonymous Lean formalization claims resolution of singularities](#item-tech-news-3) ⭐️ 8.0/10
4. [Tencent claims open-source Hy4 and HyProver solved 65 of 140 math problems](#item-tech-news-4) ⭐️ 8.0/10
5. [Amazon Trainium3 claims GB300 performance-per-dollar edge as merchant sales loom](#item-tech-news-5) ⭐️ 8.0/10
6. [Bitter Lesson Essay Reframes Agent Memory as Uncertainty Reduction](#item-tech-news-6) ⭐️ 7.0/10
7. [Blog argues local open-weight models are now good enough](#item-tech-news-7) ⭐️ 7.0/10
8. [Datasette Apps adds sandboxed HTML and JavaScript apps to Datasette](#item-tech-news-8) ⭐️ 7.0/10
9. [Anthropic and OpenAI say unreleased models found internet crypto weaknesses](#item-tech-news-9) ⭐️ 7.0/10
10. [Qwen4-35B-A3B arrives on Hugging Face with multimodal MoE, 1M context](#item-tech-news-10) ⭐️ 7.0/10
11. [China&\#x27;s 2026 AI inspection finds training-data flaws at over 60% of registered services](#item-tech-news-11) ⭐️ 7.0/10
12. [MiniMax M4 called best domestic model, but internal score is only 50](#item-tech-news-12) ⭐️ 7.0/10
13. [DeepMind open-sources Lean 4 formalizations of nearly 28,000 papers](#item-tech-news-13) ⭐️ 7.0/10
14. [NSA weighs AI cryptography limits; major labs pause work](#item-tech-news-14) ⭐️ 7.0/10

**Financial News**
1. [Trump signs BAAJA permitting-reform law](#item-finance-news-1) ⭐️ 9.0/10
2. [Mercedes-Benz, labor reach preliminary deal to keep all German plants](#item-finance-news-2) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Clay Institute Reportedly Hails Anthropic Riemann Proof, Withholds $1M Prize](https://aihot.news/daily/2026-12-07) ⭐️ 9.0/10

AIHOT&\#x27;s December 7 digest reported that the Clay Mathematics Institute called a formally verified proof of the Riemann hypothesis by Anthropic mathematician Levent Alpöge a moment of great historical significance, but said formal verification alone is not enough to award the $1 million Millennium Prize. The institute reportedly requires mathematicians to genuinely understand the proof and for the result to gain broad acceptance. The digest cites no primary statement, paper, or independent confirmation, so the claim remains unverified.

rss · AIHOT 日报 · Dec 7, 00:00

**「Background: the proof and the prize bar」** The Riemann hypothesis, posed by Bernhard Riemann in 1859, is one of the seven Millennium Prize Problems and has stood open for 167 years, as external references note. According to those references, Levent Alpöge — a number theorist employed by Anthropic since 2024 — announced on 20 November 2026 a proof of the Riemann hypothesis and of the generalized Riemann hypothesis for Dirichlet L-functions, found with an internal version of Claude and released as a Lean formalization of roughly 175,000 files and 17 million lines. The distinction the digest reports turns on Clay&\#x27;s stated bar: formal verification alone does not satisfy the requirement that mathematicians genuinely understand the proof and that it gain broad acceptance.

**「What the Prize Rules Require」** The practical consequence falls on Alpöge and anyone building on the result: the Clay Mathematics Institute does not accept direct submissions of proposed solutions, so a Lean formalization — released November 20, 2026, per Wolfram MathWorld — cannot itself trigger the award. Recognition now depends on the proof appearing in a refereed venue and mathematicians reading and accepting the argument, a process the Institute controls rather than the formalization.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Alp%C3%B6ge&#x27;s_proof_of_the_Riemann_hypothesis">Alpöge&#x27;s proof of the Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/">Alpöge/Claude proof of the Generalized Riemann Hypothesis</a></li>
<li><a href="https://scimonitors.com/en/alpoge-riemann-proof-memo-lean-verification/">Riemann Hypothesis Proof: Alpöge&#x27;s 4-Page Memo and MIT Lean ...</a></li>
<li>Millennium Prize Problems - Wikipedia</li>
<li>Millennium Prize Problems -- from Wolfram MathWorld</li>

</ul>
</details>

**Tags**: `#Riemann hypothesis`, `#formal verification`, `#AI for mathematics`, `#Anthropic`, `#research policy`

---

<a id="item-tech-news-2"></a>
### [SGLang v1.0.0 adds Rust serving stack and stricter compatibility](https://github.com/sgl-project/sglang/releases/tag/v1.0.0) ⭐️ 8.0/10

SGLang v1.0.0 begins the framework&\#x27;s 1.x line with stricter upgrade rules: in the cases fixed in this release, unsupported settings now fail at startup or with a 4xx, options deprecated in 0.5 are removed, and admin routes require their own --admin-api-key rather than accepting --api-key alone. The release adds sgl-router 0.1.0, a Rust router published on PyPI and Docker Hub that replaces the removed sgl-model-gateway, plus an experimental Rust frontend server \(sglang-server\) that covers nearly all of the Python server&\#x27;s HTTP API and is off by default behind SGLANG\_RUST\_SERVER=1. The release notes report up to 59% more throughput per GPU for DeepSeek-V4.1-Flash PD serving on GB300 and up to 49% faster first tokens with long shared prefixes on 4x B300; these are vendor figures, not independently verified. It also adds 12 models, Cambricon MLU support, broader T-Head SAIL PPU support, and says a written compatibility policy for 1.x is still to come.

github · Fridge003 · Dec 4, 22:25

**「Background」** SGLang&\#x27;s 0.5 series had already deprecated several flags, choice values, and environment variables, and it adjusted or ignored some settings it could not honor with only a warning. v1.0.0 removes those deprecated interfaces and replaces the legacy sgl-model-gateway with the versioned sgl-router 0.1.0.

**「Impact」** Operators upgrading from 0.5 should audit launch commands and admin clients before rollout: removed flags and environment variables stop startup with an error that names the replacement, and administrative routes need --admin-api-key configured separately.

**Tags**: `#LLM serving`, `#SGLang`, `#open-source infrastructure`, `#inference performance`, `#release engineering`

---

<a id="item-tech-news-3"></a>
### [Anonymous Lean formalization claims resolution of singularities](https://www.math.ias.edu/~bhatt/resolutions/index.html) ⭐️ 8.0/10

An anonymous Lean formalization hosted at a math.ias.edu URL claims to resolve singularities, a central problem in algebraic geometry. The item presents the development as an anonymous claim drawing discussion, not as a peer-reviewed or independently verified result. The supplied material does not identify the author, describe the Lean version or dependencies, or confirm that the formal statement matches the claimed theorem.

hackernews · fireflysentinel · Dec 7, 01:58 · [Discussion](https://news.ycombinator.com/item?id=50790089)

**「Background」** Lean is a proof assistant for writing mathematical definitions and proofs in a form that a machine can check. Resolution of singularities is a longstanding problem in algebraic geometry: it asks whether the singular points of an algebraic variety can be eliminated by a birational transformation. A commenter notes that Heisuke Hironaka won a Fields Medal for a restricted case, while the general problem has remained open for decades.

**「Impact」** For mathematicians and Lean users, the immediate task is verification: the development must be checked for the intended theorem statement and for any axioms or unproved assumptions before it can be treated as a proof of resolution of singularities.

**「Community discussion」** Commenters treated the claim as potentially major, with one saying Hironaka won a Fields Medal for a restricted version and that the problem has remained open for about 60 years. Others questioned the anonymous provenance and the speculated inference cost, linked to Lean Prover Zulip discussion, and asked whether an algebraic-geometry result about singularities applies to singularities in GR/QM unification.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Lean_%28proof_assistant%29">Lean ( proof assistant) - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#Lean`, `#formal verification`, `#theorem proving`, `#algebraic geometry`, `#AI-assisted mathematics`

---

<a id="item-tech-news-4"></a>
### [Tencent claims open-source Hy4 and HyProver solved 65 of 140 math problems](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

Tencent&\#x27;s research page presents Hy4, an open-source 800B-parameter model with 50B active parameters, and its HyProver multi-agent theorem-proving system as solving 65 of 140 open math benchmark problems. According to a comment quoting the page, 52 problems were solved by Hy4 alone and 13 more after pairing it with HyProver; the systems use Lean-based trial-and-error feedback. These are vendor-reported results and were not independently validated in the supplied material.

hackernews · iamjs · Dec 6, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50784883)

**「Why Lean matters here」** Lean is an interactive theorem prover whose compiler mechanically checks each proof step, so a model can revise a candidate proof until it verifies instead of relying on plausible-looking prose. Tencent released Hy4 preview and Hy4 preview-FP8 weights on Hugging Face, ModelScope, GitCode and CNB, which makes the open-weight claim checkable rather than just a demo.

**「Impact」** Teams evaluating Hy4 for Lean formalization should benchmark the combined HyProver harness, not just the standalone model, because 13 of the 65 reported solves depended on that pairing. They should also treat the 65/140 figure as a vendor claim until independent Lean benchmarks reproduce it.

**「Community discussion」** Commenters disagreed about what the result demonstrates: one argued that Lean&\#x27;s trial-and-error feedback loop and the available token budget are the real achievement, not the model&\#x27;s reasoning, while another reported that Hy4-Flash scored 32% on a 74-question Lean formalization benchmark versus 74% for Astra 6.2. A further comment highlighted Hy4&\#x27;s 800B/50B active size and Artificial Analysis score of 35, betting that smaller local Qwen models with the right harness could also produce interesting math results.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/tencent/Hy4-preview">tencent / Hy 4 -preview · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#AI for mathematics`, `#theorem proving`, `#open-source LLMs`, `#Lean`, `#multi-agent systems`

---

<a id="item-tech-news-5"></a>
### [Amazon Trainium3 claims GB300 performance-per-dollar edge as merchant sales loom](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 8.0/10

At Re:Invent 2026, Trainium3 is now listed on InferenceX and, according to SemiAnalysis, demonstrates better performance per dollar than Nvidia&\#x27;s GB300. Amazon is also preparing to sell Trainium3 externally on a merchant basis next year, CEO Andy Jassy said on the Q3 2026 earnings call; the Annapurna silicon group has reported directly to Jassy under Peter DeSantis since a December 2025 reorganization. Amazon additionally disclosed Trainium3SR, an SRAM-based low-latency decode chip aimed at the fast-inference segment alongside Cerebras and Groq, and released Amazon Ergo, a 1.1-trillion-parameter open-weights MoE model with 55 billion active parameters.

rss · Semianalysis · Dec 4, 04:01

**「Background」** Trainium is Amazon’s in-house AI accelerator line, designed by Annapurna Labs, the chip subsidiary Amazon acquired in 2015. Until recently the chips were primarily rented through AWS; in December 2025 Amazon placed Annapurna under a separate organization led by Peter DeSantis that reports directly to CEO Andy Jassy rather than the AWS CEO, and Jassy later said on the Q3 2026 earnings call that external Trainium3 sales would begin in 2027.

**「Impact」** Developers and infrastructure buyers evaluating inference hardware will have another accelerator family to benchmark against GB300, but the external-sales plan is not yet a purchasable product; the supplied excerpt gives no merchant pricing, software-stack details, or customer commitments.

<details><summary>References</summary>
<ul>
<li><a href="https://www.aboutamazon.com/news/company-news/andy-jassy-peter-desantis-amazon-leadership-update">Peter DeSantis to lead Amazon&#x27;s AI models, silicon, and ...</a></li>
<li><a href="https://cryptobriefing.com/amazon-annapurna-trainium3-external-chip-sales/">Amazon prepares to sell Annapurna’s Trainium chips to outside ...</a></li>

</ul>
</details>

**Tags**: `#Amazon Trainium`, `#AI accelerators`, `#custom silicon`, `#cloud hardware`, `#semiconductor analysis`

---

<a id="item-tech-news-6"></a>
### [Bitter Lesson Essay Reframes Agent Memory as Uncertainty Reduction](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) ⭐️ 7.0/10

The essay “The Bitter Lesson for Agent Memory” argues that agent memory should be treated as information that reduces future uncertainty, rather than as a hand-engineered collection of storage mechanisms. In the Hacker News thread, the author says this means updating a model’s frozen representation of the world—including the user and their preferences—with information from ongoing experience. The piece drew about 180 comments, with debate centered on whether that principle replaces or still requires explicit memory structure.

hackernews · tosh · Dec 6, 00:06 · [Discussion](https://news.ycombinator.com/item?id=50779419)

**「Background」** The “bitter lesson” is the AI research argument that general methods which improve with more data and compute tend to outperform hand-engineered, task-specific complexity. The essay applies that argument to agent memory, questioning elaborate memory pipelines in favor of approaches centered on reducing future uncertainty.

**「Impact」** For developers building agent memory, the immediate design implication is that adding more storage or bespoke schemas is not automatically progress; the thread’s critique is that systems still need to represent when a statement was made, what scope it applies to, and how conflicting facts are resolved before reusing it in future actions.

**「Community Discussion」** Commenters debated the framing: vintermann argued that systems should not discard information until they must, while peterbell\_nyc argued that naive memory systems misgeneralize because they rarely encode temporality or scope and need conflict-resolution pipelines. nfw2 questioned the essay’s claim that event processing has no advantage over raw logs, calling universal generalization overstated.

**Tags**: `#agent memory`, `#AI agents`, `#large language models`, `#machine learning`, `#software architecture`

---

<a id="item-tech-news-7"></a>
### [Blog argues local open-weight models are now good enough](https://www.potluria.com/blog/local-models-are-good-enough-now) ⭐️ 7.0/10

A blog post argues that locally run open-weight language models have become “good enough” for many practical tasks, citing Qwen3.8-27B as a case in point for developers weighing local inference against hosted subscriptions. That is the author’s practitioner judgment, not an independently measured benchmark result. Commenters counter that Qwen3.8-27B is impressive for its size but only roughly matches Haiku-class hosted models on average, and that the author’s experience is not typical.

hackernews · potluri · Dec 6, 12:32 · [Discussion](https://news.ycombinator.com/item?id=50783316)

**「Background」** Open-weight models are distributed with downloadable weights, so they can run on a user’s own hardware instead of only through a vendor API. Whether such a model is “good enough” therefore depends on the task, latency and privacy requirements, and the cost of the hardware needed to run it.

**「Impact」** The practical consequence for teams is that “good enough” has to be verified against their own tasks and inference engine before they replace a hosted subscription; the thread’s counterexample is a user who found Qwen3.8-27B only roughly Haiku-level on average. For cost-driven adoption, one commenter argues a GPU purchase only pays back with substantial daily usage sustained over years at current hardware prices.

**「Community discussion」** Commenters split between treating Qwen3.8-27B as a turning point and cautioning that one user’s experience is not normal: Aurornis said it only roughly matches Haiku-class models on average, while alexhans argued “good enough” should mean passing a task-specific benchmark or integration test reliably. PaulKeeble added that local hardware economics remain unfavorable outside privacy-driven use because GPUs are expensive and cloud prices are falling.

**Tags**: `#local LLMs`, `#open-weight models`, `#AI inference`, `#model evaluation`, `#Hacker News discussion`

---

<a id="item-tech-news-8"></a>
### [Datasette Apps adds sandboxed HTML and JavaScript apps to Datasette](https://simonwillison.net/2026/Dec/6/datasette-apps/) ⭐️ 7.0/10

Simon Willison introduced Datasette Apps, a Datasette plugin for building custom HTML and JavaScript applications that run inside Datasette in a sandbox with controlled access to query attached databases. The supplied announcement is a video demo that uses the plugin to build a dashboard against iNaturalist pelican sightings data, and it points to the datasette-apps README for more detail. No version number, installation instructions, or compatibility details are included in the item.

rss · Simon Willison · Dec 6, 21:40

**「Background」** The plugin assumes an existing Datasette instance with databases already attached; the demo uses iNaturalist pelican-sighting data to show an app querying that data. That deployment model is the prerequisite for the sandbox: the app&\#x27;s HTML and JavaScript are hosted by Datasette rather than served as a separate site.

**「Impact」** Developers can package a dashboard as a Datasette App and expose it through Datasette&\#x27;s own permissions—create-app, view-app, edit-app, delete-app, manage-app-access, and apps-set-csp—so deployments need to grant those permissions explicitly. For apps that write data, the documented path is stored queries that whitelist specific insert or update statements, constraining app authors to pre-approved SQL rather than arbitrary writes.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/datasette/datasette-apps">GitHub - datasette / datasette - apps : Apps that live inside Datasette</a></li>
<li><a href="https://headlinesbriefing.com/dev/hacker-news/datasette-launches-sandboxed-html-app-plugin-a3c9dd33">Datasette launches sandboxed HTML app plugin</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#data-apps`, `#sandboxing`, `#sqlite`, `#open-source`

---

<a id="item-tech-news-9"></a>
### [Anthropic and OpenAI say unreleased models found internet crypto weaknesses](https://aihot.news/daily/2026-12-06) ⭐️ 7.0/10

Anthropic and OpenAI said in a joint statement, reported in AIHOT&\#x27;s Dec. 6 digest, that while testing unreleased models in recent months, each independently found weaknesses in some cryptography used to protect the internet. The companies said the flaws are rooted in underlying mathematics and had long existed, do not affect NIST post-quantum standards, and pose no immediate threat to the public. The digest provided no affected algorithms, technical specifics, or independent confirmation, and it did not identify which systems or users, if any, need to act.

rss · AIHOT 日报 · Dec 6, 00:00

**「Background」** The joint statement concerns cryptographic protections already used across the internet, not NIST&\#x27;s post-quantum standards, which are a separate migration target. Anthropic and OpenAI describe the issue as a weakness in longstanding underlying mathematics rather than a newly introduced implementation bug, so the key unresolved question is which algorithms or mathematical assumptions are affected.

**「Migration pressure, not emergency patching」** Because the reported weaknesses sit in mathematics that have always existed rather than in any newly broken implementation, the practical consequence is a schedule problem rather than an incident: Anthropic and OpenAI both back faster adoption of NIST&\#x27;s post-quantum standards to move traffic off the affected classical cryptography. Organizations whose roadmaps still treat post-quantum migration as a distant task should expect pressure to accelerate deprecation and re-keying timelines, while teams already implementing the NIST standards need not change course, since the statement says those standards are unaffected and there is no immediate threat to the public.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/joint-statement-cryptography">Joint statement from Anthropic and OpenAI on recent advances ...</a></li>
<li><a href="https://openai.com/index/joint-statement-recent-advances-cryptography/">Joint statement from OpenAI and Anthropic on recent advances ...</a></li>
<li><a href="https://www.anthropic.com/news/joint-statement-cryptography">Joint statement from Anthropic and OpenAI on recent advances ...</a></li>
<li><a href="https://openai.com/index/joint-statement-recent-advances-cryptography/">Joint statement from OpenAI and Anthropic on recent advances ...</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#cryptography`, `#Anthropic`, `#OpenAI`, `#post-quantum`

---

<a id="item-tech-news-10"></a>
### [Qwen4-35B-A3B arrives on Hugging Face with multimodal MoE, 1M context](https://aihot.news/daily/2026-12-05) ⭐️ 7.0/10

AIHOT&\#x27;s 2026-12-05 daily reports that Alibaba&\#x27;s Qwen team released Qwen4-35B-A3B, a natively multimodal mixture-of-experts model available on Hugging Face with day-0 support under the Apache-2.0 license. The model has roughly 35B main parameters with about 3.8B activated per token, plus about 20.5B PLE parameters, and accepts text, image, and video inputs with a 1M-token context window. Separately, Unsloth released dynamic GGUF quantizations that the roundup says allow local operation with 18GB of memory.

rss · AIHOT 日报 · Dec 5, 00:00

**「Context」** Qwen4-35B-A3B is a mixture-of-experts model, meaning each token is routed through only a subset of the model&\#x27;s parameters; that is why the release reports about 3.8B active parameters separately from about 35B main parameters. It also lists about 20.5B PLE parameters, a component the source does not define.

**「Impact」** Because the weights ship under Apache-2.0, developers can fine-tune and deploy Qwen4-35B-A3B commercially without the usage restrictions that accompany many open-weight releases. Local deployment is already practical rather than theoretical: Unsloth published a dynamic GGUF quantization at launch that runs in roughly 18GB of memory, and the Hugging Face GGUF build lists the full model at 56B parameters, so a single high-memory consumer GPU or laptop-class setup is the target rather than a multi-GPU server. Teams should plan on using that quantized build, since the ~35B active-parameter base weights alone are not what the 18GB figure refers to.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/unsloth/Qwen4-35B-A3B-GGUF">unsloth/Qwen4-35B-A3B-GGUF · Hugging Face</a></li>
<li><a href="https://venturebeat.com/technology/qwen4-35b-a3b-stuns-a-small-fast-cheap-apache-2-0-open-weights-model-that-can-run-locally-on-standard-laptops">Qwen4-35B-A3B stuns: a small, fast, cheap Apache 2.0 open ...</a></li>

</ul>
</details>

**Tags**: `#Qwen4`, `#multimodal models`, `#Mixture-of-Experts`, `#open-source AI`, `#AI news`

---

<a id="item-tech-news-11"></a>
### [China&\#x27;s 2026 AI inspection finds training-data flaws at over 60% of registered services](https://mp.weixin.qq.com/s/fdZUBgsiKn0VWarOst-XnA) ⭐️ 7.0/10

China&\#x27;s Ministry of Public Security Cybersecurity Bureau said a 2026 inspection of registered AI large models and services found that more than 60% of enterprises had problems in training-data sourcing, labeling, or use. The inspection also found that more than 200 AI services had not implemented the cybersecurity graded-protection system. The bureau said registering an underlying large model does not grant a compliance exemption to callers; application-layer services offered to the public must independently complete registration and a security assessment.

telegram · zaihuapd · Dec 6, 08:43

**「Background」** The inspection concerns China’s filing and registration regime for AI large-model services, under which providers register models or services with regulators. It also invokes “网络安全等级保护” \(cybersecurity classified protection\), the security-grading framework that network operators are expected to apply to their systems.

**「Compliance scope」** According to the notice, registering the underlying large model does not exempt downstream callers: any application that offers public-facing service on top of an already-filed model must complete its own registration and security assessment. Operators of such services therefore cannot rely on a vendor&\#x27;s model filing as their compliance basis, and teams whose training data comes from third parties should expect scrutiny of sourcing, labeling, and use records, since that was where inspectors reported problems at over 60% of the providers checked.

**Tags**: `#AI regulation`, `#China`, `#training data`, `#compliance`, `#cybersecurity`

---

<a id="item-tech-news-12"></a>
### [MiniMax M4 called best domestic model, but internal score is only 50](https://www.chinastarmarket.cn/detail/2554088) ⭐️ 7.0/10

At MiniMax&\#x27;s 2026 partner day, founder Yan Junjie said the newly released M4 large model is &quot;probably the best model in China right now,&quot; while noting it scores only 50 points on the company&\#x27;s internal scale, leaving room for improvement. The report frames the model within MiniMax&\#x27;s effort to train its largest-scale models under constrained domestic compute, including building clusters, sandbox and storage systems over the past year. To reduce reliance on scarce HBM, the company said it developed a sparse attention mechanism called MSA and moved KV computation to SSDs; it also said it has running heterogeneous compute, with different expert models placed on different hardware. The account gives no benchmark results, pricing, or release details, so the &quot;best domestic model&quot; characterization is a vendor claim rather than an independently measured result.

telegram · zaihuapd · Dec 6, 12:31

**「Background」** MiniMax had already documented memory-saving designs for running large models under HBM constraints: its MSA 2 attention variant reduced KV-cache memory per token, and MFlashKV placed KV-cache history on SSDs, with performance figures reported by the vendor. The M4 disclosures described in the item extend that approach with SSD-backed KV computation and heterogeneous compute for different expert models.

**「Impact」** Without published benchmarks, developers evaluating M4 cannot verify the comparative claim, and the disclosed focus on MSA sparse attention, SSD-backed KV cache, and heterogeneous compute suggests the design targets inference and training under memory and hardware constraints rather than raw benchmark leadership. Teams planning adoption should wait for reproducible evaluations and deployment details, since none were provided in the report.

<details><summary>References</summary>
<ul>
<li><a href="https://www.neoteo.com/en/what-deepseek-and-minimax-document-about-huawei-chips">DeepSeek, MiniMax and Huawei chips: what’s documented | NeoTeo</a></li>

</ul>
</details>

**Tags**: `#MiniMax`, `#large language models`, `#sparse attention`, `#KV cache`, `#heterogeneous computing`

---

<a id="item-tech-news-13"></a>
### [DeepMind open-sources Lean 4 formalizations of nearly 28,000 papers](https://github.com/google-deepmind/formal-papers) ⭐️ 7.0/10

Google DeepMind has reportedly open-sourced Formal Papers, a Lean 4 corpus of AI-generated formalizations of nearly 28,000 mathematics and computer science papers across 43 repositories. The formalizations are described as kernel-checked by Lean 4. The initial release flags 1,109 papers as having &quot;key conclusions disproved,&quot; but DeepMind expects errors and says theorem statements may diverge from the original papers, so those flags are not established mathematical refutations.

telegram · zaihuapd · Dec 7, 00:19

**「Background」** Lean 4 is a proof assistant whose kernel mechanically checks each proof step, so a formalization is accepted only if it compiles against that kernel. DeepMind&\#x27;s repository describes Formal Papers as built on PaperLib, a shared library of reusable definitions, structures, and theorems that supplies common foundations for the formalized papers.

**「Impact」** Researchers using the corpus should treat the 1,109 &quot;disproved&quot; labels as leads for review rather than confirmed results, because the source says formalization errors and misstated theorems may be responsible.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/google-deepmind/formal-papers">GitHub - google - deepmind / formal - papers : Open collection of...</a></li>

</ul>
</details>

**Tags**: `#formal verification`, `#Lean 4`, `#AI for mathematics`, `#DeepMind`, `#open source`

---

<a id="item-tech-news-14"></a>
### [NSA weighs AI cryptography limits; major labs pause work](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 7.0/10

The NSA is considering restrictions on AI-powered cryptography research, including requiring security clearances for researchers and giving the agency priority access to major findings, two people told Reuters. Google, OpenAI, and Anthropic have paused such work at the NSA&\#x27;s request. If clearance requirements are adopted, the report says they would be the strictest U.S. cryptography restrictions since the 1990s. OpenAI and Anthropic said on Saturday that slowing legitimate research would not prevent adversaries from making similar discoveries.

telegram · zaihuapd · Dec 7, 01:24

**「Background」** The reported pause followed disclosures from the AI labs about faster-than-expected progress on cryptographic math that could help unlock encryption, according to Axios reporting cited by ZeroHedge. The Financial Times, confirming an earlier New York Times report, said the NSA asked OpenAI and Anthropic to pause work after those disclosures.

**「Impact」** Researchers at the three labs have already stopped the affected work, leaving their near-term AI cryptanalysis projects on hold. A security-clearance requirement could further narrow who is allowed to participate and give the NSA early access to findings that might otherwise circulate more broadly.

<details><summary>References</summary>
<ul>
<li><a href="https://www.zerohedge.com/markets/its-about-keeping-it-you-massie-warns-ai-will-expose-nsas-secret-encryption-backdoors-labs">Amid Encryption Panic, Trump&#x27;s NSA Mulls Lockdown For AI Labs...</a></li>
<li><a href="https://www.ft.com/content/319cf763-44ce-4597-bfd6-518d73038f39?syn-25a6b1a6=1">OpenAI and Anthropic disclosures triggered US encryption warning</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#cryptography`, `#NSA`, `#AI security`, `#industry policy`

---

## Financial News

<a id="item-finance-news-1"></a>
### [Trump signs BAAJA permitting-reform law](https://www.cnbc.com/2026/12/05/baaja-permitting-law-energy-data-centers.html) ⭐️ 9.0/10

President Donald Trump signed the Bipartisan American Affordability and Jobs Act \(BAAJA\), a sweeping federal permitting overhaul meant to speed energy and infrastructure approvals by shortening environmental reviews and legal-challenge windows. The White House estimates the law will cut average household electricity bills by $178 to $251 a year, while Rhodium Group projects savings of $50 to $78 a year by 2040.

rss · CNBC Finance · Dec 5, 16:58

**「Background」** Congress had tried for years to pass permitting legislation, with industry citing projects such as the SunZia transmission line, which took nearly two decades to permit, and the Mountain Valley Pipeline, whose cost rose from $3.5 billion to $9.6 billion amid delays.

**「Impact」** Data centers are required to pay the full cost of infrastructure built to serve them, and transmission developers could see faster federal decisions, including Federal Energy Regulatory Commission authority when states fail to act.

**Tags**: `#permitting reform`, `#US energy policy`, `#electricity grid`, `#critical minerals`, `#infrastructure`

---

<a id="item-finance-news-2"></a>
### [Mercedes-Benz, labor reach preliminary deal to keep all German plants](https://media.mercedes-benz.com/en/article/60bb540f-35c5-4ce1-9e84-b194aa1b812f) ⭐️ 8.0/10

Mercedes-Benz and labor representatives reached a preliminary agreement to keep all German plants open, with employees giving up the 35-hour week to work 2.5 additional unpaid hours weekly while the company pledged more than €7 billion \($7.6 billion\) in German vehicle assembly and component plants, according to a joint statement.

telegram · zaihuapd · Dec 6, 13:46

**「Background」** The preliminary deal ends a long standoff in which Mercedes had considered closing two German plants and froze new German investment in November 2026, as high energy and labor costs and weaker China sales squeezed its home manufacturing model.

**「Impact」** The agreement gives Mercedes’ German manufacturing base a five-year transition window, according to the source.

**Tags**: `#梅赛德斯-奔驰`, `#德国汽车业`, `#劳资协议`, `#工厂投资`, `#工时制度`

---