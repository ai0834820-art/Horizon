---
layout: default
title: "Horizon Summary: 2026-12-04 (EN)"
date: 2026-12-04
lang: en
---

> From 41 items, 14 important content pieces were selected

---

**Technology News**
1. [Chrome plans to stop trusting ECDSA P-256 CA keys in 2027](#item-tech-news-1) ⭐️ 8.0/10
2. [Prelude 9B releases Apache-2.0 model with full training data and logs](#item-tech-news-2) ⭐️ 8.0/10
3. [Tailscale v1.106 adds post-quantum key exchange to WireGuard](#item-tech-news-3) ⭐️ 8.0/10
4. [Intellectual Debt After Generative AI](#item-tech-news-4) ⭐️ 8.0/10
5. [Qwen open-sources Qwen4-35B-A3B multimodal MoE with 1M context](#item-tech-news-5) ⭐️ 8.0/10
6. [The Everything Store Now Sells Annapurna Silicon](#item-tech-news-6) ⭐️ 8.0/10
7. [I quit big tech to build with AI](#item-tech-news-7) ⭐️ 7.0/10
8. [How far behind are open-weight models?](#item-tech-news-8) ⭐️ 7.0/10
9. [Cloudflare will be fully post-quantum in 2027](#item-tech-news-9) ⭐️ 7.0/10
10. [MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts model](#item-tech-news-10) ⭐️ 7.0/10
11. [Unmodified 748B DeepSeek-v4.1-Flash on one RTX 4090](#item-tech-news-11) ⭐️ 7.0/10
12. [How to hard-fork to save most funds in a quantum emergency \(2024\)](#item-tech-news-12) ⭐️ 7.0/10
13. [🤖 Anthropic 公测 Terraform provider，可用代码管理 Claude 智能体、工作区和成员](#item-tech-news-13) ⭐️ 7.0/10

**Technology Blog**
1. [Qwen4-35B-A3B on vLLM: Day-0 Support](#item-tech-blog-1) ⭐️ 8.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Chrome plans to stop trusting ECDSA P-256 CA keys in 2027](https://blog.google/security/keeping-https-connections-safe-in-chrome/) ⭐️ 8.0/10

Google&\#x27;s Chrome security team announced that Chrome intends to stop trusting Certification Authority \(CA\) keys that use ECDSA P-256 \(secp256r1\) as of March 15, 2027. HTTPS certificate chains rooted in those CA keys would therefore need another trusted algorithm or CA chain to remain trusted by Chrome. The announcement signals a broader PKI and post-quantum migration for HTTPS certificate chains, but it describes an announced roadmap rather than a shipped capability.

hackernews · arwt · Dec 4, 05:16 · [Discussion](https://news.ycombinator.com/item?id=50756729)

**「Background」** ECDSA P-256 \(secp256r1\) is a widely deployed elliptic-curve signature algorithm used in CA certificates, so Chrome&\#x27;s trust decision applies to the CA key in a site&\#x27;s certificate chain rather than to the leaf certificate alone. Chrome says it has worked on post-quantum cryptography for more than a decade and is now accelerating the ecosystem shift because of increased urgency.

**「Certificate-chain migration」** Under the announced plan, any site whose certificate chain includes an ECDSA P-256 CA key must be reissued under a different CA or key algorithm before March 15, 2027, or Chrome will no longer treat the connection as trusted. Operators should audit the entire chain—root and intermediates—rather than only the leaf certificate, because the deadline applies to CA keys.

**「Community discussion」** Commenters linked the deadline to a Bruce Schneier post claiming that ECC P-256 had been broken and speculated that ECC is materially weakening; that claim is unverified in the supplied material and is not established fact. Others asked whether the concern is specific to secp256r1 and why browsers are converging on the hybrid X25519MLKEM768 rather than SecP384r1MLKEM1024.

<details><summary>References</summary>
<ul>
<li><a href="https://blog.google/security/keeping-https-connections-safe-in-chrome/">Keeping HTTPS Connections Safe in Chrome - The Keyword</a></li>
<li><a href="https://thehackernews.com/2026/12/google-chrome-to-distrust-p-256-ca-keys.html">Google Chrome to Distrust P-256 CA Keys in March 2027 Amid ...</a></li>

</ul>
</details>

**Tags**: `#TLS`, `#post-quantum cryptography`, `#Chrome`, `#PKI`, `#ECDSA`

---

<a id="item-tech-news-2"></a>
### [Prelude 9B releases Apache-2.0 model with full training data and logs](https://openeurollm.eu/blog/prelude-announcement) ⭐️ 8.0/10

Prelude 9B, a European LLM, has been released under Apache 2.0 with its base model, pre-anneal and post-anneal checkpoints, intermediate checkpoints, training data, configuration and code, W&amp;B training logs, and evaluation results all public for researchers and developers to inspect and reuse. The instruct version is still pending, so this is a documented base-model release rather than a finished chat model. A public training-progress space is also available for a 32B run.

hackernews · magru · Dec 3, 17:32 · [Discussion](https://news.ycombinator.com/item?id=50749376)

**「Background」** Prelude is OpenEuroLLM&\#x27;s experimental 9B multilingual dense base model, and its project page says it is published with intermediate checkpoints and training resources. The model&\#x27;s Hugging Face repository identifies the checkpoints as trained on Leonardo \(CINECA\) and released under Apache 2.0.

**「Impact」** Developers can audit and reuse the Apache-2.0 training data, code, and intermediate checkpoints, but teams that need a ready instruction-tuned model must wait for the pending instruct release or fine-tune the base model themselves.

**「Community discussion」** Commenters welcomed the full training transparency and noted that the public 32B training-progress space lets them follow the next run. Others questioned whether such initiatives have limited impact or are motivated mainly by access to European funding, while one argued that the signal matters more than the immediate result.

<details><summary>References</summary>
<ul>
<li><a href="https://openeurollm.eu/prelude">Prelude 9 B | OpenEuroLLM</a></li>
<li><a href="https://pirateface.co/openeurollm/prelude-base">openeurollm / prelude -base · Pirate Face</a></li>

</ul>
</details>

**Tags**: `#open-source-llm`, `#model-release`, `#training-transparency`, `#european-ai`, `#apache-2.0`

---

<a id="item-tech-news-3"></a>
### [Tailscale v1.106 adds post-quantum key exchange to WireGuard](https://tailscale.com/blog/pqc-key-exchange) ⭐️ 8.0/10

Tailscale v1.106 introduces post-quantum key exchange for its WireGuard-based networking, targeting future decryption of recorded traffic rather than current attacks. The change adds a quantum-resistant ephemeral key exchange, but it does not make every security property of WireGuard&\#x27;s Noise handshake quantum-resistant. The remaining exchange is still theoretically vulnerable to man-in-the-middle attacks, which are outside the harvest-now-decrypt-later threat model.

hackernews · tatersolid · Dec 3, 18:29 · [Discussion](https://news.ycombinator.com/item?id=50750276)

**「Background」** WireGuard’s standard Noise handshake relies on X25519, an elliptic-curve key exchange not designed to resist a future quantum computer, leaving recorded traffic exposed to “harvest now, decrypt later” attacks. Tailscale’s v1.106 handshake adds an ephemeral ML-KEM-768 exchange alongside X25519, with both contributing to the session keys; Tailscale’s documentation says this hybrid step applies to traffic between devices running v1.106 or later.

**「Impact」** Tailscale users get harvest-now-decrypt-later mitigation only for traffic carried inside the tunnel; data at rest and traffic on network segments outside the tunnel still need separate protection.

**「Community Discussion」** tptacek described the change as quantum-resistant ephemeral key exchange rather than full quantum resistance for WireGuard&\#x27;s Noise handshake, with the theoretical MITM gap falling outside HNDL attacks. gz5 argued the benefit extends beyond Tailscale itself, letting users tunnel non-PQC-ready applications across legacy infrastructure for HNDL protection, while still requiring separate protection outside the tunnel and at rest.

<details><summary>References</summary>
<ul>
<li><a href="https://tailscale.com/blog/pqc-key-exchange">Post-quantum key exchange in Tailscale v1.106</a></li>
<li><a href="https://tailscale.com/docs/concepts/post-quantum-cryptography">Post-quantum cryptography · Tailscale Docs</a></li>

</ul>
</details>

**Tags**: `#post-quantum cryptography`, `#Tailscale`, `#WireGuard`, `#key exchange`, `#network security`

---

<a id="item-tech-news-4"></a>
### [Intellectual Debt After Generative AI](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐️ 8.0/10

A Noema essay examines “intellectual debt” from generative AI use, focusing on how reliance on the technology can erode the technical understanding software teams need to review and maintain code. It is a conceptual piece rather than a report of a specific product release or measured result. The discussion around it centers on delegation: using AI to produce code versus letting it substitute for technical judgment.

hackernews · theanonymousone · Dec 4, 07:24 · [Discussion](https://news.ycombinator.com/item?id=50757517)

**「From technical debt to intellectual debt」** The essay extends the software-engineering metaphor of technical debt — short-term shortcuts that accrue long-term maintenance costs — to the understanding developers hold about the systems they ship. Where technical debt describes code that is fast to produce but expensive to maintain, the intellectual variety concerns knowledge that is delegated away and becomes costly to recover. The Hacker News discussion frames the practical version of the worry less as whether AI writes code than as whether the person who submits it can still explain and maintain it.

**「Impact」** For software developers, the practical checkpoint is whether an author can explain an AI-assisted change well enough for the team to maintain it. If the author cannot summarize the change in review, the team inherits code it may not understand.

**「Community Discussion」** Several commenters argued that delegating code is acceptable but delegating technical decision-making or understanding is not; one said they rejected an AI-written pull request because the author could not explain and therefore could not maintain it. A counterpoint came from another commenter who said agents had sped up CI/CD and monitoring work and asked whether “technical dividends” are now possible.

**Tags**: `#generative AI`, `#intellectual debt`, `#software engineering`, `#AI-assisted coding`, `#code review`

---

<a id="item-tech-news-5"></a>
### [Qwen open-sources Qwen4-35B-A3B multimodal MoE with 1M context](https://huggingface.co/Qwen/Qwen4-35B-A3B) ⭐️ 8.0/10

Qwen has released the weights for Qwen4-35B-A3B on Hugging Face and ModelScope under Apache 2.0, allowing free download, deployment, and commercial use. The natively multimodal mixture-of-experts model has 35B total parameters, activates 3B per inference, and supports a 1M-token context; Qwen claims its quantized version can run on a single GPU. Commenters cite a score of 25 on Artificial Analysis&\#x27;s AA Intelligence Index v5.0.2, a third-party result that places it near Mistral Large 4 \(26\) and below Qwen3.8-Flash-Next \(28\).

hackernews · Philpax · Dec 4, 02:12 · [Discussion](https://news.ycombinator.com/item?id=50755448)

**「Background」** Qwen4-35B-A3B uses a mixture-of-experts design, where “A3B” refers to roughly 3 billion parameters activated per inference rather than the model’s 35 billion total parameters. In such models only a subset of experts runs for each token, so inference compute can be closer to a much smaller dense model, while the full weights still need to fit in memory. Qwen is publishing the weights under Apache 2.0 and says a quantized version can run on a single GPU.

**「Deployment impact」** Because the weights are Apache 2.0 and only 3B parameters are active per inference, teams can download and self-host quantized builds for local coding or image-to-HTML work; Artificial Analysis ranks it as the most intelligent model under 150B parameters on its Intelligence Index. Teams serving the full 1,048,576-token context should verify memory and serving support rather than assume a single-GPU quantized setup covers that context length.

**「Community discussion」** Commenters report strong local performance: one cites 438 t/s on an RTX 6000 MaxQ 96GB using NVFP4 with 1M context, and an image-to-HTML tester said they were very impressed with the local model&\#x27;s output. Others caution that its benchmark score trails Qwen3.8-Flash-Next and that complex-task prompt adherence is weaker, while pointing to Unsloth&\#x27;s GGUF quantizations for easier local deployment.

<details><summary>References</summary>
<ul>
<li><a href="https://artificialanalysis.ai/models/qwen4-35b-a3b">Qwen4 35B A3B: Intelligence, Performance &amp; Price Analysis</a></li>
<li><a href="https://explainx.ai/blog/qwen4-35b-a3b-fp8-open-weights-apache-1m-context-december-2026">Qwen4-35B-A3B-FP8: Open Weights, 1M Context, Apache 2.0 ...</a></li>
<li><a href="https://x.com/ArtificialAnlys/status/2128682939198374000">Artificial Analysis on X: &quot;Qwen4 35B A3B is the most ...</a></li>

</ul>
</details>

**Tags**: `#open-weight LLM`, `#Qwen`, `#model release`, `#local inference`, `#benchmarks`

---

<a id="item-tech-news-6"></a>
### [The Everything Store Now Sells Annapurna Silicon](https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna) ⭐️ 8.0/10

SemiAnalysis examines Amazon’s growing custom silicon portfolio, highlighting Trainium3/Annapurna performance and design philosophy following Re:Invent.

rss · Semianalysis · Dec 4, 04:01

**Tags**: `#Amazon Trainium`, `#custom silicon`, `#AI hardware`, `#inference benchmarks`, `#semiconductor industry`

---

<a id="item-tech-news-7"></a>
### [I quit big tech to build with AI](https://drawsolve.com/blog/building-with-ai) ⭐️ 7.0/10

A mechanical engineer describes using LLM coding agents to solo-build a first-principles engineering physics engine, including how newer models let him simplify a 89-step agent pipeline to 15 steps and delete roughly 100k LOC.

hackernews · James\_Stryker\_D · Dec 4, 00:55 · [Discussion](https://news.ycombinator.com/item?id=50754860)

**Tags**: `#agentic coding`, `#LLM-assisted development`, `#software architecture`, `#AI coding agents`, `#engineering physics engine`

---

<a id="item-tech-news-8"></a>
### [How far behind are open-weight models?](https://sebastianraschka.com/blog/2026/how-far-behind-are-open-weight-models.html) ⭐️ 7.0/10

An analysis of the performance gap between open-weight and closed AI models, accompanied by substantive community debate about benchmarks, distillation, and practical model usefulness.

hackernews · ModelForge · Dec 3, 16:22 · [Discussion](https://news.ycombinator.com/item?id=50748168)

**Tags**: `#open-weight models`, `#AI benchmarks`, `#model distillation`, `#open source AI`, `#LLM competition`

---

<a id="item-tech-news-9"></a>
### [Cloudflare will be fully post-quantum in 2027](https://blog.cloudflare.com/project-quantum-leap/) ⭐️ 7.0/10

Cloudflare&\#x27;s announced plan to become fully post-quantum by 2027 is an important internet-security development, though the supplied material lacks implementation details and includes notable community skepticism.

hackernews · jupenur · Dec 3, 12:26 · [Discussion](https://news.ycombinator.com/item?id=50744609)

**Tags**: `#post-quantum cryptography`, `#Cloudflare`, `#internet security`, `#TLS`, `#quantum computing`

---

<a id="item-tech-news-10"></a>
### [MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts model](https://github.com/MiniMax-AI/MiniMax-M4) ⭐️ 7.0/10

MiniMax-M4 is an open-weight, natively multimodal MoE model drawing strong interest for claimed serving efficiency on Chinese domestic chips, though the evidence presented is thin and prior-generation benchmark skepticism surfaces in the discussion.

hackernews · cmrdporcupine · Dec 3, 15:52 · [Discussion](https://news.ycombinator.com/item?id=50747624)

**Tags**: `#open-weight models`, `#mixture-of-experts`, `#multimodal AI`, `#AI hardware`, `#model serving`

---

<a id="item-tech-news-11"></a>
### [Unmodified 748B DeepSeek-v4.1-Flash on one RTX 4090](https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090) ⭐️ 7.0/10

A research post claims to run an unmodified 748B DeepSeek-v4.1-Flash model on one RTX 4090, drawing interest and debate about heavy RAM offloading and practical costs.

hackernews · bobbitybobob · Dec 3, 20:30 · [Discussion](https://news.ycombinator.com/item?id=50751970)

**Tags**: `#LLM inference`, `#memory offloading`, `#DeepSeek`, `#consumer GPUs`, `#AI systems`

---

<a id="item-tech-news-12"></a>
### [How to hard-fork to save most funds in a quantum emergency \(2024\)](https://ethresear.ch/t/how-to-hard-fork-to-save-most-users-funds-in-a-quantum-emergency/18901) ⭐️ 7.0/10

An Ethereum research post and Hacker News discussion examine how a hard fork could recover funds in a quantum emergency, with commenters debating retroactive reversion, public-key exposure, and cross-chain consequences.

hackernews · olaird25 · Dec 3, 20:15 · [Discussion](https://news.ycombinator.com/item?id=50751763)

**Tags**: `#ethereum`, `#quantum-computing`, `#cryptography`, `#blockchain-security`, `#hard-fork`

---

<a id="item-tech-news-13"></a>
### [🤖 Anthropic 公测 Terraform provider，可用代码管理 Claude 智能体、工作区和成员](https://x.com/ClaudeDevs/status/2128621163396088106) ⭐️ 7.0/10

Anthropic has opened a public beta Terraform provider for managing Claude agents, workspaces, and members through version-controlled configuration.

telegram · zaihuapd · Dec 4, 04:35

**Tags**: `#Terraform`, `#Anthropic`, `#Claude`, `#Infrastructure as Code`, `#AI agents`

---

## Technology Blog

<a id="item-tech-blog-1"></a>
### [Qwen4-35B-A3B on vLLM: Day-0 Support](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b) ⭐️ 8.0/10

A technically detailed day-0 vLLM support post that combines architecture explanation, serving-specific optimizations, measured throughput, and bitwise-reproducible RL rollout results for Qwen4-35B-A3B.

rss · vLLM Blog · Dec 4, 00:00

**Tags**: `#vLLM`, `#Qwen4`, `#NVFP4 KV cache`, `#CUDA graphs`, `#batch invariance`

---