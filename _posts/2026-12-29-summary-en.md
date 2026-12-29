---
layout: default
title: "Horizon Summary: 2026-12-29 (EN)"
date: 2026-12-29
lang: en
---

> From 33 items, 11 important content pieces were selected

---

**Technology News**
1. [OpenSSH 10.7 ships large fix batch, begins classical cryptography response](#item-tech-news-1) ⭐️ 8.0/10
2. [Reported Ansible Galaxy compromise prompts integrity checks since December 7](#item-tech-news-2) ⭐️ 8.0/10
3. [China&\#x27;s First AI Law Draft Submitted for Initial Review](#item-tech-news-3) ⭐️ 8.0/10
4. [Investigative account traces recovery of the Morris Worm&\#x27;s source code](#item-tech-news-4) ⭐️ 7.0/10
5. [A SpaceX Odyssey: Hacking the Starlink User Terminal](#item-tech-news-5) ⭐️ 7.0/10
6. [Check utility targets Claude Desktop&\#x27;s alleged hidden device check](#item-tech-news-6) ⭐️ 7.0/10
7. [Linux man-pages project halts maintenance due to lack of funding](#item-tech-news-7) ⭐️ 7.0/10
8. [Critical Cacti flaw allows unauthenticated admin account creation under specific nginx setup](#item-tech-news-8) ⭐️ 7.0/10
9. [OpenAI Says Codex Cloud Can Build and Preview iOS Apps on iPhone](#item-tech-news-9) ⭐️ 7.0/10

**Technology Blog**
1. [MAGI-2 on vLLM-Omni: Serving a 482B MoE Diffusion Model](#item-tech-blog-1) ⭐️ 8.0/10
2. [vime v0.4.0: Async RL Rollout, Sparse Weight Sync, Online Speculative Decoding](#item-tech-blog-2) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [OpenSSH 10.7 ships large fix batch, begins classical cryptography response](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 ships an unusually large batch of bug fixes, some with security impact, according to release notes quoted in the discussion. The project says more changes were committed in the 2.5 months between openssh-10.6 and 10.7 than in all of 2025. It also presents the project&\#x27;s initial response to growing uncertainty about classical cryptography, especially finite-field and elliptic-curve cryptography in 256-bit prime fields.

hackernews · hellcow · Dec 28, 13:41 · [Discussion](https://news.ycombinator.com/item?id=51087429)

**「Background」** OpenSSH 10.7 and 10.7p1, released on 28 December 2026, follow version 10.6 by roughly two and a half months, and the release notes describe that interval as containing more commits than the whole of 2025. The project also says it has recently received a large number of security bug reports, many of them findings from AI models or produced with AI assistance, which contextualizes the volume of fixes in this release.

**「Impact」** Administrators running OpenSSH 10.6 or earlier have a concrete reason to prioritize testing and deployment of 10.7: the maintainers report security-impacting fixes in a release with more commits in 2.5 months than in all of 2025.

**「Community Discussion」** One commenter welcomed what they described as the removal of compression at this layer as a separation-of-concerns improvement, while another asked whether a shift back to ECDSA would revive nonce-reuse risks and what non-obvious operational guidance, such as VM entropy configuration, might apply. A third commenter asked whether a smaller, modern-only subset of OpenSSH capabilities exists for deployments that want to minimize attack surface.

<details><summary>References</summary>
<ul>
<li><a href="https://www.openssh.org/releasenotes.html">OpenSSH: Release Notes</a></li>
<li><a href="https://news.lavx.hu/article/openssh-10-7-ships-unprecedented-bug-fixes-and-post-quantum-defaults">OpenSSH 10.7 ships unprecedented bug fixes and post-quantum ...</a></li>

</ul>
</details>

**Tags**: `#OpenSSH`, `#security`, `#cryptography`, `#post-quantum`, `#open-source`

---

<a id="item-tech-news-2"></a>
### [Reported Ansible Galaxy compromise prompts integrity checks since December 7](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

A reported compromise of Ansible&\#x27;s official Galaxy registry has prompted guidance to verify the integrity of collections downloaded since December 7, including downloads made directly or through a mirror or cache. The available account does not detail the attack mechanism, identify affected collections, or confirm the compromise&\#x27;s full scope.

hackernews · geerlingguy · Dec 28, 17:00 · [Discussion](https://news.ycombinator.com/item?id=51090466)

**「Background」** Ansible Galaxy is the official registry from which users download reusable Ansible collections for their automation environments. Given the reported compromise, guidance calls for comparing installed files with a trusted copy or verifying a signed collection’s manifest with a trusted key.

**「Exposure checks and credential review」** Organizations that downloaded collections from Ansible Galaxy, including through a mirror or cache, on or after December 7 should inventory installed versions and verify their integrity before redeploying them. Third-party analysis reports that the attacker targeted Galaxy credentials and users&\#x27; GitHub OAuth tokens, so maintainers whose credentials were usable during the exposure window should review and rotate them.

**「Community discussion」** Commenters described package repositories as an especially high-risk target and discussed reducing exposure by self-hosting services behind a VPN. One commenter cross-posted instructions for identifying installed collections and roles, including versions, paths, sources, and install dates, after reporting that an earlier comment&\#x27;s code snippets had stopped working.

<details><summary>References</summary>
<ul>
<li>Lava Uncovers Breach of Ansible’s Official Registry | LAVA</li>
<li>Ansible Galaxy outage was a security breach via a zero-day, researchers say | MLQ.ai</li>
<li><a href="https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure">Ansible Galaxy Compromise: What We Verified Across 1,026 ...</a></li>
<li><a href="https://hol.org/blog/ansible-galaxy-compromise">Ansible Galaxy compromise on 7 December 2026, collections to ...</a></li>

</ul>
</details>

**Tags**: `#supply-chain-security`, `#ansible`, `#devops`, `#open-source`, `#security-incident`

---

<a id="item-tech-news-3"></a>
### [China&\#x27;s First AI Law Draft Submitted for Initial Review](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

China&\#x27;s first draft Artificial Intelligence Law was submitted on December 28 for initial review by the 26th session of the 14th National People&\#x27;s Congress Standing Committee, according to Xinhua. The draft contains 6 chapters and 81 articles covering AI development, governance, and international cooperation, while leaving institutional space for applications in various industries. It calls for an AI coordination mechanism, a safety-risk prevention system covering the full lifecycle, tiered and classified governance, and a dynamically adapting regulatory system, and it specifies legal liability for failing safety obligations that cause risks or serious consequences. Because this is only the first reading, the provisions are not final and may change before enactment.

telegram · zaihuapd · Dec 28, 08:18

**「Background」** China&\#x27;s AI governance has so far been built from issue-specific rules rather than a single comprehensive statute, and this draft is the first AI law to be submitted to the NPC Standing Committee. In China&\#x27;s legislative process, a &quot;first review&quot; \(初次审议\) is only the opening round: the 6-chapter, 81-article text still faces further readings and revision before it could be adopted, so its specific obligations and enforcement details remain unsettled.

**「Impact」** The draft would require AI developers and operators to prepare for risk-based, lifecycle-wide compliance obligations, including tiered and classified governance and potential legal liability for safety failures. However, the initial-review stage means the final scope of those obligations and their penalties remains uncertain.

**Tags**: `#AI regulation`, `#China tech policy`, `#AI governance`, `#risk management`, `#legislation`

---

<a id="item-tech-news-4"></a>
### [Investigative account traces recovery of the Morris Worm&\#x27;s source code](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

A Stratosphere IPS blog post documents an archival investigation that recovered the original source code of the Morris Worm 38 years after the 1988 incident. According to the account, the author started from the premise that a copy had survived somewhere, built a list of more than 30 people involved in analyzing the worm in 1988, and wrote to all of them. Commenters point to a copy of the code hosted on the Internet Archive, while the provenance of the copy the author obtained remains undisclosed in the post itself.

hackernews · WaluigiBSOD · Dec 28, 22:13 · [Discussion](https://news.ycombinator.com/item?id=51095312)

**「Background」** The Morris Worm dates to 1988 and has largely been studied through contemporaneous reports and analyses rather than its original code. Stratosphere Laboratory researcher Sebastian Garcia reported recovering the original source code, binaries, and related files from archived trial materials and publishing them together for the first time.

**「Community discussion」** Commenters focused on the gaps and provenance of the recovery: one noted that Robert Morris, the worm&\#x27;s author and the one name conspicuously missing from the author&\#x27;s list of 30-plus contacts, does not appear to have been approached, and others asked whether the author filed a FOIA request with any government agencies or who actually held the archive the code came from, given the author&\#x27;s statement that he is not authorized to name it. A commenter also noted that Morris later co-founded Viaweb and Y Combinator with Paul Graham, and another linked to an Internet Archive item hosting a copy of the source code.

<details><summary>References</summary>
<ul>
<li>The recovery of the Morris Worm&#x27;s original source code, after 38 years — Stratosphere Laboratory</li>
<li>Researcher recovers original 1988 Morris Worm source code after 38 years | MLQ.ai</li>
<li>The recovery of the Morris Worm&#x27;s original source code… | TLDR</li>

</ul>
</details>

**Tags**: `#cybersecurity-history`, `#source-code-archaeology`, `#Morris-Worm`, `#malware-analysis`, `#archival-research`

---

<a id="item-tech-news-5"></a>
### [A SpaceX Odyssey: Hacking the Starlink User Terminal](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 7.0/10

The linked conference talk, “A SpaceX Odyssey: Hacking the Starlink User Terminal,” covers security research into the Starlink user terminal, but the submitted item provides only the recording link and no technical findings. In the comments, one commenter reports that SpaceX patched the reported issue the same day, paid $100,000, and flew two students to Redmond to harden the remaining stack with PAC, MDWE, and seccomp; another identifies the TFTP daemon fix at roughly 34:30 in the video. These account details come from commenters and are not independently verified by the source item.

hackernews · ersinesen · Dec 28, 13:07 · [Discussion](https://news.ycombinator.com/item?id=51086990)

**「Background」** The session covers research by TU Wien students Georg Felber and Johannes Berndorfer, who, according to university and press reports, compromised a Starlink user terminal by accessing its local network and presented the work at the Hamburg conference. Those reports say SpaceX fixed the flaw the same day it was reported and paid the pair a $100,000 bounty.

**「Impact」** Starlink user-terminal owners cannot determine from the supplied material whether their devices ran affected firmware or need to take action, because the item only links to the talk and reports no versions or remediation details.

**「Community Discussion」** Commenters highlighted SpaceX&\#x27;s reported same-day patch and its effort to harden the stack with two visiting students, with one calling the response unusually fast compared with typical IoT and router vendors. Another commenter questioned why the researchers told SpaceX rather than the Ukrainians.

<details><summary>References</summary>
<ul>
<li><a href="https://thenextweb.com/news/starlink-dish-hack-tu-wien-students-spacex-bounty">SpaceX paid 2 students $100,000 for a Starlink flaw it fixed ...</a></li>
<li><a href="https://informatics.tuwien.ac.at/news/3301">Starlink hacked: TU Wien Students take control of the ...</a></li>
<li><a href="https://interestingengineering.com/space/musks-starlink-hacked-by-students">Starlink security flaw lets students hijack its dish via ...</a></li>

</ul>
</details>

**Tags**: `#Starlink`, `#hardware hacking`, `#vulnerability disclosure`, `#embedded security`, `#conference talk`

---

<a id="item-tech-news-6"></a>
### [Check utility targets Claude Desktop&\#x27;s alleged hidden device check](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 7.0/10

A GitHub utility, Umber-Finch-check, lets users check whether Claude Desktop&\#x27;s purported hidden device check ran on their computer. The item provides no source code details or independent verification of what the check does, what data it may access, or whether Anthropic disclosed it. The release prompted debate about telemetry and transparency in a widely used AI desktop app.

hackernews · prototo3 · Dec 28, 20:36 · [Discussion](https://news.ycombinator.com/item?id=51093851)

**「What the check involved」** Reports around the check described it as an encrypted file, \`umber-finch.bin\`, whose decryption key was delivered from Anthropic&\#x27;s server only when a check started, so the inner program could not be read from the app alone.

**「What to do about it」** Users who want to know whether the device check touched their machine should note that it is now a historical audit: Tom&\#x27;s Hardware and other outlets report Anthropic has disabled the Umber Finch component, so running the check serves to confirm past exposure rather than to stop an active probe. Disabling that component does not end device data collection, since Anthropic&\#x27;s privacy policy effective December 10, 2026 still covers device type, operating system, time zone, and IP address.

**「Community discussion」** Commenters disagreed over how to characterize the check: one argued it was likely illegal because it was not mentioned in Anthropic&\#x27;s privacy policy, while others compared it to ordinary call-home telemetry and OS-level data collection. Some users criticized Anthropic&\#x27;s posture toward users and suggested publishing transparent steps and affected locations instead of distributing a script that requires code review.

<details><summary>References</summary>
<ul>
<li><a href="https://shiftdelete.net/en/claude-desktop-umber-finch-device-check-removed">Claude Desktop update removes hidden &#x27; umber - finch &#x27; device check</a></li>
<li>Anthropic disables hidden Claude Desktop device-inspection test following &#x27;spyware&#x27; accusations — &#x27;Umber Finch&#x27; component could tally keypresses, check open ports, and scan hardware to detect misuse | Tom&#x27;s Hardware</li>
<li>Claude Desktop device check is off, but other data collection remains</li>
<li>Claude Desktop Device Check Turned Off — CASRAI</li>

</ul>
</details>

**Tags**: `#privacy`, `#telemetry`, `#claude-desktop`, `#security`, `#open-source-tools`

---

<a id="item-tech-news-7"></a>
### [Linux man-pages project halts maintenance due to lack of funding](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

The Linux man-pages project is reportedly no longer maintained because of a lack of funding. The change affects Linux developers, distributors, and others who rely on the project&\#x27;s manual pages for documentation of Linux interfaces and utilities. The supplied item provides no further detail on the funding shortfall, the current maintainer, or any replacement arrangement.

hackernews · LawnGnome · Dec 28, 20:16 · [Discussion](https://news.ycombinator.com/item?id=51093501)

**「Background」** Man pages are the standard form of software documentation on Unix and Unix-like systems, covering commands, system calls, and configuration files. In the discussion, a commenter recalled that Michael Kerrisk maintained the Linux man-pages project from 2004 to 2021 before handing it over.

**「Impact」** Users and distributions that rely on the man-pages collection will need to treat its documentation as potentially stale, or arrange alternative maintenance and funding if the project is to continue.

**「Community Discussion」** Commenters debated whether AI-generated documentation can replace technical writers: wqtz argued that documentation roles have been hit hard and that “AI can do this” is now a common response, while NordSteve reported that Claude-produced documentation was poorly organized and required more human guidance. SEJeff added that Michael Kerrisk maintained the project from 2004 to 2021 and described the subsequent handovers as a huge loss.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Man_page">man page - Wikipedia</a></li>
<li><a href="https://news.ycombinator.com/item?id=51093501">Linux man - pages are no longer maintained due to lack of funding</a></li>

</ul>
</details>

**Tags**: `#linux`, `#open-source-maintenance`, `#documentation`, `#funding`, `#community-discussion`

---

<a id="item-tech-news-8"></a>
### [Critical Cacti flaw allows unauthenticated admin account creation under specific nginx setup](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 7.0/10

Cacti versions 1.2.0 through 1.2.31 are affected by a critical, unauthenticated privilege-escalation flaw when nginx forwards requests to PHP-FPM without first checking whether the requested file exists, allowing an attacker to create a permanent administrator account. The advisory rates the issue 9.8, says no fixed release is available, and notes that public proof-of-concept code exists, although no attacks have been confirmed and no CVE has been assigned; it is tracked as GHSA-qpc4-4j9q-wc9g. Researchers reproduced the issue in a lab and identified three configurations that block exploitation.

telegram · zaihuapd · Dec 28, 13:57

**「Background」** PHP-FPM can interpret a request path as a script name plus additional path information, so nginx deployments that forward PHP paths without first confirming the target file exists may reach PHP code in unexpected ways. The Cacti advisory was published on December 27, 2026, and is tracked as GHSA-qpc4-4j9q-wc9g.

**「Impact and mitigation」** Affected operators should restrict access to Cacti, add a file-existence check to the PHP location in nginx or set cgi.fix\_pathinfo=0, and audit administrator accounts and SNMP strings, since an exploited installation could retain attacker-created admin access even after the configuration is corrected.

<details><summary>References</summary>
<ul>
<li>Cacti Auth Bypass Creates Admin Account (GHSA-qpc4-4j9q-wc9g) | Ostorlab</li>
<li>Critical Login Bypass Exposes Cacti Admin Access on nginx | TMC Insight</li>

</ul>
</details>

**Tags**: `#security vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`, `#network monitoring`

---

<a id="item-tech-news-9"></a>
### [OpenAI Says Codex Cloud Can Build and Preview iOS Apps on iPhone](https://x.com/OpenAIDevs/status/2137619257206976604) ⭐️ 7.0/10

OpenAI Developers said on December 28 that users can now build and preview iOS apps directly on an iPhone through Codex Cloud without configuring Xcode. According to the announcement, users can describe an iOS app from desktop or mobile, see a live preview alongside the conversation, and iterate on it. In a demonstration, the prompt “add a backflip to the iOS game” led the model to modify Tricks.swift and add a Flip button that can be tapped mid-air. The item is a secondary report of the vendor’s claim and provides no independent verification or technical details about build requirements or device compatibility.

telegram · zaihuapd · Dec 29, 02:35

**「Why Xcode and a Mac were the usual barrier」** Building iOS apps conventionally requires Apple’s Xcode toolchain on a Mac, so trying even a small prototype usually means setting up a local development environment before it can run. Codex Cloud shifts that build-and-preview loop into a hosted coding environment accessible through ChatGPT, allowing an iPhone or iPad preview without local Xcode setup, though 9to5Mac notes that some workflows still require a Mac.

**「Impact」** For developers, the claimed workflow could allow quick iOS prototyping and iteration from an iPhone without an Xcode setup. The report does not specify whether Xcode or a Mac is still required for final builds, testing, or App Store submission.

<details><summary>References</summary>
<ul>
<li><a href="https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/">Codex Cloud lets you preview iPhone apps without a Mac - 9to5Mac</a></li>
<li><a href="https://www.macobserver.com/news/openai-codex-lets-you-build-iphone-apps-without-setting-up-xcode/">OpenAI Codex Lets You Build iPhone Apps Without Setting Up Xcode</a></li>

</ul>
</details>

**Tags**: `#AI coding agents`, `#iOS development`, `#Codex Cloud`, `#mobile development`, `#developer tools`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [MAGI-2 on vLLM-Omni: Serving a 482B MoE Diffusion Model](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** Serving Sand.ai&\#x27;s MAGI-2, a 482B-parameter diffusion transformer that jointly denoises video and stereo audio, requires distributing a very large mixture-of-experts model while keeping attention over long video sequences tractable. vLLM-Omni added day-0 support and measured several routing, precision, attention, and offload configurations.

**「Solution」** The integration shards MAGI-2&\#x27;s 36 MoE layers by routing head: each of 16 heads selects 8 of 256 experts, and with eight-way Ulysses each worker owns two heads and all their experts. Workers project tokens into 16 vectors of width 512, exchange the full sequence, run routing and expert computation locally, then return the reduced per-head vectors, keeping the all-to-all payload to one 512-element vector per head in each direction. FlashInfer groups token rows by expert and batches the projections. On eight B300s, switching routed experts from BF16 to NVFP4 cut peak PyTorch allocation from 173.42 to 89.41 GiB, while generation time stayed near 111–113 seconds and RGB mean absolute error rose from 1.44 to 7.23; the team cautions that each configuration was timed once. Sol-Attn&\#x27;s block-sparse attention improved operator latency by up to 3.55× on RTX PRO 6000 and 3.31× on RTX 5090 at 93,795 tokens, while keeping audio, text, and reference blocks dense, but the B300 video runs used dense attention. H100 prefetch traces showed stalls with Sol-Attn in one four-second case, and B200 tests found that keeping 22 rather than 8 layers resident reduced transfer volume without a large per-step gain, leaving full-request effects unresolved.

**「Takeaway」** The report&\#x27;s larger point is that serving a 482B MoE diffusion transformer is a co-design problem: routing-head-aligned expert sharding, precision choice, sparse attention, and offload residency each shift memory, latency, and output fidelity in ways that must be measured for the workload.

**Tags**: `#mixture-of-experts`, `#diffusion-models`, `#inference-optimization`, `#quantization`, `#distributed-inference`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0: Async RL Rollout, Sparse Weight Sync, Online Speculative Decoding](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · Dec 29, 00:00

**「Background」** Reinforcement learning training couples large-scale rollout generation with frequent policy updates, and as inference clusters grow, request scheduling, weight synchronization, and train-rollout mismatch can become bottlenecks. vime v0.4.0 addresses these issues while extending its workflow across NVIDIA CUDA, Ascend NPU, and AMD ROCm.

**「Solution」** The release spreads request scheduling, scoring, and filtering across Ray nodes so rollout capacity scales with the cluster; PipelineRL also pauses decoding and preserves request state and KV cache during weight sync. In an author-reported GRPO run on 2×16 NPUs with Qwen3.5-35B-A3B, rollout time per step fell 15.15% and end-to-end throughput rose 19.22%. Weight updates use vLLM’s Weight Transfer framework, while sparse delta synchronization sends only changed values and indices after comparing each Megatron shard with an initial snapshot. On Qwen3-30B-A3B, the authors report payload dropping from 56.87 GiB to 0.38 GiB and sync time from 31.63 s to 12.58 s across three post-initial updates, with outputs matching a full checkpoint. Online DSpark and EAGLE3 draft models train on Actor features and publish updated weights to running vLLM engines; in a 30-round Qwen3-30B-A3B run, DSpark delivered a 2.02× rollout speedup and 1.21× faster full training steps, while EAGLE3 delivered 1.83× and 1.13×. New tools diagnose train-rollout inconsistency and support recovery, including Weight Checker, Trace Replay, score centering, request resumption, and engine restart. These are first-party benchmarks with limited methodological detail and independent validation.

**「Takeaway」** vime argues that decoupling rollout scheduling and weight transport, combined with online-adapted speculative drafts, can materially accelerate RL training without sacrificing numerical consistency, though its reported gains await broader independent validation.

**Tags**: `#reinforcement learning`, `#vLLM`, `#asynchronous rollout`, `#speculative decoding`, `#weight synchronization`

---