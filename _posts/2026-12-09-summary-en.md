---
layout: default
title: "Horizon Summary: 2026-12-09 (EN)"
date: 2026-12-09
lang: en
---

> From 39 items, 12 important content pieces were selected

---

**Technology News**
1. [vLLM v0.35.0 moves to Python 3.14, CUDA 13.2, and ROCm 10.1](#item-tech-news-1) ⭐️ 8.0/10
2. [HashiCorp posts security update on CI systems](#item-tech-news-2) ⭐️ 8.0/10
3. [EU designates AWS and Azure as DMA gatekeepers with six-month deadline](#item-tech-news-3) ⭐️ 8.0/10
4. [Anneal: alpha Lean 4 formal verification for Rust programs](#item-tech-news-4) ⭐️ 7.0/10
5. [Essay argues against restricting LLM use in cryptography research](#item-tech-news-5) ⭐️ 7.0/10
6. [LessWrong Commentary on Knuth’s Claude Lecture Draws Hacker News Debate](#item-tech-news-6) ⭐️ 7.0/10
7. [Google releases Nano Banana 3 image model for Gemini](#item-tech-news-7) ⭐️ 7.0/10
8. [OpenRouter 2026 report: more tokens, flat enterprise spend, faster switching](#item-tech-news-8) ⭐️ 7.0/10
9. [EU Chat Control Push Continues as Seventh Trilogue Stalls](#item-tech-news-9) ⭐️ 7.0/10
10. [Earshot runs Cohere speech-to-text in the browser at ~290 MB](#item-tech-news-10) ⭐️ 7.0/10
11. [Microsoft seeks U.S. law banning encryption-breaking AI by mid-2027](#item-tech-news-11) ⭐️ 7.0/10
12. [ChatGPT&\#x27;s dotmail gives dot its own email address](#item-tech-news-12) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [vLLM v0.35.0 moves to Python 3.14, CUDA 13.2, and ROCm 10.1](https://github.com/vllm-project/vllm/releases/tag/v0.35.0) ⭐️ 8.0/10

vLLM v0.35.0 shipped with 1,709 commits from 571 contributors \(193 first-timers\), and it changes the default platform stack: all release Docker images and wheels \(CUDA, ROCm, XPU, CPU\) move from Python 3.12 to Python 3.14, the default CUDA build moves from 13.0 to 13.2.1 with FlashInfer 0.7.6.post1, and ROCm images and wheels upgrade to ROCm 10.1 with AITER v0.1.30.post2 and MORI v1.2.4. The release adds end-to-end serving for Kimi K3.1 Pro on NVIDIA Blackwell and AMD MI355X, Tencent HY4/HY4 Flash with multimodal and DFly speculative decoding, Thinking Machines Inkling 2 Small \(594B-A17B, 1M context\) and Mini, plus NVIDIA Nemotron Shortcut, ShieldGemma 2 for \`/classify\`, and DeepSeek-V4.1 on A100 \(SM80\) and H100 \(SM90\). It also lands vendor-reported speedups such as a 27.0% end-to-end throughput gain for GLM-5.3-Flash on GB300 via default \`latency\_specialized\`, and a 2.16x faster DeepSeek-V4.1-Flash decode step at concurrency 1 on 8x MI300X using \`--monokernel\`. The release is explicitly breaking: Mamba1 models and kernels, the \`lm-format-enforcer\` structured-output backend, and models including DBRX, TeleChat2/3, TeleFLM, OpenPangu-VL, and JinaEmbeddingsV5Model were removed, while embedding/lm\_head LoRA is now opt-in and legacy \`grpc\_server\`, \`api\_server\`, \`run\_batch\`, and the TorchAO quantization backend are deprecated for removal in v0.37.0.

github · khluu · Dec 8, 11:07

**「Context」** vLLM is an open-source engine for serving and running inference on large language models, distributed with CUDA, ROCm, XPU, and CPU builds and an OpenAI-compatible server image. Its release notes combine new model integrations, hardware-specific kernels, serving features, and breaking changes, so operators need to check both compatibility and removals before upgrading.

**「Impact」** Operators upgrading must plan for the toolchain jump rather than a drop-in swap: host drivers, CUDA 13.2 and ROCm 10.1 compatibility, and Python 3.14 wheel availability need checking before replacing a 3.12-based deployment. Workloads that depend on Mamba1, the \`lm-format-enforcer\` backend, DBRX, TeleChat, or Jina embeddings will fail after upgrade and must either stay pinned to an earlier release or migrate, and any pipeline relying on embedding/lm\_head LoRA must now enable it explicitly.

**Tags**: `#vLLM`, `#LLM inference`, `#model serving`, `#release notes`, `#hardware support`

---

<a id="item-tech-news-2"></a>
### [HashiCorp posts security update on CI systems](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844) ⭐️ 8.0/10

HashiCorp published a security update about its CI systems. The supplied material does not include the advisory text, so the affected products, versions, accessed credentials, and remediation steps are not established here; this is an incident advisory rather than a technical release. Commenters separately discuss stolen release keys and related attacker indicators, but those claims come from community posts and are not confirmed by the supplied source.

hackernews · Arqu · Dec 8, 12:57 · [Discussion](https://news.ycombinator.com/item?id=50807594)

**「Background」** HashiCorp&\#x27;s CI systems build and publish software such as Terraform and Vault, and release-signing keys are what users rely on to verify that distributed binaries came from HashiCorp. Bulletin HCSEC-2026-64, published December 7, 2026 and updated December 8, says HashiCorp identified malicious CI activity on December 5; reporting on the incident says two bot accounts pushed secret-stealing GitHub Actions workflows and Go tests into 12 HashiCorp repositories, and that stolen CI credentials could allow an attacker to sign and publish releases.

**「Upgrade freeze and version pinning」** For teams running Terraform, Vault, or other HashiCorp enterprise products, external incident coverage recommends pinning exact known-good versions and holding off new releases until HashiCorp confirms the CI compromise and release-signing integrity are remediated. This turns routine upgrades into a verification step, because newly published binaries should not be trusted solely on the basis of coming through normal HashiCorp channels during the incident window.

**「Community Discussion」** Commenters linked the incident to reports of stolen HashiCorp release keys and shared domains and IP addresses they said were used by the same attacker; one commenter said their own company saw overlapping indicators over Thanksgiving. These are unverified community accounts, and the supplied source does not confirm the indicators or the scope of any key theft.

<details><summary>References</summary>
<ul>
<li><a href="https://shiftdelete.net/en/hashicorp-ci-breach-release-signing-keys-terraform-vault">HashiCorp CI Breach Exposes Release Signing Keys for Terraform...</a></li>
<li><a href="https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-8-2026/78844">HCSEC - 2026 - 64 - Security Update Regarding HashiCorp CI ...</a></li>
<li><a href="https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk">Stolen HashiCorp release keys put Terraform and Vault users at risk</a></li>
<li>Stolen HashiCorp release keys put Terraform and Vault users at risk</li>
<li>HashiCorp CI Breach Puts Release Signing Keys at Risk: Pin Terraform Providers Now | Rescana</li>
<li>HashiCorp GitHub Breach Reportedly Exposes Production Signing Keys, Threatening Terraform and Vault Supply Chain</li>

</ul>
</details>

**Tags**: `#security`, `#supply-chain`, `#hashicorp`, `#ci-cd`, `#incident-response`

---

<a id="item-tech-news-3"></a>
### [EU designates AWS and Azure as DMA gatekeepers with six-month deadline](https://www.cnbc.com/2026/12/08/amazon-microsoft-eu-tech-gatekeeper-rules.html) ⭐️ 8.0/10

The European Commission designated Amazon Web Services and Microsoft Azure as gatekeepers under the Digital Markets Act on December 8, giving both companies six months to comply. The designation follows a June preliminary finding that they should be covered; the Commission said AWS and Azure are Europe&\#x27;s largest cloud providers and that customers depend heavily on them and face difficulty switching. Amazon called the decision factually and legally wrong and said it would appeal to the EU courts, while Microsoft said regulators overlooked the growing strength of Google Cloud and Gemini.

telegram · zaihuapd · Dec 9, 02:53

**「Background」** The Digital Markets Act allows the European Commission to designate large platform providers as “gatekeepers” and require them to comply with specified competition rules. The December 8 designation follows a June preliminary finding that AWS and Azure should be subject to the law.

**「Impact」** Enterprise customers using AWS or Azure face a six-month regulatory window in which the providers must address DMA obligations, including cloud-service switching barriers and software bundling; because both companies are contesting the designation, buyers should not assume those changes will take effect on schedule.

**Tags**: `#EU DMA`, `#AWS`, `#Microsoft Azure`, `#cloud regulation`, `#gatekeeper designation`

---

<a id="item-tech-news-4"></a>
### [Anneal: alpha Lean 4 formal verification for Rust programs](https://github.com/google/anneal) ⭐️ 7.0/10

Anneal is a Google-hosted, alpha-stage project for formally verifying Rust programs in Lean 4, and it is drawing technical scrutiny on Hacker News. In the current alpha, specifications live out-of-line in Lean modules and depend on an untrusted Rust-syntax lowering tool in tools/anneal-spec; first-class inline Rust specification syntax is listed as roadmap work, according to a project excerpt quoted in the discussion. Commenters are comparing it with the Aeneas Rust-verification framework and asking whether its target is unsafe-Rust memory safety or broader program correctness.

hackernews · droidjj · Dec 9, 03:30 · [Discussion](https://news.ycombinator.com/item?id=50818064)

**「Background」** Rust&\#x27;s compiler guarantees memory safety only for code that stays within safe Rust; code using \`unsafe\` can still cause undefined behavior and must satisfy programmer-written contracts. Aeneas is an earlier toolchain that translates Rust&\#x27;s MIR into a pure lambda calculus and then into proof assistants including Lean, Coq, and HOL4, chiefly to verify functional behavior.

**「Impact」** Developers evaluating Anneal now must write specifications as separate Lean modules and rely on the untrusted tools/anneal-spec lowering tool; they cannot yet write first-class inline Rust specifications, which the project lists as roadmap work.

**「Community discussion」** Commenters pressed on scope and ergonomics: one asked whether Anneal is mainly for memory safety under unsafe Rust or general correctness, calling those orthogonal goals, while another asked how it compares with Aeneas. Others focused on the missing inline specification language—what entry and exit conditions, loop invariants, and struct invariants a programmer would write—and questioned why Lean is the right host versus language-specific verification tools such as Bitwuzla.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/google/anneal">GitHub - google/anneal: Formal verification for Rust programs ...</a></li>
<li>GitHub - AeneasVerif/aeneas: A verification toolchain for Rust programs · GitHub</li>
<li>Aeneas: Bridging Rust to Lean for Formal Verification — Lean Lang</li>

</ul>
</details>

**Tags**: `#Rust`, `#formal verification`, `#Lean 4`, `#program correctness`, `#open source`

---

<a id="item-tech-news-5"></a>
### [Essay argues against restricting LLM use in cryptography research](https://web.eecs.umich.edu/~paulgrub/essay.html) ⭐️ 7.0/10

A new essay argues that restricting large language model use in cryptography research is a bad policy, framing such limits as counterproductive for security work. The piece is an opinion and analysis contribution rather than a report of a shipped tool, enforcement mechanism, or measured result, and the supplied material gives no specific proposal or model. It has drawn a Hacker News debate focused on whether restrictions are practical and whether secrecy improves security.

hackernews · tptacek · Dec 8, 19:57 · [Discussion](https://news.ycombinator.com/item?id=50813672)

**「Background」** Paul Grubbs&\#x27;s December 8 essay responds to restrictions under consideration at frontier AI labs—reportedly Anthropic and OpenAI—on models assisting with cryptanalysis and related cryptographic work. Grubbs frames the push as a new round in the long-running tension between restricting security-relevant tools and preserving open public research.

**「Impact」** Cryptography teams are already losing access rather than facing a hypothetical rule: the NSA has circulated proposed restrictions to AI companies, Google&\#x27;s cryptography research was effectively at a standstill in November, and Anthropic has been in a holding pattern on such work since October, while MiniMax restricted its models&\#x27; cryptanalysis capabilities and postponed its M4 release. The practical fallback for researchers cut off from frontier models is open-weight models, which Hacker News commenters argue lag the best commercial models by only months — a gap that matters if the restrictions are meant to contain cryptanalytic capability.

**「Community Discussion」** Commenters disputed the practicality of such restrictions, with one arguing that anyone can rent or buy GPUs and run an &quot;abliterated&quot; open model, and that open models lag the best commercial models by only months. Another invoked Bruce Schneier&\#x27;s &quot;The Non-Security of Secrecy&quot; to argue that secrecy often creates a false sense of security, while others speculated without evidence that limits might be temporary until institutions strengthen encryption.

<details><summary>References</summary>
<ul>
<li><a href="https://aiweekly.co/alerts/grubbs-llm-crypto-limits-a-catastrophe-for-public-research">Grubbs: LLM Crypto Limits a &#x27;Catastrophe&#x27; for Public Research</a></li>
<li><a href="https://www.startuphub.ai/ai-news/artificial-intelligence/2026/grubbs-warns-ai-crypto-curbs-kill-open-research">Grubbs warns AI crypto curbs kill open research | StartupHub.ai</a></li>
<li><a href="https://emergent.sh/news/llm-restrictions-would-gut-crypto-research">LLM Restrictions Would Gut Crypto Research, Grubbs Warns</a></li>
<li><a href="https://forklog.com/en/minimax-limits-ai-model-access-over-cryptography-concerns/">MiniMax Limits AI Model Access Over Cryptography ... | ForkLog</a></li>
<li><a href="https://www.yahoo.com/news/politics/articles/exclusive-us-nsa-weighing-restrictions-200234818.html">Exclusive-US NSA weighing restrictions on AI -powered...</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#cryptography`, `#LLM restrictions`, `#security research`, `#open models`

---

<a id="item-tech-news-6"></a>
### [LessWrong Commentary on Knuth’s Claude Lecture Draws Hacker News Debate](https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end) ⭐️ 7.0/10

A LessWrong post commenting on Donald Knuth’s lecture “Claude and The Art of Computer Programming” has drawn Hacker News discussion about AI’s role in programming. The supplied material is commentary and reaction rather than the lecture itself, so Knuth’s specific claims, technical details, and any announced results cannot be verified here.

hackernews · encyclopedism · Dec 8, 14:48 · [Discussion](https://news.ycombinator.com/item?id=50809071)

**「Background」** Knuth gave the talk as his annual Christmas Lecture at Stanford; the event’s title pairs Claude with The Art of Computer Programming, the work whose errata he has long handled by corresponding with readers and fixing errors manually. A summary of the lecture also reported that Knuth discussed a rise in error reports to his books, so the AI-focused title sits alongside his established, labor-intensive correction process.

**「Community Discussion」** Commenters largely debated implications rather than the lecture’s specifics: one raised the theoretical possibility that human programming is nearing its end, while another argued that senior experts were already responsible for aligning other people’s work with project constraints before AI. Others focused on the commentary’s unusually polished writing and compared Knuth to an old master observing new artistic movements.

<details><summary>References</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=50755200">Stanford Lecture : Dr. Don Knuth – Claude and the Art of Computer ...</a></li>
<li><a href="https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end">Donald Knuth , Near The End — LessWrong</a></li>
<li><a href="https://dzen.ru/a/axgwG-5jagClXuvp">Дональд Кнут поставил приём поправок к книгам на паузу | Дзен</a></li>

</ul>
</details>

**Tags**: `#Donald Knuth`, `#AI-assisted programming`, `#LLMs`, `#programming culture`, `#community discussion`

---

<a id="item-tech-news-7"></a>
### [Google releases Nano Banana 3 image model for Gemini](https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/) ⭐️ 7.0/10

Google has released Nano Banana 3, a new version of its Gemini image-generation model, with the announcement drawing early user testing rather than published technical details. The supplied material provides no model specifications, benchmark results, pricing, or formal availability statement, so the extent of the upgrade over earlier versions is not established. Commenters describe using image generation through Gemini on the web, including comparisons with Nano Banana 2.1.

hackernews · ollin · Dec 8, 17:03 · [Discussion](https://news.ycombinator.com/item?id=50810966)

**「Background」** Nano Banana is the name used here for Google&\#x27;s Gemini image-generation model, and version 3 is the successor to the earlier 2.1 release that commenters cite as a comparison baseline. One tester reported reaching the new model through gemini.google.com, where the interface appeared to route image generation to it after a prompt.

**「Plan for variable outputs」** Developers integrating Nano Banana 3 through the Gemini API should not assume a fixed image size: Google Cloud documentation lists a 1K default plus 2K, 4K, and 8K \(~67 MP\) outputs and custom WIDTHxHEIGHT dimensions from about 512x512, while API documentation also lists native alpha transparency and layer decomposition. Pipelines that expect one flat image at a single resolution will need to handle variable dimensions and, where enabled, transparency or layered outputs.

**「Community discussion」** One commenter reported that Nano Banana 3 generated a coherent zipper-merge diagram where earlier models produced nonsensical scenes, while another built a head-to-head voting app against Nano Banana 2.1 and a third said it still failed a sailing-knot test. A Google employee also highlighted a transparent-image and parallax-scrolling workflow, an opinionated example rather than independent evidence of broad capability.

<details><summary>References</summary>
<ul>
<li>Gemini Nano Banana 3 | Gemini platform | Google Cloud Documentation</li>
<li>Nano Banana image generation - Gemini API | Google AI Studio</li>

</ul>
</details>

**Tags**: `#generative AI`, `#image generation`, `#Google Gemini`, `#model release`, `#AI models`

---

<a id="item-tech-news-8"></a>
### [OpenRouter 2026 report: more tokens, flat enterprise spend, faster switching](https://openrouter.ai/state-of-ai/2026) ⭐️ 7.0/10

OpenRouter&\#x27;s 2026 State of AI report says 57% of enterprises used more tokens in November than in June while nearly a third saw spending fall, and that model switching is accelerating. The findings come from OpenRouter&\#x27;s own platform data, a limited sample of the broader AI market, so the spending and switching trends are not necessarily representative of all enterprise AI use.

hackernews · vinhnx · Dec 8, 17:00 · [Discussion](https://news.ycombinator.com/item?id=50810899)

**「Background」** OpenRouter&\#x27;s report is based on token use on its own platform. An earlier snapshot of that platform&\#x27;s 2026 data, reported on Nov. 26, showed token volume up 44-fold year to date while total spend rose only 7.6-fold; the Dec. 8 report revisits that gap using data through November, when token use reached 3.13 quadrillion.

**「Budget by workload, not tokens」** Because the report finds token volume rising while enterprise spending stays flat or falls, teams managing AI costs should track cost per workload or per agent request rather than raw token counts, which no longer track spend. The reported acceleration in model switching also makes hard-coding a single model in production pipelines a cost and compatibility risk.

**「Community discussion」** Commenters debated how representative the platform data is: one noted that OpenRouter&\#x27;s peak of about 250 trillion tokens per week compares with roughly 490 trillion tokens per day globally, with most traffic still going through Anthropic and OpenAI, and warned against extrapolating. Another said the pattern of higher token volume with flat or lower spend matches other closed-model trackers, while a third attributed part of open-model token growth to verbose Chinese models and repeated tool calls.

<details><summary>References</summary>
<ul>
<li><a href="https://www.unite.ai/openrouter-reports-25-fold-token-growth-as-agent-use-surges/">OpenRouter Reports 25-Fold Token Growth as Agent Use ...</a></li>
<li><a href="https://cryptobriefing.com/openrouter-44x-token-growth-spending-lags/">OpenRouter data shows 44x token growth as AI spending lags behind</a></li>

</ul>
</details>

**Tags**: `#AI industry`, `#token economics`, `#model switching`, `#enterprise adoption`, `#OpenRouter`

---

<a id="item-tech-news-9"></a>
### [EU Chat Control Push Continues as Seventh Trilogue Stalls](https://www.thomasfazi.com/p/the-eu-is-sneaking-mass-surveillance) ⭐️ 7.0/10

The seventh EU trilogue on the Chat Control 2.0 CSAM regulation ended without agreement, with the European Parliament and Council still far apart and all EP groups defending their red lines, according to a Hacker News comment citing a social-media post. Another round, an eighth trilogue, is expected. A linked analysis argues that supporters are advancing mass-scanning through alternate mechanisms, but that framing is advocacy-tinged rather than a neutral procedural account. The substantive dispute is whether detection orders may cover all users of a service: the Council’s own 2023 Legal Service analysis found that such orders would amount to indiscriminate surveillance, while Parliament’s 2023 mandate allows detection against specific subjects only with a judicial order.

hackernews · iamnothere · Dec 8, 16:59 · [Discussion](https://news.ycombinator.com/item?id=50810882)

**「Background」** Chat Control is the shorthand for the EU’s proposed child sexual abuse material regulation, which would set rules for detecting and reporting such material online. Negotiations between the European Parliament and the Council have repeatedly stalled: BSCN reported that talks broke down without a deal, and Brussels Record counted five trilogues with no agreement as of its September report. That deadlock is the backdrop for claims that supporters are now pursuing the policy through other legislative routes.

**「Impact」** The unresolved trilogue leaves messaging and other online-service providers facing two different legal models—Council-backed detection orders that could apply to all users, versus Parliament’s narrower judicial-order approach—so any scanning obligation remains contingent rather than settled.

**「Community Discussion」** Commenters disagree about momentum: one cites the seventh trilogue’s failure to reach agreement as evidence that public pressure is working and urges people to keep it up, while another asks which side is winning and a third calls the repeated revival attempts a one-way ratchet. The thread treats the Council Legal Service’s 2023 finding as support for the view that broad detection orders would be indiscriminate surveillance.

<details><summary>References</summary>
<ul>
<li>EU Chat Control Talks Break Down as Parliament Rejects Mass Scanning | BSCN</li>
<li>Five trilogues, no deal: who decides Chat Control 2.0? - Brussels Record</li>

</ul>
</details>

**Tags**: `#EU Chat Control`, `#encryption`, `#surveillance policy`, `#digital rights`, `#regulation`

---

<a id="item-tech-news-10"></a>
### [Earshot runs Cohere speech-to-text in the browser at ~290 MB](https://simonwillison.net/2026/Dec/8/earshot/) ⭐️ 7.0/10

Robert Wittams ported Cohere Transcribe 2 Nano to ONNX and quantized it to 4 bits, reducing the speech-to-text model from 933 MB to about 290 MB. The resulting Earshot demo runs the model in a browser via WebAssembly and, according to Simon Willison, loaded and performed real-time transcription in Mobile Safari on an iPhone. The port and quantized weights are published on Hugging Face alongside a hosted Spaces demo; this is a working demonstration, not an independent performance benchmark.

rss · Simon Willison · Dec 8, 22:38

**「Background」** Earshot builds on Cohere Transcribe 2 Nano, a speech-to-text model that Simon Willison had reported could run real-time transcription on a Mac but remained 933 MB and therefore seemed too large to run comfortably in browser WebAssembly. The Earshot project instead ported the model to ONNX and quantized it to 4 bits, reducing it to about 290 MB while preserving real-time in-browser transcription.

**「Impact」** Developers can evaluate on-device browser transcription without sending audio to a server, but the roughly 290 MB model download remains a practical constraint, and the reported compatibility is limited to Mobile Safari on an iPhone.

**Tags**: `#speech-to-text`, `#on-device ML`, `#WebAssembly`, `#model quantization`, `#ONNX`

---

<a id="item-tech-news-11"></a>
### [Microsoft seeks U.S. law banning encryption-breaking AI by mid-2027](https://www.cnn.com/2026/12/08/tech/microsoft-ai-law) ⭐️ 7.0/10

Microsoft president Brad Smith said on December 8 that the U.S. should pass bipartisan legislation in the first half of next year barring companies from releasing dangerous AI capabilities, and he was due to meet lawmakers the same day. The five-point proposal would prohibit AI used to break encryption, forbid frontier models from improving themselves autonomously without effective human oversight, and place the most advanced models under government supervision with requirements to verify user identity. This is a policy request from a major vendor, not an enacted rule or a shipped technical control, and the source gives no draft bill text, enforcement mechanism, or timeline beyond the requested legislative window.

telegram · zaihuapd · Dec 8, 14:50

**「Background」** Smith’s proposal is organized around five priorities, including legal limits on the development and use of the most dangerous AI capabilities and safety regulation that includes government evaluations of advanced models, according to Nextgov and Bloomberg. CNBC reported that Smith asked Congress to pass AI safety legislation in the first half of 2027, the “next year” referenced in his December 8 statement. In this context, “frontier-model self-improvement” refers to a leading model autonomously enhancing its own capabilities without effective human oversight.

**「What it would mean for developers」** If adopted as described, the plan would make government oversight and user identity verification preconditions for releasing the most advanced models, adding compliance steps for frontier developers rather than leaving release decisions to them. Encryption-breaking capability would become a prohibited category to publish at all. Since no legislation has passed, none of these requirements bind developers yet.

<details><summary>References</summary>
<ul>
<li><a href="https://www.nextgov.com/artificial-intelligence/2026/12/microsoft-president-calls-ai-regulation-we-should-not-wait/417634/">Microsoft president calls for AI regulation: ‘We should not ...</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-08/microsoft-seeks-legal-limits-on-most-dangerous-ai-capabilities">Microsoft Seeks Limits on ‘Most Dangerous’ AI Capabilities</a></li>
<li><a href="https://www.cnbc.com/2026/12/08/microsoft-president-asks-congress-to-pass-ai-safety-regulation-in-2027.html">Microsoft president asks Congress to pass AI safety ... - CNBC</a></li>

</ul>
</details>

**Tags**: `#AI regulation`, `#Microsoft`, `#AI safety`, `#encryption`, `#technology policy`

---

<a id="item-tech-news-12"></a>
### [ChatGPT&\#x27;s dotmail gives dot its own email address](https://x.com/ChatGPT/status/2130424188087533570) ⭐️ 7.0/10

ChatGPT introduced dotmail, giving its dot assistant an independent email address for Pro and Business users, with Enterprise access in preview. Users can send tasks to that address, forward messages to it, or CC dot into an email thread, where it completes the work and replies from its own mailbox. The announcement did not detail setup requirements, pricing, or general availability beyond those tiers.

telegram · zaihuapd · Dec 9, 01:53

**「Background」** 9to5Mac described dotmail as letting a ChatGPT Dot help with email without connecting the user&\#x27;s inbox, and its setup instructions say a user can ask the Dot to create an address or open the Dot&\#x27;s profile and choose Customize → Contact info → Email. MacRumors reported that support for Plus users is coming soon after the Pro, Business, and Enterprise launch.

**「Impact」** For Pro and Business users, dot can now participate in existing email threads and reply from its own address rather than requiring a separate ChatGPT session. Enterprise teams should treat the capability as preview-only for now.

<details><summary>References</summary>
<ul>
<li><a href="https://9to5mac.com/2026/12/08/openai-rolls-out-dotmail-email-addresses-for-chatgpt-dots-heres-how-to-set-it-up/">OpenAI rolls out Dotmail email addresses for ChatGPT Dots ...</a></li>
<li><a href="https://www.macrumors.com/2026/12/08/chatgpt-dots-email-addresses/">ChatGPT Dots Can Now Have Their Own Email Addresses</a></li>

</ul>
</details>

**Tags**: `#ChatGPT`, `#AI agents`, `#email integration`, `#product launch`, `#Pro/Business rollout`

---