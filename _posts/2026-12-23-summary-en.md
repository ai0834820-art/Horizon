---
layout: default
title: "Horizon Summary: 2026-12-23 (EN)"
date: 2026-12-23
lang: en
---

> From 39 items, 9 important content pieces were selected

---

**Technology News**
1. [SGLang v1.0.1 Adds PyTorch 2.15, New Models, Docker Changes](#item-tech-news-1) ⭐️ 9.0/10
2. [Samba patches CVSS 9.8 memory-disclosure flaw exposing password hashes](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenWrt 25.12.7 patches 13-year-old pre-auth uhttpd root execution flaw](#item-tech-news-3) ⭐️ 8.0/10
4. [Mistral Announces Discovery Science Program and Compact Model](#item-tech-news-4) ⭐️ 7.0/10
5. [Aurora Silicon Beta Brings Linux to Apple Silicon M1–M6](#item-tech-news-5) ⭐️ 7.0/10
6. [Anthropic&\#x27;s crypto-notes: 221 notes, Claude-assisted lower-bound exploration](#item-tech-news-6) ⭐️ 7.0/10
7. [Git 2.98 improves large-repo performance and adds history squash](#item-tech-news-7) ⭐️ 7.0/10
8. [Kansas Declares Emergency Over AI Attack on Unemployment System](#item-tech-news-8) ⭐️ 7.0/10
9. [SemiAnalysis: Inner Mongolia Data Center Commitments Reach 34GW](#item-tech-news-9) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [SGLang v1.0.1 Adds PyTorch 2.15, New Models, Docker Changes](https://github.com/sgl-project/sglang/releases/tag/v1.0.1) ⭐️ 9.0/10

SGLang v1.0.1 is now available, requiring PyTorch 2.15 for CUDA 13.4 and covering 2,256 pull requests from 485 contributors. It adds support for numerous LLM/VLM, diffusion, rerank, and VLA models, including Qwen4-35B-A3B, Mistral-Large-4, Nemotron 3.5 variants, Ideogram 4.6, and LingBot-VLA-2.0. The release also adds features such as training-free middle-layer looping and NVFP4 online quantization for dense models, and separates Docker images by platform, moving AMD images to lmsysorg/sglang-rocm and nightly builds to dedicated repositories.

github · Fridge003 · Dec 22, 05:08

**「About the release」** SGLang is an open-source serving framework for running large language, vision-language, diffusion, and other models across NVIDIA, AMD, Intel, and Arm hardware. Version 1.0.1 changes the Docker Hub layout so each platform has its own repository, with nightly builds separated from releases, and requires PyTorch 2.15 for CUDA 13.4.

**「Impact」** Users installing SGLang 1.0.1 must use PyTorch 2.15 with the CUDA 13.4 extra index, while deployment automation that pulls AMD or nightly Docker images must be updated to the new repository names.

**Tags**: `#SGLang`, `#LLM inference`, `#Open source`, `#Model support`, `#Release notes`

---

<a id="item-tech-news-2"></a>
### [Samba patches CVSS 9.8 memory-disclosure flaw exposing password hashes](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

Samba has released versions 4.25.4, 4.24.11, and 4.23.15 to fix CVE-2026-125632, a CVSS 9.8 memory-disclosure vulnerability affecting all versions since 3.4.0. The flaw lets an unauthenticated attacker read up to 8 KiB of server memory per request, potentially stealing password hashes and compromising a domain controller. Samba notes that passwords already leaked remain valid after the update, and that setting \`restrict anonymous = 2\` only blocks anonymous attacks.

telegram · zaihuapd · Dec 22, 06:31

**「Background」** Samba&\#x27;s advisory traces the flaw to all branches since 3.4.0 and notes that the over-read may also crash rpcd\_classic, dropping connections for all clients it serves. It also identifies a relevant architectural difference: in Samba versions before 4.16.0, the svcctl service ran by default inside the smbd process serving the attacker&\#x27;s own connection. A report on the advisory says an anonymous client can reach the vulnerable path through the svcctl QueryServiceStatusEx call.

**「Impact」** Administrators should update to a fixed release and change any credentials they suspect were exposed, because patching does not invalidate stolen password hashes. \`restrict anonymous = 2\` is not a complete mitigation, as it only prevents anonymous attacks.

<details><summary>References</summary>
<ul>
<li><a href="https://www.samba.org/samba/security/CVE-2026-125632.html">Samba - Security Announcement Archive</a></li>
<li><a href="https://metascan.ru/blog/cve-2026-125632-samba-rpc">CVE - 2026 - 125632 — раскрытие памяти Samba через... | METASCAN</a></li>
<li><a href="https://1275.ru/vulnerability/samba-zakryla-15-uyazvimostey-dve-kriticheskie-zahvat-domena-i-kod-na-servere_62563">Samba закрыла 15 уязвимостей, две критические - захват домена...</a></li>

</ul>
</details>

**Tags**: `#samba`, `#security vulnerability`, `#CVE`, `#memory disclosure`, `#open source`

---

<a id="item-tech-news-3"></a>
### [OpenWrt 25.12.7 patches 13-year-old pre-auth uhttpd root execution flaw](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 8.0/10

OpenWrt 25.12.7 fixes a CVSS 9.8 uhttpd vulnerability that lets anyone able to reach the router&\#x27;s web interface execute commands as root without logging in. The project says the affected code dates to 2013 and every build shipping uhttpd-mod-ubus is vulnerable, although root execution was demonstrated on only one build. Default firewall rules block internet access to the service, so an attacker must be on a network that can reach the web interface. OpenWrt 24.10 is end-of-life and has no dedicated fix.

telegram · zaihuapd · Dec 22, 11:40

**「Background」** uhttpd is the web server that serves OpenWrt&\#x27;s router administration interface, and the vulnerable code is in the uhttpd-mod-ubus component used by that interface. OpenWrt says the code dates to 2013 and that every build carrying uhttpd-mod-ubus is affected.

**「Action for exposed web interfaces」** Because the flaw allows unauthenticated root command execution from any host that can reach the router&\#x27;s web interface, operators who cannot upgrade immediately should restrict access to the LuCI web interface to trusted hosts or management networks using firewall rules or a bound management address. Upgrades to 25.12.7 are needed for protection, since the older 24.10 branch is out of support and has not received a dedicated fix.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html">OpenWrt Patches 13 - Year -Old Router Web Interface Flaw That Can...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/21/1">oss-security - OpenWRT : uhttpd pre-auth RCE etc. prior to 25 . 12 . 7</a></li>
<li>OpenWrt uhttpd Unauthenticated RCE Fixed in 25.12.7</li>
<li>OpenWrt 25.12.7 patches CVSS 9.8 unauthenticated uhttpd remote code execution flaw | ForeThreat</li>

</ul>
</details>

**Tags**: `#OpenWrt`, `#uhttpd`, `#安全漏洞`, `#远程命令执行`, `#路由器固件`

---

<a id="item-tech-news-4"></a>
### [Mistral Announces Discovery Science Program and Compact Model](https://mistral.ai/news/mistral-discovery/) ⭐️ 7.0/10

Mistral announced Mistral Discovery, a frontier-AI-for-science initiative combining research partnerships with a new compact model. The supplied announcement material includes no benchmarks, technical specifications, or availability details, so the model&\#x27;s capabilities and release status remain unverified here. In the Hacker News thread, commenters refer to the compact release as &quot;nano,&quot; and one reports testing it as an alternative to Qwen 3.8 Flash Next; a quoted passage lists CNRS, INRIA, universities, CERN, ASML, and Samsung as partners.

hackernews · notfried · Dec 22, 15:58 · [Discussion](https://news.ycombinator.com/item?id=51008586)

**「Context」** Mistral Discovery combines a science-focused research program with research partnerships and a new compact model, according to the announcement summary, rather than being only a model launch. Commenters compare that partnership structure to OpenAI&\#x27;s Voyager program, but the supplied material provides no benchmark baseline or prior Mistral science initiative to establish how the two differ technically.

**「Impact」** Researchers at the named partners — CNRS, Inria, CERN, ASML and Samsung — gain a structured channel for their scientific problems to feed into Mistral&\#x27;s research, while no comparable access route is stated for outside teams. Developers can already compare the compact “nano” model with Qwen, but the supplied material includes no benchmarks, license terms or hardware requirements, so teams should independently evaluate it before relying on it.

**「Community Discussion」** Commenters praised the small model&\#x27;s apparent capability and framed Mistral as a useful third option outside U.S. and Chinese AI camps, with one hobbyist in computational chemistry and structural biology expressing interest. Others compared Discovery to OpenAI&\#x27;s Voyager program, arguing that public perception and trust may be the main difference, while questioning whether Mistral&\#x27;s recent visibility reflects a broader trend.

<details><summary>References</summary>
<ul>
<li>Mistral Discovery launches with open AI science ambitions | Magica</li>

</ul>
</details>

**Tags**: `#Mistral AI`, `#AI for Science`, `#Open-weight Models`, `#Research Partnerships`, `#Model Release`

---

<a id="item-tech-news-5"></a>
### [Aurora Silicon Beta Brings Linux to Apple Silicon M1–M6](https://aurorasilicon.org/) ⭐️ 7.0/10

Aurora Silicon has announced a beta of its Linux distribution for Apple Silicon Macs spanning M1 through M6. The distribution is Omarchy-based, and the announcement drew interest from MacBook users considering dual-booting Linux as well as objections from commenters who want a different base. One early tester reported that alpha builds have been daily-driver usable on M1, M4, and M5 machines, with working deep sleep and good battery life, while noting that M3 models are not yet strong for gaming. The supplied material provides limited technical detail and no independent verification of these claims.

hackernews · jgoyvaerts · Dec 22, 13:38 · [Discussion](https://news.ycombinator.com/item?id=51006486)

**「Prior Apple Silicon Linux work」** Running Linux natively on Apple Silicon has required separate kernel and driver work for Apple-designed chips and peripherals; Asahi Linux has been the main project making that possible. Aurora Silicon packages installers for several Linux distributions and adapts display, speaker, and Wi-Fi support, and its public beta is reported to cover most Macs from M1 through M6.

**「Impact」** Users weighing a dual-boot MacBook now have another Linux distribution to evaluate, but adoption may hinge on whether they accept the Omarchy base or wait for alternative forks.

**「Community Discussion」** Commenters split over the Omarchy base: one argued that Omarchy is raising the bar for ARM hardware support and predicted Asahi Linux will fall behind unless it permits LLM-generated code, while another said they would not use anything built on Omarchy and would wait for forks. A separate commenter asked whether the software can run on iPads, a question not answered in the supplied thread.

<details><summary>References</summary>
<ul>
<li><a href="https://aurorasilicon.org/">Aurora Silicon | Linux and Windows on Apple Silicon</a></li>
<li><a href="https://appleinsider.com/articles/26/12/22/aurora-silicon-beta-brings-linux-to-every-apple-silicon-generation">Aurora Silicon beta brings Linux to all Apple Silicon variants</a></li>
<li><a href="https://itsfoss.com/news/asahi-linux-drops-mit-for-gpl/">Asahi Linux Drops MIT and Goes Full GPL After AI Tools Were ...</a></li>

</ul>
</details>

**Tags**: `#Linux`, `#Apple Silicon`, `#ARM`, `#hardware support`, `#open source`

---

<a id="item-tech-news-6"></a>
### [Anthropic&\#x27;s crypto-notes: 221 notes, Claude-assisted lower-bound exploration](https://github.com/anthropics/crypto-notes) ⭐️ 7.0/10

Anthropic&\#x27;s crypto-notes repository collects 221 cryptography notes, including a Claude-assisted exploration of verifiable lower bounds for cryptographic functions. A quoted theorem in that exploration describes a public-key encryption scheme that, for some c &gt; 0 and all large n, takes n gates to use and more than n\(log n\)^c gates to break. The result is explicitly characterized as too weak for practical cryptography, so the repository is a notes collection rather than a deployable scheme.

hackernews · madars · Dec 22, 19:56 · [Discussion](https://news.ycombinator.com/item?id=51012335)

**「Background」** Security arguments for public-key encryption generally rest on unproven hardness assumptions; a verified lower bound would show that any circuit breaking a scheme requires more than a stated number of gates, which is the problem the repository&\#x27;s theory notes on verifiable lower bounds address. Concurrent coverage of the release describes the same collection of roughly 220 numbered cryptography and complexity notes as also claiming proofs of open problems, including the Aaronson–Ambainis conjecture, a superlinear circuit lower bound, and graph isomorphism in n^O\(log n\).

**「Impact」** For researchers trying to use the collection, the repository&\#x27;s included index is described as bare, so community-built full-text search and note summaries are the practical way to navigate it. The lower-bound example itself is too weak to support a deployable encryption scheme.

**「Community discussion」** One commenter called the included index markdown &quot;rather bare&quot; and said they used Gemini to build a searchable full-text index, while another linked summaries of 187 of the 221 notes. The discussion treated these as navigation aids rather than evidence about the theorem&\#x27;s practical strength.

<details><summary>References</summary>
<ul>
<li>Anthropic Quietly Dumps 222 Cryptography Research Notes On GitHub, Including Claimed Proofs Of Decades-Old Open Problems</li>
<li>Anthropic Posts 222 Claude-Authored Crypto Notes to GitHub | AI Weekly</li>
<li>Anthropic Drops 222 Claude Cryptography Notes on GitHub With Lean Proofs - DEV Community</li>

</ul>
</details>

**Tags**: `#cryptography`, `#AI-assisted research`, `#complexity theory`, `#open-source repository`

---

<a id="item-tech-news-7"></a>
### [Git 2.98 improves large-repo performance and adds history squash](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 7.0/10

Git 2.98 is out with performance improvements for pushing to large repositories and for repositories that share objects through alternates. The release contains 707 non-merge commits and adds a squash subcommand to git history. Its version number jumps from 2.56.1 to 2.98 as a signal that Git 3.0 is approaching; under the current plan, 3.0 will follow 2.99, make SHA-256 and reftable the defaults for new repositories, and require Rust to build from source, with no date set.

telegram · zaihuapd · Dec 22, 05:53

**「Background」** Git&\#x27;s 2.x line had reached 2.56.1 — Git 2.56-rc0 arrived on September 11, 2026 — before this release, so jumping straight to 2.98 rather than 2.57 leaves only 2.99 ahead of the planned 3.0 version. Reports from mid-to-late 2026 described the 3.0 plan as defaulting new repositories to SHA-256 object hashing and reftable references and making Rust a mandatory build requirement, while noting that no firm release date had been confirmed.

**「Impact」** Developers working with large repositories or alternates should see faster operations after upgrading, while packagers and others who build Git from source should prepare for Rust as a build requirement before 3.0 ships.

<details><summary>References</summary>
<ul>
<li><a href="https://citforum.ru/news/49708/">Git 2 . 98 ускорил push в крупных репозиториях и добавил git ...</a></li>
<li><a href="https://dev.to/techaiwire/git-30-will-default-to-sha-256-and-require-rust-3h8n">Git 3.0 will default to SHA-256 and require Rust</a></li>
<li><a href="https://blog.imseankim.com/git-3-0-sha-256-reftable-rust-mandatory-build-breaking-changes/">Git 3.0 Is Coming Late 2026: SHA-256, Reftable, and Mandatory ...</a></li>
<li><a href="https://www.deployhq.com/blog/git-3-0-on-the-horizon-what-git-users-need-to-know-about-the-next-major-release">Git 3.0: Release Date, Features, and What Developers Need to Know</a></li>

</ul>
</details>

**Tags**: `#Git`, `#open source`, `#release`, `#performance`, `#Git 3.0`

---

<a id="item-tech-news-8"></a>
### [Kansas Declares Emergency Over AI Attack on Unemployment System](https://content.govdelivery.com/attachments/KSOG/2026/12/21/file_attachments/3905562/EO%2026-08%20KDOL%20Cyberattack%20Response%20Executed.pdf) ⭐️ 7.0/10

On December 21, Kansas Governor Laura Kelly declared a disaster emergency and signed an executive order \(EO 26-08\) that temporarily extends the deadline for unemployment claims after what the state describes as an AI cyberattack forced its unemployment insurance system offline. The state labor department said Social Security numbers and bank account details of people who filed claims between July 1, 2018, and December 9, 2026 may have been exposed; the attack is described as contained, but no full restoration date has been set. The executive order states that unemployment insurance systems in more than 30 states have been affected by attacks of this kind. The report gives no technical details of the attack and provides no evidence for its characterization as AI-driven.

telegram · zaihuapd · Dec 22, 12:01

**「Background」** The Kansas declaration follows an earlier multistate response: Maryland became the first state to declare an emergency over cyberattacks disrupting government agencies nationwide and mobilized National Guard cybersecurity specialists, the Los Angeles Times reported. Kansas officials now say more than 30 states&\#x27; unemployment insurance systems have been affected by such attacks.

**「Impact」** Claimants whose Kansas unemployment records date from July 1, 2018 through December 9, 2026 should treat their Social Security numbers and bank account details as potentially exposed and watch for identity-theft and fraudulent-deposit activity. Because the unemployment system remains offline with no confirmed restoration date, the executive order&\#x27;s relaxed late-filing deadline is the immediate practical relief for claimants, and the reported involvement of more than 30 states means residents elsewhere may face similar exposure.

<details><summary>References</summary>
<ul>
<li><a href="https://www.latimes.com/world-nation/story/2026-12-11/maryland-becomes-first-state-to-declare-emergency-over-cyberattacks-targeting-government-agencies">Maryland becomes first state to declare emergency over...</a></li>
<li>Governor Laura Kelly Issues Disaster Declaration, Executive Order in Response to Cyberattack, KDOL Provides Update On AI Cyberattack Impacts | Press Releases | Kansas Office of the Governor</li>
<li>Kansas governor issues disaster declaration after AI-driven cyberattack</li>

</ul>
</details>

**Tags**: `#网络安全`, `#AI`, `#政府系统`, `#数据泄露`, `#失业保险`

---

<a id="item-tech-news-9"></a>
### [SemiAnalysis: Inner Mongolia Data Center Commitments Reach 34GW](https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias) ⭐️ 7.0/10

SemiAnalysis estimates that Inner Mongolia had about 34 GW of committed data center capacity as of November, with roughly 25 GW of that in Ulanqab. About 4 GW has been delivered and another 4 GW is under construction, with operating capacity projected to triple between 2026 and 2028. The report identifies power delivery, not generation, as the main bottleneck: local electricity supply is ample but difficult to route to campuses, and supply is expected to be tight in 2027. Dedicated power facilities under construction are planned to support 7.6 GW of load, which is still short of the full committed capacity.

telegram · zaihuapd · Dec 22, 13:43

**「Background」** In SemiAnalysis’s framing, committed capacity counts planned or contracted projects rather than completed facilities, so it can far exceed delivered capacity. The pipeline has grown quickly in Ulanqab, which coverage of the report says rose from 10 GW in 2025 to 25 GW as of November 2026.

**「Impact」** Operators and planners relying on Inner Mongolia for AI infrastructure should treat the 34 GW figure as a long-term commitment rather than near-term available capacity, because even the planned dedicated power infrastructure covers only 7.6 GW of load.

<details><summary>References</summary>
<ul>
<li>China’s West Texas: Inside Inner Mongolia’s 34GW Datacenter Market</li>

</ul>
</details>

**Tags**: `#data centers`, `#AI infrastructure`, `#power constraints`, `#China`, `#industry analysis`

---