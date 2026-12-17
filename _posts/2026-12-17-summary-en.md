---
layout: default
title: "Horizon Summary: 2026-12-17 (EN)"
date: 2026-12-17
lang: en
---

> From 37 items, 10 important content pieces were selected

---

**Technology News**
1. [iOS camera-permission bypass let apps access camera after “Don’t Allow”](#item-tech-news-1) ⭐️ 8.0/10
2. [Four US States Sue AI Companies Over Safety Oversight](#item-tech-news-2) ⭐️ 8.0/10
3. [Oracle Patches 24-Year-Old XML DB Flaw Enabling Unauthenticated RCE](#item-tech-news-3) ⭐️ 8.0/10
4. [Chinese Teams Report 270 K Superconductivity in La-Sc-H Hydrides](#item-tech-news-4) ⭐️ 8.0/10
5. [Canada passes Bill C-22; Windscribe says it will leave the country](#item-tech-news-5) ⭐️ 7.0/10
6. [Redis confirms breach: backups from 26 customer databases taken](#item-tech-news-6) ⭐️ 7.0/10
7. [Google Unveils Gemini Titanium, a Gated Cyber-Defense Model](#item-tech-news-7) ⭐️ 7.0/10
8. [Fast.ai essay argues AI tools neglect problem-finding research](#item-tech-news-8) ⭐️ 7.0/10
9. [Google announces Gemini Live 1 and Gemini Live Duplex 1](#item-tech-news-9) ⭐️ 7.0/10
10. [Opensky draws attention as open-source alternative to OpenAI Skydive](#item-tech-news-10) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [iOS camera-permission bypass let apps access camera after “Don’t Allow”](https://dbg.re/posts/cve-2026-86990-cmcapture-camera-permission-bypass/) ⭐️ 8.0/10

A disclosed iOS camera-permission bypass, CVE-2026-86990, reportedly let an app access the camera even after the user tapped “Don’t Allow.” The report says Apple fixed the flaw in October 2026 updates; a community comment lists iOS and iPadOS 27.2, 26.7.2 and 18.7.11, macOS 27.2 and 26.7.2, and visionOS 27.2. The available material does not describe the exploit mechanism or severity.

hackernews · MrFinch · Dec 16, 19:19 · [Discussion](https://news.ycombinator.com/item?id=50924548)

**「Background」** iOS and iPadOS normally gate camera access behind a user permission prompt, with apps relying on system frameworks such as CoreMedia to capture video. Apple&\#x27;s CVE-2026-86990 advisory describes a flaw in CoreMedia that allowed a malicious app to access the camera without user permission, which the company addressed by improving access restrictions.

**「Remediation and remaining exposure」** Any device still running a build older than the fixes remains exposed, so the practical action is to install them: the patch list cited in the article, per commenter jrmg, covers iOS and iPadOS 27.2, 26.7.2 and 18.7.11, macOS 27.2 and 26.7.2, and visionOS 27.2. Apple&\#x27;s advisory describes the impact as a malicious app accessing the camera without user permission on iOS, iPadOS, macOS and visionOS, while EveryCVE rates it medium severity \(CVSS 5.1\) and lists no public exploit code.

**「Community discussion」** A commenter who says they worked on Apple’s FaceTime team argues that the green camera indicator was controlled by the privileged process using the camera, so processes at that access level could use the camera regardless; another commenter calls it surprising that Apple’s secure-exclaves post indicates hardware enforcement only on the iPhone 18 and Duo. A separate commenter notes that the exact fixed OS versions should have been stated up front in the article.

<details><summary>References</summary>
<ul>
<li><a href="https://vulmon.com/vulnerabilitydetails?qid=CVE-2026-86990">CVE - 2026 - 86990 - Malicious App May Access Camera Without</a></li>
<li><a href="https://vulners.com/cve/CVE-2026-86990">CVE - 2026 - 86990 - vulnerability database | Vulners.com</a></li>
<li><a href="https://vulners.com/cve/CVE-2026-86990">CVE - 2026 - 86990 - vulnerability database | Vulners.com</a></li>
<li><a href="https://everycve.com/CVE-2026-86990">CVE - 2026 - 86990 : An access issue was addressed with improved...</a></li>

</ul>
</details>

**Tags**: `#iOS security`, `#privacy`, `#permission bypass`, `#CVE`, `#mobile OS`

---

<a id="item-tech-news-2"></a>
### [Four US States Sue AI Companies Over Safety Oversight](https://www.cnbc.com/2026/12/16/four-states-sue-anthropic-openai-meta-spacex-over-safety-concerns.html) ⭐️ 8.0/10

Attorneys general from Rhode Island, Kentucky, New Mexico, and New Hampshire have sued Anthropic, OpenAI, Meta, SpaceX, Alphabet, Alibaba, DeepSeek, Moonshot AI, and Zhipu in federal court in Rhode Island, CNBC reported. The suit accuses the companies of racing to develop more advanced models without properly addressing existing safety problems, and asks the court to impose independent safety oversight, hold the companies liable for model-caused harm, and protect whistleblowers. The states also sought a preliminary injunction barring the US companies from training or releasing frontier models until they demonstrate that their systems are safe enough; no ruling is reported.

telegram · zaihuapd · Dec 16, 15:33

**「Background」** A preliminary injunction is an interim court order that can freeze challenged conduct while a lawsuit proceeds; here, the states seek that remedy to block frontier-model training or release before a final ruling on liability. The requested independent safety oversight, liability findings, and whistleblower protections would be separate rulings or remedies in the same case.

**「Impact」** If granted, the requested injunction would pause frontier-model training and release at the named US companies pending a safety showing, directly constraining their model-development schedules; the filing itself does not impose that pause.

**Tags**: `#AI regulation`, `#AI safety`, `#litigation`, `#frontier models`, `#industry news`

---

<a id="item-tech-news-3"></a>
### [Oracle Patches 24-Year-Old XML DB Flaw Enabling Unauthenticated RCE](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html) ⭐️ 8.0/10

Oracle&\#x27;s December Critical Patch Update fixes CVE-2026-127507, a 24-year-old XML DB flaw dubbed Oracle24Shell that lets unauthenticated attackers execute operating-system commands against affected databases with a CVSS score of 9.8. The bug is an integer underflow leading to an out-of-bounds write when parsing HTTP authentication headers, and it can be triggered through the database listener on default port 1521 without leaving normal failed-login audit records. Oracle lists 19.3–19.32, 21.3–21.24, and 23.4.0–23.26.3 \(including Free\) as affected, directing 19c and 23ai users to 19.33 and 23.26.4 or later and 21c users to the December patch. No confirmed in-the-wild exploitation has been reported, but technical analysis and third-party exploit code are circulating; unsupported releases such as 9.2 and 10.2 share the underlying flaw and require upgrading or restricting network access because no official patches will be issued.

telegram · zaihuapd · Dec 16, 16:25

**「Background」** Oracle XML DB is the Oracle Database Server component involved in XML and HTTP-based access; this flaw is an integer-underflow, out-of-bounds write triggered while parsing HTTP authentication headers. The report says the defect has existed for roughly 24 years, and a GitHub proof-of-concept is explicitly labeled for Oracle Database Free 23.26.3 on x86-64 Linux and for authorized testing only.

**「Impact」** Administrators running Oracle Database 19c, 21c or 23ai must upgrade to 19.33, 23.26.4 or later \(or apply the December patch for 21c\), because the flaw is reachable through the default 1521 database listener without authentication. Organizations still on unsupported releases such as 9.2 and 10.2 have no regular patch path and must either migrate or tightly restrict network access to the listener, which should not be exposed to the internet in any case.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/dinosn/CVE-2026-127507">GitHub - dinosn/ CVE - 2026 - 127507 : CVE - 2026 - 127507 Oracle 24 Shell ...</a></li>
<li><a href="https://adminkit.net/guides/is-port-1521-oracle-exposed/">Is Port 1521 (Oracle) Exposed? | AdminKit</a></li>
<li><a href="https://exposeguard.com/ports/1521-oracle">Port 1521 (Oracle): Is It Safe to Expose? | ExposeGuard</a></li>

</ul>
</details>

**Tags**: `#security vulnerability`, `#Oracle Database`, `#remote code execution`, `#CVE`, `#patch management`

---

<a id="item-tech-news-4"></a>
### [Chinese Teams Report 270 K Superconductivity in La-Sc-H Hydrides](https://www.xinhuanet.com/20261217/2eee38d54bd64f7abce21375099ad03b/c.html?hl=zh-CN) ⭐️ 8.0/10

Two Jilin University physics teams led by Liu Guangtao and Huang Xiaoli independently observed superconducting transitions at 270 K or above in hydrogen-rich La-Sc-H compounds under high pressure, setting a new record, and both papers were published simultaneously in Nature. Liu&\#x27;s team prepared the cage-structured hydride LaSc₂H₂₄ and said it reproduced transitions above 270 K in more than ten samples, building on a design concept from Ma Yanming and a theoretical prediction by Han Yu. Huang&\#x27;s team confirmed a 270 K-or-above transition in a cubic La-Sc-H system and used hydrogen-deuterium isotope substitution, which lowered the transition temperature by about 72 K, as evidence that hydrogen-atom vibrations play a key role.

telegram · zaihuapd · Dec 17, 00:46

**「背景」** 笼型富氢化合物被认为是实现室温超导的主要候选体系之一，但通常需要在高压下才能稳定存在。据吉林大学 2026 年 7 月发布的成果介绍，该校团队此前已通过理论计算预测出 LaSc₂H₂₄，并开展了高压实验；此次两项研究进一步在该类 La–Sc–H 体系中独立观测到 270 K 及以上的超导转变。

**「Impact」** These are laboratory results obtained under high pressure, so they do not demonstrate ambient-pressure or device-ready superconductivity. The isotope result does provide researchers with a concrete check on hydrogen-vibration behavior when screening related hydrides for higher transition temperatures.

<details><summary>References</summary>
<ul>
<li><a href="https://phy.jlu.edu.cn/info/1017/7118.htm">JACS | 刘寒雨、钟鑫、刘广韬在高压强下La-Sc-H三元氢基超导体研究取...</a></li>

</ul>
</details>

**Tags**: `#superconductivity`, `#materials science`, `#high-pressure physics`, `#hydrogen-rich compounds`, `#Nature`

---

<a id="item-tech-news-5"></a>
### [Canada passes Bill C-22; Windscribe says it will leave the country](https://news.ycombinator.com/item?id=50927980) ⭐️ 7.0/10

A Hacker News post citing the Canadian Civil Liberties Association reports that Canada has passed Bill C-22, which would allow the government to secretly order digital services to build lawful-access surveillance capabilities without judicial authorization. According to the CCLA, such orders could compel companies to track users&\#x27; locations, contacts, and app usage and retain that data for up to 6 months; the post says all opposition parties voted against the bill. Canadian VPN provider Windscribe responded by announcing that it will not comply and is pulling out of Canada. These details come from the CCLA and Windscribe as relayed in the submission, and have not been independently verified here.

hackernews · slopinthebag · Dec 16, 23:44

**「Background」** Bill C-22, the Lawful Access Act, had already passed the House of Commons and was before the Senate at an earlier stage, with the Canadian Civil Liberties Association urging Canadians to petition senators to reject it. The bill was written to apply to digital service providers with subscribers in Canada regardless of the company&\#x27;s country of origin, and Windscribe and Signal had previously threatened to move operations out of Canada if it passed as written.

**「Impact」** Digital-service providers operating in Canada face orders, imposable in secret and without judicial authorization, to build interception capabilities and retain location, contact, and app-usage data for up to six months — and Windscribe&\#x27;s announced exit shows firms may leave the market rather than comply, cutting Canadian users off from services they rely on. Engineering and security teams should also treat mandated lawful-access access as a standing attack surface: the CALEA wiretap systems U.S. carriers were required to build were reportedly among the entry points Salt Typhoon used against AT&amp;T, Verizon, and Lumen.

**「Community discussion」** Windscribe founder Yegor wrote in the comments that C-22 was tabled in March and moved through the House and Senate with little media or public attention, urging readers to follow legislation early. Commenters also argued that mandated access creates an attack surface, citing reports that Salt Typhoon breached AT&amp;T and Verizon through CALEA wiretap systems, and predicted Charter Section 8 challenges to the bill&\#x27;s worst provisions; one user said they contacted their MP without a response and worried about losing access to Signal if it pulled out of Canada.

<details><summary>References</summary>
<ul>
<li><a href="https://id-times.com/news/canadians-are-running-out-of-time-to-oppose-bill-c-22/">Canadians Are Running Out Of Time To Oppose Bill C - 22 - ID Times</a></li>
<li><a href="https://betakit.com/tailscale-windscribe-co-sign-open-letter-asking-feds-to-further-amend-bill-c-22/">Tailscale, Windscribe co-sign open letter asking feds to... | BetaKit</a></li>
<li><a href="https://nmfta.org/news/salt-typhoon-exploits-isps-achilles-heel/">Salt Typhoon Exploits ISP’s Achille’s Heel - NMFTA</a></li>
<li><a href="https://raisedtowalk.org/episode/ministry-wiretap-calea-dark-mark/">The Ministry Wiretap : CALEA Explained: The... | Raised to Walk</a></li>
<li><a href="https://shattered.io/fbi-dcnet-salt-typhoon-wiretap-breach-2026/">Salt Typhoon Stole 18 Months of FBI Wiretap Data [2026]</a></li>

</ul>
</details>

**Tags**: `#privacy`, `#surveillance`, `#technology policy`, `#cybersecurity`, `#Canada`

---

<a id="item-tech-news-6"></a>
### [Redis confirms breach: backups from 26 customer databases taken](https://redis.io/blog/security-incident-redis-development-systems-122026/) ⭐️ 7.0/10

Redis confirmed that 8.4 MB of backups from 26 customer databases were taken in a security incident. The disclosed scope is limited to those 26 databases, but the supplied material does not identify the affected customers or explain how the data was accessed. The incident affects organizations relying on Redis for customer database backups.

hackernews · wondersky · Dec 16, 18:45 · [Discussion](https://news.ycombinator.com/item?id=50923985)

**「Background」** Redis&\#x27;s disclosure follows a December 14 compromise of its development systems, during which attackers hijacked two Redis engineers&\#x27; GitHub accounts and used a stolen access key. The affected backups came from 26 entry-level databases purchased through third-party services, and Redis said it was rotating its APT signing key.

**「Impact」** The 26 affected customers should treat the contents of the taken backups as potentially exposed and determine whether those backups included credentials or other sensitive data that would need rotation. Because backups can contain complete database contents, verifying what was stored in the affected backups is the practical next step.

**「Community discussion」** One commenter argued that access keys need a data-volume permission—limiting how much data a token can read, alongside read/write and expiry limits—so narrow fetch tasks cannot pull entire histories. Another praised the clarity of the disclosure and urged HashiCorp/IBM to match it.

<details><summary>References</summary>
<ul>
<li><a href="https://redis.io/blog/security-incident-redis-development-systems-122026/">Security Incident: Redis development systems | Redis</a></li>
<li><a href="https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html">Two Redis Engineers&#x27; GitHub Accounts Hijacked in Attack ...</a></li>
<li><a href="https://vinish.dev/redis-security-incident-github-tokens-26-backups-apt-key">Redis Security Incident: Stolen GitHub Tokens, 26 Exposed ...</a></li>

</ul>
</details>

**Tags**: `#security incident`, `#Redis`, `#data breach`, `#cloud security`, `#access control`

---

<a id="item-tech-news-7"></a>
### [Google Unveils Gemini Titanium, a Gated Cyber-Defense Model](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/) ⭐️ 7.0/10

Google has announced Gemini Titanium, which it presents as a frontier AI model specialized for cyber defense and available only through gated access. The available material for this item is limited to the announcement&\#x27;s title and URL, so the specific capabilities Google claims, who qualifies for access, and in what markets the model is offered cannot be confirmed here. No benchmarks, architecture details, pricing, or independent evaluation were provided.

hackernews · acossta · Dec 16, 16:03 · [Discussion](https://news.ycombinator.com/item?id=50921547)

**「Background」** Google introduced Gemini Titanium as its first dedicated frontier cybersecurity model, aimed at vulnerability discovery, patching, and red teaming; Google says researchers used it to help uncover zero-day vulnerabilities in critical systems. Access is limited to a small group of partners, and Google plans to offer the model&\#x27;s capabilities to customers through the cybersecurity firm it acquired.

**「Access and capability limits」** Security teams that want to use Gemini Titanium for vulnerability discovery, patching, or red teaming will have to go through Google&\#x27;s gated access process, and Hacker News commenters argued that application and vetting requirements favor large, established organizations over smaller startups. Prospective users should also confirm which tasks are permitted, since commenters said the restrictions appear stricter for reverse engineering than for penetration testing, even though defenders rely on reverse engineering to decode malicious code.

**「Community discussion」** Commenters questioned why Google appears to treat reverse engineering as more dangerous than penetration testing, with one arguing that rapidly decoding malicious scripts and executables is a core defensive need models handle well. Others raised concern that gated access and vetting requirements make such cyber-focused models practical mainly for large enterprises or government agencies, leaving small startups and individual developers unsure how to use them.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>
<li><a href="https://www.cnbc.com/2026/12/16/google-gemini-titanium-cybersecurity-ai-wiz.html">Google unveils Gemini Titanium cybersecurity AI model - CNBC</a></li>
<li><a href="https://techcrunch.com/2026/12/16/google-launches-titanium-its-first-dedicated-frontier-cyber-model/">Google launches Titanium, its first dedicated frontier cyber ...</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/">Introducing Gemini Titanium for frontier cyber defense</a></li>

</ul>
</details>

**Tags**: `#AI models`, `#cybersecurity`, `#Google Gemini`, `#AI safety gating`, `#frontier AI`

---

<a id="item-tech-news-8"></a>
### [Fast.ai essay argues AI tools neglect problem-finding research](https://www.fast.ai/posts/2026-12-09-problem-finding/) ⭐️ 7.0/10

A fast.ai essay contends that how AI models are trained and used today undervalues iterative problem identification, the exploratory stage that decades of research on effective problem solving treats as central. The argument is that current models are built to take a well-defined problem with clear constraints and output a solution, and are good at producing solutions to difficult software problems even from limited initial direction — an orientation that rewards answering over finding the right question. The piece is an opinion essay drawing on existing research rather than a new technical result or product announcement, so its claims about AI&\#x27;s limitations are argued rather than measured.

hackernews · eigenBasis · Dec 16, 16:23 · [Discussion](https://news.ycombinator.com/item?id=50921804)

**「Background」** Research on human problem solving has long separated “problem finding”—exploring and reframing what question to pursue—from solving a problem once its constraints are set, and the essay draws on findings from biology, art and industrial design. Current LLM workflows generally begin with a user-supplied task, leaving that exploratory stage largely dependent on human judgment.

**「Impact」** For engineers and students who lean on AI assistants, the essay&\#x27;s framing implies that problem exploration should stay with the human rather than be delegated: if the model is aimed at well-specified tasks, the work of deciding what the task is and whether it is the right one still has to happen before prompting. That is an argument drawn from the essay and cited research, not an experimental finding.

**「Community discussion」** Commenters pushed back on the framing more than the substance: one argued the title is backwards, because the essay claims these research-backed practices expose a flaw in how AI is built, not that AI discredits them, proposing the idea that AI neglects decades of research instead. Another argued that AI remains a strong partner for problem identification as long as the person accepts that identifying the right problem is still their job, and a quoted study of students sketching arrangements from 27 objects was cited to illustrate how much time real problem exploration takes — some spent up to 50 minutes of a one-hour exercise.

<details><summary>References</summary>
<ul>
<li><a href="https://www.fast.ai/posts/2026-12-09-problem-finding/">AI Undermines Decades of Research on Effective Problem Solving ...</a></li>

</ul>
</details>

**Tags**: `#AI`, `#LLMs`, `#problem solving`, `#software engineering`, `#education`

---

<a id="item-tech-news-9"></a>
### [Google announces Gemini Live 1 and Gemini Live Duplex 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/) ⭐️ 7.0/10

Google announced two real-time voice models: Gemini Live 1 \(gemini-live-1\) for production voice agents in Google AI Studio and the Gemini API, and Gemini Live Duplex 1 \(gemini-live-duplex-1\) for interactive live voice and screen-sharing experiences. Duplex 1 can be tried in Google AI Studio and built on over WebRTC and WebSocket through the Live Interactions API, with asynchronous tool calling and Google Search grounding. The supplied material describes buildable APIs but includes no independent technical evaluation.

hackernews · acossta · Dec 16, 20:07 · [Discussion](https://news.ycombinator.com/item?id=50925298)

**「Background」** Google&\#x27;s earlier Gemini Live API already provided low-latency bidirectional voice and video interactions with Gemini, according to its reference documentation. The newly announced Duplex model is documented as a full-duplex audio-visual model served through the Live Interactions API, separate from the Live API endpoint used by earlier Gemini voice models.

**「Impact」** Developers building voice products now need to match the model and transport to the use case: gemini-live-1 for production voice agents, and gemini-live-duplex-1 over WebRTC or WebSocket for interactive voice and screen-sharing experiences. Early user reports of audio drift and speaker feedback also make testing in realistic audio setups a practical concern.

**「Community discussion」** One tester reported that after a couple of minutes with Duplex 1 in AI Studio, the audio lagged a couple of sentences behind the on-screen transcript, which they suspected was a UI problem. Another described a feedback loop with Gemini Live 1 when using a microphone and speakers at maximum volume without headphones, saying the model identified the issue but could not isolate its own voice, while a third tester said Gemini Live 1 seemed good.

<details><summary>References</summary>
<ul>
<li><a href="https://aistudio.google.com/docs/models/gemini-live-duplex-1">Gemini Live Duplex 1 - Gemini API | Google AI Studio</a></li>
<li><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/reference/models/live-api">Gemini Live API reference | Gemini Enterprise Agent Platform ...</a></li>

</ul>
</details>

**Tags**: `#Gemini Live`, `#voice agents`, `#real-time API`, `#multimodal AI`, `#Google AI`

---

<a id="item-tech-news-10"></a>
### [Opensky draws attention as open-source alternative to OpenAI Skydive](https://github.com/saadkamal/opensky) ⭐️ 7.0/10

An early-stage open-source AI assistant called Opensky, positioned as an alternative to OpenAI&\#x27;s Skydive, drew significant Hacker News attention for its rapid development by multiple contributors. Commenters pointed to 356 commits added in roughly two days and said they were curious how the project would look in six months. They also flagged that the demo is sped up—documentation cites 73 seconds while the video runs 33 seconds, with AI voice dubbed in—and debated its local inference support and ability to compete with models that ingest audio and video directly.

hackernews · alfanick · Dec 16, 15:19 · [Discussion](https://news.ycombinator.com/item?id=50920909)

**「Background」** Opensky is presented as an open-source alternative to OpenAI&\#x27;s Skydive, which OpenAI introduced on Dec. 14 as a voice-driven interface in the ChatGPT desktop app for macOS that lets users direct ChatGPT and watch it operate the computer in real time, according to PYMNTS. OpenAI describes Skydive as a fast way for AI to operate a computer while retaining frontier-model accuracy, measuring speed by how quickly the model can see new information and click based on what it sees.

**「Local privacy option」** Opensky gives users a way to avoid sending desktop-control data to a cloud model by running the assistant locally with Ollama and Whisper, while still offering cloud-backed ChatGPT or Gemini Live modes. Users concerned about privacy would need to pick the offline configuration, which the project lists for macOS, Windows, and Linux.

**「Community discussion」** Commenters found the multi-contributor pace striking but disagreed on local inference: one accessibility-focused commenter said local inference is still needed to avoid entrusting device data to a provider, while another said Opensky already permits a local model. Several also criticized the sped-up demo and questioned whether a sequential transcription pipeline can compete with models that consume audio and video streams directly.

<details><summary>References</summary>
<ul>
<li><a href="https://openai.com/index/meet-skydive/">Meet Skydive | OpenAI</a></li>
<li><a href="https://www.pymnts.com/news/artificial-intelligence/2026/openais-skydive-lets-users-talk-ai-through-desktop-tasks/">PYMNTS | OpenAI ’s Skydive Lets Users Talk AI Through Desktop...</a></li>
<li><a href="https://github.com/saadkamal/opensky">GitHub - saadkamal/opensky: The best open-source alternative ...</a></li>

</ul>
</details>

**Tags**: `#open-source`, `#AI assistants`, `#speech-recognition`, `#local inference`, `#multimodal AI`

---