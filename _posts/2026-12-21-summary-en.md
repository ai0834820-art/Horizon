---
layout: default
title: "Horizon Summary: 2026-12-21 (EN)"
date: 2026-12-21
lang: en
---

> From 23 items, 8 important content pieces were selected

---

**Technology News**
1. [Gemini writeup reports live feed of chat titles](#item-tech-news-1) ⭐️ 8.0/10
2. [Emby subtitle conversion flaw enables unauthenticated remote code execution](#item-tech-news-2) ⭐️ 8.0/10
3. [DeepSeek&\#x27;s 3FS Repository Resurfaces on Hacker News](#item-tech-news-3) ⭐️ 7.0/10
4. [Investigation traces a 17-year-old macOS compression-flag bug](#item-tech-news-4) ⭐️ 7.0/10
5. [Essay spotlights TypeScript Content Mapper API for external types](#item-tech-news-5) ⭐️ 7.0/10
6. [SemiAnalysis estimates 34GW committed datacenter capacity in Inner Mongolia](#item-tech-news-6) ⭐️ 7.0/10
7. [China&\#x27;s MSS: Optimizely flaw injected code into 178 websites](#item-tech-news-7) ⭐️ 7.0/10
8. [OpenAI study finds staff often can&\#x27;t tell what Codex did in their sessions](#item-tech-news-8) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Gemini writeup reports live feed of chat titles](https://paul.koeck.dev/writeups/gemini-chat-titles) ⭐️ 8.0/10

A writeup reports that a vulnerability in Google&\#x27;s Gemini exposed a live feed of chat titles. Commenters focus on the flaw&\#x27;s production impact and describe a 70-day remediation delay. They also question whether the exposure was limited to consumer @gmail.com accounts or included corporate accounts in separate Cloud organizations, and they debate the $31,337 bounty.

hackernews · sdko · Dec 20, 19:52 · [Discussion](https://news.ycombinator.com/item?id=50980867)

**「Background」** Google Gemini is Google&\#x27;s AI assistant, and the reported flaw involved a live stream of chat titles rather than the contents of users&\#x27; conversations. In the linked Hacker News discussion, a commenter argued that title-only exposure is less serious than chat-content exposure and noted how little bug bounties pay relative to security salaries.

**「Exposure Scope and Next Steps」** If a live feed of Gemini chat titles was reachable in production, the practical concern is that titles are user-authored descriptions of a task, so metadata alone can reveal what someone was working on even without message bodies. One commenter said the key unresolved question is whether the stream was limited to consumer @gmail.com Gemini accounts or also included corporate accounts resident in separate Google Cloud organizations, and said they intended to raise it with their Google account representatives; the material supplied here does not settle that scope.

**「Community discussion」** Commenters expressed surprise that a simple flaw reached production and criticized the reported 70-day fix window; one said they would ask their Google account representatives whether corporate Cloud accounts were affected. Another argued that the $31,337 bounty, despite its leet-speak styling, seemed low for an issue with PR risk.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50980867">I got a live feed of everyone&#x27;s Gemini chat titles | Hacker News</a></li>
<li><a href="https://gemini.google.com/">Google Gemini</a></li>

</ul>
</details>

**Tags**: `#security`, `#Google Gemini`, `#AI privacy`, `#vulnerability disclosure`, `#bug bounty`

---

<a id="item-tech-news-2"></a>
### [Emby subtitle conversion flaw enables unauthenticated remote code execution](http://4.10.2.0/) ⭐️ 8.0/10

A GitHub security advisory reports that Emby Server&\#x27;s unauthenticated subtitle conversion endpoint allows parameter injection into ffmpeg, which can also trigger a heap out-of-bounds write in the built-in AC-4 decoder. On Emby Server 4.10.2.0, a deterministic exploit chain was verified without credentials: it creates or truncates files in paths writable by the service user, resets the configuration to enter the setup wizard, gains administrator access, and executes code as the service user. Any deployment with an accessible HTTP port is affected.

telegram · zaihuapd · Dec 20, 11:18

**「How the flaw works」** Emby Server uses ffmpeg for subtitle conversion, and the advisory says requests to that unauthenticated interface can inject arguments into the ffmpeg invocation. The injected arguments can reach the bundled AC-4 decoder, where the advisory reports a heap out-of-bounds write that provides the primitive for file writes and control-flow hijacking.

**「Impact」** Because the verified chain requires no authentication and works through the exposed HTTP port, operators should restrict network access to that endpoint; the demonstrated path to service-user code execution also makes the service account&\#x27;s filesystem permissions part of the exposure.

**Tags**: `#security vulnerability`, `#Emby Server`, `#ffmpeg`, `#remote code execution`, `#parameter injection`

---

<a id="item-tech-news-3"></a>
### [DeepSeek&\#x27;s 3FS Repository Resurfaces on Hacker News](https://github.com/deepseek-ai/3fs) ⭐️ 7.0/10

The deepseek-ai/3fs repository resurfaced on Hacker News, drawing attention to DeepSeek&\#x27;s open-source high-performance distributed filesystem. No new release was announced in the item, and a commenter said the project was published two years ago while questioning why its commit history appeared to have been cleared. Another commenter noted that 3FS relies extensively on FoundationDB for distributed metadata storage.

hackernews · anigbrowl · Dec 20, 18:22 · [Discussion](https://news.ycombinator.com/item?id=50979897)

**「Background」** 3FS is DeepSeek&\#x27;s open-source distributed filesystem designed for AI training and inference workloads. Its architecture uses stateless metadata services backed by a transactional key-value store such as FoundationDB.

**「Impact」** Developers evaluating 3FS should validate its throughput against the theoretical total throughput of the underlying storage and account for its FoundationDB-backed metadata layer, two concerns raised in the discussion.

**「Community Discussion」** One commenter argued that the throughput looks low relative to the theoretical total throughput of the underlying storage, while another emphasized that distributed filesystems are complex and often require a dedicated team of experts at scale.

<details><summary>References</summary>
<ul>
<li>GitHub - deepseek-ai/3FS: A high-performance distributed file system designed to address the challenges of AI training and inference workloads. · GitHub</li>
<li>3FS/docs/design_notes.md at main · deepseek-ai/3FS · GitHub</li>

</ul>
</details>

**Tags**: `#distributed-filesystems`, `#ai-infrastructure`, `#open-source`, `#foundationdb`, `#high-performance-storage`

---

<a id="item-tech-news-4"></a>
### [Investigation traces a 17-year-old macOS compression-flag bug](https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug) ⭐️ 7.0/10

A technical post investigates a 17-year-old macOS bug involving file compression flags and filesystem behavior. The discussion focuses on whether the fault lies in install\(1\) setting a flag on an unmodified file or in the filesystem allowing the compressed flag to be cleared without decompressing the file. Commenters also note that Apple retained the resource-fork-based HFS compression method during the transition to APFS rather than making it fully transparent.

hackernews · todsacerdoti · Dec 20, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50979750)

**「Background」** macOS&\#x27;s HFS compression relies on file flags to mark compressed files; when tools such as \`install -C\` copy or clear those flags through APIs like \`chflags\(2\)\` and \`fchflags\(2\)\`, pre-existing HFS-compressed files can appear empty even though their data remains. The flag-copying behavior in \`install\(1\)\` dates to OS X 10.1 in 2001, while HFS compression arrived in OS X 10.6 in 2009, which explains why the interaction is described as about 17 years old.

**「Impact」** Developers who manipulate compression flags through POSIX file APIs should not assume the filesystem will transparently handle decompression; commenters report that Apple has described similar behavior as working as intended.

**「Community discussion」** Commenters disagree about the root cause: one argues that the filesystem, not install\(1\), is responsible for permitting the compressed flag to be cleared without decompressing the file, while another reports that Apple treated similar flag interactions as expected behavior. Several commenters also question why the resource-fork-based HFS compression mechanism was carried into APFS.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.yossarian.net/2026/12/20/a-17-year-old-macos-bug">A 17 year old macOS bug - blog.yossarian.net</a></li>
<li><a href="https://news.lavx.hu/article/17-year-old-macos-install-c-bug-can-make-hfs-compressed-files-appear-empty">17-year-old macOS install -C bug can make HFS-compressed ...</a></li>

</ul>
</details>

**Tags**: `#macOS`, `#filesystem`, `#compression`, `#HFS+`, `#software bugs`

---

<a id="item-tech-news-5"></a>
### [Essay spotlights TypeScript Content Mapper API for external types](https://colinhacks.com/essays/typescript-content-mappers) ⭐️ 7.0/10

The essay introduces TypeScript&\#x27;s Content Mapper API as a way to map TypeScript types to external content such as SQL and GraphQL, aiming to enable type-safe cross-language integrations. The supplied material gives no version, release status, or implementation details, so it does not establish whether the API is shipped, experimental, or merely proposed. Discussion focuses on the potential for frameworks and ORMs rather than on measured behavior.

hackernews · colinmcd · Dec 20, 07:48 · [Discussion](https://news.ycombinator.com/item?id=50974454)

**「Background」** Horizon&\#x27;s earlier coverage reported that TypeScript 7.1 is bringing Content Mappers, a mechanism that lets \`tsc\` and editors understand file formats the compiler would otherwise not process. That earlier report focused on the plugin mechanism itself, establishing the baseline for current discussion of specific cross-language integrations.

**「Potential impact」** Commenters expect that a working SQL mapper of this kind would reduce reliance on ORMs and simplify the ORMs that remain. That is an expectation from the discussion, not a demonstrated result in the supplied material.

**「Community discussion」** One commenter pointed to Java&\#x27;s Manifold as an existing tool with comparable out-of-the-box SQL, GraphQL, JSON, and XML support, while another argued against globally shared types and said each context should define only what it needs, attributing that view to a Rich Hickey talk. Other replies focused on the framework ecosystem and on AI-assisted development rather than reported experience with the TypeScript API.

<details><summary>References</summary>
<ul>
<li>TypeScript&#x27;s new Content Mapper API is a big deal</li>
<li>TypeScript 7.1&#x27;s Content Mapper plugins let… · Deniz Genc</li>

</ul>
</details>

**Tags**: `#TypeScript`, `#type systems`, `#compiler APIs`, `#SQL integration`, `#developer tooling`

---

<a id="item-tech-news-6"></a>
### [SemiAnalysis estimates 34GW committed datacenter capacity in Inner Mongolia](https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias) ⭐️ 7.0/10

SemiAnalysis’s bottom-up China Datacenter Model estimates that Inner Mongolia had about 34GW of committed datacenter capacity by November, including roughly 25GW in Ulanqab, well above the previously cited 12.5GW for Ulanqab as of June. Of that total, the firm estimates about 4GW has been delivered and about 4GW is under construction, with roughly 7GW on an announced construction timeline and the remainder still in early land or power-quota stages; these are modeled commitments rather than confirmed live deployments. SemiAnalysis expects live capacity in the region to triple between 2026 and 2028.

rss · Semianalysis · Dec 20, 05:34

**「Background」** SemiAnalysis&\#x27;s earlier report from the same trip profiled Envision&\#x27;s 800MW campus, one of China&\#x27;s largest single datacenter sites. Before this analysis, the most widely cited benchmark for the region was Goldman Sachs&\#x27; count of 12.5GW of operating and planned capacity in Ulanqab as of June, up from 3.3GW in July 2025, a figure also reflected in coverage of Wired&\#x27;s reporting on committed projects.

**「Power delivery bottleneck」** In Ulanqab, datacenter power use has grown about sixfold since 2024 and reached roughly 9% of the city’s electricity consumption, while SemiAnalysis reports rack utilization above 65% and an implied load ratio near 80% in August 2026. Because Inner Mongolia’s dedicated power infrastructure is planned to support 7.6GW of datacenter load at full buildout, operators and grid planners face a delivery constraint before the full 34GW of committed capacity can be energized; SemiAnalysis expects 2027 to be a tight year and says further expansion is needed.

<details><summary>References</summary>
<ul>
<li>China&#x27;s Ulanqab Data Centers: Who Pays for the Grid Wait</li>
<li>Ulanqab becomes China&#x27;s AI data-center capital, 12.5 GW planned | AI Weekly</li>

</ul>
</details>

**Tags**: `#data centers`, `#China AI infrastructure`, `#power capacity`, `#market analysis`

---

<a id="item-tech-news-7"></a>
### [China&\#x27;s MSS: Optimizely flaw injected code into 178 websites](https://mp.weixin.qq.com/s/Bmow0vF0ZcqGOUW_AewdVA) ⭐️ 7.0/10

China&\#x27;s Ministry of State Security said attackers exploited a vulnerability in website optimization platform Optimizely to inject malicious code into the official websites of 178 organizations, including BBC, CNN, HSBC, Zoom, and IKEA. According to the disclosure, the victim organizations&\#x27; servers were not breached; the malicious script was delivered alongside legitimate resources through Optimizely&\#x27;s official CDN, and the payload was rewritten 26 times on the day of the incident. Blockchain records reportedly show the attacker&\#x27;s wallet received multiple cryptocurrency payments, while it remains unclear how many bank card numbers and login credentials reached the attackers&\#x27; server.

telegram · zaihuapd · Dec 20, 03:02

**「Background」** Optimizely is a website optimization platform whose JavaScript is embedded on customer sites, creating a supply-chain risk if that code is compromised. Earlier, Report URI reported on November 16 that researchers had inspected 1,611 Optimizely scripts and found 188 infected across 178 organizations; the malicious JavaScript could replace cryptocurrency payment addresses and capture payment-card data.

**「Impact」** Because the malicious payload was served through Optimizely’s official CDN rather than a compromised origin server, organizations using its experiment snippet may need to audit that third-party script and monitor for unexpected changes instead of relying on domain-based trust alone; an analysis reported that common defenses missed the trusted Optimizely domain.

<details><summary>References</summary>
<ul>
<li><a href="https://www.163.com/dy/article/LBUPT16Q0511B8LM.html">Optimizely 安 全 漏 洞 遭利用： 汇 丰 、宜 家 、Zoom等 178 家 知名网站被投毒</a></li>
<li><a href="https://www.ithome.com/1/028/259.htm">Optimizely 安 全 漏 洞 遭利用： 汇 丰 、宜 家 、Zoom 等 178 ...</a></li>
<li><a href="https://original.ifeng.com/c/8y7yfS8nmSg">178 家 网站遭植入 恶 意 代 码 ： Optimizely 被利用， 汇 丰 、CNN、Zoom 中 招</a></li>
<li><a href="https://www.reflectiz.com/blog/optimizely-supply-chain-attack/">Optimizely Supply Chain Attack: Lessons From Zoom and CNN</a></li>

</ul>
</details>

**Tags**: `#cybersecurity`, `#supply-chain-attack`, `#CDN`, `#web-security`, `#Optimizely`

---

<a id="item-tech-news-8"></a>
### [OpenAI study finds staff often can&\#x27;t tell what Codex did in their sessions](https://thenextweb.com/news/openai-codex-research-decisions-human-oversight-study) ⭐️ 7.0/10

OpenAI&\#x27;s study &quot;Staying in the loop&quot; found that in quizzes about their own recent Codex sessions, researchers reported not knowing what the agent had done in 43% of cases. Across 540 multiple-choice questions answered by 94 researchers, the correct-answer rate was 45%. The analysis covered 150,000 internal context windows from April through November and found that Codex mentioned fewer than half of its design decisions in its final answers. OpenAI said many of the experiments carried low risk and that important results received additional checks.

telegram · zaihuapd · Dec 20, 16:56

**「Background」** Human-in-the-loop oversight of an AI agent depends on a reviewer being able to reconstruct the agent’s actions and decisions after the fact, not just approve or reject its final output. As coding agents such as Codex handle longer, multi-step sessions, that reconstruction becomes a distinct oversight problem from model accuracy or task speed.

**「Verification burden」** Organizations deploying coding agents should treat an agent’s final response as an incomplete audit record: the study reports that Codex’s final answers mentioned fewer than half of design decisions and that researchers were unsure what the agent did in 43% of cases. Review workflows therefore need to expose and check session traces or logs before work is accepted, rather than relying on the summary alone; OpenAI says it uses Codex logs alongside other safeguards internally.

<details><summary>References</summary>
<ul>
<li>Running Codex safely at OpenAI</li>

</ul>
</details>

**Tags**: `#OpenAI`, `#Codex`, `#AI agents`, `#human oversight`, `#AI safety`

---