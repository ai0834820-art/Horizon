---
layout: default
title: "Horizon Summary: 2026-12-13 (EN)"
date: 2026-12-13
lang: en
---

> From 22 items, 5 important content pieces were selected

---

**Technology News**
1. [OpenAI abc conjecture preprint prompts debate on Lean proof claims](#item-tech-news-1) ⭐️ 9.0/10
2. [MediaTek Wi-Fi drivers reportedly enable WPA2/WPA3 bypass](#item-tech-news-2) ⭐️ 8.0/10
3. [Home Assistant 2026.12.2 ships critical security fix, linked to orjson flaws](#item-tech-news-3) ⭐️ 8.0/10
4. [Low-cost GPU analysis reports re-used images in Alzheimer&\#x27;s papers](#item-tech-news-4) ⭐️ 7.0/10
5. [SECOM Trust issued 1.01M certificates with predictable serial numbers](#item-tech-news-5) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenAI abc conjecture preprint prompts debate on Lean proof claims](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf) ⭐️ 9.0/10

The OpenAI math repository on GitHub hosts a preprint dated December 11, 2026, titled &quot;The abc conjecture,&quot; and Hacker News discussion points to a large accompanying Lean formalization. Commenters report about 100,000 lines of Lean proof in total—roughly 27,000 for abc and 70,000 for transcendence, excluding mathlib—and link to repository notes claiming Lean also proves the classical and generalized Riemann hypotheses. The supplied material contains no paper text, so the mathematical claims and the reported formalization cannot be independently assessed here. The item is a preprint; peer review and independent validation are not established by the available evidence.

hackernews · asdfologist · Dec 12, 18:11 · [Discussion](https://news.ycombinator.com/item?id=50867875)

**「Background」** The abc conjecture is a central number-theory claim about coprime positive integers satisfying a + b = c: roughly, the product of the distinct prime factors of abc should rarely be much smaller than c, a constraint with broad consequences for Diophantine equations. The preprint arrives amid a wave of AI-assisted mathematics in which Lean formalization is used to make proofs machine-checkable; a running Wikipedia list of such discoveries recorded independent expert verification as pending in early December 2026.

**「Impact」** The reported ~100,000-line Lean development, excluding mathlib, means independent checking would require building and reviewing that codebase—substantially more than reading a short preprint—before the claims can be treated as established.

**「Community Discussion」** Commenters focused on overlap with Levent Alpöge&\#x27;s earlier claim: one noted repository notes saying Alpöge announced on December 7, 2026 that he and a colleague used Claude to obtain results on related Lean problem statements, while another asked why those results had not been released. The thread treated the possibility of two distinct Riemann Hypothesis proofs within three weeks as striking but did not establish verification.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/List_of_mathematical_discoveries_made_with_artificial_intelligence">List of mathematical discoveries made with artificial... - Wikipedia</a></li>
<li><a href="https://www.datacamp.com/blog/abc-and-vojta-conjectures-claudes-new-proof-claims">ABC and Vojta Conjectures : Claude&#x27;s New Proof Claims | DataCamp</a></li>

</ul>
</details>

**Tags**: `#abc-conjecture`, `#lean`, `#formal-verification`, `#ai-for-math`, `#number-theory`

---

<a id="item-tech-news-2"></a>
### [MediaTek Wi-Fi drivers reportedly enable WPA2/WPA3 bypass](https://www.openwall.com/lists/oss-security/2026/12/12/5) ⭐️ 8.0/10

A Dec. 12 oss-security disclosure reports severe flaws in MediaTek access-point Wi-Fi drivers that can bypass WPA2/WPA3 authentication, recover WPA3 SAE session keys and trigger pre-authentication reboots. Security researcher Mohammed al-Ramadany says he demonstrated the issues on a GL.iNet GL-MT6000 router using MediaTek&\#x27;s mt\_wifi driver, joining a WPA2 or WPA3 network without a password, and that every firmware version he checked was unfixed. The flaws are relevant to widely deployed MediaTek-based routers and access points, including OpenWrt hardware, though the disclosure does not establish a complete affected-device list and is not an independently verified advisory.

hackernews · throwaway887228 · Dec 12, 17:42 · [Discussion](https://news.ycombinator.com/item?id=50867581)

**「Background」** MediaTek&\#x27;s mt\_wifi driver, used on its own Wi-Fi SoCs, differs from the open-source mt76 driver in that it performs authentication, the 4-way handshake, SAE, and WPS inside the kernel rather than handing those functions to hostapd. The reported flaws were exercised over the air against a single GL.iNet GL-MT6000 running firmware 4.11.4 with mt\_wifi 7.6.7.1, from a device that did not know the Wi-Fi password, so the disclosure describes that one tested configuration rather than a survey of all MediaTek-based access points.

**「Who needs to act」** Operators of MediaTek-based access points — the researcher tested a GL.iNet GL-MT6000, and MediaTek Wi-Fi chipsets are widely used in consumer and enterprise routers, including OpenWrt devices — should treat the Wi-Fi passphrase as unreliable access control until a fixed driver is available. Because the disclosure says the firmware versions he checked were unpatched, the practical step is to confirm a vendor fix for your specific model rather than assume switching to WPA3 closes the hole.

**「Community discussion」** Commenters highlighted how widely MediaTek SoCs are used in routers and OpenWrt hardware, and one pointed to a comparable Broadcom Wi-Fi stack flaw. Another reported that their GL.iNet MT-6000 had SSH exposed on all interfaces with password authentication enabled by default, while a commenter also recalled an older WPS authentication bypass that worked even when WPS was disabled.

<details><summary>References</summary>
<ul>
<li><a href="https://www.neoteo.com/en/mediatek-mt-wifi-wpa-bypass-reported-on-one-router">MediaTek mt_wifi WPA bypass reported on one router - NeoTeo</a></li>
<li><a href="https://seclists.org/oss-sec/2026/q4/1132">MediaTek mt_wifi AP driver: WPA2/WPA3 authentication bypass ...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">oss-security - MediaTek mt_wifi AP driver: WPA2/WPA3 ...</a></li>
<li><a href="https://www.sentinelone.com/vulnerability-database/cve-2026-20430/">CVE-2026-20430: Mediatek SDK Privilege Escalation Flaw</a></li>

</ul>
</details>

**Tags**: `#MediaTek`, `#Wi-Fi security`, `#WPA3`, `#authentication bypass`, `#OpenWrt`

---

<a id="item-tech-news-3"></a>
### [Home Assistant 2026.12.2 ships critical security fix, linked to orjson flaws](https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/) ⭐️ 8.0/10

Home Assistant published version 2026.12.2 on December 11, 2026 as a critical security update, and the release is drawing attention on Hacker News. The supplied announcement text contains no CVE identifier, affected component, or severity rating, so the specific flaw is not established here. Commenters pointed to a Trail of Bits post dated December 10, 2026 titled &quot;Unpatched critical vulnerabilities in orjson&quot; and to a related Hacker News thread, indicating the JSON library is the likely focus of the release. Users are being directed to upgrade to 2026.12.2.

hackernews · coryalthoff · Dec 12, 17:04 · [Discussion](https://news.ycombinator.com/item?id=50867211)

**「Background」** The update surfaced alongside Trail of Bits&\#x27; December 10 disclosure of unpatched critical vulnerabilities in orjson, a Python JSON library; Trail of Bits said the flaws could enable code execution and JSON cache poisoning, released a patched fork called meteorjson, and recommended pydantic\_core or Python&\#x27;s built-in json module as alternatives. The supplied item does not establish which Home Assistant components use orjson or whether 2026.12.2 directly addresses those library flaws.

**「Remote access cutoff for older versions」** Users on Home Assistant 2026.12.1 or older lose Nabu Casa&\#x27;s Link remote access until they upgrade, so installations that depend on remote connectivity should move to 2026.12.2 promptly. The same orjson flaw affects ESPHome and Music Assistant, which per the cited coverage also require updates.

**「Community discussion」** One commenter reported losing all device names after upgrading from 2026.9 on a Docker install with an external config directory, suggesting the documented name migration did not cover that setup, while another described Home Assistant upgrades as reliably simple because the UI takes a backup and then upgrades. A third user said they had upgraded and considered themselves largely protected since their instance is reachable only over WireGuard.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/">Unpatched critical vulnerabilities in orjson - The Trail of Bits Blog</a></li>
<li><a href="https://nrb.bg/en/trail-of-bits-and-openai-expose-five-unpatched-python-flaws/">Trail of Bits and OpenAI expose five unpatched Python flaws — NRB</a></li>
<li><a href="https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/">Critical security update in Home Assistant 2026 . 12 . 2</a></li>
<li><a href="https://www.smarterhome.guru/story/home-assistant-2026-12-2-fixes-orjson-flaws-link-remote-access-off-for-older-versions">Home Assistant 2026 . 12 . 2 : orjson fix, Link cut-off - SmarterHome.guru</a></li>
<li><a href="https://www.howtogeek.com/home-assistant-cuts-off-remote-access-for-older-versions-heres-why/">Home Assistant urges users to update immediately or lose remote...</a></li>

</ul>
</details>

**Tags**: `#Home Assistant`, `#security vulnerability`, `#orjson`, `#open source`, `#software updates`

---

<a id="item-tech-news-4"></a>
### [Low-cost GPU analysis reports re-used images in Alzheimer&\#x27;s papers](https://science.caseyhandmer.com/alzheimers/) ⭐️ 7.0/10

Casey Handmer reports finding re-used image regions across Alzheimer&\#x27;s research papers by using a GPU to compare image regions from the same researcher&\#x27;s papers, allowing for cropping, rescaling, rotation, mirroring, recoloring and contrast inversion. The reported run took a few days on one GPU and cost under $100, a low enough barrier that commenters questioned why journals do not screen every submission similarly. The work identifies duplicated image regions; it does not by itself establish intent or misconduct.

hackernews · momentmaker · Dec 12, 21:44 · [Discussion](https://news.ycombinator.com/item?id=50870018)

**「Context」** Image-reuse screening compares figure regions across papers while allowing for cropping, scaling, rotation, mirroring, and color or contrast changes, since duplicated panels can indicate reuse rather than independent experiments. The finding follows earlier public discussion of image reuse in Alzheimer&\#x27;s research; in the thread, a commenter identifying as an Alzheimer&\#x27;s researcher argued that falsified papers do not by themselves explain the field&\#x27;s focus on amyloid.

**「Screening cost drops to a single GPU run」** For journals and research-integrity offices, the reported cost of under $100 and a few days on one GPU — as summarized by commenters — puts routine pre-publication image screening within reach of small titles, not just large publishers; commercial services such as Proofig already sell automated image proofing to publishers and institutes. Retroactive auditing is narrower than forward screening, because commenters note retracted papers often lose their figure files and some NIH author manuscripts never included them, so a sweep can only flag duplicates that survive in the accessible record.

**「Community discussion」** Commenters focused on why journals do not run comparable low-cost image screening on every submission. A self-identified Alzheimer&\#x27;s researcher with an h-index of 35 argued that falsified papers did not lead the field down the amyloid path and that amyloid&\#x27;s causal role is one of medicine&\#x27;s most replicated findings.

<details><summary>References</summary>
<ul>
<li><a href="https://www.proofig.com/">Image Integrity &amp; Image Plagiarism Checker for Research | Proofig AI</a></li>

</ul>
</details>

**Tags**: `#research-integrity`, `#image-analysis`, `#GPU-computing`, `#scientific-publishing`, `#Alzheimers-research`

---

<a id="item-tech-news-5"></a>
### [SECOM Trust issued 1.01M certificates with predictable serial numbers](https://bugzilla.mozilla.org/show_bug.cgi?id=2096366) ⭐️ 7.0/10

SECOM Trust Systems issued about 1.01 million certificates whose serial numbers were generated from a startup-time random-number-generator seed, making the serials insufficiently random and reproducible in some issuance environments. A third-party researcher found the flaw, and Mozilla disclosed it in Bugzilla on October 30, 2026; SECOM replaced the generator and removed the time-dependent seed on November 5, so certificates issued afterward are not affected. As of November 30, 143,179 affected certificates were still valid, and the disclosure does not show that predictable serial numbers alone compromised private keys.

telegram · zaihuapd · Dec 12, 13:39

**「Why serial-number randomness matters」** TLS certificate serial numbers are assigned by the issuing CA rather than derived from the subscriber&\#x27;s key pair, so browser programs and baseline PKI expectations treat them as values that must be unique and difficult to predict. Here the weakness came from SECOM&\#x27;s issuance environment seeding its random number generator with the process start time, a pattern that makes the generated serial numbers reproducible to anyone who can guess when the service was launched.

**「Impact」** Because the November 5 fix only affects newly issued certificates, the 143,179 still-valid certificates issued earlier remain a separate remediation item for their holders; predictable serial numbers alone are not evidence of private-key compromise.

**Tags**: `#TLS certificates`, `#CA security`, `#random number generation`, `#Mozilla`, `#PKI`

---