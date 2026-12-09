---
layout: default
title: "Horizon Summary: 2026-12-09 (EN)"
date: 2026-12-09
lang: en
---

> From 80 items, 19 important content pieces were selected

---

**Technology News**
1. [vLLM v0.35.0 adds models, Python 3.14, CUDA 13.2](#item-tech-news-1) ⭐️ 8.0/10
2. [HashiCorp Publishes CI Security Update; Scope and Impact Unclear](#item-tech-news-2) ⭐️ 8.0/10
3. [Clay Institute Calls Anthropic Mathematician&\#x27;s Formally Verified Riemann Proof Historic, Withholds $1M Prize](#item-tech-news-3) ⭐️ 8.0/10
4. [Google&\#x27;s Anneal brings Lean 4 formal verification to Rust in alpha](#item-tech-news-4) ⭐️ 7.0/10
5. [Google launches Nano Banana 3 image model with object editing](#item-tech-news-5) ⭐️ 7.0/10
6. [Article alleges EU is advancing Chat Control through less transparent means](#item-tech-news-6) ⭐️ 7.0/10
7. [Cloudflare CLI 1.0 reaches general availability](#item-tech-news-7) ⭐️ 7.0/10
8. [LessWrong Essay Reflects on Knuth’s “Claude and The Art of Computer Programming”](#item-tech-news-8) ⭐️ 7.0/10
9. [dbshare.town publishes SQLite databases via AT Protocol and Bluesky PDSs](#item-tech-news-9) ⭐️ 7.0/10
10. [Cohere&\#x27;s Apache 2.0 Transcribe 2 models get a live web app](#item-tech-news-10) ⭐️ 7.0/10
11. [Microsoft Seeks US Law Banning Encryption-Breaking AI by Mid-2027](#item-tech-news-11) ⭐️ 7.0/10
12. [EU Names AWS and Azure DMA Gatekeepers, Sets Six-Month Deadline](#item-tech-news-12) ⭐️ 7.0/10
13. [OpenRouter report claims 250T weekly tokens, 79% from agents](#item-tech-news-13) ⭐️ 7.0/10

**Technology Blog**
1. [MixFusion: Mixed-Resolution Batching for Diffusion Serving](#item-tech-blog-1) ⭐️ 9.0/10
2. [vLLM Sleep Leaves Just 3 MiB for the Trainer](#item-tech-blog-2) ⭐️ 9.0/10
3. [Relentless Positivity as Workplace Strategy in Big Tech](#item-tech-blog-3) ⭐️ 6.0/10

**Financial News**
1. [CSIS study estimates China outspent U.S. on industrial policy more than fivefold](#item-finance-news-1) ⭐️ 8.0/10
2. [Fed Expected to Raise Rates as Next Moves Divide Economists](#item-finance-news-2) ⭐️ 8.0/10
3. [China’s First Smart-Driving Insurance Pilot Launches in Beijing](#item-finance-news-3) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [vLLM v0.35.0 adds models, Python 3.14, CUDA 13.2](https://github.com/vllm-project/vllm/releases/tag/v0.35.0) ⭐️ 8.0/10

vLLM v0.35.0, built from 1,709 commits by 571 contributors, adds model support including Kimi K3.1 Pro on NVIDIA Blackwell and AMD MI355X, Tencent HY4 and HY4 Flash, Thinking Machines Inkling 2 Small and Mini, and NVIDIA Nemotron Shortcut. All release Docker images now default to Python 3.14; the default CUDA build moves to CUDA 13.2.1 with FlashInfer 0.7.6.post1, and ROCm images and wheels move to ROCm 10.1. Breaking changes include removal of Mamba1 models and kernels, the lm-format-enforcer structured-output backend, several CLI flags, and model architectures such as DBRX and TeleChat2/3; embedding/lm\_head LoRA is now opt-in. The release notes report performance gains, including 27.0% end-to-end throughput for GLM-5.3-Flash on GB300 with latency\_specialized enabled by default.

github · khluu · Dec 8, 11:07

**「Background」** vLLM is an open-source inference and serving engine for large language models, distributed through prebuilt Docker images and Python wheels. Those images pin a specific Python and accelerator stack, so changes to defaults such as Python 3.14 and CUDA 13.2.1 affect how operators build and deploy vLLM rather than only which models it can serve.

**「Impact」** Operators upgrading should test before rollout: deployments that depend on Mamba1, lm-format-enforcer, embedding/lm\_head LoRA without opting in, or the removed flags will need configuration changes, and environments pinned to Python 3.12-based images or older CUDA/ROCm stacks should validate drivers and wheels against the new defaults.

**Tags**: `#vLLM`, `#LLM inference`, `#open source`, `#model support`, `#hardware acceleration`

---

<a id="item-tech-news-2"></a>
### [HashiCorp Publishes CI Security Update; Scope and Impact Unclear](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844) ⭐️ 8.0/10

HashiCorp published a security update concerning its CI systems, but the advisory material provided here does not identify affected products, versions, remediation steps, or a timeline. Commenters linked an external report alleging stolen HashiCorp release keys and shared attacker indicators, leaving the scope and any supply-chain impact unconfirmed.

hackernews · Arqu · Dec 8, 12:57 · [Discussion](https://news.ycombinator.com/item?id=50807594)

**「Background」** HashiCorp&\#x27;s bulletin HCSEC-2026-64, published December 7 and updated December 8, says the company identified malicious activity involving its CI systems on December 5 and began an investigation. Because CI systems build and sign software releases, Aikido&\#x27;s analysis noted that stolen CI credentials could let an attacker sign and publish HashiCorp releases, while no malicious release had been found at the time.

**「Release-signing trust at risk」** Organizations consuming HashiCorp release artifacts such as Vault and Packer should treat existing signature verification as potentially unreliable until HashiCorp confirms which Signore signing credentials were exposed and rotates them, because coverage reports that production release keys and software-signing credentials left the CI/CD environment. In the interim, pin previously vetted versions and verify artifacts through independent channels rather than assuming a valid HashiCorp signature proves authenticity.

**「Community Discussion」** One commenter linked an Aikido report alleging stolen HashiCorp release keys, while another said Gigasheet encountered three of the same indicators—euploading\[.\]com and two IP addresses—over Thanksgiving and listed additional domains for HashiCorp to check. These are unverified community claims and do not establish the incident&\#x27;s scope.

<details><summary>References</summary>
<ul>
<li><a href="https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-8-2026/78844">HCSEC - 2026 - 64 - Security Update Regarding HashiCorp CI ...</a></li>
<li><a href="https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk">Stolen HashiCorp release keys put Terraform and Vault users at risk</a></li>
<li>Stolen HashiCorp release keys put Terraform and Vault users at risk</li>
<li>HashiCorp&#x27;s keys to the kingdom allegedly nicked in GitHub raid</li>
<li>HashiCorp GitHub Breach 2026: CI/CD Supply-Chain Attack Exposes Release-Signing Keys</li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#HashiCorp`, `#CI/CD`, `#incident-response`

---

<a id="item-tech-news-3"></a>
### [Clay Institute Calls Anthropic Mathematician&\#x27;s Formally Verified Riemann Proof Historic, Withholds $1M Prize](https://aihot.news/daily/2026-12-07) ⭐️ 8.0/10

AIHOT&\#x27;s December 7 digest reported that the Clay Mathematics Institute described Anthropic mathematician Levent Alpöge&\#x27;s formally verified proof of the Riemann hypothesis as a historically significant moment, but said it will not award the $1 million Millennium Prize yet. The institute&\#x27;s stated condition is that formal verification alone is insufficient: mathematicians must genuinely understand the proof and broadly accept it. The digest provides no proof details, original source, or independent verification.

rss · AIHOT 日报 · Dec 7, 00:00

**「Background」** Levent Alpöge, an Anthropic mathematician, announced in mid-November 2026 that he believed he had proved the Riemann hypothesis with assistance from Claude, and a formal proof was released on 20 November 2026. The Riemann hypothesis is one of the Millennium Prize Problems, the set for which Clay awards its $1 million prizes.

**「Prize remains gated by review」** Mathematicians and teams building on formal proofs should treat the result as verified in code but not yet as a consensus solution: Clay says the $1 million Millennium Prize remains unpaid until mathematicians understand and broadly accept the proof, so the formal check alone does not settle the Riemann Hypothesis for downstream work.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Alp%C3%B6ge&#x27;s_proof_of_the_Riemann_hypothesis">Alpöge &#x27;s proof of the Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://coinmag.org/news/anthropic-researcher-says-claude-aided-proof-of-riemann-hypothesis">Anthropic researcher says Claude aided proof of Riemann hypothesis</a></li>
<li><a href="https://en.wikipedia.org/wiki/Millennium_Prize_Problems">Millennium Prize Problems - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#AI 数学`, `#黎曼猜想`, `#形式化验证`, `#Anthropic`, `#研究新闻`

---

<a id="item-tech-news-4"></a>
### [Google&\#x27;s Anneal brings Lean 4 formal verification to Rust in alpha](https://github.com/google/anneal) ⭐️ 7.0/10

Google has released Anneal, an alpha tool for formally verifying Rust programs in Lean 4. In this alpha, specifications live out-of-line in Lean modules and are processed by an untrusted Rust-syntax lowering tool in tools/anneal-spec; first-class inline Rust specification syntax is only on the roadmap. That leaves the specification workflow—including how programmers express entry and exit conditions, loop invariants, and struct invariants—as an open design question.

hackernews · droidjj · Dec 9, 03:30 · [Discussion](https://news.ycombinator.com/item?id=50818064)

**「Prior Rust-to-Lean verification work」** Anneal builds on earlier Rust verification work that uses Lean as the proof assistant: Aeneas, for example, translates Rust&\#x27;s MIR into a pure lambda calculus so safe Rust code can be modeled and reasoned about in Lean. Anneal&\#x27;s stated focus is narrower and harder—proving that unsafe Rust is free of undefined behavior and obeys its specifications—so its alpha-stage limits on how specifications are written are central to evaluating it.

**「Impact」** Rust teams experimenting with Anneal must maintain specifications in Lean modules and account for the untrusted spec-lowering step, rather than writing specifications inline in Rust. The alpha therefore suits proof-of-concept verification work, not a drop-in assurance pipeline.

**「Community discussion」** Commenters asked for a comparison with Aeneas, another Rust verification framework for Lean and other proof assistants, and pressed on what the programmer must actually write—entry and exit conditions, loop invariants, and struct invariants. Another commenter questioned whether Lean, which they characterized as mathematics-oriented, is a better fit than a specialized verification system such as Bitwuzla.

<details><summary>References</summary>
<ul>
<li>google/anneal: Formal verification for Rust programs in Lean 4 - GitHub</li>
<li><a href="https://github.com/AeneasVerif/aeneas">GitHub - AeneasVerif/ aeneas : A verification toolchain for Rust ...</a></li>

</ul>
</details>

**Tags**: `#formal verification`, `#Rust`, `#Lean 4`, `#programming languages`, `#open source`

---

<a id="item-tech-news-5"></a>
### [Google launches Nano Banana 3 image model with object editing](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) ⭐️ 7.0/10

Google announced Nano Banana 3, a new Gemini image-generation model, and began rolling it out globally on December 9 in the Gemini app and Google Search. It can edit individual objects within an image, set colors by hex value, specify fonts, produce transparent backgrounds and apply custom styles; Google AI Pro and Ultra subscribers also get it in Google Pics, Docs, Slides and Drive. Google claims improvements in multi-turn consistency, subject consistency and text rendering, but the supplied material does not include independent benchmarks.

hackernews · ollin · Dec 8, 17:03 · [Discussion](https://news.ycombinator.com/item?id=50810966)

**「Context」** Nano Banana is Google&\#x27;s name for its Gemini image-generation model line, distributed through the Gemini app and other Google products. This release follows earlier Nano Banana versions that Hacker News commenters use as their comparison baseline, including one they refer to as Nano Banana 2.1.

**「Impact」** Google AI Pro and Ultra subscribers can use the model inside Google Pics, Docs, Slides and Drive, bringing object-level editing and transparent backgrounds into those workflows rather than only the Gemini app.

**「Discussion」** Commenters tested the model on concrete tasks: one built a head-to-head app against Nano Banana 2.1 and said the new model appears to share some of the earlier model&\#x27;s quirks, while another reported that a zipper-merge diagram finally made sense after earlier models produced collisions. A third commenter said the model still failed a request to depict common sailing knots.

**Tags**: `#generative AI`, `#image generation`, `#Google Gemini`, `#model release`, `#AI evaluation`

---

<a id="item-tech-news-6"></a>
### [Article alleges EU is advancing Chat Control through less transparent means](https://www.thomasfazi.com/p/the-eu-is-sneaking-mass-surveillance) ⭐️ 7.0/10

The linked article alleges that the EU is advancing Chat Control — its contentious communications-scanning proposal — through less transparent means rather than an open legislative route. The supplied material does not identify the specific procedure, so the central “backdoor” claim remains an allegation rather than a documented change. In the Hacker News thread, a commenter relaying a social-media post said the seventh trilogue on “chatcontrol 2.0” had just ended without agreement, with the European Parliament and Council still far apart and all Parliament groups defending their red lines.

hackernews · iamnothere · Dec 8, 16:59 · [Discussion](https://news.ycombinator.com/item?id=50810882)

**「Background」** “Chat Control” is the shorthand for EU proposals that would allow scanning of private communications for child sexual abuse material. In July 2026, the European Parliament approved a limited “mini Chat Control” extension after a motion to reject it failed, while talks on the broader Chat Control 2.0 regulation later stalled: a sixth trilogue ended without agreement in September over scanning private messages. A seventh trilogue was scheduled for 8 December.

**「Impact」** If the Council&\#x27;s position prevails, providers could be required to deploy client-side or server-side scanning of private messages — an approach one analysis describes as functionally a backdoor and incompatible with end-to-end encryption, leaving encrypted-messaging providers to either weaken their security guarantees or exit the EU market. Commenters report that the 7th trilogue ended without agreement, so no scanning obligation is in force yet and the compatibility question remains unresolved.

**「Community discussion」** The most substantive exchange centered on legal scope: one commenter cited former MEP Patrick Breyer and a 2023 Council Legal Service analysis concluding that detection orders aimed at all users of a service would amount to indiscriminate surveillance, and said Parliament’s 2023 mandate allowed detection only against a specific subject with a judicial order. Others framed the repeated attempts as a policy ratchet, while one commenter asked plainly which side is winning.

<details><summary>References</summary>
<ul>
<li><a href="https://brusselssignal.eu/2026/07/european-parliament-approves-mini-chat-control/?trk=article-ssr-frontend-pulse_little-text-block">European Parliament approves ‘mini- chat control ’ - Brussels Signal</a></li>
<li><a href="https://senaldeseguridad.es/article/2026/10/eu-parliament-and-council-fail-to-agree-on-private-chat-scanning-in-chat-control-h21dg6">EU Parliament and Council fail to agree on private chat scanning in...</a></li>
<li><a href="https://fightchatcontrol.eu/">Fight Chat Control – Stop EU Chat Control , Contact Your MEPs</a></li>
<li><a href="https://cyberinsider.com/eu-chat-control-2-compromise-private-message-scanning/">EU weighs Chat Control 2 . 0 plan that could force apps to scan ...</a></li>
<li><a href="https://top10.dev/story/chat-control-20-what-mandatory-client-side-scanning-means-for-your-stack-1203">Chat Control 2 . 0 : what mandatory client - side scanning ... — top10.dev</a></li>

</ul>
</details>

**Tags**: `#EU Chat Control`, `#surveillance`, `#encryption`, `#digital rights`, `#tech policy`

---

<a id="item-tech-news-7"></a>
### [Cloudflare CLI 1.0 reaches general availability](https://developers.cloudflare.com/changelog/post/2026-12-08-general-availability/) ⭐️ 7.0/10

Cloudflare&\#x27;s \`cf\` CLI 1.0 is now generally available, according to a Dec. 8, 2026 changelog post, giving Cloudflare users command-line access to configuration. The supplied material does not specify which services, commands, or compatibility guarantees the 1.0 release covers. The release is relevant to automation and AI-agent workflows, but no independent testing or detailed capability list is available here.

hackernews · qainsights · Dec 8, 20:39 · [Discussion](https://news.ycombinator.com/item?id=50814250)

**「What came before」** Cloudflare configuration has largely meant either the web dashboard or direct calls to its API, with third-party command-line tools such as jordantrizz/cloudflare-cli covering narrow slices like DNS records. The new cf CLI instead generates more than 2,900 commands directly from Cloudflare&\#x27;s API schema and presents them through one consistent interface aimed at both people and coding agents.

**「Impact」** Teams can incorporate the CLI into scripts and agent-driven operations, but should verify command coverage before replacing dashboard steps or existing infrastructure-as-code workflows, because the supplied announcement provides no feature list.

**「Community discussion」** Commenters welcomed the CLI for agent-driven debugging, with one noting that a read-only token makes it easy to let agents inspect configuration, and another relaying the product manager&\#x27;s claim that it can cover everything the dashboard does. A separate commenter argued that infrastructure-as-code needs remain better served by Alchemy&\#x27;s Cloudflare tooling, while another asked whether the CLI only wraps public APIs—a question the supplied comments do not answer.

<details><summary>References</summary>
<ul>
<li><a href="https://developers.cloudflare.com/changelog/post/2026-12-08-general-availability/">Cloudflare CLI ( cf ) 1 . 0 is now generally available · Changelog</a></li>
<li><a href="https://github.com/jordantrizz/cloudflare-cli">GitHub - jordantrizz/ cloudflare - cli : CLI utility managing CloudFlare ...</a></li>

</ul>
</details>

**Tags**: `#Cloudflare`, `#CLI`, `#DevOps`, `#AI agents`, `#Cloud infrastructure`

---

<a id="item-tech-news-8"></a>
### [LessWrong Essay Reflects on Knuth’s “Claude and The Art of Computer Programming”](https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end) ⭐️ 7.0/10

A LessWrong essay reflects on Donald Knuth’s lecture “Claude and The Art of Computer Programming,” using it as a prompt to discuss AI, programming, and human intellectual work rather than to report a product or research result. The associated Hacker News thread drew 822 points and 553 comments, indicating substantial reader interest in the lecture and its themes. Because the available material is an essay and discussion, it does not establish new technical claims or a change to Knuth’s published work.

hackernews · encyclopedism · Dec 8, 14:48 · [Discussion](https://news.ycombinator.com/item?id=50809071)

**「Context」** Donald Knuth&\#x27;s The Art of Computer Programming is his long-running multi-volume reference on algorithms, and he is known for corresponding directly with readers who report errors in it. The talk was his annual Stanford Christmas Lecture, titled &quot;Claude and The Art of Computer Programming,&quot; and coverage of it says he discussed a rise in the number of error reports to his books.

**「Community discussion」** Discussion ranged from literary appreciation—one commenter praised the essay’s prose as unusually skillful—to existential debate about whether human programming and broader intellectual effort remain relevant as AI improves, including one commenter’s hypothetical about “giant luxury People Zoos.” Another commenter compared Knuth and his generation to old masters confronting Surrealism and Dadaism, suggesting that unfamiliar new techniques need not erase older ways of working.

<details><summary>References</summary>
<ul>
<li><a href="https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end">Donald Knuth , Near The End — LessWrong</a></li>
<li><a href="https://news.ycombinator.com/item?id=50755200">Stanford Lecture : Dr. Don Knuth – Claude and the Art of Computer ...</a></li>
<li><a href="https://dzen.ru/a/axgwG-5jagClXuvp">Дональд Кнут поставил приём поправок к книгам на паузу | Дзен</a></li>

</ul>
</details>

**Tags**: `#AI and programming`, `#Donald Knuth`, `#LLMs`, `#philosophy of AI`, `#software engineering`

---

<a id="item-tech-news-9"></a>
### [dbshare.town publishes SQLite databases via AT Protocol and Bluesky PDSs](https://simonwillison.net/2026/Dec/9/dbshare-town/) ⭐️ 7.0/10

dbshare.town, a new platform by Alex Garcia, lets users publish SQLite databases through Bluesky&\#x27;s AT Protocol: public databases are stored as files on the user&\#x27;s own PDS, while private databases use the Spaces mechanism that entered public beta on December 1. Sign-in uses an AT Protocol handle and requests scoped permissions for repository collections, SQLite blobs, and the town.dbshare.vault space. Public files are retrievable through a stable com.atproto.sync.getBlob URL keyed by DID and CID; Bluesky&\#x27;s PDS sends open CORS headers, so browser tools such as Datasette Lite can open them directly.

rss · Simon Willison · Dec 9, 04:01

**「Background」** AT Protocol is mostly used for social posts, images, and videos, but its Personal Data Server \(PDS\) can host other file types as blobs, and the protocol permits experimentation with different formats. The Spaces mechanism, which creates a namespace within a PDS that can be restricted to specific users or groups, entered public beta on December 1. Those two capabilities are what let dbshare.town store public SQLite files directly on a user&\#x27;s PDS and offer private databases through a Spaces vault.

**「Impact」** Developers can offer database-publishing or file-sharing tools without hosting the content themselves: dbshare.town writes metadata to the user&\#x27;s repository while the SQLite blob stays on the user&\#x27;s PDS, shifting hosting, moderation, and DMCA takedown handling to that provider.

**Tags**: `#SQLite`, `#AT Protocol`, `#Bluesky`, `#decentralized storage`, `#database sharing`

---

<a id="item-tech-news-10"></a>
### [Cohere&\#x27;s Apache 2.0 Transcribe 2 models get a live web app](https://simonwillison.net/2026/Dec/7/transcribe-2/) ⭐️ 7.0/10

Cohere released its Transcribe 2 speech-to-text family under Apache 2.0, comprising a 4.32GB full model and a 933MB Nano variant; both are published on Hugging Face and reported to score well on the OpenASR leaderboard. Simon Willison built simonw/cohere-transcribe-ui, a web app that runs locally and transcribes uploaded audio or microphone input with either model or both for comparison. The app&\#x27;s live-transcription mode works around the models&\#x27; lack of native streaming by detecting short pauses and repeatedly reprocessing the growing clip up to a 20-second cap. A follow-up update notes that Robert Wittams got a quantized Nano version running in WebAssembly for live transcription directly in the browser.

rss · Simon Willison · Dec 7, 21:46

**「Background」** Cohere is positioning Transcribe 2 as a successor to its March speech-recognition model: an audiotale.net report says the new model&\#x27;s 4.39% English word error rate is 1.87 percentage points better than that predecessor and 3.45 points better than OpenAI&\#x27;s Whisper large-v3. Word error rate is the standard metric used to compare speech-recognition systems, with lower scores indicating fewer transcription errors.

**「Impact」** Because Transcribe 2 Nano is small and Apache 2.0-licensed, developers can ship speech-to-text that never leaves the device: Robert Wittams&\#x27; Earshot converts Nano to a 4-bit ONNX model, cutting it from roughly 933MB to about 290MB, and runs live microphone transcription in the browser via ONNX Runtime Web with WebGPU and a WebAssembly fallback, including Mobile Safari. The tradeoff is that browsers without WebGPU fall back to slower WASM execution, so real-time performance will vary by client hardware.

<details><summary>References</summary>
<ul>
<li><a href="https://audiotale.net/articles/cohere-transcribe-2-open-apache-2-0-speech-model-4-39-english-wer-runs-on-vllm">Cohere Transcribe 2 : open Apache 2 . 0 speech model , 4.39...</a></li>
<li><a href="https://github.com/rjwittams/earshot">GitHub - rjwittams/earshot: Speech to text that stays on your ...</a></li>
<li><a href="https://inite.ai/en/news/earshot-runs-cohere-speech-model-in-the-browser-at-290-mb">Earshot: Cohere speech model runs in the browser - inite.ai</a></li>

</ul>
</details>

**Tags**: `#speech-to-text`, `#open-source models`, `#Cohere`, `#live transcription`, `#AI tools`

---

<a id="item-tech-news-11"></a>
### [Microsoft Seeks US Law Banning Encryption-Breaking AI by Mid-2027](https://www.cnn.com/2026/12/08/tech/microsoft-ai-law) ⭐️ 7.0/10

Microsoft President Brad Smith on Dec. 8 called for bipartisan U.S. legislation in the first half of 2027 that would bar companies from releasing dangerous AI capabilities, and said he would meet lawmakers that day. Microsoft&\#x27;s five-point proposal would ban AI used to break encryption and bar frontier models from self-improving without effective human oversight, while subjecting the most advanced models to government oversight and user identity verification. The plan is a policy proposal, not an enacted requirement.

telegram · zaihuapd · Dec 8, 14:50

**「Background」** Encryption-breaking AI refers to models capable of defeating cryptographic protections used for secure communications and data, while frontier self-improvement refers to leading models autonomously enhancing their own capabilities. Microsoft&\#x27;s five-point plan would treat both as release risks and add government oversight and identity checks for the most advanced models; it is a recommendation to Congress, not an enacted rule.

**「What the proposal would change for developers」** If enacted, the plan would subject frontier-model developers to government evaluations before release and let regulators halt releases deemed too dangerous, while users of the most advanced models would have to verify their identity. Because this remains a proposal rather than passed legislation, developers face no new compliance requirement yet, and Microsoft&\#x27;s stated timetable targets the first half of 2027.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/08/microsoft-president-asks-congress-to-pass-ai-safety-regulation-in-2027.html">Microsoft president asks Congress to pass AI safety ... - CNBC</a></li>
<li><a href="https://www.geekwire.com/2026/microsoft-calls-for-ai-safety-law-that-would-let-the-government-halt-dangerous-model-releases/">Microsoft calls for AI safety law that would let the ...</a></li>

</ul>
</details>

**Tags**: `#AI governance`, `#AI safety`, `#Microsoft`, `#regulation`, `#encryption`

---

<a id="item-tech-news-12"></a>
### [EU Names AWS and Azure DMA Gatekeepers, Sets Six-Month Deadline](https://www.cnbc.com/2026/12/08/amazon-microsoft-eu-tech-gatekeeper-rules.html) ⭐️ 7.0/10

On Dec. 8, the European Commission designated Amazon Web Services and Microsoft Azure as gatekeepers under the Digital Markets Act, giving both companies six months to comply. The designation follows a preliminary finding in June that the two cloud platforms should be covered. Amazon called the decision factually and legally wrong and said it will appeal to EU courts, while Microsoft argued regulators ignored the growing strength of Google Cloud and Gemini; the Commission said AWS and Azure are Europe&\#x27;s largest cloud providers and that enterprises face high dependence and difficulty switching.

telegram · zaihuapd · Dec 9, 02:53

**「Background」** The Digital Markets Act lets the European Commission designate large digital-platform providers as gatekeepers and impose competition-related obligations on them. The Commission&\#x27;s December 8 decision followed a June preliminary finding that AWS and Azure should be covered, and it marked the first time cloud services were designated under the law.

**「Customer impact」** For AWS and Azure customers, the Commission’s first cloud-specific DMA designations open the way for obligations covering interoperability, data access, contract terms, bundling and portability. Enterprises should map proprietary dependencies and review exit costs during the six-month compliance window.

<details><summary>References</summary>
<ul>
<li><a href="https://digital-markets-act.ec.europa.eu/commission-designates-amazons-and-microsofts-cloud-services-under-digital-markets-act-2026-12-08_en">Commission designates Amazon&#x27;s and Microsoft&#x27;s cloud services ...</a></li>
<li><a href="https://digital-markets-act.ec.europa.eu/commission-designates-amazons-and-microsofts-cloud-services-under-digital-markets-act-2026-12-08_en">Commission designates Amazon &#x27;s and Microsoft&#x27;s cloud services ...</a></li>
<li><a href="https://webiano.digital/europes-next-dma-fight-is-about-cloud-lock-in-and-ai-control/">Europe’s next DMA fight is about cloud lock-in and AI control</a></li>

</ul>
</details>

**Tags**: `#EU DMA`, `#cloud computing`, `#AWS`, `#Microsoft Azure`, `#tech regulation`

---

<a id="item-tech-news-13"></a>
### [OpenRouter report claims 250T weekly tokens, 79% from agents](https://openrouter.ai/state-of-ai/2026) ⭐️ 7.0/10

OpenRouter&\#x27;s annual State of AI report claims the platform processed 250 trillion tokens in the last full week of November 2026, up from 5.4 trillion in the week of December 1, 2025. It attributes the increase primarily to agents, whose API keys accounted for 79% of tokens in November versus 19% a year earlier, and says open-weight models rose from 31% to 78% of token share between the week of December 1, 2025, and the week of November 23, 2026. The figures are vendor-reported platform data; the supplied summary does not describe the methodology or provide independent verification.

telegram · zaihuapd · Dec 9, 04:11

**「Background」** OpenRouter&\#x27;s report compares the week of Nov. 23, 2026 with the week of Dec. 1, 2025, when its platform handled 5.4 trillion tokens; in that 2025 week, agents accounted for 19% of tokens and open-weight models 31%. Those are OpenRouter platform figures, so the 79% agent share and 78% open-weight share describe a shift in usage on that platform rather than an industry-wide census.

**「Impact」** For developers using OpenRouter, the reported mix means most token volume is attributed to agent workloads and open-weight models, so usage and cost controls need to account for automated, multi-step calls rather than only interactive chat.

<details><summary>References</summary>
<ul>
<li>State of AI 2026 | OpenRouter</li>
<li>What 3.13 quadrillion tokens processed on OpenRouter show about the AI economy in 2026</li>

</ul>
</details>

**Tags**: `#AI agents`, `#open-weight models`, `#LLM API usage`, `#OpenRouter`, `#industry report`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [MixFusion: Mixed-Resolution Batching for Diffusion Serving](https://vllm.ai/blog/2026-12-07-mixfusion) ⭐️ 9.0/10

rss · vLLM Blog · Dec 7, 00:00

**「Background」** Diffusion serving repeatedly runs denoising steps, but vLLM-Omni&\#x27;s ordinary batching groups requests by height, width, and resolution, so mixed-resolution traffic fragments into small batches despite shared model weights. This leaves the GPU underused and delays requests waiting to join a compatible group.

**「Solution」** MixFusion&\#x27;s insight is to separate token-wise work, which can be shared across resolutions, from attention, which must preserve each sample&\#x27;s complete sequence. The implementation splits each image-token sequence into equal GCD-length chunks, stacks chunks from different samples for projections and normalizations while retaining each chunk&\#x27;s sample mapping, spatial RoPE, and conditioning, then restores full text-and-image sequences for joint attention through varlen packing or grouped fixed-length routes. In the authors&\#x27; H200 replay, mean batch size rose from 1.22 to 3.23 and median admission wait fell from 14.33 s to 0.63 s; a mixed four-image step improved 13.7%, from 793.1 to 684.4 ms, while HTTP throughput gained 5.9-6.6%. The tradeoff was visible: 1536² median latency worsened from about 40.6 s to 49.5 s, and earlier A100 runs showed roughly 19.3-20.0% higher TP=4 throughput but higher P99. Tracing attributed the gain to fewer host submissions and size-dependent operator improvements, not merely less GPU work: kernels per step fell from 17,116 to about 6,977, submission gaps fell from 155.6 to 4.5 ms, while GPU activity slightly increased. Uniform-resolution traffic gained nothing, compilation remained largely eager, and visual-quality evaluation is still open.

**「Takeaway」** The authors conclude that chunk-based mixed-resolution batching can recover utilization when ordinary batching fragments traffic, but the benefit is workload-specific and must be weighed against large-image tail latency and unresolved sensitivity of outputs to batching layout.

**Tags**: `#diffusion serving`, `#mixed-resolution batching`, `#vLLM-Omni`, `#CUDA profiling`, `#performance tradeoffs`

---

<a id="item-tech-blog-2"></a>
### [vLLM Sleep Leaves Just 3 MiB for the Trainer](https://vllm.ai/blog/2026-12-07-sleep-whole-gpu) ⭐️ 9.0/10

rss · vLLM Blog · Dec 7, 00:00

**「Background」** In colocated RL, vLLM sleeps between rollouts so the trainer can use the GPUs, and any memory vLLM retains is unavailable to the trainer. On a GB300 node running DeepSeek-V4.1-Flash with DP4EP4, level-1 sleep still left 16,730 MiB on the busiest GPU.

**「Solution」** The authors reduce that to 3 MiB in stages. Removing CUDA contexts from API servers and using locked cudaHostAlloc weight backups cuts the footprint to 4,887 MiB, leaving CUDA context, graph executables, and driver state. They checkpoint each worker with vLLM’s CUDACheckpointExecutor, which copies remaining GPU memory to host and restores it at the same addresses so captured graphs survive. Since a checkpoint cannot contain links into other processes, GPUs, or NICs, they release custom all-reduce and NVLS resources before checkpoint and rebuild them after restore. The last ~128 MiB comes from NVIDIA’s UVM driver after pageable host-memory accesses; pinned staging, NUMA binding, and uvm\_disable\_sam\_migration=1 remove it. After the first cycle, sleep takes 3–6 s and wake 4–7 s, gsm8k accuracy is unchanged, and the trainer gains a second micro-batch for 6–7% more throughput. Main still covers only single-node TP without expert parallelism; DP+EP and several interconnects require open patches, and some GPUs retain 125–129 MiB under host-memory pressure.

**「Takeaway」** The work’s broader point is that process checkpointing plus disciplined release-and-rebuild of external links can make colocated sleep a near-total GPU handoff, not just a partial offload. Its payoff, though, depends on driver fixes and library changes that are still being upstreamed.

**Tags**: `#vLLM`, `#GPU memory management`, `#CUDA checkpointing`, `#colocated RL`, `#NUMA/pinned memory`

---

<a id="item-tech-blog-3"></a>
### [Relentless Positivity as Workplace Strategy in Big Tech](https://seangoedecke.com/relentless-positivity-in-big-tech-companies/) ⭐️ 6.0/10

rss · Sean Goedecke · Dec 7, 00:00

**「Background」** In big tech companies, Sean Goedecke argues, relentless positivity is simultaneously a cultural norm, a political tactic, and a survival strategy. Because senior leaders rather than technical detail often decide political disputes, the reaction an engineer displays when a project is obstructed can matter as much as the merits of the case.

**「Solution」** Goedecke&\#x27;s central insight is that positivity should be drilled like a boxer&\#x27;s defensive reflex: when something goes wrong, the trained response should be warmth rather than visible complaint, because it is precisely when you least feel positive that the reflex matters most. The practical payoff is defensive. Good vibes give opponents nothing to latch onto and signal to senior leaders, who typically lack your technical context but read people well, that you are calm and rational; if you already have an engineering leader&\#x27;s support, positivity also gives that leader room to sell your position upward. Goedecke adds a second, less cynical reason: colleagues who appear to be sabotaging you are often responding to their own tangled incentives, so avoiding unnecessary enemies preserves relationships you may later value.

Crucially, positivity is not capitulation. Goedecke&\#x27;s model is the way senior VPs decline: effusive thanks and enthusiasm, no negative word and not even a &quot;but,&quot; yet no commitment at all, since every affirmative phrase is hedged with &quot;hope,&quot; &quot;explore,&quot; or &quot;next year&quot; — which in his experience is a synonym for never. He acknowledges exceptions: occasional flashes of anger or a dropped guard in private can build rapport, and he has seen senior managers be openly rude with good results, though he reads this as both a circuit breaker and a power flex and does not recommend it to engineers, who cannot flout social norms without consequence. He also concedes the cost honestly — deliberately installing an emotional reflex that differs from your natural one is a form of self-alienation, though he sees the line between that and professionalism as thin. His advice carries the caveat &quot;if you want to achieve your goals&quot;; those content to be iconoclasts should be negative with open eyes, expecting apparent agreement that commits to nothing and support that quietly evaporates.

**「Takeaway」** Goedecke&\#x27;s thesis is that relentless positivity is a learned political defense that lets engineers hold their ground without conceding commitment, and its value is greatest exactly when it feels least natural. The broader point is that this is a chosen tradeoff — a small, deliberate alienation in exchange for functioning within the currents of big tech — not a moral requirement.

**Tags**: `#big tech workplace`, `#organizational politics`, `#career strategy`, `#professional communication`, `#emotional labor`

---

## Financial News

<a id="item-finance-news-1"></a>
### [CSIS study estimates China outspent U.S. on industrial policy more than fivefold](https://www.cnbc.com/2026/12/09/us-china-tech-industrial-policy.html) ⭐️ 8.0/10

A CNBC report, citing a CSIS study, estimates China spent over $5 trillion on industrial policy from 2019 to 2024, more than five times the $989.6 billion estimated for the U.S.

rss · CNBC Finance · Dec 9, 02:19

**「Background」** The comparison comes as Washington restricts advanced technology exports to China and subsidizes domestic chip production, while Beijing coordinates state support, universities and companies around strategic technologies.

**「Impact」** German companies are pursuing partnerships and joint ventures with Chinese firms to access university-developed technology, the German Chamber of Commerce in China said.

**Tags**: `#industrial policy`, `#US-China tech rivalry`, `#semiconductors`, `#government subsidies`, `#AI infrastructure`

---

<a id="item-finance-news-2"></a>
### [Fed Expected to Raise Rates as Next Moves Divide Economists](https://www.cnbc.com/2026/12/07/fed-rate-hike-december-2026-outlook.html) ⭐️ 8.0/10

The Federal Reserve is expected to raise its benchmark interest rate by a quarter percentage point this week to a range of 4% to 4.25%, a move markets have fully priced. The next moves are contested: the Fed&\#x27;s preferred inflation gauge was 3.8% in October, above its 2% target, while November payrolls fell by 6,000.

rss · CNBC Finance · Dec 7, 20:42

**「Background」** The Fed sets interest rates to balance its mandates of stable prices and full employment, and its preferred inflation gauge has remained above its 2% goal while the labor market shows mixed signals.

**「Impact」** The increase would affect borrowing costs, though JPMorgan Asset Management&\#x27;s David Kelly argues that higher rates now mostly hit housing rather than the broader economy.

**Tags**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#inflation`, `#labor market`

---

<a id="item-finance-news-3"></a>
### [China’s First Smart-Driving Insurance Pilot Launches in Beijing](https://tech.ifeng.com/c/8yh3zWp9sHw?hl=zh-CN) ⭐️ 7.0/10

Beijing launched China’s first commercial insurance pilot for intelligent connected new-energy vehicles, covering 372 L2-level models from eight automakers including Xiaomi and Li Auto, plus selected L3 and L4 vehicles. The pilot involves 15 insurers, including PICC, Ping An and CPIC, and is limited to newly purchased listed vehicles in Beijing.

telegram · zaihuapd · Dec 8, 12:22

**「Background」** The launch follows more than eight months of preparation and involves 15 insurers, including PICC, Ping An and China Pacific. At launch it is limited to newly purchased listed intelligent connected new-energy vehicles in Beijing, making it a local trial rather than a nationwide product.

**「Impact」** Beijing buyers of covered models can insure assisted-driving, automated parking, charging and OTA update scenarios under the main policy, with add-ons for software and hardware upgrade losses and doubled coverage while assisted driving is active.

<details><summary>References</summary>
<ul>
<li><a href="https://www.locdd.com/t/topic/118210">locdd.com/t/topic/118210</a></li>
<li><a href="https://www.ithome.com/1/038/822.htm">ithome.com/1/038/822.htm</a></li>

</ul>
</details>

**Tags**: `#智能驾驶保险`, `#北京试点`, `#新能源汽车`, `#商业车险`, `#L2-L4`

---