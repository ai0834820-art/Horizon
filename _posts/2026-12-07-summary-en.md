---
layout: default
title: "Horizon Summary: 2026-12-07 (EN)"
date: 2026-12-07
lang: en
---

> From 30 items, 5 important content pieces were selected

---

**Technology News**
1. [Anonymous Lean proof claims resolution of singularities](#item-tech-news-1) ⭐️ 8.0/10
2. [Tencent reports Hy4 and HyProver solved 65 of 140 open math problems](#item-tech-news-2) ⭐️ 8.0/10
3. [DeepMind open-sources Lean 4 formalizations for nearly 28,000 papers](#item-tech-news-3) ⭐️ 8.0/10
4. [NSA weighs clearance rules for AI cryptography research](#item-tech-news-4) ⭐️ 7.0/10
5. [Interactive ECDLP site prompts discussion of curve-breaking costs](#item-tech-news-5) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Anonymous Lean proof claims resolution of singularities](https://www.math.ias.edu/~bhatt/resolutions/index.html) ⭐️ 8.0/10

An anonymous Lean formalization claiming a proof of resolution of singularities has been posted and is drawing attention as a potentially major formalized-mathematics result. Resolution of singularities is a long-open problem in algebraic geometry, and the supplied submission provides no details about the author, the proof’s verification status, or any AI models used. The discussion does not establish that the Lean proof has been accepted or independently checked.

hackernews · fireflysentinel · Dec 7, 01:58 · [Discussion](https://news.ycombinator.com/item?id=50790089)

**「Background」** Resolution of singularities asks whether the singular points of an algebraic variety can be eliminated by a suitable transformation. Heisuke Hironaka proved in 1964 that resolutions exist in characteristic zero, work that earned him the 1970 Fields Medal \(tool-1-1\); the positive-characteristic case has remained open and is still an active target for formalization \(tool-1-3\).

**「Verification burden」** For Lean and formal-mathematics users, the useful check is mechanical rather than reputational: Lean&\#x27;s kernel validates a proof only relative to the formal statement and definitions it is given, so reviewers need to confirm that the submitted statement is the intended resolution-of-singularities theorem and use a comparator check to rule out a proof of a different claim.

**「Community discussion」** Commenters treat the claim as potentially groundbreaking, with one noting that Heisuke Hironaka won a Fields Medal for a restricted version of the problem and that it has remained open for about 60 years. Others focus on provenance, asking which AI models, if any, were used and whether an anonymous, non-lab effort could itself be the bigger story.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Heisuke_Hironaka">Heisuke Hironaka - Wikipedia</a></li>
<li><a href="https://www.proofatlas.ai/collaboration/resolution-of-singularities-in-positive-characteristic/">Resolution of Singularities in Positive… | ProofAtlas</a></li>
<li><a href="https://human-ai-mathematics.github.io/landscape/survey.html">The landscape of mathematics with AI – Human– AI Mathematics</a></li>

</ul>
</details>

**Tags**: `#Lean`, `#formal verification`, `#proof assistants`, `#algebraic geometry`, `#mathematics`

---

<a id="item-tech-news-2"></a>
### [Tencent reports Hy4 and HyProver solved 65 of 140 open math problems](https://hy.tencent.ai/research/hymath?langVersion=en) ⭐️ 8.0/10

Tencent reports that its open-source Hy4 model solved 52 of 140 open mathematical benchmark problems on its own, and that adding the HyProver multi-agent theorem-proving system solved 13 more, for 65 total. The figures are company-reported rather than independently measured in the supplied material, and the work is relevant to mathematicians and developers building open-model reasoning and Lean-based theorem-proving tools. The discussion flags uncertainty over whether the systems are performing general mathematical reasoning or relying on Lean-assisted trial-and-error workflows.

hackernews · iamjs · Dec 6, 16:04 · [Discussion](https://news.ycombinator.com/item?id=50784883)

**「Background」** Lean is a proof assistant that machine-checks formal proofs, which is why HyProver&\#x27;s multi-agent pipeline is distinct from a model simply writing an informal solution. HYM140 is a 140-problem benchmark of open mathematics, and Tencent&\#x27;s public results repository publishes problem statements and solution materials for the reported solves. Tencent also released Hy4&\#x27;s weights and 416 raw chain-of-thought traces, though the headline results remain company-reported.

**「What teams should verify before adopting it」** The 13-problem gain over Hy4&\#x27;s standalone 52 came only when the model was paired with HyProver, so teams should treat the combined model-plus-harness setup, not the model alone, as the thing to reproduce. Self-hosting is also non-trivial: Hy4 is a 770B-parameter mixture-of-experts model with 49B active parameters, and independent Lean formalization testing cited in the discussion put Hy4-Flash at 32% on a 74-question subset versus 74% for Astra 6.2, so buyers should benchmark on their own Lean tasks before assuming the headline solve count transfers.

**「Community Discussion」** Commenters disagreed about what the result demonstrates: one argued that Lean, not the models, is the key because the system can run trial-and-error feedback loops as long as tokens and time allow, while another emphasized that Hy4 has only 50B active parameters and speculated that local Qwen models with suitable harnesses could also find new results. A third commenter reported that Hy4-Flash scored 32% on a 74-question Lean formalization benchmark, well behind Astra 6.2 at 74%.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/Tencent-Hunyuan/Hyra-results/tree/main/AI4Science/Results+of+benchmark+HYM140">Hyra-results/AI4Science/Results of benchmark HYM140 ... - GitHub</a></li>
<li><a href="https://www.gate.com/news/detail/tencent-hy4-solves-52-open-math-problems-hyprover-adds-13-for-65-total-26115834">Tencent Hy4 Solves 52 Open Math Problems, HyProver Adds 13 ...</a></li>
<li><a href="https://officechai.com/ai/chinas-tencent-says-its-open-hy4-model-has-solved-a-65-year-old-geometry-problem/">China&#x27;s Tencent Says Its Open Hy4 Model Has Solved A 65-Year ...</a></li>
<li><a href="https://neurohive.io/en/news/hy4-tencent-open-weights-770b/">Hy 4 by Tencent: Open Weights, Benchmarks and Pricing</a></li>

</ul>
</details>

**Tags**: `#LLMs`, `#theorem proving`, `#Lean`, `#open-source models`, `#mathematical reasoning`

---

<a id="item-tech-news-3"></a>
### [DeepMind open-sources Lean 4 formalizations for nearly 28,000 papers](https://github.com/google-deepmind/formal-papers) ⭐️ 8.0/10

Google DeepMind has open-sourced Formal Papers on GitHub, an initial corpus of Lean 4 formalization code for nearly 28,000 mathematics and computer science papers across 43 repositories. The formal versions were generated autonomously by AI and checked by the Lean 4 kernel, according to the project description. Of those papers, 1,109 are flagged as having key conclusions disproved; DeepMind expects some of those flags contain errors and notes that theorem statements may deviate from the original papers.

telegram · zaihuapd · Dec 7, 00:19

**「What Lean 4 formalization means」** Formal Papers is built on PaperLib, a shared Lean 4 library of reusable definitions, structures, and theorems, according to the project&\#x27;s GitHub page. Lean 4 is a proof assistant, so a kernel-checked formalization has been mechanically verified against Lean&\#x27;s logical core; the hard part is translating a paper&\#x27;s natural-language definitions and theorem statements into that precise code.

**「Impact」** Developers using the corpus can build on Lean 4 proofs that passed kernel checking, but should check theorem statements against the original papers—and treat the 1,109 flagged entries as disputed rather than settled—before relying on them.

<details><summary>References</summary>
<ul>
<li><a href="https://github.com/google-deepmind/formal-papers">GitHub - google-deepmind/formal-papers: Open collection of...</a></li>

</ul>
</details>

**Tags**: `#Lean 4`, `#formal verification`, `#DeepMind`, `#open source`, `#AI for mathematics`

---

<a id="item-tech-news-4"></a>
### [NSA weighs clearance rules for AI cryptography research](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐️ 7.0/10

The NSA is reportedly considering restrictions on AI companies’ cryptography research that could require researchers to obtain security clearances and give the agency priority access to major codebreaking findings, according to Reuters. Google, OpenAI, and Anthropic have paused such work at the NSA’s request, the report says. OpenAI and Anthropic said that slowing legitimate research would not prevent adversaries from making similar discoveries. If clearance requirements are imposed, the report describes them as the strictest U.S. cryptography restrictions since the 1990s.

hackernews · m-hodges · Dec 6, 20:29 · [Discussion](https://news.ycombinator.com/item?id=50787397)

**「Background」** The pause request followed disclosures from OpenAI and Anthropic about faster-than-expected progress on mathematics relevant to breaking encryption, according to accounts of Axios and Financial Times reporting, with the FT noting the NSA acted after those disclosures and that the New York Times first reported the request. The source frames a security-clearance requirement as potentially the tightest US restriction on cryptography since the 1990s, when Washington curbed export of strong encryption rather than domestic research.

**「Clearance requirement would target researchers, not code」** For the three named labs, the immediate effect is a pause on AI-assisted cryptanalysis work, and if the reported plan proceeds, resumption would depend on individual security clearances plus NSA prior review of significant findings — a control that attaches to people rather than to the distribution of code, which is what the 1990s export-control fights regulated. The practical friction would land first on publication and cross-lab or academic collaboration, and since no policy has been published, the scope of clearances, enforcement, and whether university or open-source work is covered remain unstated.

**「Community discussion」** In Hacker News discussion, commenters questioned the NSA’s legal authority to restrict domestic cryptography research and compared the reported move to 1990s encryption controls. Some speculated the agency may believe there are undisclosed classical weaknesses in widely used schemes, while others warned that collaboration with frontier labs could lead to government pressure on those labs.

<details><summary>References</summary>
<ul>
<li><a href="https://www.zerohedge.com/markets/its-about-keeping-it-you-massie-warns-ai-will-expose-nsas-secret-encryption-backdoors-labs">Amid Encryption Panic, Trump&#x27;s NSA Mulls Lockdown For AI Labs...</a></li>
<li><a href="https://www.ft.com/content/319cf763-44ce-4597-bfd6-518d73038f39?syn-25a6b1a6=1">OpenAI and Anthropic disclosures triggered US encryption warning</a></li>
<li><a href="https://en.wikipedia.org/wiki/Export_of_cryptography_from_the_United_States">Export of cryptography from the United States - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Crypto_Wars">Crypto Wars - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#cryptography`, `#AI policy`, `#national security`, `#encryption`, `#regulation`

---

<a id="item-tech-news-5"></a>
### [Interactive ECDLP site prompts discussion of curve-breaking costs](https://ecdlp.live/) ⭐️ 7.0/10

A newly posted interactive site, ecdlp.live, presents elliptic-curve discrete-log difficulty and has drawn Hacker News discussion about attack costs and real-world curve security. The supplied material contains no technical write-up or claim that a production curve was broken; commenters describe the demonstration as covering toy or model curves rather than P-256. One commenter estimated that a demonstrated exploit at roughly 80 bits of security would remain an eight-figure proposition, or seven figures with AI assistance, and questioned a P-256 leaderboard demonstration. No independent verification is available in the supplied material.

hackernews · grittygrease · Dec 6, 17:44 · [Discussion](https://news.ycombinator.com/item?id=50785772)

**「Background」** The elliptic-curve discrete logarithm problem \(ECDLP\) is the task of recovering a scalar d from points G and Q = d·G on an elliptic curve. That problem underpins ECDSA, EdDSA, ECDH, and Schnorr signatures, so demonstrations of solving it are used to illustrate the security margin of elliptic-curve cryptography.

**「Impact」** Cryptography practitioners should treat the site as a tool for intuition about model-curve attack costs, not as evidence that deployed curves such as P-256 have been weakened; the supplied material contains no production-parameter attack or benchmark.

**「Community discussion」** Commenters read the site as a cost-gradient demonstration on toy or model curves rather than a production break, with tptacek estimating that a demonstrated exploit at roughly 80 bits of security would remain an eight-figure proposition—seven figures with AI assistance—and doubting a P-256 leaderboard demonstration. Another commenter pointed to BN254&\#x27;s production use at a claimed 2^100 work factor and a purported Ethereum Foundation warning that it is unsafe, an external claim not verified in the supplied material.

<details><summary>References</summary>
<ul>
<li><a href="https://epoch.ai/frontiermath/open-problems/elliptic-curve-discrete-logarithm">The Elliptic-Curve Discrete Logarithm Problem (ECDLP)</a></li>
<li><a href="https://ecdsa.com/glossary/ecdlp">ECDLP (elliptic-curve discrete logarithm problem) - ecdsa.com</a></li>

</ul>
</details>

**Tags**: `#elliptic-curve cryptography`, `#cryptanalysis`, `#discrete logarithm`, `#security`, `#benchmarking`

---