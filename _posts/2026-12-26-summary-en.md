---
layout: default
title: "Horizon Summary: 2026-12-26 (EN)"
date: 2026-12-26
lang: en
---

> From 30 items, 4 important content pieces were selected

---

**Technology News**
1. [Google reports backdoor in Debian anacron package, versions 2.3-46 to 2.3-53](#item-tech-news-1) ⭐️ 8.0/10
2. [vLLM v0.36.0 adds FP8/NVFP4 KV cache and wider model support](#item-tech-news-2) ⭐️ 7.0/10
3. [Freenet 1.0 released as Rust rewrite of decentralized network](#item-tech-news-3) ⭐️ 7.0/10
4. [The Grug Brained Developer: Simplicity Over Complexity](#item-tech-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Google reports backdoor in Debian anacron package, versions 2.3-46 to 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

Google&\#x27;s security team says it found a backdoor in Debian&\#x27;s anacron package, affecting versions 2.3-46 through 2.3-53, that can run a 4 KB payload with root privileges. According to the team, the code was hidden in an error-fix change and has been present since December 2025. The payload&\#x27;s contents are unknown and are suspected to load additional code. Google said it verified the backdoor locally and notified Debian on December 23; no evidence of exploitation is reported.

telegram · zaihuapd · Dec 25, 04:40

**「Background」** Anacron is a Linux utility that runs scheduled tasks missed while a machine was powered off. Google researcher Charlie Schaezlein reported on the oss-security mailing list that the modification was introduced in December 2025, and coverage of the disclosure names Ubuntu and Kali Linux among the downstream distributions affected.

**「Exposure and action」** Any Debian host or derivative running an affected anacron build — a cron-style job scheduler that normally runs tasks as root — carries the reported privilege-escalation path until it is patched or removed, so operators should treat 2.3-46 through 2.3-53 as suspect and watch for Debian&\#x27;s advisory and updated package. Because the payload is said to be able to fetch further code, confirming suspicions requires examining the package on the host rather than relying on behavior alone.

<details><summary>References</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian ...</a></li>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package ...</a></li>
<li><a href="https://cybersecuritynews.com/debian-anacron-backdoor/">Google Uncovers Year-Old Backdoor in Debian’s Anacron That ...</a></li>

</ul>
</details>

**Tags**: `#supply-chain security`, `#Debian`, `#anacron`, `#backdoor`, `#root privilege escalation`

---

<a id="item-tech-news-2"></a>
### [vLLM v0.36.0 adds FP8/NVFP4 KV cache and wider model support](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 7.0/10

vLLM v0.36.0 is available as CUDA 13.2 PyPI wheels and matching CUDA, ROCm 10.1, CPU, and XPU Docker images, with the release comprising 1,055 commits from 427 contributors. It adds Qwen4 MoE on CUDA, ROCm and XPU; Molmo3, Cohere Transcribe 2.0 and SigLIP2 NaFlex model support; and native FP8-KV attention on Hopper SM90 via FlashAttention 4 alongside an NVFP4 full-attention KV cache paired with FP8 for sliding-window layers. The release notes also report NVIDIA and ROCm optimizations, including 1.1–3.4x end-to-end throughput from a WNA16 linear path that replaces per-forward dequantization and roughly 3x faster exact Triton top-k/top-p sampling. On the serving API side, the Rust frontend adds Anthropic \`/v1/messages\` and \`/v1/responses/render\` support, while wheels use \`cp311-abi3\` tagging.

github · khluu · Dec 25, 10:21

**「Background」** vLLM is a community-developed LLM inference engine distributed through PyPI wheels and Docker images for CUDA, ROCm, CPU, and XPU platforms.

**「Impact」** Deployments can use these optimizations only on the specified hardware and software stacks—native FP8-KV attention is listed for Hopper SM90, for example, and the default CUDA build targets CUDA 13.2—so operators must choose the matching PyPI wheel or Docker image and relevant backend flags. The throughput and speedup figures are reported in the release notes without independent benchmark details.

**Tags**: `#vLLM`, `#LLM inference`, `#KV cache`, `#multimodal`, `#release notes`

---

<a id="item-tech-news-3"></a>
### [Freenet 1.0 released as Rust rewrite of decentralized network](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 1.0 has been released as the Rust-based implementation of the long-running decentralized network. Community comments describe it as a rewrite of the original Java Freenet, which was renamed Hyphanet, and say the current platform is WebAssembly-based. The release targets the peer-to-peer and privacy-oriented networking space, but no source content was supplied, so supported platforms and other release details are not established here.

hackernews · theanonymousone · Dec 25, 18:01 · [Discussion](https://news.ycombinator.com/item?id=51052051)

**「Background」** Freenet 1.0 arrives after years of architectural rewrites, with the current platform built around WebAssembly contracts and delegates. The name has a complicated lineage: the original Java-based Freenet was renamed Hyphanet, while the newer Rust implementation—previously called Locutus—took the Freenet name; coverage of the release says Freenet 1.0 is not compatible with Hyphanet, though Ian Clarke has promised that apps already deployed on the current Freenet platform will keep working across updates.

**「Impact」** For users considering a local install, one reported operational concern is cleanup: a commenter said Freenet kept running after running \`freenet service uninstall\` and closing the Mac app, and that root-owned symlinks required manual removal. That is a single user report, not a verified property of the 1.0 release, but it makes uninstall behavior worth checking before deployment.

**「Community discussion」** Commenters debated whether Freenet&\#x27;s value depends on strong anonymity, with one arguing that without it the network has no unique selling point compared with the ordinary internet. A developer praised the WebAssembly-based design but criticized platform-specific ABIs, saying they make it harder for toolchains to support hosts automatically with well-typed interfaces.

<details><summary>References</summary>
<ul>
<li><a href="https://daily.steinslab.io/en/events/2026-12-26-freenet-1-0-decentralized-network/">Freenet 1.0 Released: A New Take on Decentralized Networks</a></li>
<li><a href="https://xenospectrum.com/en/freenet-app-backwards-compatibility/">Freenet 1.0 Released: Decentralized Web Platform Needs No ...</a></li>

</ul>
</details>

**Tags**: `#decentralized networks`, `#privacy`, `#peer-to-peer`, `#Rust`, `#open source`

---

<a id="item-tech-news-4"></a>
### [The Grug Brained Developer: Simplicity Over Complexity](https://grugbrain.dev/) ⭐️ 7.0/10

The Grug Brained Developer, a 2022 essay, is being discussed again on Hacker News for its argument that software developers should favor simplicity and treat complexity as a primary risk. The piece uses a caveman persona to advocate explicit code, cautious abstraction, and pragmatic engineering choices.

hackernews · tosh · Dec 25, 13:35 · [Discussion](https://news.ycombinator.com/item?id=51049398)

**「Background」** The Grug Brained Developer is an essay on grugbrain.dev written in the voice of a caveman programmer who has &quot;program many long year&quot; and collects his lessons into a short, deliberately funny page aimed partly at younger developers.

**「Community Discussion」** Commenters largely endorsed the essay&\#x27;s anti-complexity stance, though one argued that many spaghetti codebases result from too little abstraction and architecture rather than too much. Another called the essay essential reading for junior developers.

<details><summary>References</summary>
<ul>
<li><a href="https://grugbrain.dev/">The Grug Brained Developer</a></li>

</ul>
</details>

**Tags**: `#software complexity`, `#software engineering`, `#simplicity`, `#programming culture`, `#developer advice`

---