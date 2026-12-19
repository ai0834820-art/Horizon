---
layout: default
title: "Horizon Summary: 2026-12-19 (EN)"
date: 2026-12-19
lang: en
---

> From 44 items, 16 important content pieces were selected

---

**Technology News**
1. [Immich v4.0 released for self-hosted photo management](#item-tech-news-1) ⭐️ 8.0/10
2. [Anthropic Researchers Release Early-Stage Rattle Language and Compiler](#item-tech-news-2) ⭐️ 8.0/10
3. [Blog post examines three bugs in Anthropic&\#x27;s verified Rattle parser](#item-tech-news-3) ⭐️ 7.0/10
4. [Google Announces Gemini Helium for High-Throughput Workloads](#item-tech-news-4) ⭐️ 7.0/10
5. [Meta Releases Muse Glimmer 1.5, a 30B Open-Weight Model](#item-tech-news-5) ⭐️ 7.0/10
6. [Redis confirms compromised GitHub accounts affected package-signing key](#item-tech-news-6) ⭐️ 7.0/10
7. [GTA VI Reportedly Playable at 30 FPS on Linux](#item-tech-news-7) ⭐️ 7.0/10
8. [Cockroach Labs to make new CockroachDB versions closed source](#item-tech-news-8) ⭐️ 7.0/10
9. [chonk.cpp reports 107.9 tok/s for 95B Mistral on one RTX 3090](#item-tech-news-9) ⭐️ 7.0/10
10. [OpenAI Introduces GPT-Live-1.2 With Full-Duplex Video](#item-tech-news-10) ⭐️ 7.0/10
11. [Report alleges HMRC breach affected 8.5 million without notifying victims](#item-tech-news-11) ⭐️ 7.0/10
12. [A Critique of AI Benchmark Reliability and Evaluation Rigor](#item-tech-news-12) ⭐️ 7.0/10
13. [libjpeg-turbo maintainer raises funding and handoff questions](#item-tech-news-13) ⭐️ 7.0/10
14. [Nvidia proposes non-US server ownership, revenue sharing with cloud providers](#item-tech-news-14) ⭐️ 7.0/10
15. [Huawei targets over 2 million AI chips in 2027 amid HBM shortage](#item-tech-news-15) ⭐️ 7.0/10
16. [Nvidia Reportedly Asks Cloud Partners to Vet Downstream Chip Users](#item-tech-news-16) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Immich v4.0 released for self-hosted photo management](https://immich.app/blog/v4.0.0-release) ⭐️ 8.0/10

Immich has released v4.0, a major version of its open-source, self-hosted photo-management software. The supplied item confirms only the version number and announcement; it contains no release notes or details on new features, compatibility, or upgrade requirements. That leaves users unable to determine from this source alone what changed in v4.0.

hackernews · crtasm · Dec 18, 21:51 · [Discussion](https://news.ycombinator.com/item?id=50957839)

**「Background」** Immich is a self-hosted photo and video management project, and its release notes have flagged new API breaking changes alongside bug fixes in prior releases. Its upgrade documentation accordingly tells operators to read the release notes for breaking changes and to update IMMICH\_VERSION in their .env file when pinning a version, which makes each major release a deliberate upgrade step rather than an automatic one.

**「Impact」** For a household photo archive, the comments indicate that recovery remains technical: one user says backup and restore require stopping the container and writing custom scripts for the database and media, making it unlikely that non-technical family members could recover the photos.

**「Community discussion」** Commenters praised Immich&\#x27;s daily usability for mixed iOS/Android households, and one said they chose it over Ente because its files remain visible on disk if the installation fails. Others reported deployment friction, including Tailscale connections that drop and need manual reconnection, and raised an open question about whether AI-driven photo culling can be done privately without local model hardware.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/immich-app/immich/releases">Releases · immich -app/ immich · GitHub</a></li>
<li><a href="https://docs.immich.app/install/upgrading/">You can see versions that had breaking changes here. | Immich</a></li>

</ul>
</details>

**Tags**: `#open source`, `#self-hosting`, `#photo management`, `#backups`, `#software release`

---

<a id="item-tech-news-2"></a>
### [Anthropic Researchers Release Early-Stage Rattle Language and Compiler](https://github.com/anthropics/rattle) ⭐️ 8.0/10

Anthropic researchers have released Rattle, an early-stage programming language and compiler research artifact, as a GitHub repository and are seeking feedback on its design. The project is presented as a research artifact rather than a finished tool, with discussion centering on its language and compiler ideas and on the assumptions behind its formal refinement claims.

hackernews · guybedo · Dec 18, 16:15 · [Discussion](https://news.ycombinator.com/item?id=50953345)

**「Background」** Rattle is Anthropic&\#x27;s research-preview programming-language project, described as a Rust-like verified language bundled with a proof assistant called AnTT and a formal model of x86 processors running Linux. Its stated motivation is formal verification of software as LLMs write more of the code.

**「Community Discussion」** A commenter identifying as one of Rattle&\#x27;s creators said the team is sharing it early as a research artifact to solicit feedback on the language. Another commenter argued that the documentation of the refinement theorem lists unsupported cases instead of specifying assumptions such as weak or strong fairness, leaving the verification&\#x27;s applicability difficult to assess.

<details><summary>References</summary>
<ul>
<li><a href="https://explainx.ai/blog/anthropic-rattle-verified-rust-like-language-antt-proof-checker-x86-model-research-preview-december-2026">Anthropic Rattle: Verified Rust-Like Language Explained ...</a></li>

</ul>
</details>

**Tags**: `#programming languages`, `#compilers`, `#formal verification`, `#research artifacts`, `#Anthropic`

---

<a id="item-tech-news-3"></a>
### [Blog post examines three bugs in Anthropic&\#x27;s verified Rattle parser](https://modulovalue.com/blog/bugs-in-a-verified-parser/) ⭐️ 7.0/10

A blog post reports three bugs in Anthropic&\#x27;s verified Rattle parser and argues that verification does not by itself guarantee end-to-end parser correctness. According to the analysis, correctness can still depend on trusted frontend assumptions and on the specification against which the verified component is checked. The critique is aimed at readers working on formal verification and parser correctness, not an announcement of a fix or new release.

hackernews · modulovalue · Dec 18, 23:17 · [Discussion](https://news.ycombinator.com/item?id=50958822)

**「Rattle’s trusted frontend」** Anthropic’s Rattle is a research-preview repository that combines a Rust-like verified programming language, the AnTT proof assistant, and a formal model of x86 processors running Linux. Its README states that, because the surface language does not yet have defined semantics, the frontend’s compilation of Rattle source to MIR is trusted, placing the parser and related frontend machinery outside the formally verified core.

**「Scope of Rattle’s verification guarantee」** For Rattle users, a passing verification claim should not be read as end-to-end compiler correctness: formal verification shows that the verified parser agrees with its specification, while Anthropic acknowledges that parts of the compilation process remain trusted, so developers should treat unverified frontend stages and specification assumptions as part of the trusted computing base and test them separately.

**「Community discussion」** Commenters debated where trust actually sits after verification: one argued that software specifications are far larger and more subjective than mathematical ones, making bugs in the specification itself easier, while another said that generating a specification from code or a prompt and checking against it is validation rather than verification. A commenter also pointed to Rattle&\#x27;s README, which they said states that the frontend&\#x27;s compilation to MIR is trusted and lists known frontend bugs.

<details><summary>References</summary>
<ul>
<li><a href="https://explainx.ai/blog/anthropic-rattle-verified-rust-like-language-antt-proof-checker-x86-model-research-preview-december-2026">Anthropic Rattle: Verified Rust-Like Language Explained ...</a></li>
<li><a href="https://news.ycombinator.com/item?id=50958822">Three bugs in Anthropic&#x27;s verified Rattle parser | Hacker News</a></li>
<li>Anthropic Rattle: Verified Rust-Like Language Explained | explainx.ai Blog</li>
<li>Anthropic Releases Rattle for 10x Faster Debug Builds | TMC Insight</li>

</ul>
</details>

**Tags**: `#formal verification`, `#parser bugs`, `#software correctness`, `#specification`, `#trusted computing base`

---

<a id="item-tech-news-4"></a>
### [Google Announces Gemini Helium for High-Throughput Workloads](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/) ⭐️ 7.0/10

Google announced Gemini Helium, a new Gemini model aimed at high-throughput workloads, parallel subagents, and complex multi-step tasks. Google says Helium matches Hydrogen&\#x27;s highest intelligence level under default thinking settings while producing more than 40% fewer output tokens, and estimates a 20%–30% cost reduction in medium-thinking mode on its internal real-time coding tests. Helium is priced at $1.50 per million input tokens and $7.50 per million output tokens, supports a 1-million-token context window, and is available today in the Gemini API, Google AI Studio, Google Antigravity, Gemini for enterprise, the Gemini app, and Google AI Pro and Ultra subscriptions.

hackernews · \_hmj · Dec 18, 16:33 · [Discussion](https://news.ycombinator.com/item?id=50953587)

**「Background」** Gemini Helium follows Gemini 4 Hydrogen, which became generally available on 12 November 2026 with a 1,048,576-token context window. Comparisons place Helium on the same rate card as Hydrogen, making Hydrogen the prior model against which Helium’s positioning is understood.

**「Impact」** Developers evaluating Helium for high-volume agent or coding workloads should treat its reported output-token reduction and cost savings as vendor claims from internal tests, since the announcement does not provide independent comparisons against competing providers.

**「Community Discussion」** Commenters broadly criticized Google&\#x27;s Gemini naming scheme as hard to track and compare, with some arguing that negative perceptions from Google Search and Assistant spill over onto models they consider competitive and competitively priced. One commenter reported that in its own KradleBench Minecraft multi-agent benchmark, Helium was the best-performing Google model for latency-sensitive work, while another said Gemini drafting in Gmail and Docs on a paid Workspace was disappointing.

<details><summary>References</summary>
<ul>
<li>Gemini Helium vs Gemini 4 Hydrogen: Same Rate Card</li>

</ul>
</details>

**Tags**: `#Google Gemini`, `#large language models`, `#AI model releases`, `#AI benchmarking`, `#Hacker News`

---

<a id="item-tech-news-5"></a>
### [Meta Releases Muse Glimmer 1.5, a 30B Open-Weight Model](https://dev.meta.ai/models/muse-glimmer) ⭐️ 7.0/10

Meta has released Muse Glimmer 1.5, an open-weight 30B model available on Hugging Face and an update to Muse Glimmer 1.0. A linked image-to-HTML evaluation reports a large improvement over the earlier version but still rates the output &quot;barely usable&quot; for that work, saying it captures basic structure without finesse. Community discussion otherwise highlights coding capability and benchmark comparisons with other open-weight models.

hackernews · giancarlostoro · Dec 18, 21:24 · [Discussion](https://news.ycombinator.com/item?id=50957517)

**「Background」** Meta describes Muse Glimmer 1.5 as a 30-billion-parameter dense multimodal model and its strongest local open model. It follows the earlier Muse Glimmer 1.0, which commenters in the thread describe as more useful and clever than people assumed and which serves as the comparison point for this release.

**「Impact」** For developers considering local deployment, hardware and speed are a practical trade-off: a commenter notes that Muse Glimmer 1.5 is a dense 30B model and expects it to be slower than Mistral 5 Nano on the same hardware despite comparable benchmark performance.

**「Community Discussion」** One commenter reported that Muse Glimmer 1.5 produced a better Swift solution than Qwen 4 35B on a test prompt involving custom context-menu handling, though it ran slower. Another noted that benchmark performance looks comparable to Mistral 5 Nano, while the image-to-HTML reviewer remained skeptical of its usability despite the improvement.

<details><summary>References</summary>
<ul>
<li>Muse Glimmer 1.5: Pushing the Frontier of Local Agentic Models</li>
<li>Muse Glimmer 1.5 | Meta</li>

</ul>
</details>

**Tags**: `#open-weight LLM`, `#multimodal AI`, `#model release`, `#benchmarks`

---

<a id="item-tech-news-6"></a>
### [Redis confirms compromised GitHub accounts affected package-signing key](https://knoxcall.com/blog/article/redis-github-breach-package-signing-key) ⭐️ 7.0/10

Redis has confirmed that hijacked GitHub accounts affected a package-signing key, creating a supply-chain security concern for the open-source project. The available report does not specify which key was affected, how many accounts were compromised, whether malicious packages were published, or what remediation is planned.

hackernews · MadrasThorn · Dec 18, 20:56 · [Discussion](https://news.ycombinator.com/item?id=50957204)

**「Background」** Redis confirmed the incident on December 16, 2026, according to contemporaneous reports, which said attackers used two Redis engineers&\#x27; GitHub accounts to push secret-stealing CI workflows to nine Redis repositories. Two of those workflows reached an environment tied to the packages.redis.io signing key used for Redis&\#x27;s Linux packages, according to those reports.

**「Impact」** Redis has replaced its open-source Redis signing key, created separate signing keys for APT, revoked the compromised GitHub tokens, and begun rotating the APT repository signing key. Users and build systems that verify or fetch Redis Linux packages should therefore expect changed keys and update their trusted-key configuration rather than relying on the old key.

**「Community discussion」** Commenters treated the incident as another example of CI/CD secrets being a weak point, with one calling for a second factor on sensitive read/write secrets, including package publishing, and another describing GitHub workflows and tests as a common attack vector. One user reported that a server build script failed after the project&\#x27;s public-key URL changed, while another questioned why a personal GitHub account appeared to have stronger security than corporate accounts.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html">Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack Targeting...</a></li>
<li><a href="https://robauto.ai/blog/redis-github-accounts-ci-secrets">Redis CI Compromise: Hijacked Engineer GitHub Accounts Pushed...</a></li>
<li><a href="https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html">Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack Targeting...</a></li>
<li><a href="https://tifon.dev/materia/aa06d031-97a6-49ab-818d-2085b815cc8f">Redis confirms CI/CD breach: hijacked engineer GitHub accounts...</a></li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#github`, `#redis`, `#open-source`

---

<a id="item-tech-news-7"></a>
### [GTA VI Reportedly Playable at 30 FPS on Linux](https://portwatch-vi.xyz/) ⭐️ 7.0/10

A community tracker site, portwatch-vi.xyz, linked on Hacker News, reports that GTA VI is playable at 30 FPS on Linux, with commenters saying the porting work began roughly 25 days after the game&\#x27;s executable became available. The claim comes without a technical write-up, reproducible benchmarks, or frame-time data, and the reported evidence is anecdotal rather than independently measured. The site is described as tracking an AI-assisted, collaborative porting effort rather than an official Rockstar release.

hackernews · notfried · Dec 18, 21:47 · [Discussion](https://news.ycombinator.com/item?id=50957790)

**「Background」** PortWatch VI tracks community attempts to recompile, emulate, or port the leaked Xbox Series build of GTA VI to PC. An earlier tracker entry reported that TeK&\#x27;s group had players, cars, and proximity voice chat working at 25–30 fps on a private fork of CGBJ&\#x27;s build.

**「Impact」** For Linux users evaluating the reported port, a 30 FPS figure alone does not establish stable playability: commenters note the site omits 1% low or frame-time data, so whether the experience degrades into severe stutters remains unverified. Treat the claim as anecdotal until independent benchmarks are available.

**「Community Discussion」** One commenter said they watch the game played daily and that it looks good without a single crash, while another called the effort one of the most interesting developments in collaborative AI-assisted large-scale software development and argued professional developers should not dismiss it. A different commenter pushed back that 1% lows matter more than average FPS, since a periodic drop to 5 FPS breaks immersion more than routine fluctuation between 30 and 25 FPS, and another found the LLM-generated site design grating.

<details><summary>References</summary>
<ul>
<li>PortWatch VI: Does GTA VI run on PC yet?</li>
<li>PortWatch VI: Live GTA 6 PC Port Tracker &amp; Builds</li>

</ul>
</details>

**Tags**: `#Linux gaming`, `#GTA VI`, `#AI-assisted development`, `#software porting`, `#performance metrics`

---

<a id="item-tech-news-8"></a>
### [Cockroach Labs to make new CockroachDB versions closed source](https://www.cockroachlabs.com/blog/source-code-protection/) ⭐️ 7.0/10

Cockroach Labs announced that new versions of CockroachDB will be closed source, ending source-code availability for future releases of its distributed SQL database. The supplied announcement does not specify the first affected version, a release timeline, or terms for existing users.

hackernews · aghuang · Dec 18, 20:50 · [Discussion](https://news.ycombinator.com/item?id=50957123)

**「Background」** CockroachDB has been distributed as source code under the source-available CockroachDB Software License. In September 2026, Cockroach Labs announced that future CockroachDB and Pebble development would move to private repositories, describing the change as one of source visibility rather than licensing, with pricing and existing customer rights unchanged.

**「Impact」** Teams relying on an open-source CockroachDB build cannot assume a vendor-neutral community fork will replace upstream: Oxide Computer, which has said it maintains an Apache-licensed fork for its control plane, states that the fork is not intended to be a community project and will not accept outside contributions. Those users therefore need to establish their own maintenance or commercial support path rather than assume an existing fork will serve as a shared upstream.

**「Community discussion」** Commenters focused on licensing history and maintained forks: one noted that the linked article dates from September and that CockroachDB had been source-available since 2019, with 23.1.28 as the last Business Source release and later re-licensed under Apache-2 in April 2026, while Oxide maintains a 22.1 fork and Cloudflare is reported to maintain another. Another cited a Cloudflare manager hiring for its fork, which he said supports products including Durable Objects, and a commenter argued that closed-source distribution offers weaker protection against inspection in the AI era.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cockroachlabs.com/blog/source-code-protection/">CockroachDB Moves to Private Source Code Development</a></li>
<li><a href="https://technewsreel.com/software-and-development/cockroach-labs-moves-development-to-private-repositories-to-counter-ai-threats">Cockroach Labs Moves Development to Private Repositories to ...</a></li>
<li>508 - Whither CockroachDB? | RFD | Oxide</li>
<li>Whither CockroachDB? | Lobsters</li>

</ul>
</details>

**Tags**: `#CockroachDB`, `#databases`, `#open source`, `#licensing`, `#distributed systems`

---

<a id="item-tech-news-9"></a>
### [chonk.cpp reports 107.9 tok/s for 95B Mistral on one RTX 3090](https://github.com/V3sr/chonk.cpp) ⭐️ 7.0/10

The Show HN project chonk.cpp reports 107.9 tok/s for Mistral 5 Nano \(95B\) on a single RTX 3090, an author-reported result rather than an independently verified benchmark. In a v1.1 update, the author reports that 32K-context runs with Q8\_0 and MTP-2 raised prefill from 412.51 to 1,625.37 tok/s and decode from 67.63 to 79.33 tok/s, while a 4K mixed-prose test on Q6\_K reached 1,605 tok/s prefill. Those figures use different quantization, context lengths, and prompt types, so they do not represent one apples-to-apples measurement.

hackernews · V3sr · Dec 18, 19:57 · [Discussion](https://news.ycombinator.com/item?id=50956530)

**「Background」** Mistral 5 Nano is a mixture-of-experts model with 95.2B total parameters but only 6.7B active parameters per token, making it small enough to consider serving on a single GPU. That distinction explains how a model labeled 95B can fit within the 24 GB VRAM budget of an RTX 3090.

**「Impact」** Local-inference users with 24GB-class GPUs have a concrete project to test, but throughput appears sensitive to hardware and settings: one commenter reported about 70 tok/s on an RTX 4090 after getting it running and said further tuning was likely needed.

**「Community discussion」** Commenters treated the result as promising but not settled: one reported about 70 tok/s on an RTX 4090 after initial setup, while another asked how Mistral 5 Nano compares in real use with Qwen3.8 and Inkling-2-Mini \(Q4\) within a 24GB VRAM budget. A third questioned whether a 95B model is practical on 32GB of VRAM plus 64GB of DDR5.

<details><summary>References</summary>
<ul>
<li>mistralai/NemoChonk-Nano-95B-A7B-Preview · Hugging Face</li>
<li>Mistral 5 Nano | Mistral documentation</li>

</ul>
</details>

**Tags**: `#LLM inference`, `#local AI`, `#GPU optimization`, `#open-source tool`, `#Mistral`

---

<a id="item-tech-news-10"></a>
### [OpenAI Introduces GPT-Live-1.2 With Full-Duplex Video](https://openai.com/index/introducing-gpt-live-1-2/) ⭐️ 7.0/10

OpenAI has introduced GPT-Live-1.2, a real-time voice model with full-duplex video that lets ChatGPT listen, speak, and see simultaneously. The supplied release notice does not include technical specifications, latency figures, pricing, or details on which ChatGPT platforms support the feature.

hackernews · ilkkao · Dec 18, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50953208)

**「Background」** OpenAI&\#x27;s earlier GPT-Live model was built on a full-duplex architecture that let it listen and speak at the same time, including brief acknowledgments such as &quot;mhmm&quot; during conversations. GPT-Live-1.2 extends that same full-duplex design to video, allowing the model to process speech and video while responding in real time.

**「Impact」** Developers integrating GPT-Live-1.2 through the API must send microphone audio and camera video over the same WebRTC connection and handle camera on/off changes during a conversation, making live input-state handling part of the integration. OpenAI says the model is available in both ChatGPT and the API.

**「Community Discussion」** A commenter reports connecting GPT-Live-1.2 to a PS5 MCP that feeds it a full H.264 video stream, describing it as a proper gaming companion. Another commenter, citing 18 months of testing OpenAI audio models, argues that recent live-mode versions have degraded in performance and conversational naturalness compared with an earlier, higher-latency version, while others question who the product is for.

<details><summary>References</summary>
<ul>
<li><a href="https://community.openai.com/t/introducing-gpt-live-1-2-with-full-duplex-video/1439661">Introducing GPT‑Live‑1.2 with full-duplex video</a></li>
<li><a href="https://openai.com/index/introducing-gpt-live/">Introducing GPT-Live | OpenAI</a></li>
<li><a href="https://openai.com/index/introducing-gpt-live-1-2/">Introducing GPT‑Live‑1.2 with full-duplex video - OpenAI</a></li>
<li><a href="https://developers.openai.com/api/docs/models/gpt-live-1.2">GPT-Live-1.2 Model | OpenAI API - developers.openai.com</a></li>

</ul>
</details>

**Tags**: `#multimodal AI`, `#real-time video`, `#OpenAI`, `#AI agents`, `#product launch`

---

<a id="item-tech-news-11"></a>
### [Report alleges HMRC breach affected 8.5 million without notifying victims](https://therecord.media/british-tax-agency-hacked-and-never-told-victims) ⭐️ 7.0/10

A report alleges that HMRC, the British tax agency, was hacked and that 8.5 million affected people were never told their data was stolen. The available item provides no source article text or independent confirmation, so the incident&\#x27;s scope, timing, and disclosure decision remain unverified.

hackernews · dp-hackernews · Dec 18, 18:20 · [Discussion](https://news.ycombinator.com/item?id=50955223)

**「Earlier context」** HMRC was reprimanded by the UK Information Commissioner&\#x27;s Office for breaching the GDPR over a cyberattack affecting 8.5 million people, according to contemporaneous coverage. More than two years later, reporting says HMRC still had not notified those affected and confirmed it did not plan to contact them.

**「Impact」** The 8.5 million people whose names, addresses and contact details were exposed still have not been notified, leaving them unable to connect the incident to possible targeted scams. The ICO&\#x27;s reprimand also records that HMRC knew about the Oracle WebLogic vulnerability, CVE-2017-10271, from March 2023 and accepted the risk while planning a migration, a concrete warning for public-sector operators that deferring a patch can still draw regulatory action.

**「Community discussion」** Commenters disputed characterizing the exposed data as low-sensitivity, arguing that callers&\#x27; names, addresses, and contact dates and times would be useful for scams impersonating HMRC. Another commenter pointed to the Canada Revenue Agency&\#x27;s authentication measures as a possible comparison.

<details><summary>References</summary>
<ul>
<li>HMRC reprimanded by data watchdog over cyberattack affecting 8.5m people</li>
<li>HMRC Reprimanded Over 8.5 Million Record Data Breach</li>
<li><a href="https://theartofservice.com/72-hours/incidents/gb-hmrc-ico-reprimand-weblogic-8-5m-records-2026-12">ICO reprimands HMRC over 8.5 million records stolen from…</a></li>
<li><a href="https://www.mlex.com/mlex/articles/2569212/uk-tax-authority-reprimanded-over-cyberattack-exposing-data-of-8-5-million-people">UK tax authority reprimanded over cyberattack exposing data ...</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#data-breach`, `#privacy`, `#government`, `#HMRC`

---

<a id="item-tech-news-12"></a>
### [A Critique of AI Benchmark Reliability and Evaluation Rigor](https://hamel.dev/blog/posts/benchmarks/) ⭐️ 7.0/10

A blog post critically examines why AI benchmarks can mislead and argues that reliable model evaluation requires stronger methodological rigor. Aimed at AI and machine-learning practitioners, the piece focuses on benchmark reliability and evaluation practice rather than presenting a new benchmark or model.

hackernews · matt\_d · Dec 18, 08:44 · [Discussion](https://news.ycombinator.com/item?id=50948647)

**「Why benchmark scores are used and questioned」** AI benchmarks aggregate model scores on standardized tasks, which is why practitioners often treat them as shortcuts for comparing models and choosing one. This post by Hamel Husain and Antaripa Saha examines why popular benchmarks can be misleading, flawed, or open to manipulation, with the stated guidance not to use someone else’s score to choose a model.

**「Community Discussion」** Commenters argued that benchmark scores are often poor guides to real work because frontier models vary sharply by task and AI evaluation lacks the experimental rigor of mature sciences. One commenter noted that coding benchmarks face a design trap: visible tests can be satisfied trivially, while hidden tests may measure how well a model guesses the specification and can reject otherwise correct solutions; another proposed signal-to-noise ratio as a simpler way to identify noisy benchmarks.

<details><summary>References</summary>
<ul>
<li><a href="https://hamel.dev/blog/posts/benchmarks/">Lies , Damned Lies , and AI Benchmarks – Hamel ’s Blog</a></li>
<li><a href="https://draqee.com/">Draqee — Explore the Future of Artificial Intelligence</a></li>

</ul>
</details>

**Tags**: `#AI benchmarks`, `#LLM evaluation`, `#benchmark reliability`, `#machine learning`, `#evaluation methodology`

---

<a id="item-tech-news-13"></a>
### [libjpeg-turbo maintainer raises funding and handoff questions](https://github.com/libjpeg-turbo/libjpeg-turbo/discussions/959) ⭐️ 7.0/10

The libjpeg-turbo maintainer has opened a GitHub discussion about the project&\#x27;s future, asking whether companies that benefit from the widely used JPEG codec library will fund its continued maintenance. A quoted passage from the maintainer says the companies&\#x27; answer has been that 17 years of experience with the codebase is worth nothing to them. The thread considers options including a handoff or fork, but reports no concrete technical change or resolution.

hackernews · Y-bar · Dec 18, 14:18 · [Discussion](https://news.ycombinator.com/item?id=50951802)

**「Background」** libjpeg-turbo has operated as an independent open source project supported by patronage and funded development rather than a single corporate owner; the project solicits general sponsors, paid support, targeted fixes, and smaller donations through GitHub Sponsors or PayPal. In the discussion, the maintainer frames the alternative to sustainable funding as burnout followed by competing forks, some potentially containing AI-generated code that could create legal complications for organizations and countries.

**「Impact」** For organizations that depend on libjpeg-turbo, the immediate concern is not a reported code or API change but continuity of maintenance and security response if funding or a handoff is not resolved.

**「Community discussion」** Commenters debated funding and governance models: one predicted vetted, &quot;one-way&quot; contribution policies, while another proposed a SQLite-style split with free code and paid tests or benchmarks. A commenter who says they filed a 2024 security report disputed the maintainer&\#x27;s account of security engagement, while another urged an early fork or handoff before burnout.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/libjpeg-turbo/libjpeg-turbo/discussions/959">The Future of Libjpeg-Turbo - GitHub</a></li>
<li><a href="https://libjpeg-turbo.org/About/Sponsors">libjpeg-turbo | About / Sponsors</a></li>

</ul>
</details>

**Tags**: `#open-source sustainability`, `#libjpeg-turbo`, `#maintainer burnout`, `#software supply chain`, `#community governance`

---

<a id="item-tech-news-14"></a>
### [Nvidia proposes non-US server ownership, revenue sharing with cloud providers](https://www.bloomberg.com/news/articles/2026-12-17/nvidia-proposes-new-revenue-sharing-terms-to-cloud-providers?srnd=phx-technology) ⭐️ 7.0/10

Nvidia has begun proposing pricing terms and other details to cloud providers for a new commercial model in which Nvidia retains ownership of data-center servers outside the US and shares revenue with the provider, Bloomberg reported, citing people familiar with the matter. The proposal calls for multi-year commitments to use Nvidia&\#x27;s latest Vera Rubin 200 chips, with the revenue split depending on the price the cloud provider charges customers, typically an hourly GPU rental fee. Bloomberg&\#x27;s report does not specify revenue-share percentages, contract lengths, or which providers were approached.

telegram · zaihuapd · Dec 18, 05:00

**「Background」** Nvidia&\#x27;s Vera Rubin platform is the data-center generation after Blackwell, with cloud deployments confirmed from AWS, Google Cloud, Microsoft Azure and Oracle Cloud, as well as providers including CoreWeave, Lambda, Nebius and Nscale.

<details><summary>References</summary>
<ul>
<li><a href="https://awesomeagents.ai/hardware/nvidia-rubin-r200/">NVIDIA Rubin R200 - Next-Gen AI Superchip | Awesome Agents Rack-Scale Agentic AI Supercomputer | NVIDIA Vera Rubin NVL72 NVIDIA Vera Rubin GPU Specs: HBM4, FP4 &amp; Cloud Timeline | Spheron Infrastructure for Scalable AI Reasoning | NVIDIA Vera Rubin ... Nvidia Vera Rubin Rental Prices: Compare 14 Providers Vera Rubin GPU: Cloud Pricing, Specs &amp; When to Buy | GPU Tracker NVIDIA VR200 - CUDO Compute</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#cloud computing`, `#AI infrastructure`, `#business model`, `#GPU`

---

<a id="item-tech-news-15"></a>
### [Huawei targets over 2 million AI chips in 2027 amid HBM shortage](https://www.reuters.com/world/china/huawei-targets-over-2-million-ai-chips-2027-memory-shortage-threatens-goal-2026-12-18/) ⭐️ 7.0/10

Huawei has told suppliers it aims to ship more than 2 million AI chips in 2027, roughly double this year&\#x27;s volume, Reuters reported, citing three people familiar with the matter. The figure is planning guidance rather than a firm delivery forecast; Huawei rotating chairman Xu Zhijun has said Ascend shipments exceeded 1 million in 2026. According to the sources, a shortage of high-bandwidth memory \(HBM\) could prevent Huawei from meeting the target. Huawei has asked some customers to supply their own HBM and warned that some products may use older HBM2, HBM2E, or LPDDR5 memory instead.

telegram · zaihuapd · Dec 18, 10:37

**「Background」** Huawei&\#x27;s rotating chairman Xu Zhijun previously said that shipments of the company&\#x27;s Ascend AI chips had already exceeded 1 million units in 2026, which is the baseline that the reported 2027 guidance of more than 2 million units would roughly double. High-bandwidth memory \(HBM\) is the fast memory paired with AI chips, and the reported guidance points to HBM as the main constraint: Huawei has asked some customers to supply their own HBM and warned that some products may fall back to older HBM2, HBM2E, or LPDDR5 memory.

**「Impact」** Customers planning Ascend deployments may need to procure HBM themselves or accept older memory in some products, adding procurement work and capacity-planning uncertainty.

**Tags**: `#华为`, `#AI芯片`, `#HBM内存`, `#供应链`, `#半导体`

---

<a id="item-tech-news-16"></a>
### [Nvidia Reportedly Asks Cloud Partners to Vet Downstream Chip Users](https://thenextweb.com/news/nvidia-neoclouds-export-controls-vet-downstream-customers-cnbc) ⭐️ 7.0/10

Nvidia is reportedly requiring cloud companies that rent its chips to screen downstream compute users beyond their direct customers and to report suspected export-control violations, supplying vetting records on request. The documents reportedly followed a U.S. rule effective November 19 that restricts Chinese companies’ remote access to advanced AI chips. Nvidia CEO Jensen Huang testified before the Senate on December 3 that chipmakers have little ability to know who is using their chips several layers down the supply chain.

telegram · zaihuapd · Dec 18, 14:24

**「Background」** The request follows a U.S. rule that took effect on November 19 restricting Chinese companies&\#x27; remote access to advanced AI chips, extending export-control concerns from physical shipments to rented cloud compute. At a Senate hearing on December 3, Nvidia CEO Jensen Huang said chipmakers have almost no way of knowing who is using their chips several layers downstream.

**「Impact」** Cloud providers renting Nvidia chips would need compliance procedures covering downstream users of that compute, not only their direct tenants, and would have to retain records that can be produced if Nvidia asks.

**Tags**: `#export controls`, `#Nvidia`, `#AI chips`, `#cloud computing`, `#regulation`

---