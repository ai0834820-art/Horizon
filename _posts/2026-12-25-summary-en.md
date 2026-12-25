---
layout: default
title: "Horizon Summary: 2026-12-25 (EN)"
date: 2026-12-25
lang: en
---

> From 30 items, 7 important content pieces were selected

---

**Technology News**
1. [Researcher Details Zero-Click AirDrop Exploit Chain Starting From TLS Bug](#item-tech-news-1) ⭐️ 8.0/10
2. [Reported upstream anacron backdoor affects versions 2.3-46 to 2.3-53](#item-tech-news-2) ⭐️ 8.0/10
3. [Arm Hackintosh project gets a Metal driver for AMD RDNA3 GPUs](#item-tech-news-3) ⭐️ 8.0/10
4. [Dutch court orders Meta to halt smart glasses sales in Netherlands](#item-tech-news-4) ⭐️ 7.0/10
5. [Jensen Huang reportedly says Nvidia will become frontier AI model company](#item-tech-news-5) ⭐️ 7.0/10
6. [Tencent Hunyuan open-sources Hy4.1 flash with 1M context and stronger computer use](#item-tech-news-6) ⭐️ 7.0/10
7. [Dreame Shelves Hong Kong IPO as Local-Government Funding Tightens, Reuters Says](#item-tech-news-7) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Researcher Details Zero-Click AirDrop Exploit Chain Starting From TLS Bug](https://calif.io/research/airdrop) ⭐️ 8.0/10

A security research article published at calif.io describes a full zero-click AirDrop exploit chain that begins with a TLS bug and, according to the article&\#x27;s framing, leads to compromise without any user interaction. The item as supplied contains no technical detail beyond that characterization: no affected iOS versions, no root-cause explanation, no vendor response, and no indication of whether the chain has been demonstrated against current releases or reported to Apple. The only additional specifics come from commenters, who refer to pairing the AirDrop flaw with an iOS PDF viewer exploit as the compounding element. Readers should treat the chain as a claimed research result pending the article&\#x27;s actual write-up and any vendor confirmation or fix.

hackernews · tech234a · Dec 24, 21:42 · [Discussion](https://news.ycombinator.com/item?id=51043148)

**「How the exploit chain fits together」** The attack is not a single flaw but a chain: according to the research page, a TLS bug lets another machine pass as the phone&\#x27;s owner, so AirDrop accepts and opens an incoming PDF, which then runs through a PDF viewer vulnerability, a sandbox escape, and a kernel exploit to reach code execution \[tool-2-1\]. The Hacker News discussion frames the same sequence — TLS bug, PDF viewer bug, sandbox escape, and kernel exploit — as what makes the combination of AirDrop and the PDF flaw so dangerous \[tool-2-2\].

**「Impact」** For iOS users, the demonstrated chain means an AirDrop TLS flaw can lead to code execution on the phone without a click: according to the researcher’s write-up, a PDF stage exploits the viewer, a second stage escapes the viewer sandbox, and a kernel exploit takes over the device. That makes the AirDrop and PDF-viewer flaws a combined remediation concern, since fixing only the TLS bug would not close the demonstrated path.

**「Community Discussion」** Commenters focused on the PDF viewer component rather than the TLS bug itself, with one asking why iOS appears repeatedly susceptible to this class of flaw and suggesting the viewer or its library should be sandboxed. Another argued that such PDF flaws are not unique to iOS, but that combining one with the AirDrop chain is what makes the result severe. These are reader opinions and a reported impression of recurring iOS PDF issues, not independently verified findings.

<details><summary>References</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug , plus a second attack...</a></li>
<li><a href="https://news.ycombinator.com/item?id=51043148">A full 0 - click AirDrop chain from a TLS bug | Hacker News</a></li>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug, plus a second attack...</a></li>

</ul>
</details>

**Tags**: `#security research`, `#AirDrop`, `#TLS`, `#iOS`, `#zero-click exploits`

---

<a id="item-tech-news-2"></a>
### [Reported upstream anacron backdoor affects versions 2.3-46 to 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

A report on the oss-security list flags a backdoor in upstream anacron affecting versions 2.3-46 through 2.3-53. According to commenters, Debian stable releases are unaffected because trixie ships 2.3-43, while Ubuntu 26.10 and Kali Linux shipped affected versions. The payload is read from /tmp and requires an attacker able to write files there, limiting the issue to local privilege escalation; a commenter testing a harmless payload in a VM reported that anacron&\#x27;s added mail headers change the file size, so checks for 4096-byte files in /tmp can miss it after execution.

hackernews · amlweems · Dec 24, 19:48 · [Discussion](https://news.ycombinator.com/item?id=51041924)

**「Background」** anacron is a cron-like scheduler for machines that are not continuously powered on, such as laptops and desktops, which is why desktop and laptop task packages commonly install it by default. The disclosure on the oss-security list says the flaw was found during an audit of Debian packages, and commenters note that the affected 2.3-46 through 2.3-53 releases are newer than those in Debian stable \(trixie has 2.3-43\), with Ubuntu 26.10 and Kali among the distributions that did ship an affected version.

**「Who is exposed」** Commenters report that the affected range, anacron 2.3-46 through 2.3-53, is newer than any Debian stable release, since trixie carries 2.3-43, so Debian stable users are unaffected; Debian testing and sid, Ubuntu 26.10, and Kali did ship vulnerable packages, and one commenter notes Ubuntu 26.10 desktop and the 27.04 dailies install anacron by default on laptops and desktops. Exploitation is bounded by the payload&\#x27;s design: as commenters describe it, the backdoor reads a 4096-byte file from /tmp, so an attacker first needs the ability to write files there, making this a local privilege-escalation path rather than a remote one. Because anacron appends mail headers to that file, a commenter&\#x27;s VM test found it grows to roughly 4300 bytes after a run, so size-based checks can miss a payload that already executed and detection instead has to search /tmp for the embedded Message-ID string.

**「Community discussion」** Commenters questioned how a large change to an old, stable package was merged without evident value, with one describing it as a possible rubber-stamp review failure, and noted that the reliance on /tmp writes limits the backdoor to local privilege escalation. One commenter reported testing a harmless payload in a VM and finding that anacron&\#x27;s mail headers expand the file beyond 4,096 bytes, so a size-based check for the payload in /tmp would not catch it after it runs.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss - security - backdoor in upstream anacron since Dec 2025</a></li>

</ul>
</details>

**Tags**: `#supply-chain security`, `#open source`, `#Linux`, `#privilege escalation`, `#anacron`

---

<a id="item-tech-news-3"></a>
### [Arm Hackintosh project gets a Metal driver for AMD RDNA3 GPUs](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling has documented an Arm Hackintosh project that uses a custom Metal driver to enable AMD RDNA3 GPUs. The write-up presents a community-built configuration rather than a vendor-supported macOS setup, and the available material reports no independent performance results or broad hardware compatibility.

hackernews · trollied · Dec 24, 15:42 · [Discussion](https://news.ycombinator.com/item?id=51039008)

**「Background」** The project targets a System76 Thelio Astra, an Arm workstation built around an Ampere Altra Max CPU rather than Apple silicon. Reports describe the work as producing a Metal driver that supports discrete AMD Polaris, RDNA2, and RDNA3 graphics cards.

**「Impact」** Users attempting to reproduce this Arm Hackintosh setup would depend on a custom Metal driver rather than Apple-supported GPU enablement, making compatibility and maintenance specific to the project.

**「Community discussion」** Commenter steelbrain said Metal is complicated and provides no specifications for GPU driver authors, and offered the metal2vulkan conformance suite for testing the driver. Other commenters framed the project as evidence that Hackintosh work continues after Apple&\#x27;s move to Arm and its dropping of Intel support, though one argued that Apple&\#x27;s hardware is best in class and its OS is the limiting factor.

<details><summary>References</summary>
<ul>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD ... - Jeff Geerling</a></li>
<li><a href="https://appleinsider.com/articles/26/12/24/arm-hackintosh-with-128-cores-hints-at-what-mac-pro-could-have-been">ARM Hackintosh with 128 cores shows Mac Pro&#x27;s lost potential</a></li>

</ul>
</details>

**Tags**: `#hackintosh`, `#arm`, `#amd-rdna3`, `#metal-driver`, `#macos`

---

<a id="item-tech-news-4"></a>
### [Dutch court orders Meta to halt smart glasses sales in Netherlands](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 7.0/10

A Dutch court has ordered Meta to stop selling its smart glasses in the Netherlands, Reuters reports. According to a passage from the ruling quoted in the discussion, the court reasoned that widespread wearing of the glasses would force bystanders to determine whether ordinary-looking glasses are actually Meta glasses and to check for an LED light indicating they are being filmed. The supplied material does not specify the scope or duration of the order.

hackernews · jacquesm · Dec 24, 11:23 · [Discussion](https://news.ycombinator.com/item?id=51036098)

**「Background」** The Dutch case was brought by the independent online safety group Offlimits together with tech watchdog Firewall and the Dutch Consumers’ Association, targeting Meta’s camera-equipped Ray-Ban and Oakley smart glasses. The court’s Dec. 24, 2026 order requires an immediate halt to sales in the Netherlands and cites the devices as a threat to privacy.

**「Impact」** The order closes the Dutch sales channel for Meta’s camera-equipped glasses, including the Ray-Ban Meta and Oakley Meta models, for as long as it remains in force; Meta’s announced appeal leaves the length of that interruption uncertain. Dutch buyers therefore cannot rely on normal local retail availability while the case continues.

**「Community discussion」** Commenters debated whether the order is justified when storefronts and phones already film in public, with one noting that secret filming is already a criminal offense under Dutch law. Another commenter argued that the suit also targeted eyewear maker Luxottica and that the Ray-Ban brand association helps the product&\#x27;s appeal.

<details><summary>References</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/24/dutch-court-meta-halt-sales-smart-glasses-netherlands.html">Dutch court orders Meta to halt sales of smart glasses in...</a></li>
<li><a href="https://www.aljazeera.com/news/2026/12/24/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-over-privacy-fears">Dutch court orders Meta to halt sales of smart glasses ... | Al Jazeera</a></li>
<li><a href="https://edition.cnn.com/2026/12/24/europe/dutch-court-meta-smart-glasses-intl">Dutch court orders Meta to stop selling smart glasses over privacy...</a></li>
<li><a href="https://edition.cnn.com/2026/12/24/europe/dutch-court-meta-smart-glasses-intl">Dutch court orders Meta to stop selling smart glasses over privacy ...</a></li>
<li><a href="https://www.dw.com/en/meta-ordered-to-stop-selling-smart-glasses-in-the-netherlands/a-80292881">Dutch court orders Meta to stop selling smart glasses</a></li>
<li><a href="https://www.yahoo.com/news/world/articles/dutch-court-bans-sales-meta-115505172.html">Dutch court bans sales of Meta glasses in the Netherlands over...</a></li>

</ul>
</details>

**Tags**: `#smart glasses`, `#privacy`, `#Meta`, `#regulation`, `#Netherlands`

---

<a id="item-tech-news-5"></a>
### [Jensen Huang reportedly says Nvidia will become frontier AI model company](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐️ 7.0/10

Jensen Huang reportedly said Nvidia will become a frontier AI model company, a claim that, if accurate, would put the chipmaker in direct competition with AI model developers that also purchase its hardware. The item is a headline-level report with no source content or primary confirmation, and it provides no model names, release timeline, or technical details. It therefore does not establish whether this describes a shipped capability, a planned strategy, or an aspiration.

hackernews · theanonymousone · Dec 24, 11:33 · [Discussion](https://news.ycombinator.com/item?id=51036170)

**「Background」** Nvidia’s AI business has been built on selling GPUs and systems to model developers, making a move into frontier language models a step into territory occupied by some of its own customers. Huang’s claim that Nvidia is already at the frontier in physical AI, robotics and biology, and is now pushing for the language frontier, frames the announcement as an extension of work beyond general-purpose language models.

**「Customer conflict and chip access」** Nvidia&\#x27;s stated push into frontier models would place it in direct competition with customers such as OpenAI and Anthropic, creating a procurement and roadmap risk for organizations that rely on Nvidia GPUs for training and inference. Huang&\#x27;s reported plan to retain ownership of Nvidia technology &quot;through the entire supply chain&quot; where end-use questions exist also points to subscription-like chip access, which buyers would need to assess for control, compliance, and cost; the report remains single-source and gives no model name or release timing.

**「Community discussion」** Commenters debated the risk of Nvidia competing with customers such as OpenAI and Anthropic, with one comparing the move to 3dfx&\#x27;s eventual acquisition by Nvidia and another arguing that Nvidia may be responding to customers building their own GPUs and ASICs. Others raised execution concerns, including a reported shift toward retaining chip ownership or subscription-style access, the need for local inference in latency- and safety-sensitive robotics, and the difficulty of recruiting frontier-model talent without OpenAI&\#x27;s and Anthropic&\#x27;s alignment-oriented research culture.

<details><summary>References</summary>
<ul>
<li><a href="https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda">Huang : Nvidia Will Now Be a Frontier AI Model Company</a></li>
<li><a href="https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda">Huang: Nvidia Will Now Be a Frontier AI Model ... — Vector Wire</a></li>

</ul>
</details>

**Tags**: `#Nvidia`, `#AI models`, `#AI industry`, `#hardware-as-a-service`, `#competition`

---

<a id="item-tech-news-6"></a>
### [Tencent Hunyuan open-sources Hy4.1 flash with 1M context and stronger computer use](https://mp.weixin.qq.com/s?src=11&amp;amp;timestamp=1798096080&amp;amp;ver=7167) ⭐️ 7.0/10

Tencent&\#x27;s Hunyuan team released and open-sourced Hy4.1 flash on December 24, a mixture-of-experts model with 220 billion total parameters and 12 billion active per token. It accepts image and text input, supports a 1-million-token context window, and is priced at the same level as Hy4 flash. The company reports a 74.9% task success rate on OSWorld 2.1, 6.8 percentage points higher than Hy4 flash, alongside stronger office and front-end development capabilities. Tencent also updated its flagship Hy4 to reduce overthinking and token use at an unchanged price.

telegram · zaihuapd · Dec 24, 07:34

**「Background」** Hy4.1 flash is the successor to Tencent&\#x27;s Hy4 flash, the lower-cost tier in a Hy model family that also includes the flagship Hy4. Tencent positions Hy4.1 flash as its most cost-effective Hy model to date, continuing the role Hy4 flash played in the lineup \(tool-2-1\).

**「Impact」** Teams evaluating models for desktop automation and long-document office work now have a same-priced candidate with a reported 6.8-point OSWorld 2.1 gain and a 1-million-token context window. The announcement does not provide licensing terms or full evaluation details, so adopters would need to verify both before relying on the benchmark result.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/Tencent-Hunyuan/Hy4.1-flash">GitHub - Tencent - Hunyuan / Hy 4 . 1 - flash · GitHub</a></li>

</ul>
</details>

**Tags**: `#Tencent Hunyuan`, `#open-source models`, `#mixture-of-experts`, `#multimodal LLM`, `#computer-use agents`

---

<a id="item-tech-news-7"></a>
### [Dreame Shelves Hong Kong IPO as Local-Government Funding Tightens, Reuters Says](https://www.reuters.com/business/retail-consumer/how-chinas-dreame-went-2-billion-state-pledges-bailout-2026-12-24) ⭐️ 7.0/10

Reuters, citing about 20 people familiar with the matter, reported that Dreame has shelved a planned 2027 Hong Kong IPO that had been discussed at a roughly RMB 70 billion valuation. The report says the hardware maker&\#x27;s expansion relied heavily on local-government money: 23 of 29 funds linked to its Sky Factory had local-government participation, with cumulative pledged contributions of RMB 14.2 billion. After local-fund approvals tightened in June, Dreame faced funding shortfalls and creditor demands, shut down its satellite, car-making and aviation units, and cut headcount by about 10,000 in four months to 13,000, according to the report. It ultimately turned to JD.com for a bailout, Reuters said.

telegram · zaihuapd · Dec 24, 10:17

**「The funding model behind Dreame’s expansion」** Dreame’s expansion relied heavily on local-government capital: 23 of the 29 funds linked to its Sky Factory unit had local-government participation, with 142 billion yuan in pledged contributions directed toward more than 80 startups. Former employees told Reuters that the company treated such government money as an alternative revenue source, making the later tightening of local-fund approvals a direct constraint on its expansion plans.

**「Impact」** For suppliers, creditors, and the more than 80 startups funded through Sky Factory-affiliated funds, the reported halt in local-government funding and resulting debt-collection pressure create a direct counterparty and financing risk. JD said its investment is intended to help Dreame restore continuity of operations, but the supplied report gives no amount or terms, leaving it unclear how far that support extends beyond Dreame itself.

<details><summary>References</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261222A0E8VT00">刘强 东 为何救俞浩于水火？_ 腾讯新闻</a></li>

</ul>
</details>

**Tags**: `#科技产业`, `#硬件`, `#融资与IPO`, `#裁员`, `#地方国资`

---