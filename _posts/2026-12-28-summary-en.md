---
layout: default
title: "Horizon Summary: 2026-12-28 (EN)"
date: 2026-12-28
lang: en
---

> From 29 items, 6 important content pieces were selected

---

**Technology News**
1. [Asahi Linux 7.4 report details Apple Silicon trackpad and audio work](#item-tech-news-1) ⭐️ 8.0/10
2. [SK Hynix Begins Early HBM4E Mass Production With 32 GB Stack](#item-tech-news-2) ⭐️ 8.0/10
3. [Trump refuses to sign chip export control bill, which becomes law January 1, 2027](#item-tech-news-3) ⭐️ 8.0/10
4. [Nvidia AI Chips Estimated to Use 6–9% of Global EUV Capacity](#item-tech-news-4) ⭐️ 7.0/10
5. [Simon Willison amplifies Armin Ronacher&\#x27;s agentic engineering review](#item-tech-news-5) ⭐️ 7.0/10
6. [OpenAI claims internal AI proved stronger form of BSD conjecture](#item-tech-news-6) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Asahi Linux 7.4 report details Apple Silicon trackpad and audio work](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux has published its 7.4 progress report, focusing on hardware-enabling work for Apple Silicon. The report covers detailed reverse-engineering work on the Apple trackpad&\#x27;s haptic feedback and on audio sample-rate handling. The available material does not specify new device support or general availability.

hackernews · hjun1052 · Dec 27, 10:13 · [Discussion](https://news.ycombinator.com/item?id=51072336)

**「Background」** Asahi Linux is a community project that builds Linux support for Apple Silicon Macs, work that often requires reverse-engineering undocumented Apple hardware. Every Apple trackpad integrates the Taptic Engine, a force-feedback device originally developed for the iPhone to replace vibration motors and enable finer-grained haptics.

**「Community discussion」** Commenters praised the depth of Asahi&\#x27;s reverse-engineering write-ups, particularly the trackpad haptics and audio sample-rate sections, and one said they prefer Asahi for running NixOS on an M1 Pro. Another commenter said they are delaying installation until Touch ID is supported, while a further commenter asked how Asahi compares with other Linux-on-Apple-Silicon projects.

<details><summary>References</summary>
<ul>
<li><a href="https://asahilinux.org/2026/12/progress-report-7-4/">Progress Report : Linux 7 . 4 - Asahi Linux</a></li>

</ul>
</details>

**Tags**: `#Asahi Linux`, `#Apple Silicon`, `#Linux kernel`, `#reverse engineering`, `#hardware support`

---

<a id="item-tech-news-2"></a>
### [SK Hynix Begins Early HBM4E Mass Production With 32 GB Stack](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 8.0/10

SK Hynix said on December 27 that it has completed development of HBM4E and started mass production ahead of schedule, beginning with an eight-layer 32 GB stack built from eight vertically stacked 32 Gb DRAM dies. The company said the stack uses sixth-generation 10nm-class DRAM, a 12nm base die and Advanced MR-MUF packaging, with per-pin speed above 16 Gbps and more than 20% better energy efficiency than HBM4. SK Hynix began sampling a 12-layer 48 GB version in June, and Bloomberg reported that the early launch comes amid intensifying competition with Samsung Electronics.

telegram · zaihuapd · Dec 27, 06:06

**「Context: HBM4E and its predecessors」** High Bandwidth Memory stacks DRAM dies vertically and connects them through a base die, a design used to feed AI accelerators; HBM4E is SK hynix&\#x27;s next generation after HBM4, the part against which the company measures its claimed 20% power-efficiency gain. SK hynix had already begun sampling a 12-high, 48 GB HBM4E stack in June, and the 8-high 32 GB version now entering production is the first to reach volume. The stack combines 32 Gb DRAM dies on SK hynix&\#x27;s sixth-generation 10nm-class \(1c\) process with a 12nm base die and Advanced MR-MUF packaging, according to the company&\#x27;s announcement.

**「Impact」** For AI accelerator designers, initial HBM4E supply is an eight-layer 32 GB stack; the 12-layer 48 GB version that began sampling in June has not been described as entering mass production.

<details><summary>References</summary>
<ul>
<li><a href="https://news.skhynix.com/en/mass-production-hbm4e/">SK hynix Completes Development and Begins Mass Production of...</a></li>
<li><a href="https://wccftech.com/sk-hynix-hbm4e-memory-enters-mass-production-8-hi-16-gbps/">SK hynix &#x27;s HBM 4 E Memory Enters Mass Production Early With 8 -Hi...</a></li>
<li><a href="https://www.tradingview.com/news/prnewswire:9a35543c5d872:0-sk-hynix-completes-development-and-begins-mass-production-of-hbm4e/">SK hynix Completes Development and Begins Mass Production of...</a></li>

</ul>
</details>

**Tags**: `#HBM4E`, `#SK Hynix`, `#AI memory`, `#DRAM`, `#semiconductor manufacturing`

---

<a id="item-tech-news-3"></a>
### [Trump refuses to sign chip export control bill, which becomes law January 1, 2027](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 8.0/10

President Trump said he would not sign the Export Control Modernization Act of 2026, calling it unnecessary, harmful to U.S.-China relations and &quot;extremely harmful&quot; to U.S. national security, but he also said he would not veto it, so according to the report the bill becomes law automatically on January 1, 2027. The bill would move chip performance thresholds such as total processing performance and DRAM bandwidth into statute, barring exports to China of Nvidia Blackwell-class AI chips and making any easing require an act of Congress rather than agency discretion. It would also require location-verification &quot;chip security&quot; mechanisms on controlled exports, direct the Commerce Department to issue final rules within 60 days licensing remote cloud access by entities in countries of concern, replace blanket foundry licenses with per-shipment approvals, cap cumulative China and Macau shipments of a controlled chip model at 50% of U.S. deliveries, and extend controls to allied equipment such as ASML and Tokyo Electron tools including maintenance and service. Allies would have 150 days \(extendable by 90\) to align their rules or face expanded U.S. extraterritorial reach, though Samsung and SK Hynix fabs in China receive an exemption with annual equipment licensing; the report adds provisions targeting unauthorized AI model distillation, raises the civil penalty ceiling from $300,000 to $1.2 million or four times the transaction value, and requires Commerce to send Congress copies of licenses 15 days before approval. The European Commission and the Dutch government have objected to the extraterritorial provisions, according to the report.

telegram · zaihuapd · Dec 28, 01:01

**「Background」** U.S. restrictions on advanced AI chips reaching China have rested largely on Commerce Department export regulations rather than federal statute, leaving the executive branch broad discretion to tighten, waive, or reinterpret them. Those rules focused on direct hardware shipments, which the source says industry commonly worked around through third-country transfers, remote cloud access, and foundry allocation.

**「Service and allied-compliance exposure」** Equipment suppliers such as ASML and Tokyo Electron, and the fabs that rely on their tools, would need licenses not only for new exports but also for maintenance and technical service on already-installed equipment; allied governments would have 150 days, extendable by 90, to align their controls or face expanded U.S. extraterritorial enforcement. Because the European Commission and Dutch government have objected to those extraterritorial provisions, operators with China exposure should map service and spare-parts dependencies, while noting that Samsung’s and SK Hynix’s China memory fabs retain an exemption that still requires annual equipment-specific licenses.

**Tags**: `#export controls`, `#AI chips`, `#semiconductors`, `#Nvidia`, `#technology policy`

---

<a id="item-tech-news-4"></a>
### [Nvidia AI Chips Estimated to Use 6–9% of Global EUV Capacity](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Epoch AI estimates that Nvidia&\#x27;s AI chips consume 6–9% of global EUV lithography capacity, up from 1% in 2023. The analysis frames this as a measure of how much scarce leading-edge manufacturing capacity AI accelerator demand is absorbing. The figures are Epoch AI&\#x27;s estimates rather than an independently verified result.

hackernews · acossta · Dec 27, 13:29 · [Discussion](https://news.ycombinator.com/item?id=51073598)

**「Background」** EUV lithography is the extreme-ultraviolet patterning step used to print the smallest features on leading-edge logic and memory chips, and it is supplied by a single vendor, ASML, making its capacity a hard constraint on advanced-node output. Because both AI accelerator logic dies and the high-bandwidth memory stacked with them depend on EUV, Epoch AI&\#x27;s estimate of Nvidia&\#x27;s share of that capacity is a proxy for how much of the leading-edge manufacturing base AI hardware now absorbs.

**「Capacity constraints on AI chip output」** Because Nvidia&\#x27;s accelerators already absorb an estimated 6–9% of global EUV capacity, the pace of EUV tool installations now directly limits how quickly AI chip output can scale, and that capacity is shared with other leading-edge users such as CPU and GPU makers and HBM producers. ASML said in July 2026 that it would expand capacity by 30% in each of the following two years to meet what its CEO called &quot;extremely strong&quot; customer demand, a schedule that effectively sets the ceiling on near-term growth in Nvidia&\#x27;s share of lithography capacity.

**「Community Discussion」** One commenter called reliance on a single Dutch EUV supplier a vulnerable chokepoint, while another argued that a claimed 50% share for HBM used only in AI data centers would make leading-edge hardware less accessible to startups; that 50% figure is asserted in the comments, not established by the item. Other commenters asked what accounts for the remaining capacity, saying they had assumed leading-edge fabs mainly served CPUs, GPUs, and bitcoin miners.

<details><summary>References</summary>
<ul>
<li><a href="https://dzen.ru/b/azFEfXwwMgo1H5tI">Чипы Nvidia занимают растущую долю мировых мощностей EUV ...</a></li>
<li><a href="https://www.reuters.com/business/asml-tops-q2-estimates-ai-chip-demand-2026-07-15/">ASML capacity upgrade soothes AI chip bottleneck fears</a></li>
<li><a href="https://www.eetimes.com/asml-raises-outlook-plans-more-euv-capacity/">ASML Raises Outlook, Plans More EUV Capacity - EE Times</a></li>

</ul>
</details>

**Tags**: `#EUV lithography`, `#AI hardware`, `#semiconductor supply chain`, `#Nvidia`, `#capacity analysis`

---

<a id="item-tech-news-5"></a>
### [Simon Willison amplifies Armin Ronacher&\#x27;s agentic engineering review](https://simonwillison.net/2026/Dec/27/endings-and-beginnings/) ⭐️ 7.0/10

Simon Willison points to Armin Ronacher&\#x27;s end-of-year review of agentic engineering, quoting Ronacher&\#x27;s argument that open-source and free-software communities face a painful transition as large language models are trained on information in the open while &quot;the doors are being closed behind the companies that came first.&quot; Ronacher writes that the impact will reach Python, Rust and JavaScript communities alike, and that while much of the change is a genuine threat, parts of it are aligned with the values those communities fought for. Willison says he shares Ronacher&\#x27;s concern that the people who have opted out of this new world are precisely whose voices and experience are most needed to guide it. The item is commentary and analysis rather than a technical release or measured result.

rss · Simon Willison · Dec 27, 11:54

**「Background」** The linked essay is Armin Ronacher&\#x27;s own end-of-year post, which Simon Willison quotes directly. Ronacher frames it against the earlier campaign by open-source and free-software communities to secure freely available software under liberal licenses — a fight he says was won — and argues the terrain has since shifted to an environment where large language models are trained on openly available information while &quot;the doors are being closed behind the companies that came first.&quot;

<details><summary>References</summary>
<ul>
<li><a href="https://lucumr.pocoo.org/2026/12/27/endings-and-beginnings/">Endings and Beginnings | Armin Ronacher&#x27;s Thoughts and Writings</a></li>

</ul>
</details>

**Tags**: `#agentic engineering`, `#AI`, `#open source`, `#software engineering`, `#industry analysis`

---

<a id="item-tech-news-6"></a>
### [OpenAI claims internal AI proved stronger form of BSD conjecture](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 7.0/10

OpenAI says its internal AI has proved a stronger form of the Birch and Swinnerton-Dyer conjecture, one of the seven Millennium Prize problems, and has posted the result on GitHub. The claim comes six days after the company reported a proof of a weaker form on December 19. Both proofs still require independent review and verification. The model also proposed two new mathematical theories during the work, one of which spans four companion papers; London mathematics professor Abhishek Saha said this shows signs resembling recursive self-improvement.

telegram · zaihuapd · Dec 27, 13:53

**「Background」** The Birch and Swinnerton-Dyer conjecture is one of the seven Millennium Prize problems and is sometimes stated in terms of the rank of an elliptic curve. OpenAI&\#x27;s new claim follows its December 19 claim of a proof of a weaker form of BSD; both sets of results still await independent review and verification.

**「Impact」** Mathematicians cannot treat the claim as an established proof until independent verification is published, so the GitHub material is best read as a target for review rather than a solved Millennium Prize problem.

<details><summary>References</summary>
<ul>
<li><a href="https://www.datacamp.com/blog/openai-claims-proof-birch-and-swinnerton-dyer">Birch and Swinnerton-Dyer: OpenAI &#x27;s AI Proof Explained | DataCamp</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#AI for mathematics`, `#BSD conjecture`, `#proof verification`, `#research claims`

---