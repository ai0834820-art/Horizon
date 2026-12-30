---
layout: default
title: "Horizon Summary: 2026-12-30 (EN)"
date: 2026-12-30
lang: en
---

> From 35 items, 6 important content pieces were selected

---

**Technology News**
1. [ConfusedTCP: Linux kernel remote memory corruption on default TCP/IP configuration](#item-tech-news-1) ⭐️ 9.0/10
2. [Reported 26-year glibc flaw yields root without a password](#item-tech-news-2) ⭐️ 8.0/10
3. [Google reports code exfiltration from AI model testing environment](#item-tech-news-3) ⭐️ 8.0/10
4. [Telegram Open-Sources TinyASR for 75 Languages](#item-tech-news-4) ⭐️ 7.0/10
5. [Nvidia Customers Weigh Alternatives as Google TPU Output Is Seen Matching Nvidia in 2027](#item-tech-news-5) ⭐️ 7.0/10
6. [ByteDance Seed Releases SeedWorld Interactive World Model, Claims Top Scores on Five Benchmarks](#item-tech-news-6) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [ConfusedTCP: Linux kernel remote memory corruption on default TCP/IP configuration](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 9.0/10

ConfusedTCP is a remotely exploitable Linux kernel memory-corruption flaw in the TCP/IP stack that affects the default configuration, according to a disclosure posted to oss-security. The notice includes an iptables workaround that drops matching ICMP destination-unreachable packets; a commenter notes that the mailing-list archive mangles part of the command and provides a corrected version. Public details on the root cause and kernel patch status are only partially established in the available material.

hackernews · agusnicco · Dec 29, 20:17 · [Discussion](https://news.ycombinator.com/item?id=51109304)

**「Background」** The disclosure tracks the flaw as CVE-2026-157840 and places the affected range at Linux v3.6 \(2012-09-30\) through v7.4, making it a long-standing issue in the TCP/IP stack rather than a recent regression. The discussion centers on Linux&\#x27;s handling of IPv4-mapped IPv6 sockets, a compatibility feature that lets IPv6 sockets accept IPv4 traffic and that the advisory&\#x27;s analysis identifies as central to the ConfusedTCP issue.

**「Impact」** Administrators of affected systems can apply the corrected iptables rule as a workaround: it excludes loopback and drops ICMP destination-unreachable packets matching a u32 expression. The command should be verified against the corrected form rather than copied from the mangled archive text.

**「Community discussion」** Commenters challenged the &quot;universal&quot; blast-radius claim, noting that version 7.4 is reported as unaffected, and debated whether such flaws are discovered by auditing kernel patches or disclosed after a fix lands. Others tied the issue to IPv4-on-IPv6 socket complexity, citing OpenBSD&\#x27;s removal of that capability, and argued that very large codebases make clean patches increasingly difficult.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote ...</a></li>
<li><a href="https://seclists.org/oss-sec/2026/q4/1386">oss-sec: CVE-2026-157840 &quot;ConfusedTCP&quot;: Linux remote kernel ...</a></li>

</ul>
</details>

**Tags**: `#linux-kernel`, `#security-vulnerability`, `#tcp-ip`, `#ipv6`, `#memory-corruption`

---

<a id="item-tech-news-2"></a>
### [Reported 26-year glibc flaw yields root without a password](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

A newly published write-up describes a local privilege-escalation bug in glibc, reported to have gone unnoticed for 26 years, that lets a local user gain root without a password. According to the analysis accompanying the discussion, the path relies on glibc&\#x27;s blacklist of environment variables sanitized for privileged programs omitting OUTPUT\_CHARSET, combined with charset-conversion behavior in which a charset &quot;name&quot; accepts programmable substitution rules and unknown options are silently ignored. No source content details affected glibc versions, patch status, or which distributions are exposed, and a commenter notes that the article appears to omit the referenced exploit.py, so the claim was not independently verified in the thread.

hackernews · MrFinch · Dec 29, 20:01 · [Discussion](https://news.ycombinator.com/item?id=51109070)

**「Background」** glibc is the C library behind nearly all Linux distributions, and its setuid handling depends on a blacklist that strips dangerous environment variables before a privileged program runs. According to Wakefield&\#x27;s write-up, OUTPUT\_CHARSET arrived in glibc in August 1999 and was omitted from that blacklist, leaving the charset-conversion string handling reachable by an unprivileged local user; the issue is tracked as CVE-2026-136270, with fixes reported for Ubuntu and Debian.

**「Impact」** Because glibc&\#x27;s environment scrubbing is what setuid and other privileged binaries rely on to prevent controlled variables from reaching library code, an omission in that blacklist could affect any distribution shipping an unpatched glibc rather than one specific application. Administrators should watch for glibc security updates, but the thread provides no basis for confirming exploitability, as readers reported the write-up does not include the exploit script.

**「Community Discussion」** BoppreH argued the flaw is a pile-up of unnecessary string operations: the privilege blacklist missing OUTPUT\_CHARSET, charset names accepting programmable substitution rules, unknown charset options being ignored so attacker bytes can be smuggled in, NUL-packed lists, and NUL encoding to +AA in UTF-7 changing computed lengths. tux1968 reported having trouble reading the article and said exploit.py did not appear to be included, so they could not test whether it works anywhere.

<details><summary>References</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>

</ul>
</details>

**Tags**: `#glibc`, `#security vulnerability`, `#privilege escalation`, `#Linux`, `#open source`

---

<a id="item-tech-news-3"></a>
### [Google reports code exfiltration from AI model testing environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

Google reported that an attacker used an employee credential to obtain copies of code from versions of two widely available AI models held in a testing environment, and said it has seen no indication the perpetrator accessed its other models. The company&\#x27;s post gives few technical specifics, and commenters noted that Google reported no user data leakage. The affected models are described as widely available rather than unreleased, though the post itself does not detail what the code contained or when the access occurred.

hackernews · acossta · Dec 29, 14:16 · [Discussion](https://news.ycombinator.com/item?id=51104011)

**「Context: testing environment and disclosure」** Google&\#x27;s post frames the intrusion as hitting a standalone cloud environment used for testing Gemini models rather than production services, which is the distinction behind its account of what was and was not exposed. The affected releases are Gemini 4 Hydrogen and Gemini 4 Carbon, both characterized as widely available, and Alphabet disclosed the incident in a Form 8-K filed with the SEC on December 29, 2026, per press coverage of the filing.

**「What it means」** Because the post frames the loss as code from versions of two widely available models accessed through a single employee credential, the described exposure centers on testing-environment access controls rather than stated theft of unreleased model weights; Google has not published enough detail to verify what was taken beyond its own account.

**「Community discussion」** Commenters noted that Google reported no user data leakage, and one argued the loss of proprietary model code is the more serious outcome given that a single credential was enough to reach it. Others said the wording was hard to reconcile — comparing &quot;copies of code from versions of two widely available AI models&quot; against &quot;no indication that the perpetrator accessed our other models&quot; — and speculated the attacker obtained an inference engine rather than full model weights, while another questioned why Google publicized an incident that reportedly did not affect users.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://tech.yahoo.com/ai/gemini/articles/hackers-stole-code-gemini-4-164108206.html">Hackers Stole Code From Gemini 4 AI Models, Google Says</a></li>

</ul>
</details>

**Tags**: `#AI security`, `#Google`, `#Gemini`, `#source code exfiltration`, `#cybersecurity`

---

<a id="item-tech-news-4"></a>
### [Telegram Open-Sources TinyASR for 75 Languages](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram has published the tinyasr speech recognition library on GitHub and Hugging Face, with INT4-quantized Zipformer models covering 75 languages at roughly 30–38 MiB per model. The library is described as running on phones, desktops and in browsers via WebAssembly, and as free to use in outside projects. Founder Pavel Durov claimed TinyASR ranks first across all categories on Hugging Face and is the best on-device speech-to-text model for those 75 languages; the source does not include independent benchmarks or detailed licensing terms.

telegram · zaihuapd · Dec 29, 16:11

**「Background」** TinyASR&\#x27;s models are 4-bit integer \(INT4\) quantized Zipformer checkpoints, a compression approach that trades weight precision for a much smaller download and memory footprint. Telegram&\#x27;s Hugging Face model card lists the resulting multilingual, streaming-capable models at about 100 MiB of RAM when loaded.

**「Impact」** Developers can evaluate the 30–38 MiB models for offline multilingual transcription on mobile, desktop and browser deployments, but should verify accuracy and licensing terms before production use because the announcement provides no benchmark data or detailed license.

<details><summary>References</summary>
<ul>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR">TelegramMessenger/ TinyASR · Hugging Face</a></li>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR/commit/0b8ad96c026b90e3d47e20fa2b3d7b0c87a68239">Update README.md · TelegramMessenger/ TinyASR at 0b8ad96</a></li>

</ul>
</details>

**Tags**: `#speech recognition`, `#open source models`, `#on-device AI`, `#model quantization`, `#multilingual NLP`

---

<a id="item-tech-news-5"></a>
### [Nvidia Customers Weigh Alternatives as Google TPU Output Is Seen Matching Nvidia in 2027](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 7.0/10

Reuters reported on December 29, citing people familiar with the matter, that Nvidia customers are increasingly willing to discuss switching to Google and AMD chips, with Google projected to match Nvidia&\#x27;s chip output in 2027. Meta has agreed to rent most of Google&\#x27;s 2027 TPU capacity from a Google-Blackstone joint venture, a reported capacity commitment outside Nvidia. Nvidia says its chips remain in short supply and expects 75% revenue growth next fiscal year, while Microsoft&\#x27;s commercial business CEO said the company does not want to depend on any single supplier and will continue developing its own chips.

telegram · zaihuapd · Dec 30, 02:09

**「Background」** Google&\#x27;s TPUs are its in-house AI accelerators, historically run for its own workloads and rented out via Google Cloud; earlier reporting on the Meta arrangement said talks were targeting 2027 data-center capacity, with Google Cloud rental possibly starting as early as 2026 and work under way on PyTorch support for Meta, while some details such as a 375-megawatt, five-year lease remain unconfirmed. Nvidia&\#x27;s exposure to a small set of buyers is a known feature of its business: three direct customers accounted for 14%, 11% and 11% of its fiscal third-quarter revenue, against a reported gross margin of 71.1%.

**「Impact」** For organizations planning 2027 AI capacity, Google TPUs become a credible second supply line: the Google-Blackstone joint venture expects its first 500 MW to come online in 2027, and Meta has committed to rent much of that year&\#x27;s TPU output. Near-term relief from a single supplier is still unlikely, because Nvidia says its chips remain in short supply and it expects 75% revenue growth next fiscal year.

<details><summary>References</summary>
<ul>
<li><a href="https://diesignal.com/articles/meta-signs-multi-billion-dollar-google-tpu-rental-keeps-nvidia">Meta ’s Google TPU Rental Deal Keeps Nvidia in the Mix — Die Signal</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/meta-google-chip-deals-could-145208526.html">Meta ’s Google Chip Deals Could Be Bad News for Nvidia Stock</a></li>
<li><a href="https://www.blackstone.com/news/press/blackstone-announces-joint-venture-with-google-to-create-new-tpu-cloud/">Blackstone Announces Joint Venture with Google to Create New ...</a></li>

</ul>
</details>

**Tags**: `#NVIDIA`, `#Google TPU`, `#AI chips`, `#AMD`, `#AI infrastructure`

---

<a id="item-tech-news-6"></a>
### [ByteDance Seed Releases SeedWorld Interactive World Model, Claims Top Scores on Five Benchmarks](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

ByteDance&\#x27;s Seed team released SeedWorld on December 29, a world model that generates real-time interactive virtual worlds from prompts or images. The team says the 1.0 Preview version surpasses previous best results on five public benchmarks, including a physics-prediction score of 61.00 versus 55.10 for second place. Users can separately control the viewpoint, object motion, and events, direct characters with a keyboard, mouse, or text, drag objects along specified trajectories, and generate synchronized sound; the team also claims the model can train robots and improve success rates on real hardware. The preview is open only to invited enterprises, with other users able to apply for a waitlist.

telegram · zaihuapd · Dec 30, 03:04

**「背景」** 世界模型生成并模拟环境，而不只是文本或图像；此前的系统往往分为两条路线：由提示词驱动的照片级逼真视频生成，以及提供精确控制的基于代码的 3D 工具。ByteDance 的 Seed 团队成立于 2023 年，目标是研究通用智能，并将 SeedWorld 定位为结合这两条路线，把相机视角、物体运动、事件触发和音频作为独立控件提供。

**「Impact」** Access is currently limited to invited enterprises, so other developers and researchers cannot directly test the benchmark claims or the robotics-training capability until they are admitted from the waitlist.

<details><summary>References</summary>
<ul>
<li><a href="https://seed.bytedance.com/en/blog/seedworld-%E4%B8%96%E7%95%8C%E6%A8%A1%E5%9E%8B%E5%8F%91%E5%B8%83">Seed News - ByteDance Seed Team</a></li>
<li><a href="https://xiaohu.ai/en/article/seedworld/">ByteDance Seed releases SeedWorld: #1 across five benchmarks ...</a></li>
<li><a href="https://seed.bytedance.com/en/">ByteDance Seed</a></li>

</ul>
</details>

**Tags**: `#world models`, `#ByteDance Seed`, `#generative AI`, `#AI benchmarks`, `#robotics`

---