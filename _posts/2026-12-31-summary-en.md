---
layout: default
title: "Horizon Summary: 2026-12-31 (EN)"
date: 2026-12-31
lang: en
---

> From 32 items, 6 important content pieces were selected

---

**Technology News**
1. [US agencies urge faster post-quantum migration with NIST deadlines](#item-tech-news-1) ⭐️ 8.0/10
2. [40C3 Talk Shows How Terminal Emulators Leak Fingerprints](#item-tech-news-2) ⭐️ 8.0/10
3. [Ladybird releases Windows alpha for its independent browser engine](#item-tech-news-3) ⭐️ 7.0/10
4. [Deep dive into USB-C cable and power-delivery interoperability](#item-tech-news-4) ⭐️ 7.0/10
5. [China Issues First Mandatory L2 Assistance Standard, Effective 2027](#item-tech-news-5) ⭐️ 7.0/10
6. [Open-source UEFI tool unlocks fused-off CUDA cores on RTX 40 GPUs](#item-tech-news-6) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [US agencies urge faster post-quantum migration with NIST deadlines](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

Five U.S. government agencies issued a follow-up joint statement on December 30, 2026, urging faster migration to post-quantum cryptography. NIST guidance updated the same day says elliptic-curve algorithms smaller than 384 bits are now deprecated and will be disallowed after December 31, 2027. It also names DSA, deprecated Diffie-Hellman groups, and pairing-based cryptography as among the most vulnerable classes requiring immediate mitigation. The guidance says RSA and other algorithms are deprecated after the end of 2028 and proposed for full prohibition after the end of 2032.

hackernews · ledoge · Dec 30, 22:10 · [Discussion](https://news.ycombinator.com/item?id=51125217)

**「Background」** The joint statement is a follow-up to earlier U.S. government post-quantum guidance, including NSA&\#x27;s Commercial National Security Algorithm \(CNSA\) guidance and NIST/CISA recommendations for transitioning elliptic-curve cryptography. Those earlier recommendations provide the migration framework that the new statement urges agencies to accelerate.

**「Migration planning」** Organizations relying on P-256, Ed25519, or other elliptic-curve algorithms below 384 bits need to inventory certificates, signatures, and key-exchange dependencies now, since the guidance marks them deprecated and disallows them after Dec. 31, 2027; RSA systems face a later but fixed transition window, with deprecation after 2028 and a planned prohibition after 2032. NIST presents its transition report as a resource for technology providers as well as federal agencies, so vendors and operators should align their roadmaps with those dates.

**「Community discussion」** Commenters disagreed on how much is new: LawnGnome said the guidance adds specificity on algorithm classes and individual algorithms and that an official source is useful, while jawns called it a reiteration with greater urgency. Others raised unresolved questions about how it affects FIPS encryption requirements under NIST 800-171/CMMC 2.0 and why the statement emphasizes Diffie-Hellman and pairing-based schemes.

<details><summary>References</summary>
<ul>
<li>USG Follow-Up Joint Statement on Post-Quantum Cryptography &gt; National Security Agency/Central Security Service &gt; Press Release View</li>
<li>USG Follow-Up Joint Statement on Post Quantum Cryptography | CISA</li>
<li><a href="https://www.nist.gov/news-events/news/2026/10/nist-report-provides-guidelines-transition-post-quantum-cryptography">NIST Report Provides Guidelines for Transition to Post ...</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#NIST`, `#cryptography policy`, `#elliptic-curve cryptography`, `#security migration`

---

<a id="item-tech-news-2"></a>
### [40C3 Talk Shows How Terminal Emulators Leak Fingerprints](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 8.0/10

A 40C3 talk, “Fingerprinting the Terminally Online,” examines how much a terminal emulator reveals when an application sends several kilobytes of carefully crafted escape sequences. It covers fingerprinting through Unicode character-width measurements and the latency of automatic Cursor Position Report responses, and includes a demonstration of client leaks.

hackernews · ryan-c · Dec 30, 13:37 · [Discussion](https://news.ycombinator.com/item?id=51118740)

**「Background」** Terminal emulators respond to escape-sequence queries such as cursor position reports, and implementations can differ in their Unicode width measurements and response timing. Prior work by commenter jquast includes ttyscan, a terminal capability scanner that sends queries and follows them with cursor position reports to detect non-responding automation, and the wcwidth library for measuring character display width.

**「Impact」** For terminal users, the practical concern is that programs able to send escape sequences may distinguish emulator software through its behavior rather than asking it to self-identify, which is the exposure illustrated by the talk’s client-leak demonstration.

**「Community discussion」** Commenter jquast said they have worked on terminal fingerprinting for years, citing unique Unicode width measurements and Cursor Position Report response latency in their ttyscan project. Another commenter argued that automatic detection of 256-color or 24-bit ANSI support relies on unreliable heuristics and is privacy-invasive, preferring that programs ask users what output they want or can see.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/jquast/wcwidth">jquast /wcwidth: Python and C11 library that measures the width of...</a></li>
<li><a href="https://opendeer.net/en/repo/jquast/ttyscan">ttyscan · terminal capability scanner · OpenDeer</a></li>

</ul>
</details>

**Tags**: `#terminal-emulators`, `#fingerprinting`, `#privacy`, `#security`, `#escape-sequences`

---

<a id="item-tech-news-3"></a>
### [Ladybird releases Windows alpha for its independent browser engine](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

Ladybird, an independent browser engine written from scratch, has released an alpha build for Windows. The release extends the non-Chromium, open-source project to Windows users, but the supplied announcement provides no version number, system requirements, or compatibility details, and the build remains an alpha rather than a production-ready browser.

hackernews · frabjoused · Dec 30, 16:50 · [Discussion](https://news.ycombinator.com/item?id=51120999)

**「Background」** Ladybird is an open-source web browser released under the BSD 2-Clause License and developed by the Ladybird Browser Initiative, a nonprofit organization focused solely on the browser. The project describes itself as a new browser engine built from scratch and backed by a 501\(c\)\(3\) nonprofit, with alpha builds listed for Windows, macOS, and Linux.

**「Embedding and compatibility considerations」** Developers choosing a browser runtime for desktop apps gain a Windows build as a candidate embedding target: one commenter already uses Ladybird as a render back-end, and an open project issue notes that Tauri permits custom runtimes, so a third-party adapter could target the documented LibWebView interface instead of the Ladybird team maintaining an Electron-style framework. Because this release is an alpha — and one commenter testing on macOS reported roughly 50–100 ms of extra latency for an intensive WebAssembly instrument versus Chrome — teams should treat it as evaluation material rather than a drop-in production replacement for Electron or Tauri.

**「Community discussion」** Commenters saw strong potential in Ladybird as an embeddable non-Chromium engine, with one saying they already use it as a render backend, while hands-on reports described slower canvas and WebAssembly performance than Chrome on macOS alongside fast browsing and memory that dropped after heavy sites were closed. One commenter reported memory rising from 112 MB on an empty start to about 1.5 GB with five or six heavy sites, and another noted that the browser made no immediate outbound requests on first launch.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Ladybird_%28web_browser%29">Ladybird (web browser ) - Wikipedia</a></li>
<li><a href="https://ladybird.org/">Ladybird is a truly independent web browser , backed by a non-profit.</a></li>
<li><a href="https://tech-insider.org/tauri-vs-electron-2026/">Tauri vs Electron: 101x Smaller Installers, Similar Memory</a></li>
<li><a href="https://github.com/LadybirdBrowser/ladybird/issues/4341">Embedded version of Ladybird · Issue #4341 · LadybirdBrowser ...</a></li>

</ul>
</details>

**Tags**: `#browser engines`, `#open source`, `#Windows`, `#web browsers`, `#cross-platform`

---

<a id="item-tech-news-4"></a>
### [Deep dive into USB-C cable and power-delivery interoperability](https://chuck.is/usb-c/) ⭐️ 7.0/10

A detailed explainer examines the hidden complexity and interoperability failures of USB-C cables, chargers, and devices. It is aimed at hardware and systems readers and covers compliance problems alongside practical diagnostic tools.

hackernews · speckx · Dec 30, 17:21 · [Discussion](https://news.ycombinator.com/item?id=51121362)

**「USB-C power negotiation」** USB-C charging relies on resistor-based signaling in cables and devices before USB Power Delivery negotiates a power profile; the 56 kΩ pull-up is one such marker, and its absence can cause slow charging. Because this negotiation depends on the charger, cable, and device, a limiting component may be hard to identify from the charging behavior alone.

**「Practical consequences for users」** For readers troubleshooting USB-C gear, a device that refuses to charge may be the faulty party rather than the cable or charger: commenters report cheap devices whose USB-C ports lack the resistors needed to request power from a standards-compliant PD charger, and one suggests carrying a short USB-A-to-USB-C cable as a workaround. That compliance gap is being narrowed by regulation — EU Directive 2022/2380 requires a USB-C port and, above 15 W, USB PD on twelve device types from 28 December 2024 and on laptops from 28 April 2026 — so non-compliant hardware will increasingly be older or non-EU stock, though the directive does not address cable capability labeling or diagnostics.

**「Community discussion」** One commenter argued that USB-C has mostly pushed cable complexity one level deeper, replacing obvious physical incompatibility with silent failures that do not identify whether the cable, port, or device is at fault. Others reported cheap USB-C devices that will not charge from PD-compliant chargers, with one commenter attributing this to two resistors, and recommended diagnostics including whatcable on macOS and usbeehive or the usbee GNOME extension on Linux; another commenter valued being able to standardize on USB-C, while a further commenter asked whether a compliance registry exists.

<details><summary>References</summary>
<ul>
<li><a href="https://www.whatcable.uk/">WhatCable: Know what your USB-C cable can really do</a></li>
<li><a href="https://www.raydingcable.com/usb-c-56k-resistor/">USB-C Cable 56kΩ Resistor Explained | RayDing Cable</a></li>
<li><a href="https://safeguard.sh/resources/blog/charging-ports-evolution-usb-c-pd-qi2-and-juice-jacking">Charging Ports: USB - C , USB PD, Qi2, the EU Rule... | Safeguard Blog</a></li>

</ul>
</details>

**Tags**: `#usb-c`, `#hardware`, `#standards`, `#interoperability`, `#diagnostics`

---

<a id="item-tech-news-5"></a>
### [China Issues First Mandatory L2 Assistance Standard, Effective 2027](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 7.0/10

China&\#x27;s State Administration for Market Regulation announced on 30 December 2026 that GB 47955—2026, the country&\#x27;s first mandatory national standard for L2 combined driving assistance, will take effect on 1 January 2027. The standard divides systems into three function categories—basic single-lane, basic multi-lane and navigate-on-pilot assistance—and sets requirements for driver-state monitoring, human-machine interaction that clarifies driver and system responsibility, and data recording. Its test scenarios include domestic road situations such as construction-zone recognition and response and roundabout driving.

telegram · zaihuapd · Dec 30, 13:38

**「背景」** 该标准由工业和信息化部组织制定并归口，并于2026年6月27日经国家市场监督管理总局、国家标准化管理委员会批准发布；此前的2025年9月已有公开征求意见稿及编制说明。

**「Impact」** Automakers and ADAS suppliers offering these L2 functions in China will need to align driver-monitoring, human-machine interaction and data-recording software with the mandatory requirements, and validate systems against the added construction-zone and roundabout scenarios, before the January 2027 effective date.

<details><summary>References</summary>
<ul>
<li>《智能网联汽车 组合驾驶辅助系统安全要求》强制性国家标准正式发布</li>
<li>强制性国家标准 《智能网联汽车 组合驾驶辅助系统 安全要求》 （征求意见稿） 编制说明 2025年09月</li>

</ul>
</details>

**Tags**: `#automotive`, `#standards-regulation`, `#ADAS`, `#driver-monitoring`, `#China`

---

<a id="item-tech-news-6"></a>
### [Open-source UEFI tool unlocks fused-off CUDA cores on RTX 40 GPUs](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 7.0/10

An open-source UEFI-stage tool, nv-uefi-unlocker, reportedly re-enables soft-disabled CUDA cores on several RTX 40-series GPUs without hardware modification or VBIOS flashing. Community tests cited in the report claim an RTX 4050 mobile reaches 3,072 cores—about 20% more and close to an RTX 4060—for a roughly 13% benchmark gain, while an RTX 4080 is said to approach RTX 4080 Super performance and an RTX 4090 reaches 16,896 cores. The tool modifies temporary registers during UEFI so a power cycle restores the original state. It reportedly cannot bypass physical fuses, leaves memory specifications unchanged, and requires Secure Boot adjustments; the performance figures remain unverified here.

telegram · zaihuapd · Dec 31, 00:00

**「背景」** Modern NVIDIA GPUs ship with some compute units disabled, either because of binning or for product segmentation, and such blocks have generally been treated as hard to reverse without hardware modification. Earlier community efforts explored lower-level unlocking, including RTX 3080 10GB UEFI experiments, a Turing-family boot-hook project, and Windows pre-boot UEFI projects listing RTX 20/30/40 support, though these remain experimental and are still limited by physically fused-off hardware.

**「Impact」** Affected owners would need to change Secure Boot settings to run the unlocker, and because memory specifications and physical fuses remain untouched, any gains are limited to the unlocked compute units and disappear after a power cycle.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker">GitHub - physicsdolphin / nv - uefi - unlocker : UEFI pre-driver NVIDIA...</a></li>
<li><a href="https://gpu-unlock.net/projects">GPU Unlock Projects on GitHub : Linux, Windows, NixOS, vGPU</a></li>

</ul>
</details>

**Tags**: `#GPU`, `#hardware-modding`, `#RTX 40 series`, `#open-source`, `#UEFI`

---