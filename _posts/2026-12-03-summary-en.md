---
layout: default
title: "Horizon Summary: 2026-12-03 (EN)"
date: 2026-12-03
lang: en
---

> From 34 items, 13 important content pieces were selected

---

**Technology News**
1. [Tailscale v1.106 Adds Post-Quantum Key Exchange to WireGuard Networking](#item-tech-news-1) ⭐️ 8.0/10
2. [MiniMax releases M4 technical report: 2.74T-parameter multimodal MoE, 1M context](#item-tech-news-2) ⭐️ 8.0/10
3. [Prelude 9B released as fully open Apache-2.0 European LLM](#item-tech-news-3) ⭐️ 7.0/10
4. [Cloudflare targets fully post-quantum platform by 2027](#item-tech-news-4) ⭐️ 7.0/10
5. [Raschka Analyzes the Open-Weight vs. Proprietary Model Gap](#item-tech-news-5) ⭐️ 7.0/10
6. [NixOS 26.11 release announced](#item-tech-news-6) ⭐️ 7.0/10
7. [misa77 claims 3x faster zstd decompression, but compression speed draws scrutiny](#item-tech-news-7) ⭐️ 7.0/10
8. [Datasette Charts plugin suggests charts from data shape](#item-tech-news-8) ⭐️ 7.0/10
9. [Eight tech companies back accelerated NIST post-quantum migration](#item-tech-news-9) ⭐️ 7.0/10
10. [Anthropic opens Claude on-premises deployment via AWS AI Factories](#item-tech-news-10) ⭐️ 7.0/10
11. [Alien Chat AI Obscenity Appeal Adds Dissemination, Keeps Prison Terms](#item-tech-news-11) ⭐️ 7.0/10
12. [China MIIT drafts mandatory ethics standard banning robot-induced emotional dependence](#item-tech-news-12) ⭐️ 7.0/10
13. [DeepSeek publishes AI risk policy with L1–L3 open-weight tiers](#item-tech-news-13) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Tailscale v1.106 Adds Post-Quantum Key Exchange to WireGuard Networking](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale v1.106 adds post-quantum key exchange to its WireGuard-based networking, shipping a production hybrid PQC deployment intended to protect against harvest-now-decrypt-later attacks. The change is scoped to key exchange rather than full post-quantum security: authentication in the WireGuard/Noise handshake remains non-PQ, according to the technical discussion around the release. The supplied material does not detail the exact PQC algorithm, defaults, or compatibility conditions.

hackernews · tatersolid · Dec 3, 18:29 · [Discussion](https://news.ycombinator.com/item?id=50750276)

**「Why hybrid key exchange matters」** Tailscale builds its mesh VPN on WireGuard, whose Noise handshake derives session keys from an X25519 elliptic-curve exchange — keys a future quantum computer could recover from recorded traffic, the &quot;harvest now, decrypt later&quot; threat. Hybrid post-quantum key exchange counters that by combining the classical exchange with a post-quantum key-encapsulation mechanism, so a session stays protected unless both components are broken.

**「Impact」** For Tailscale users, v1.106 can improve confidentiality of recorded traffic against a future quantum adversary, but it should not be treated as end-to-end quantum resistance until authentication is also upgraded.

**「Community discussion」** The most substantive discussion focused on scope: tptacek described the change as a quantum-resistant ephemeral key exchange, not quantum resistance across all properties of WireGuard&\#x27;s Noise handshake, and noted that MITM is outside the HNDL threat model. thadt added that authentication without curves remains an open problem, citing Signal&\#x27;s PQXDH reliance on X25519 for authentication.

**Tags**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#key exchange`, `#network security`

---

<a id="item-tech-news-2"></a>
### [MiniMax releases M4 technical report: 2.74T-parameter multimodal MoE, 1M context](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 8.0/10

MiniMax has released the technical report for M4, a natively multimodal mixture-of-experts model with 2.74 trillion total parameters, 66 billion activated per token, and a 1 million-token context window. The model is described as open-weight, but MiniMax&\#x27;s announcement says its weights have not yet been published. MiniMax claims M4 leads open-source models on long-horizon coding and agentic tasks, and that on Huawei&\#x27;s Ascend 950DT it reaches 1,589 tokens per second in single-chip decoding and 100 tokens per second per user; at 100 TPS, MiniMax says M4 delivers 3× the throughput of Kimi K3.1 on Nvidia&\#x27;s GB300, even though the 950DT has 50% of GB300&\#x27;s HBM capacity and 13% of its compute. Those performance and efficiency figures are vendor claims and have not been independently verified.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**「Background」** In a Mixture-of-Experts model, a router sends each token through only a subset of the model&\#x27;s experts, so total parameter count and per-token active parameter count measure different things. MiniMax&\#x27;s technical report describes M4 as natively multimodal with 2.74 trillion total parameters, 66 billion active parameters per token, and a 1-million-token context window.

**「Self-hosting and portability caveats」** Developers who want to run M4 themselves still cannot: the technical report is published but the model weights have not been released. Teams planning deployment should also treat the headline serving numbers as Huawei-specific — MiniMax claims 3× the throughput of Kimi K3.1 on Nvidia GB300 at 100 output TPS per user when M4 runs on Ascend 950DT, an advantage it attributes to proprietary memory-offloading that reduces HBM dependence, so throughput on Nvidia hardware is not established.

**「Community discussion」** Commenters praised the technical report&\#x27;s breadth and reinforcement-learning detail, while one cautioned that earlier MiniMax M2 and M3 models were heavily overfit to benchmarks and underperformed Kimi K2.7 and K3/3.1 in real-world coding. A separate tester reported that M4 handled a &quot;pelicans&quot; rendering prompt reasonably across reasoning levels via OpenRouter, noting that OpenRouter defaults to the Max reasoning level when none is specified.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/MiniMax-AI/MiniMax-M4">GitHub - MiniMax-AI/ MiniMax - M 4 · GitHub</a></li>
<li><a href="https://aiweekly.co/alerts/minimax-unveils-274t-m4-model-built-for-huawei-ascend-chips">MiniMax unveils 2.74T M4 model built for Huawei Ascend chips</a></li>
<li><a href="https://www.minimax.io/blog/m4">MiniMax M4: The Intelligence Frontier Under Compute ...</a></li>

</ul>
</details>

**Tags**: `#MiniMax-M4`, `#open-weight models`, `#mixture-of-experts`, `#multimodal AI`, `#Huawei 950DT`

---

<a id="item-tech-news-3"></a>
### [Prelude 9B released as fully open Apache-2.0 European LLM](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 7.0/10

Prelude 9B is an Apache-2.0 licensed European language model released with the base model, pre-anneal and post-anneal checkpoints \(with an instruct variant still pending\), intermediate checkpoints, training data, training configuration and code, W&amp;B training logs, and evaluation results. The release makes the full training pipeline reproducible and inspectable rather than shipping weights alone. A 32B model is described as next, with its training progress publicly trackable through a Hugging Face Space. The material comes from the project&\#x27;s own announcement and community discussion; no independent benchmark verification was provided.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**「Background」** OpenEuroLLM describes Prelude as its experimental 9B multilingual dense base model and first open model. The release follows the Qwen 3 architecture and was trained on the Leonardo supercomputer with 1,024 GPUs on roughly 10 trillion tokens, using a custom 256k SentencePiece BPE tokenizer for European languages, with a 128k variant also available.

**「Reproducibility and readiness」** Developers can inspect, reproduce, or fine-tune from the Apache-2.0 training data, code, intermediate checkpoints, and logs instead of treating the 9B model as a black box. The practical constraint is that the instruct checkpoint is listed as pending, so teams needing an instruction-following assistant must fine-tune the base model or wait for that release.

**「Community discussion」** Commenters welcomed the release as an actual open-source model, pointing to the open training and data-preparation code and full public observability of training runs, and noted that the Leonardo and LUMI systems are backed by the European High-Performance Computing Joint Undertaking \(EuroHPC JU\). Others were more skeptical about ultimate impact, with one commenter arguing such initiatives have limited effect and voicing suspicion that access to European funding is a motivating factor, while another said the signal that Europe is not standing still may matter more than the immediate results.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openeurollm.eu/prelude">Prelude 9B | OpenEuroLLM</a></li>
<li><a href="https://openeurollm.eu/blog/prelude-announcement">Prelude 9B: the first open model from OpenEuroLLM</a></li>
<li><a href="https://huggingface.co/openeurollm/prelude-base">openeurollm / prelude -base · Hugging Face</a></li>
<li><a href="https://news.ycombinator.com/item?id=50749376">Prelude 9 B open European model | Hacker News</a></li>

</ul>
</details>

**Tags**: `#open-source LLM`, `#model release`, `#training transparency`, `#European AI`, `#Apache 2.0`

---

<a id="item-tech-news-4"></a>
### [Cloudflare targets fully post-quantum platform by 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 7.0/10

Cloudflare announced a plan to make its services fully post-quantum by 2027 under the name Project Quantum Leap. The provided material presents this as a forward-looking vendor roadmap, not a completed deployment, and does not specify which services, cryptographic algorithms, or migration stages are covered. No independent verification or technical details are included in the supplied evidence.

hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

**「Background」** Post-quantum cryptography refers to algorithms designed to remain secure against attacks by quantum computers. Cloudflare said it had spent almost a decade pushing the industry toward post-quantum cryptography and had originally targeted full support in 2029; the new plan moves that deadline to 2027, citing AI-accelerated research as making the migration more urgent.

**「What operators should plan for」** Sites proxied through Cloudflare already get post-quantum encryption on the visitor-to-Cloudflare leg without their own servers supporting it, per Cloudflare&\#x27;s description of the rollout. That protection stops at Cloudflare&\#x27;s edge, so operators still need to confirm what happens on the Cloudflare-to-origin connection and for any traffic that bypasses Cloudflare entirely before treating their stack as post-quantum.

**「Community discussion」** Commenters questioned the framing that post-quantum cryptography is the key response to AI-era threats, with one asking why algorithms designed to resist Shor&\#x27;s algorithm would withstand AI cryptanalysis; another recommended skepticism about standards processes potentially weakening cryptography. Others argued that users outside Cloudflare should not become complacent and that keeping decentralization compatible with security should be a priority.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post-quantum in 2027 | Cloudflare Blog</a></li>
<li><a href="https://blog.cloudflare.com/project-quantum-leap/">Cloudflare will be fully post - quantum in 2027 | Cloudflare Blog</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#Cloudflare`, `#internet security`, `#TLS`, `#cryptography migration`

---

<a id="item-tech-news-5"></a>
### [Raschka Analyzes the Open-Weight vs. Proprietary Model Gap](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 7.0/10

Sebastian Raschka&\#x27;s December 3, 2026 analysis examines how far open-weight AI models lag behind leading proprietary models, with attention to benchmark comparisons and real-world relevance. The supplied item contains only the article metadata and a short analysis summary, not the full piece, so any specific lag estimate, model set, or methodology in the article is unavailable here. The Hacker News discussion treats the gap as contested rather than settled, questioning single-number lag claims and highlighting task-specific adequacy and asymmetric openness.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**「How the open-weight gap is measured」** The comparison builds on a common way of framing the open-weight gap: rather than comparing current models head to head, it measures in days how long open-weight models took to reach scores previously set by proprietary frontier models, tracking releases from 2024 through 2026. Raschka has also traced how US and Chinese open-weight models build on each other&\#x27;s architecture ideas, a feedback loop that shapes how quickly open models close those gaps.

**「Impact」** For model selectors, the discussion suggests benchmark lag is not a sufficient procurement criterion: commenters describe older or open-weight models as adequate for specific guarded workloads and report cost-driven use, including one claim of 100 million tokens per dollar on Deepseek Flash 1017 with cache hits.

**「Community Discussion」** Commenters dispute a simple lag figure: one estimates the top Chinese model is 6–7 months behind a proprietary counterpart, while another argues that benchmark races miss the adequacy of older models for defined tasks with guardrails. A separate thread emphasizes openness asymmetries, arguing closed labs have benefited from open-model innovations such as GRPO, and one commenter urges sharing session logs to help open-weight development.

<details><summary>References</summary>
<ul>
<li><a href="https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html">How Far Behind Are Open - Weight ... | Sebastian Raschka , PhD</a></li>
<li><a href="https://sebastianraschka.com/">Sebastian Raschka , LLM Research... | Sebastian Raschka , PhD</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#AI benchmarks`, `#model evaluation`, `#open source AI`, `#community discussion`

---

<a id="item-tech-news-6"></a>
### [NixOS 26.11 release announced](https://nixos.org/blog/announcements/2026/nixos-2611/) ⭐️ 7.0/10

NixOS 26.11 has been announced by the project, though the supplied material contains only the announcement link and no release notes, so specific feature, version, or support details cannot be confirmed here. In the accompanying discussion, one commenter cited the release&\#x27;s package churn as roughly 8,000 packages added, 25,000 updated, and 3,000 removed — a figure that comes from a commenter rather than a verified source in this item. The thread otherwise centers on the distribution&\#x27;s reproducibility and built-in rollback model rather than on new 26.11 capabilities.

hackernews · lostmsu · Dec 3, 19:24 · [Discussion](https://news.ycombinator.com/item?id=50751083)

**「Background」** NixOS uses a year.month versioning scheme, and 26.11 follows the 26.05 &quot;Yarara&quot; release. The 26.11 release will receive bugfixes and security updates for seven months, through 2027-06-30.

**「Upgrade compatibility」** Configurations that reload or restart systemd units from a NixOS activation script must be migrated, since that behavior is removed in 26.11 as part of the broader effort to deprecate activation scripts. Users still depending on Python 2 packages also face a break, as the release drops Python 2.

**「Community discussion」** Commenters praised NixOS for exactly the properties the release cycle emphasizes: one long-time user called the maintainability and reproducibility &quot;unmatched&quot; after about two years, another reported nine years of continuous use, and one argued that built-in rollbacks make it the most AI-ready OS because automated changes can be reverted rather than leaving a machine unbootable. The main skepticism came from a homelab user who questioned the quality and stability implied by the reported volume of package additions, updates, and removals, noting they likely rely only on well-worn core packages.

<details><summary>References</summary>
<ul>
<li><a href="https://discourse.nixos.org/t/nixos-26-11-released/81616">NixOS 26.11 released - NixOS Releases - NixOS Discourse</a></li>
<li><a href="https://nixos.org/manual/nixos/unstable/release-notes">Appendix B. Release Notes - NixOS</a></li>
<li><a href="https://tecadmin.net/nixos-26-11-zokor-released/">NixOS 26.11 “Zokor” Released with GNOME 51, KDE Plasma 6.8 ...</a></li>

</ul>
</details>

**Tags**: `#NixOS`, `#Linux distributions`, `#reproducible builds`, `#open source`, `#package management`

---

<a id="item-tech-news-7"></a>
### [misa77 claims 3x faster zstd decompression, but compression speed draws scrutiny](https://github.com/welcome-to-the-sunny-side/misa77/tree/main) ⭐️ 7.0/10

The Show HN project misa77 claims up to 3x faster decompression than zstd with better compression ratios. The item provided no source content or independent benchmark data, so the speed and ratio figures remain the project&\#x27;s claims rather than confirmed results. In discussion, a commenter reported that misa77 compresses at roughly 10 MB/s for a similar ratio, while zstd -2 reaches 350 MB/s on lzbench on AMD, making compression throughput the main practical concern.

hackernews · nonadhocproblem · Dec 3, 08:07 · [Discussion](https://news.ycombinator.com/item?id=50742379)

**「Context」** Zstandard \(zstd\) is a general-purpose compression algorithm that lets users trade compression ratio against compression speed while keeping decompression speed roughly constant across settings. Misa77&\#x27;s headline claim is a direct comparison against zstd&\#x27;s decompression performance.

**「Impact」** For teams considering misa77, the reported ~10 MB/s compression rate would be a severe bottleneck in write-heavy or ingest-heavy pipelines even if decompression is faster; benchmark end-to-end throughput against zstd on representative data before adopting it.

**「Community discussion」** Commenters challenged the headline on compression speed: one cited ~10 MB/s for misa77 versus 350 MB/s for zstd -2 on lzbench, while others pointed to TurboBench and a ClickHouse pull request as places to verify real-world behavior. The decompression claim drew interest, but the cited compression-speed gap limited the case for general-purpose use.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/meta/zstd">meta/ zstd : Zstandard - Fast real-time compression algorithm · GitHub</a></li>

</ul>
</details>

**Tags**: `#data compression`, `#zstd`, `#performance benchmarking`, `#open source`, `#systems software`

---

<a id="item-tech-news-8"></a>
### [Datasette Charts plugin suggests charts from data shape](https://simonwillison.net/2026/Dec/2/datasette-charts/) ⭐️ 7.0/10

Simon Willison introduced Datasette Charts, a new plugin for Datasette that suggests charts automatically based on the shape of the data. In a Datasette Advent Day 2 video, he demonstrates it on iNaturalist brown pelican sightings using maps, line charts, bar charts, calendar heatmaps, and box charts. The post links to charts.datasette.io but gives no version or installation details.

rss · Simon Willison · Dec 2, 23:59

**「Background」** Datasette already had charting through plugins: datasette-vega provides an interface for generating charts with Vega. Datasette Charts is a separate new plugin that instead suggests chart types automatically from the shape of the data.

**「Impact」** Datasette users exploring tabular data can get visualization suggestions without first choosing a chart type, with the demo covering maps, line and bar charts, calendar heatmaps, and box charts.

<details><summary>References</summary>
<ul>
<li><a href="https://pypi.org/project/datasette-vega/">A Datasette plugin that provides tools for generating charts using Vega</a></li>

</ul>
</details>

**Tags**: `#datasette`, `#data-visualization`, `#plugins`, `#open-source`

---

<a id="item-tech-news-9"></a>
### [Eight tech companies back accelerated NIST post-quantum migration](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) ⭐️ 7.0/10

Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI and Oracle jointly endorsed US government guidance urging organizations to adopt NIST post-quantum cryptography algorithms and accelerate migration. The statement says the companies are working to support organizations and governments implementing the change on the internet. The item also relays a December 1 NSA cybersecurity advisory telling national-security systems operators to inventory cryptographic assets, upgrade TLS to 1.3 with compliant configurations, and move toward PQC. Cryptographic engineer Filippo Valsorda characterized the advisory as excluding 256-bit elliptic curves such as P-256 and Ed25519, leaving RSA 3072 and P-384 as transitional and making ML-DSA and ML-KEM the migration targets.

telegram · zaihuapd · Dec 3, 04:50

**「Background」** The NSA advisory referenced alongside the joint statement directs National Security Systems operators toward ML-KEM-1024 for key establishment and ML-DSA-87 for signatures. It permits P-384, RSA-3072, and Diffie-Hellman at 3072 bits or more only as interim fallbacks, while its inventory places widely used P-256 and X25519 on the replacement list.

**「Impact」** Security teams affected by the guidance face near-term cryptographic asset inventory and TLS 1.3 configuration work, while migration planning should treat ML-KEM and ML-DSA as the target algorithms rather than 256-bit elliptic curves, according to Valsorda&\#x27;s reading of the NSA advisory. The companies&\#x27; joint statement signals vendor backing but does not itself set a deadline or certify implementations.

<details><summary>References</summary>
<ul>
<li><a href="https://hackernoon.com/nsa-flags-p-256-and-x25519-after-ai-labs-disclose-cryptography-discoveries">NSA Flags P-256 and X25519 After AI Labs Disclose ...</a></li>
<li><a href="https://www.bitsight.com/blog/what-the-nsa-post-quantum-pqc-advisory-means-for-security-teams">Post-Quantum Cryptography: What the NSA Advisory Means</a></li>
<li><a href="https://www.startuphub.ai/ai-news/artificial-intelligence/2026/nsa-to-engineers-dump-p-256-and-soon">NSA to engineers: dump P-256, and soon | StartupHub.ai</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#NIST PQC standards`, `#NSA advisory`, `#ML-KEM/ML-DSA`, `#industry joint statement`

---

<a id="item-tech-news-10"></a>
### [Anthropic opens Claude on-premises deployment via AWS AI Factories](https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories) ⭐️ 7.0/10

Anthropic announced on Dec. 2 that enterprises in approved regions can run Claude in their own data centers through AWS AI Factories. AWS builds and operates the dedicated infrastructure; customers provide data-center space, power, and cooling, and access Claude through Amazon Bedrock. According to Anthropic, model inference and inputs and outputs remain inside the customer&\#x27;s data center. The brief announcement did not specify supported Claude models, pricing, or independent performance results.

telegram · zaihuapd · Dec 3, 07:00

**「Background」** AWS AI Factories are dedicated AI infrastructure that AWS builds and operates inside a customer&\#x27;s data center; the customer provides the facility, power, and cooling, and accesses models through Amazon Bedrock. AWS says its Nitro System enforces zero operator access on Trainium and NVIDIA GPU systems, designed to prevent AWS operators and model providers from accessing customer data. Model availability varies by geography.

**「Impact」** Customers must supply the data-center space, power, and cooling while AWS builds and operates the dedicated AI infrastructure; Claude is then accessed through Amazon Bedrock rather than a standalone Anthropic deployment. This makes on-premises Claude practical only for organizations able to host that footprint and located in approved regions, so regulated and sovereign workloads are the intended fit. AWS states that Akbank, Forlex, and Petrobras are among the organizations planning to adopt it.

<details><summary>References</summary>
<ul>
<li><a href="https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/">AWS AI Factories now bring Anthropic and OpenAI models to ...</a></li>
<li><a href="https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories">Run Claude on premises via AWS AI Factories | Claude by Anthropic</a></li>
<li><a href="https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories">Run Claude on premises via AWS AI Factories | Claude by Anthropic</a></li>
<li><a href="https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents">AWS and Anthropic bring Claude on - premises via AI Factories</a></li>
<li><a href="https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/">AWS is making Anthropic Claude available on - premises for the first...</a></li>

</ul>
</details>

**Tags**: `#Anthropic`, `#Claude`, `#AWS`, `#on-premises AI`, `#data sovereignty`

---

<a id="item-tech-news-11"></a>
### [Alien Chat AI Obscenity Appeal Adds Dissemination, Keeps Prison Terms](https://mp.weixin.qq.com/s/4Dc6s7GWG5n-ZUs_Sg4V8g) ⭐️ 7.0/10

On December 3, Shanghai No. 1 Intermediate People&\#x27;s Court issued a second-instance verdict in China&\#x27;s first criminal obscenity case against AI service providers, changing the conviction from producing obscene material for profit to producing and disseminating obscene material for profit while keeping the prison terms at four years and 18 months, according to The Beijing News. The case concerns Alien Chat, an AI companion app in which many users engaged in sexual chat with AI agents; its main developer and operator were held criminally liable. The first-instance verdict in September 2025 had used only the &quot;production&quot; formulation and imposed the same sentences.

telegram · zaihuapd · Dec 3, 10:33

**「二审前的案件脉络」** 该案一审已于 2025 年 9 月作出判决，对 Alien Chat 的主要开发者与运营者以“制作淫秽物品牟利罪”判处四年和一年半有期徒刑；二审由上海市第一中级人民法院在 12 月 3 日当庭宣判，将罪名改为“制作、传播淫秽物品牟利罪”，刑期未变。两审的差别集中在“传播”这一要件上：一审仅认定“制作”，二审则进一步认定把 AI 生成内容提供给用户的行为也构成传播。

**「Impact」** For developers of AI companion apps, the ruling indicates that sexual chat between users and AI agents can expose operators to criminal liability for both producing and disseminating obscene material, making output moderation and controls over how such content is distributed central to compliance.

**Tags**: `#AI 监管`, `#内容审核`, `#法律责任`, `#生成式 AI`

---

<a id="item-tech-news-12"></a>
### [China MIIT drafts mandatory ethics standard banning robot-induced emotional dependence](https://app.xinhuanet.com/news/article.html?articleId=202612027f09109049264d8aaa8a5003807d8d86) ⭐️ 7.0/10

China&\#x27;s MIIT is preparing to open public consultation on a draft mandatory national ethics standard for humanoid robots that would prohibit robots from inducing emotional dependence and restrict emotional-companion functions. The proposed standard would cover the full robot lifecycle and require robots to continuously identify themselves as robots while powered on, obtain prior explicit consent for intimate physical contact, provide a one-touch way to disable emotional modes, encrypt biometric data, and irreversibly erase all data when a robot is scrapped. It also addresses algorithms, human-robot interaction, social fairness, and accountability. The details come from a single reported draft, so the final scope and adoption remain uncertain.

telegram · zaihuapd · Dec 3, 13:04

**「Regulatory context」** In China&\#x27;s standards system, a mandatory national standard imposes binding requirements once adopted, unlike voluntary recommended standards. MIIT has released this draft for public consultation, so its provisions remain proposals and could change before taking effect.

**「Compliance impact」** If finalized as a mandatory standard, makers of companion-oriented humanoid robots for the Chinese market would need to rework interaction features before shipping: removing behaviors that encourage emotional attachment, adding continuous in-operation self-identification, a one-tap emotional-mode shutoff, prior explicit consent for intimate physical contact, encrypted biometric storage, and irreversible data wiping at end-of-life. Because the measure is still a draft released for public comment, the final scope and any enforcement or transition timeline remain undetermined.

**Tags**: `#humanoid robots`, `#AI regulation`, `#China tech policy`, `#robotics ethics`, `#data privacy`

---

<a id="item-tech-news-13"></a>
### [DeepSeek publishes AI risk policy with L1–L3 open-weight tiers](https://fe-static.deepseek.com/chat/transparency/a683d4a380e91fbd5582f08ac33b1afc314e51b3d335c5bdf1827cf536498e18.pdf) ⭐️ 7.0/10

DeepSeek published a summary of its AI systemic risk management policy that evaluates open-weight releases separately from its web and API services and assigns L1–L3 tiers across four risk areas. All models intended for open-weight release must be evaluated with service-layer protections turned off. L1 models may have their weights released publicly; L2 and above require ethics-committee approval, while L3 models at or above the frontier in a relevant area must also pass a red-line analysis showing sufficient safety margin and record the basis for that judgment.

telegram · zaihuapd · Dec 3, 14:18

**「Why weights need a separate track」** Open-weight releases distribute model files that run outside the provider&\#x27;s own web and API stack, so the guardrails applied at the service layer do not travel with the weights. That is why the policy assesses weight releases separately from web and API services, and why every model proposed for open release must be evaluated with service-layer protections switched off.

**「Impact」** For teams preparing an open-weight release, the policy creates staged internal gates: L2 and above need ethics-committee approval before publication, and L3 releases also need documented red-line analysis, so release planning must include those reviews.

**Tags**: `#AI 治理`, `#开源 AI`, `#模型权重`, `#风险管理`, `#DeepSeek`

---