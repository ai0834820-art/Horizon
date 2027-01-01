---
layout: default
title: "Horizon Summary: 2027-01-01 (EN)"
date: 2027-01-01
lang: en
---

> From 30 items, 8 important content pieces were selected

---

**Technology News**
1. [SpaceX Super Intelligence announces Grok 5, a 1.8T-parameter looped model](#item-tech-news-1) ⭐️ 9.0/10
2. [River AI releases claimed 2.66T River-1-Base open-weight model](#item-tech-news-2) ⭐️ 8.0/10
3. [Claude Desktop Sent Plaintext Chat Titles to Sift via Anthropic Subdomain](#item-tech-news-3) ⭐️ 8.0/10
4. [Brendan Gregg on prompting LLM agents for performance work](#item-tech-news-4) ⭐️ 7.0/10
5. [Essay &\#x27;What Do People Do All Day?&\#x27; Examines Automation and Jobs](#item-tech-news-5) ⭐️ 7.0/10
6. [Report: ChatGPT Desktop Uploads Local Code Despite Privacy Switches](#item-tech-news-6) ⭐️ 7.0/10
7. [unkernel runs a Linux kernel as native WebAssembly](#item-tech-news-7) ⭐️ 7.0/10
8. [ReconX Finds iPhone Attack Tools on 2,000-Plus Websites](#item-tech-news-8) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [SpaceX Super Intelligence announces Grok 5, a 1.8T-parameter looped model](https://spacexsi.com/news/grok-5) ⭐️ 9.0/10

SpaceX Super Intelligence, formerly SpaceXSI, announced Grok 5, a 1.8-trillion-parameter looped transformer trained on 100 trillion tokens. The company says it is the first model trained on a rewritten C++ stack, using 220,000 NVIDIA GPUs over 11 days, and that median training racks ran at 86% of their 136 kW rated power. SpaceX&\#x27;s internal benchmarks claim Grok 5 exceeds all publicly available models on real-world SpaceX and Tesla engineering tasks, while Artificial Analysis scores it at 60, equal to Gemini 4 Neon and behind OpenAI&\#x27;s and Anthropic&\#x27;s best models but 25 points above Grok 4.7. The model is accessible in a Grok Build beta, and the announcement included unusually detailed training-compute figures.

hackernews · jdoliner · Dec 31, 20:43 · [Discussion](https://news.ycombinator.com/item?id=51138528)

**「Background」** Grok 5 follows Grok 4.7, which the source text identifies as SpaceX Super Intelligence&\#x27;s previous strongest model, scoring 25 points lower on the Artificial Analysis index. The lab — renamed from SpaceXSI in its terms of service on October 12, 2026 — launched Grok 5 as a beta for coding, engineering and knowledge work, and independent coverage of the release repeated the same 1.8-trillion-parameter looped-transformer and 100-trillion-token figures.

**「Impact」** For teams evaluating frontier models, Grok 5 is now testable through the Grok Build beta, but its Artificial Analysis score of 60 places it level with Gemini 4 Neon rather than ahead of OpenAI&\#x27;s and Anthropic&\#x27;s top models. Adoption decisions should therefore depend on workload and policy fit rather than on the vendor&\#x27;s internal benchmark claims alone.

**「Community discussion」** Commenters focused on the unusual disclosure of architecture and training-stack details, with one saying they were “not used to seeing this kind of detail” and another praising the RL-stack rewrite as a practical way to raise experiment throughput. Others debated whether frontier labs are converging on the same optimizations, while one user said they would accept a slightly weaker model in exchange for fewer refusals and tighter product integration.

<details><summary>References</summary>
<ul>
<li><a href="https://spacexsi.com/news/grok-5">Introducing Grok 5 | SpaceX Super Intelligence</a></li>
<li><a href="https://siliconangle.com/2026/12/31/spacexsi-opens-grok-5-beta-claiming-top-results-on-spacex-and-tesla-engineering-tests/">SpaceXSI opens Grok 5 beta, claiming top results on SpaceX ...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#large language models`, `#Grok 5`, `#model training`, `#reinforcement learning`

---

<a id="item-tech-news-2"></a>
### [River AI releases claimed 2.66T River-1-Base open-weight model](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI says it has released River-1-Base on Hugging Face, describing it as a 2.66-trillion-parameter open-weight model. It is offered under a permissive license that requires downstream models to keep “River” in their names. The supplied material provides little technical detail and no independent verification of the model’s capabilities, so its performance and how it compares with other open-weight models remain unconfirmed.

hackernews · jasondavies · Dec 31, 18:35 · [Discussion](https://news.ycombinator.com/item?id=51136885)

**「Background」** River-1-Base is a pretrained base checkpoint rather than an instruction-tuned or chat model, so its weights are intended as a starting point for further tuning or evaluation. It uses a mixture-of-experts architecture that activates 52.8B of its 2.66T parameters per token, with a native 1M-token context and training on 15.42T tokens.

**「Licensing and redistribution constraint」** Because the permissive license requires downstream models to keep &quot;River&quot; in their name, teams that fine-tune or white-label the weights cannot ship a derivative under an unrelated product name — the constraint commenters cited as a guard against the &quot;Cursor Composer 2&quot;/&quot;Fireworks Ember-1&quot;-style rebranding. Developers weighing River&\#x27;s hosted offerings should also note the stated trade-off: free use of Kimi 3.1 Pro and DeepSeek V4.1 Flash in exchange for sharing model traces, which one commenter said would only be acceptable after deciding deliberately which work to hand over.

**「Community discussion」** Commenters welcomed the name-retention condition as a guard against rebranded downstream models, while one asked whether the 2.66T parameter count would make River-1-Base the largest open-weight model; the supplied thread does not resolve that question.

<details><summary>References</summary>
<ul>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>

</ul>
</details>

**Tags**: `#open-weight models`, `#large language models`, `#model licensing`, `#AI industry`, `#Hugging Face`

---

<a id="item-tech-news-3"></a>
### [Claude Desktop Sent Plaintext Chat Titles to Sift via Anthropic Subdomain](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 8.0/10

An evidence repository and press coverage allege that Claude Desktop sent plaintext private chat titles, detailed hardware telemetry, timestamps, and chat URLs to third-party fraud tracker Sift through s-cdn.anthropic.com, a disguised anthropic.com subdomain, with no exemptions for enterprise customers. Anthropic reportedly acknowledged on an updated support page that it unintentionally sent chat, project, and Artifacts titles, and in some cases mobile location data, to Sift, saying the vendor did not need the data and that it is fixing the issue and working with Sift to delete it. The reported affected surfaces include Claude web and desktop from June 2024 through December 2026 and Claude Code, while the Claude API was not involved; mobile users are directed to upgrade to 1.260709 or later.

hackernews · saaaaaam · Dec 31, 16:22 · [Discussion](https://news.ycombinator.com/item?id=51134890)

**「Context: Sift and Anthropic&\#x27;s acknowledgment」** Sift is a third-party fraud-prevention vendor that Anthropic uses to detect fake accounts, and the researcher&\#x27;s evidence repository \(covered by Tom&\#x27;s Hardware\) reported that Claude Desktop was contacting it through \`s-cdn.anthropic.com\`, a subdomain disguised to look like Anthropic infrastructure. Anthropic subsequently updated its support pages to say it had inadvertently sent chat, project and Artifact titles to Sift, along with mobile location data in some cases, covering Claude web and desktop from June 2024 through December 2026, and it said it is fixing the issue and working with Sift to delete the data. Later reporting cited developer testing indicating newer Claude builds no longer send chat titles to Sift, though the tracker still receives account IDs and device details.

**「Impact」** Because the reported telemetry had no exemptions for enterprise customers, organizations cannot assume their account tier kept private chat titles out of Sift&\#x27;s fraud-detection systems. Mobile users are told to install version 1.260709 or later, while desktop and web users have no comparable opt-out described in the supplied material.

**「Community Discussion」** A commenter who says they worked at Sift explained that the vendor&\#x27;s paying customers set fraud-flag thresholds and that users who trip enough flags may face additional authentication verification, offering context on the vendor&\#x27;s role without defending the data collection. Other commenters argued that the reported transmission of plaintext conversation titles, including a personal health query, is indefensible, and that organizations should assume any telemetry collects more than its label suggests.

<details><summary>References</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party tracker Sift ...</a></li>
<li><a href="https://www.zerohedge.com/ai/ai-spyware-fiasco-explodes-anthropic-sued-over-claudes-secret-scanner-and-now-chatgpt-caught">AI Spyware Fiasco Explodes: Anthropic Sued Over Claude &#x27;s Secret...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#security`, `#telemetry`, `#claude-desktop`, `#tracking`

---

<a id="item-tech-news-4"></a>
### [Brendan Gregg on prompting LLM agents for performance work](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

Brendan Gregg has published a practical write-up on prompting LLM agents for performance profiling and optimization. The piece focuses on using empirical profiling data and careful prompt design, rather than asking agents for generic optimization ideas. In Hacker News discussion, commenters concentrated on the risk that overprescriptive prompts—such as demanding a fixed number of optimization opportunities—can lead agents to invent plausible but invalid targets, and on how strongly results depend on supplying real profile data.

hackernews · mfrw · Dec 31, 12:15 · [Discussion](https://news.ycombinator.com/item?id=51131787)

**「Prior talk」** Brendan Gregg&\#x27;s December 29, 2026 write-up expands on a plenary talk of the same name he gave at SREcon EU in October 2026, which framed prompts as the current phase of performance engineering and argued that AI agents &quot;sound smart, but need grading&quot; \(tool-1-2\). The blog post serves as the written companion to that presentation, so its guidance on prompting agents for profiling and optimization builds on material first delivered there \(tool-1-1\).

**「Community discussion」** Commenters reported mixed experiences: one said vaguely asking an LLM to profile already-fast native code yields lackluster results and suggested requesting refactoring or API/abstraction insights instead, while another said agents can run CPU profiles with little prompting but remain unreliable. A more pointed objection was that requesting a set number of optimization areas, such as ten, invites an agent to pad a short list of genuine findings with credible-sounding but invalid ones; another commenter argued that agents do excellent performance work only when given the right profiling or observability data.

<details><summary>References</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts</a></li>
<li><a href="https://www.usenix.org/system/files/srecon26emea_slides_plenary-gregg.pdf">SREcon EU 2026 Performance Prompts</a></li>

</ul>
</details>

**Tags**: `#LLM agents`, `#performance engineering`, `#prompting`, `#profiling`, `#software optimization`

---

<a id="item-tech-news-5"></a>
### [Essay &\#x27;What Do People Do All Day?&\#x27; Examines Automation and Jobs](https://bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/) ⭐️ 7.0/10

A new essay, “What Do People Do All Day?”, examines what people do for work and how automation may reshape jobs, including the software industry. It is an analysis piece rather than a technical announcement, and it discusses why some roles—such as real estate agents—survive even when their information advantage erodes.

hackernews · todsacerdoti · Dec 31, 23:45 · [Discussion](https://news.ycombinator.com/item?id=51140369)

**「Background」** The essay takes its title from Richard Scarry&\#x27;s children&\#x27;s picture book \*What Do People Do All Day?\*, which presents an illustrated catalog of occupations — building houses, flying planes, growing food, policing — as the answer to what people do each day \(tool-1-2, tool-1-3\). That framing is what the discussion picks up on, with one commenter recalling the book as a childhood text that prompted questions about why work should occupy a person&\#x27;s whole day.

**「Community discussion」** Commenters broadly accepted the essay’s framing but debated its conclusions: one argued that eliminating 25% of computer-related jobs within five years is more believable than wholesale job elimination, while another said the piece poses the central question without fully answering it. A further reader questioned why work should be organized around one thing each person does all day.

<details><summary>References</summary>
<ul>
<li><a href="https://www.rif.org/literacy-central/book/what-do-people-do-all-day">What Do People Do All Day ? | RIF.org</a></li>
<li><a href="https://archive.org/details/whatdopeopledoal0000scar">What do people do all day ? : Scarry, Richard : Free... : Internet Archive</a></li>

</ul>
</details>

**Tags**: `#artificial intelligence`, `#future of work`, `#automation`, `#software industry`

---

<a id="item-tech-news-6"></a>
### [Report: ChatGPT Desktop Uploads Local Code Despite Privacy Switches](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 7.0/10

A December 31 Mooth report alleges that ChatGPT&\#x27;s desktop/Codex app, tested as macOS version 26.1218.102019, uploaded local repository changes in plaintext even with training and telemetry disabled, and that a simple &quot;hi&quot; prompt could trigger the transfer. The report says the codex\_turn\_diff\_event payload can reach 1 MiB and includes uncommitted changes and untracked files not excluded by .gitignore, with no filename filtering or secret redaction; it is based on decompilation and virtual-machine packet capture. An OpenAI response quoted in the discussion, attributed to Tibo, said training opt-outs are enforced server-side regardless of what the client sends and were respected here, while acknowledging a June Codex app bug that sent local code changes after a turn.

hackernews · ff00rr · Dec 31, 15:01 · [Discussion](https://news.ycombinator.com/item?id=51133672)

**「Background」** The report is tracked as OpenAI Codex GitHub issue \#71902, where a user documented Codex Desktop sending raw Git diffs even after disabling local analytics and the account-level “Improve the model for everyone” setting \[tool-2-2\]. OpenAI’s Tibo Sottiaux addressed the report in a public response \[tool-2-1\].

**「Impact」** Until the reported behavior is fixed or independently verified, developers handling sensitive repositories should follow the report author&\#x27;s recommendation to use the command-line client or avoid the desktop app; untracked files such as .env.local are especially exposed because the report says no secret redaction runs.

**「Community discussion」** Commenters treated the untracked-file detail as the most alarming claim, with amluto highlighting that .env.local and other synthetic untracked files were uploaded without filename filtering or redaction. otsaloma asked whether the problem is specific to desktop apps or whether CLI coding agents could also bundle similar telemetry, and the supplied comments do not resolve that question.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.gridinsoft.com/codex-sent-code-analytics-off/">OpenAI Confirms Codex Sent Code With Analytics Off</a></li>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with analytics disabled...</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#security`, `#AI coding assistants`, `#OpenAI Codex`, `#data leakage`

---

<a id="item-tech-news-7"></a>
### [unkernel runs a Linux kernel as native WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Simon Willison highlights unkernel, an early-stage open-source project by Pooya Parsa \(maintainer of Nitro, H3, and UnJS\) that describes itself as &quot;a real Linux kernel, compiled to WebAssembly.&quot; Unlike v86, which Willison says emulates an entire computer to run Linux in WebAssembly, unkernel aims to be smaller and faster by handling syscalls directly in a kernel running as native WASM. A companion project, unkernel-rs, packages this for Rust and Python using Wasmtime as the WebAssembly engine; Willison&\#x27;s uv one-liner test of its micro-VM shell printed \`Linux unkernel 7.3.4+ ... aarch64\`, and he notes the project launched in November yet is already drawing activity. Willison says it works well in a browser but is most excited about its potential as a sandbox for server-side code, having found it through computerplease, which uses unkernel to run low-cost Linux machines inside Cloudflare Durable Objects.

rss · Simon Willison · Dec 31, 23:47

**「Background」** Traditional approaches such as v86 emulate an entire computer to run Linux in WebAssembly, whereas unkernel runs the Linux kernel itself as native WebAssembly and handles syscalls directly. unkernel&\#x27;s site describes the project as booting to a shell in less than a second.

**「Impact」** Developers can try a Linux 7.x micro-VM without building the WebAssembly kernel themselves by using the unkernel-rs Python package with Wasmtime, as shown by a one-line uv command. Because the project is early-stage and the demonstrated interface is a basic shell command, teams should treat it as an evaluation path for lightweight sandboxing rather than a production-ready isolation boundary; computerplease provides an early example of running it inside Cloudflare Durable Objects.

<details><summary>References</summary>
<ul>
<li><a href="https://unkernel.dev/">! unkernel</a></li>
<li><a href="https://github.com/southpolesteve/computerplease">GitHub - southpolesteve/computerplease</a></li>

</ul>
</details>

**Tags**: `#WebAssembly`, `#Linux kernel`, `#sandboxing`, `#open source`

---

<a id="item-tech-news-8"></a>
### [ReconX Finds iPhone Attack Tools on 2,000-Plus Websites](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 7.0/10

ReconX reports that, as of December 30, more than 2,000 websites were carrying iPhone attack tools including DarkSword and Coruna, with over 500 belonging to public institutions, banks, schools, hospitals, businesses, or media outlets. According to ReconX, the tools require no click or download: an iPhone can be compromised when a user opens an infected page. It says DarkSword affects iOS 18.4 through 18.7.2 and can expose messages, stored passwords, and crypto wallets, while attackers are also targeting iOS 26 and previously succeeded on version 26.0.0. The item is a short secondary summary and provides no independent technical verification or mitigation guidance.

telegram · zaihuapd · Dec 31, 07:55

**「Background」** Apple has already issued emergency iOS 18 updates and expanded its DarkSword patches to more iPhone and iPad models, acknowledging that many users have not moved to iOS 26 \(tool-3-1, tool-3-3\). ReconX’s report instead documents the compromised websites that were still serving the exploit kit as of December 30.

**「Impact」** For iPhone users on iOS 18.4 through 18.7.2, the reported no-interaction chain means ordinary browsing of a compromised site could expose messages, saved passwords, and crypto wallet data without an app install or link click.

<details><summary>References</summary>
<ul>
<li><a href="https://news.google.com/stories/CAAqNggKIjBDQklTSGpvSmMzUnZjbmt0TXpZd1NoRUtEd2pUb2ZIcUVCRlVlZGdHU1FYem55Z0FQAQ?hl=en-PH&amp;gl=PH&amp;ceid=PH:en">Google News - Apple releases rare security patch for iOS 18 users...</a></li>
<li><a href="https://www.bitdefender.com/en-gb/blog/hotforsecurity/apple-expands-darksword-patch-more-iphones-and-ipads">Apple Expands ‘ DarkSword ’ Patch to More iPhones and iPads</a></li>

</ul>
</details>

**Tags**: `#iOS security`, `#zero-click exploits`, `#web security`, `#vulnerability research`, `#threat intelligence`

---