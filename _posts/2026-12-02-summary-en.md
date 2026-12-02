---
layout: default
title: "Horizon Summary: 2026-12-02 (EN)"
date: 2026-12-02
lang: en
---

> From 38 items, 10 important content pieces were selected

---

**Technology News**
1. [NSA advises organizations to begin post-quantum migration now](#item-tech-news-1) ⭐️ 8.0/10
2. [Astral&\#x27;s ty Python type checker reaches 1.0, recommended for production](#item-tech-news-2) ⭐️ 8.0/10
3. [AT Protocol launches Spaces public beta for private, group-shared data](#item-tech-news-3) ⭐️ 8.0/10
4. [Simon Willison Argues Code-Driven AI Illustrations Beat Image Models](#item-tech-news-4) ⭐️ 7.0/10
5. [Guide to Recovering an ISP Router&\#x27;s Credentials](#item-tech-news-5) ⭐️ 7.0/10
6. [Datasette 1.0a46 adds browser-based large CSV and TSV imports](#item-tech-news-6) ⭐️ 7.0/10
7. [Amazon releases Ergo, a 1.1T-parameter open-weight MoE model on Bedrock](#item-tech-news-7) ⭐️ 7.0/10
8. [Tencent reportedly to shift up to half Nvidia budget to domestic chips](#item-tech-news-8) ⭐️ 7.0/10
9. [Microsoft flags revenue hit from nearly day-long November Outlook outage](#item-tech-news-9) ⭐️ 7.0/10
10. [CAS institute claims domestic-record 1 Tbps laser downlink](#item-tech-news-10) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [NSA advises organizations to begin post-quantum migration now](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) ⭐️ 8.0/10

The NSA has released a press release advising organizations to begin transitioning to post-quantum cryptography now to protect the nation. It is guidance rather than a new algorithm or shipped cryptographic capability, and the available account provides no technical detail. The supplied material includes no deadline, migration steps, or revised threat assessment.

hackernews · intunderflow · Dec 2, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50730738)

**「Earlier NSA guidance」** The NSA&\#x27;s Commercial National Security Algorithm Suite 2.0 already required National Security Systems to transition to post-quantum cryptography by 2035 and said software implementations should begin immediately, according to a May report on the guidance. The new advisory pushes that transition message to a broader set of organizations amid concern that adversaries could collect encrypted data now and decrypt it once quantum capabilities become available.

**「Planning and procurement consequence」** For national-security and critical-infrastructure operators, the advisory makes post-quantum migration a near-term planning and procurement task: CISA, NSA, and NIST recommend starting now with quantum-readiness roadmaps, cryptographic inventories, risk assessments, and vendor engagement because migration takes time. The immediate compatibility concern is locating and scheduling replacements for embedded or vendor-supplied cryptography before “harvest now, decrypt later” collection exposes long-lived sensitive data.

**「Community discussion」** Commenters treated the advisory as a push to prioritize PQC adoption rather than a warning that RSA or ECDSA is broken today; one quoted a separate same-day release saying recent SI advances do not present an immediate and widespread threat, and another noted the wording is “transition” and “must prioritize implementation,” not “must immediately stop” using non-PQC algorithms. Another commenter said the apparent rationale is adversaries collecting encrypted data for later decryption, while a third highlighted that CNSA 2.0 still permits AES-256, SHA-384, and SHA-512 and deprecates older algorithms.

<details><summary>References</summary>
<ul>
<li><a href="https://www.scien.cx/2026/05/10/protect-data-from-quantum-computers/">Protect Data from Quantum Computers – Sciencx</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4615285/nsa-announces-post-quantum-cryptography-measures-to-safeguard-national-security/">NSA Announces Post-Quantum Cryptography Measures to Safeguard ...</a></li>
<li><a href="https://www.cisa.gov/sites/default/files/2023-08/Quantum+Readiness_Final_CLEAR_508c+%283%29.pdf">Quantum-Readiness: Migration to Post-Quantum Cryptography - CISA</a></li>
<li><a href="https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/">NSA Advises Immediate Transition to Post-Quantum Cryptography ...</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#cybersecurity`, `#NSA`, `#cryptography policy`, `#Hacker News discussion`

---

<a id="item-tech-news-2"></a>
### [Astral&\#x27;s ty Python type checker reaches 1.0, recommended for production](https://simonwillison.net/2026/Dec/1/ty/) ⭐️ 8.0/10

Astral&\#x27;s ty, a Python type checker, has reached version 1.0, and the team now recommends it for production use. OpenAI says ty is now its default and most widely deployed type checker, covering many millions of lines of critical Python; OpenAI reports that migrating internally produced a median 24x speedup and a 73% reduction in peak memory usage — figures that come from the vendor rather than independent measurement. ty also offers built-in Django support, but only when the separate django-types package is installed.

rss · Simon Willison · Dec 1, 21:53

**「Context」** A Python type checker analyzes annotations statically, flagging mismatches without executing the code. ty is Astral&\#x27;s entry in that category, and the 1.0 label is what moves it from an early-stage tool to one the maintainers say is ready for production work. Its Django coverage depends on the separate django-types package, which supplies the stubs the checker reads.

**「Impact」** Python teams evaluating a switch to ty should note that Django projects need the django-types package installed alongside ty to get the advertised built-in Django support. The 24x speedup and 73% memory reduction are OpenAI&\#x27;s own reported migration results, so organizations should benchmark against their own codebases before assuming similar gains.

**Tags**: `#python`, `#type-checking`, `#developer-tools`, `#astral`, `#open-source`

---

<a id="item-tech-news-3"></a>
### [AT Protocol launches Spaces public beta for private, group-shared data](https://simonwillison.net/2026/Dec/1/at-protocol-spaces/) ⭐️ 8.0/10

AT Protocol has launched a public beta of Spaces, adding a way to publish private or selectively shared data on the Bluesky-backed network; until now, data published to the protocol was public and mirrored across the network. Data remains on the user&\#x27;s PDS—including the popular free bsky.social host—and is attached to a &quot;space,&quot; a group whose members are granted permission to read it. The project presents Spaces as a platform for developers to build on rather than an end-user feature.

rss · Simon Willison · Dec 1, 20:48

**「Why data location matters」** AT Protocol keeps each user&\#x27;s data on a Personal Data Server \(PDS\), with the free Bluesky-hosted bsky.social the most widely used, and until now everything published there was public and extensively mirrored across the network. Spaces leaves that data on the same PDS but attaches it to a group whose members are granted read permission, so selective sharing is a protocol-level arrangement rather than a move to separate hosting. The AT Protocol announcement describes Spaces as a platform for building applications rather than an end-user feature.

**「Impact」** Developers building on AT Protocol can now design applications with group-scoped access controls while keeping user data on the same PDS, instead of requiring everything to be public. Because the beta is a platform capability rather than an end-user feature, adoption depends on developers building applications on the Spaces model.

**「Community discussion」** A commenter reported using the earlier alpha to build small apps for a friend group and expected the community to create interoperable applications; another highlighted AT Protocol&\#x27;s visual Spaces guide. Others raised possible uses, including private repositories on Tangled and client-side encryption before storing archives on ATProto.

**Tags**: `#AT Protocol`, `#Bluesky`, `#decentralized social`, `#privacy`, `#protocol design`

---

<a id="item-tech-news-4"></a>
### [Simon Willison Argues Code-Driven AI Illustrations Beat Image Models](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 7.0/10

In a blog post, Simon Willison argues that code-driven AI illustrations—such as LLM-generated SVG or other design assets—are more practically useful than text-to-image model outputs because the results can be edited and fit business requirements. In the Hacker News thread, Willison says Anthropic has not provided a text-to-image model and is not hurt by that omission because Claude can generate visual design assets from code for business customers. The item is an opinion-driven workflow argument, not a product release or an independently measured comparison.

hackernews · gmays · Dec 2, 01:56 · [Discussion](https://news.ycombinator.com/item?id=50724017)

**「Background」** Text-to-image models such as ChatGPT Images and Google&\#x27;s Nano Banana generate raster images from a prompt, which are difficult to edit structurally after generation. The alternative discussed here has an LLM write SVG, HTML/CSS, or other code that defines the illustration, so the output can be modified, parameterized, and embedded like a normal front-end asset.

**「Practical impact」** Teams using Claude for visual assets can request SVG or other code-defined designs and then edit parameters directly, avoiding a raster-only workflow. The tradeoff is a human review step: commenters describe the output as editable but not reliably good-looking, and production work may still need a dedicated SVG pipeline or designer oversight.

**「Community Discussion」** A commenter who says he left Figma to build an image-model-based UI design tool argued that editability does not settle whether the output is actually good, and that LLMs need a verifiable target to work toward. Others reported using ChatGPT to drive Darktable and Photoshop and to generate adjustable Blender or FreeCAD code, describing those workflows as impressive or satisfying.

<details><summary>References</summary>
<ul>
<li><a href="https://www.svggenie.com/blog/create-svg-with-claude-ai">How to Create SVGs with Claude AI: Artifacts, Code, and ...</a></li>

</ul>
</details>

**Tags**: `#AI illustration`, `#code generation`, `#SVG`, `#LLM tools`, `#design workflows`

---

<a id="item-tech-news-5"></a>
### [Guide to Recovering an ISP Router&\#x27;s Credentials](https://xetera.dev/article/finding-your-isp-routers-credentials) ⭐️ 7.0/10

A practitioner write-up walks through recovering the login credentials on an ISP-provided router, aimed at networking and embedded-security readers who want administrative access to hardware they did not choose. The article is a hands-on tutorial rather than a product or policy announcement, and the available material does not specify which router models, firmware versions, or extraction methods it covers. Reader interest centers on the broader goal of replacing or bypassing ISP equipment, not on a new tool release.

hackernews · 8organicbits · Dec 2, 00:08 · [Discussion](https://news.ycombinator.com/item?id=50723105)

**「Background」** ISP-supplied routers commonly authenticate over PPPoE, keeping the ISP username and password inside the router rather than exposing them in the normal admin UI. The guide&\#x27;s method is to stand up a fake PPPoE server and capture the PAP authentication handshake in Wireshark; it also notes that some ISP firmware hides settings such as custom DNS.

**「Impact」** The practical stake for readers is control of their own network edge: commenters describe needing credentials or certificates held inside ISP gear — including an 802.1x certificate pulled from a Pace 8256AC supplied by AT&amp;T — before a third-party router could authenticate on the provider&\#x27;s network. Anyone following the same path should expect the work to vary by ISP and device, since the authentication material is device- and provider-specific.

**「Community Discussion」** Commenters traded related experiences rather than evaluating the article itself: one recalled inspecting unencrypted DOCSIS neighborhood traffic in the pre-TLS era, another described disassembling Pace 8256AC firmware to recover a malformed 802.1x certificate, and a third pointed to programmable ONT sticks that plug into a router&\#x27;s SFP+ port. Others noted that some ISPs actively encourage customer-owned routers, and that Fritzbox devices include a built-in packet capture feature that can help with this kind of recovery.

<details><summary>References</summary>
<ul>
<li><a href="https://xetera.dev/article/finding-your-isp-routers-credentials">How to find your ISP username and password (PPPoE) | Xetera</a></li>
<li><a href="https://daily.dev/posts/finding-your-isp-router-s-credentials-jf8xsdmgf">Finding your ISP router&#x27;s credentials - daily.dev</a></li>

</ul>
</details>

**Tags**: `#router security`, `#firmware analysis`, `#ISP hardware`, `#networking`, `#embedded systems`

---

<a id="item-tech-news-6"></a>
### [Datasette 1.0a46 adds browser-based large CSV and TSV imports](https://simonwillison.net/2026/Dec/1/large-csv-imports-in-datasette-datasette-advent-day-1/) ⭐️ 7.0/10

Datasette 1.0a46, an alpha release, adds large CSV and TSV imports through the browser upload tool. Files of any size are streamed and parsed in the browser, then sent to the Datasette insert API in batches. Simon Willison demonstrated the feature by importing 26,000 rows of iNaturalist observation data in a few seconds, then showed faceting and a new interface for selecting and reordering table columns.

rss · Simon Willison · Dec 1, 23:59

**「Context」** Datasette 1.0a46 is an alpha pre-release of Willison&\#x27;s open-source data tool, and the changelog entry for this import feature is dated the same day as the demo. Willison says the project accumulated many new features over the past year that he hadn&\#x27;t explained well, so he is publishing a short video each day through Christmas in an advent-calendar format to document them one at a time.

**「Impact」** For Datasette users running 1.0a46, large CSV and TSV files can be imported from the browser without manually splitting them first; the browser handles streaming and parsing, while the insert API receives batched writes. The feature is still part of an alpha release.

**Tags**: `#Datasette`, `#CSV import`, `#open source`, `#data tooling`, `#browser streaming`

---

<a id="item-tech-news-7"></a>
### [Amazon releases Ergo, a 1.1T-parameter open-weight MoE model on Bedrock](https://pasqualepillitteri.it/en/news/38315/amazon-launches-ergo-open-weights-model-1-1-trillion-parameters) ⭐️ 7.0/10

Amazon announced Ergo on December 1 at re:Invent, its first self-developed open-weight model: a 1.1-trillion-parameter mixture-of-experts model that activates 55 billion parameters per token and is already available on Amazon Bedrock at $1 per million input tokens and $3 per million output tokens. Amazon claims Ergo ranks first or second among open-weight models on its benchmarks, trailing only Moonshot&\#x27;s Kimi and still behind OpenAI&\#x27;s and Anthropic&\#x27;s closed models, while running code at one-tenth the cost of Claude Opus 5.5 and 10% less than Kimi K3.1 Pro. Outlets cited in the post frame the release as a US-based alternative to Chinese open models as Washington considers restrictions on them. These figures come from a brief aggregator post citing third-party reports rather than Amazon&\#x27;s own documentation, so the parameter, pricing, and benchmark claims remain unverified.

telegram · zaihuapd · Dec 2, 02:00

**「Background」** Open weights mean customers can fine-tune and modify the model and run it on their own hardware as well as through a hosted service; Amazon is offering Ergo on Bedrock under that model.

**「What it means for builders」** Teams currently routing coding or agent workloads to a Chinese open-weight model&\#x27;s API get a US-hosted substitute on Bedrock at $1 per million input tokens and $3 per million output tokens, which Amazon says is about 10% cheaper than Kimi K3.1 Pro and one-tenth the coding cost of Claude Opus 5.5 — a relevant hedge while Washington weighs restrictions on Chinese open-weight models. Because Ergo is delivered through Bedrock rather than as downloadable weights in practice, the comparison that matters is against hosted APIs, not self-hosted inference, and its first-or-second-place open-weight ranking is a vendor claim that has not been independently verified.

<details><summary>References</summary>
<ul>
<li><a href="https://www.testingcatalog.com/amazon-releases-ergo-open-weights-model-for-coding-agents/">Amazon releases Ergo open - weights model for coding agents</a></li>
<li><a href="https://www.ycroaster.com/blog/us-restrict-chinese-open-weight-ai-yc-f26-kimi-qwen-platform-risk">Washington May Restrict Chinese Open - Weight AI ... | YC Roaster Blog</a></li>

</ul>
</details>

**Tags**: `#Amazon`, `#open-weight models`, `#MoE`, `#Amazon Bedrock`, `#AI model pricing`

---

<a id="item-tech-news-8"></a>
### [Tencent reportedly to shift up to half Nvidia budget to domestic chips](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/) ⭐️ 7.0/10

Reuters reported that Tencent plans to move up to half of the at least RMB 30 billion it had earmarked for Nvidia chip purchases in 2027 to domestic suppliers, with Alibaba and ByteDance making similar reallocations. Tencent is said to increase purchases from Huawei and Enflame; Alibaba is adding self-developed Pingtouge chips, while ByteDance is expanding in-house work while continuing to buy from Huawei and Cambricon. The reported shift follows tighter US restrictions on renting high-end compute in overseas data centers, and domestic capacity is unlikely to meet demand near term because of advanced-node foundry limits and constrained domestic expansion; Tencent&\#x27;s total 2027 spending is expected to fall, and Alibaba may lower a 20 GW long-term data-center target.

telegram · zaihuapd · Dec 2, 05:34

**「Background」** The budget shift follows U.S. efforts to close a workaround in which Chinese AI companies rented advanced Nvidia compute through data centers outside China. In November 2026, reports said the Commerce Department was preparing to finalize a rule restricting such remote access, and that tighter curbs were already affecting Chinese AI developers.

**「Capacity, not budget, is the binding constraint」** For Tencent, Alibaba and ByteDance, moving budget to Huawei, Cambricon, Enflame and in-house silicon does not secure equivalent compute, because domestic output is capped by advanced-node foundry supply: Huawei alone has taken roughly 43% of SMIC&\#x27;s advanced-process wafers, with other GPU vendors queued behind it \(tool-3-3\). Cambricon&\#x27;s reported target of about 500,000 AI accelerators in 2026 shows domestic supply is ramping but still small relative to the volumes the three cloud providers were buying from Nvidia \(tool-3-1\). Buyers planning 2027 clusters should therefore expect domestic chips to be obtained through foundry and vendor allocation rather than open purchase, and should size training and inference plans against those constrained volumes.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/11/30/us-chip-curbs-china-ai-models.html">U.S. chip curbs could widen China AI model gap - CNBC</a></li>
<li><a href="https://www.forbes.com/sites/jonmarkman/2026/11/12/chinese-ai-firms-rush-to-rent-nvidia-chips-abroad-before-a-new-us-rule/">Chinese AI Firms Rush To Rent Nvidia Chips Abroad Before A ...</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/semiconductors/cambricon-targets-500000-ai-chips-in-2026-as-china-accelerates-domestic-hardware-push">Cambricon targets 500,000 AI chips in 2026 as China accelerates...</a></li>
<li><a href="https://eu.36kr.com/en/p/4003692000104585">Four Key Development Paths for Domestic GPUs: Comprehensive...</a></li>

</ul>
</details>

**Tags**: `#NVIDIA`, `#China chips`, `#AI compute`, `#semiconductor supply chain`, `#export controls`

---

<a id="item-tech-news-9"></a>
### [Microsoft flags revenue hit from nearly day-long November Outlook outage](https://www.cnbc.com/2026/12/01/microsoft-outlook-outage-revenue-impact.html) ⭐️ 7.0/10

Microsoft&\#x27;s commercial business CEO said on Dec. 1 that a nearly day-long Outlook outage in November may reduce year-over-year revenue growth for Microsoft 365 commercial cloud by 1 to 2 percentage points. CNBC estimated the impact at nearly $500 million, while Microsoft shares fell 2% that day. The executive said users in Europe and Asia were affected more heavily and that Microsoft will bear the corresponding cost under its service-level agreements.

telegram · zaihuapd · Dec 2, 07:30

**「Why an outage shows up in revenue growth」** Microsoft 365 commercial cloud is Microsoft&\#x27;s subscription bundle of Office applications and cloud services, and its year-over-year growth rate is a figure the company reports each quarter, so a service disruption can register in that metric rather than only in support costs. Under service-level agreements, customers typically receive credits when uptime targets are missed, which is the mechanism behind Aaltof&\#x27;s statement that Microsoft will bear the corresponding cost per its SLA.

**「Customer credits and continuity」** Affected Microsoft 365 customers, especially in Europe and Asia, face the practical task of claiming service-level credits; Microsoft said it will bear the SLA cost, and Newsmax reported that the nearly $500 million figure reflects customer credits. The disruption was not limited to Outlook—Wikipedia lists Teams and Copilot among the Microsoft 365 services affected from November 12 to 14—so organizations should check whether other workloads were disrupted when assessing credits and continuity plans.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2026_Microsoft_outage">2026 Microsoft outage - Wikipedia</a></li>
<li><a href="https://www.newsmax.com/us/microsoft-outlook-tech-outage/2026/12/02/id/1278179/">Microsoft: Outlook Outage May Cost Nearly $500 Million - Newsmax</a></li>

</ul>
</details>

**Tags**: `#Microsoft`, `#Outlook outage`, `#cloud reliability`, `#SLA`, `#business impact`

---

<a id="item-tech-news-10"></a>
### [CAS institute claims domestic-record 1 Tbps laser downlink](https://www.ithome.com/1/035/627.htm) ⭐️ 7.0/10

The Chinese Academy of Sciences&\#x27; Aerospace Information Research Institute, working with several partners, reported a 1 Tbps laser-communication downlink at the Miyun station of China&\#x27;s remote-sensing satellite ground station, calling it a domestic speed record. The experiment achieved hour-level stable zero-error transmission with efficiency above 95% despite strong atmospheric turbulence, according to the source. The team says the approach could support Tbps-class links for remote-sensing satellites and 6G satellite networks; the report describes an experiment, not an operational service.

telegram · zaihuapd · Dec 2, 10:40

**「Why laser links are hard」** Laser communication sends data on a narrow optical beam rather than radio waves, which allows much higher capacity but makes the link sensitive to precise pointing and atmospheric turbulence. In free-space links, turbulence can cause intensity fluctuations and errors, so stable operation over time is a separate challenge from achieving a peak data rate.

**「Impact」** The reported link gives remote-sensing and 6G satellite planners a domestic Tbps-class reference point, but because it was conducted at a fixed ground station, it does not yet show that an orbiting satellite can deliver that rate to users.

**Tags**: `#laser communication`, `#satellite networks`, `#6G`, `#wireless communications`, `#China research`

---