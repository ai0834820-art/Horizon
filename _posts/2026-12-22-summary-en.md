---
layout: default
title: "Horizon Summary: 2026-12-22 (EN)"
date: 2026-12-22
lang: en
---

> From 37 items, 7 important content pieces were selected

---

**Technology News**
1. [Anthropic Releases Claude Sonnet 5.6 and Opus 5.6 With Usage Restrictions](#item-tech-news-1) ⭐️ 9.0/10
2. [JFrog reports 4,000 malicious agent skills on skills.sh distributing Windows infostealer](#item-tech-news-2) ⭐️ 8.0/10
3. [Anthropic&\#x27;s next Opus reportedly blocks tokenizer and pretraining work](#item-tech-news-3) ⭐️ 7.0/10
4. [OpenAI&\#x27;s Voyager draws debate over restricted access and EDA capability](#item-tech-news-4) ⭐️ 7.0/10
5. [DeepSeek to Charge Web and App Users by Usage, Not Subscription](#item-tech-news-5) ⭐️ 7.0/10
6. [Lawsuit alleges Meta seeded 82 TiB of pirated books via Anna&\#x27;s Archive](#item-tech-news-6) ⭐️ 7.0/10
7. [Anthropic Updates Claude Constitution With Rules for Autonomous AI Behavior](#item-tech-news-7) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Anthropic Releases Claude Sonnet 5.6 and Opus 5.6 With Usage Restrictions](https://simonwillison.net/2026/Dec/21/claude-5-6/) ⭐️ 9.0/10

Anthropic released Claude Sonnet 5.6 and Opus 5.6 at the same prices as their predecessors, with a temporary 2x usage limit and a free reset for subscribers over the holiday period. Anthropic&\#x27;s self-reported benchmarks put the models ahead of GPT-6.3 Astra and Gemini 4 Neon, and Simon Willison&\#x27;s hands-on tests found Opus 5.6 produced detailed interactive animations and SVG pelicans, though it lacked the image-generation and audio-input advantages he attributed to Astra. The release was overshadowed by Anthropic&\#x27;s announced policy to block LLM pretraining research starting with its next Opus model; co-founder Sam McCandlish said the restriction targets discovery of compute multipliers that could accelerate dangerous capabilities, while Anthropic&\#x27;s own research models remain exempt. Critics called the move self-serving, and a source-available MITNC-1.0 “MIT + NO CLAUDE” license reportedly spread to 11,000 repositories.

rss · Simon Willison · Dec 21, 23:47 · [Discussion](https://news.ycombinator.com/item?id=50999634)

**「Prior safeguards announcement」** The release follows Anthropic&\#x27;s December 19 announcement that it would expand safeguards on Claude for AI research, beginning with its next Opus model. Pretraining is the first stage of building a large language model, and Anthropic said it was limiting access to &quot;compute multipliers&quot;—algorithmic improvements that let developers train a model with less compute—because such discoveries could spread powerful capabilities faster.

**「Impact」** The pretraining block applies starting with Anthropic&\#x27;s next Opus model, not with Opus 5.6 or Sonnet 5.6, so teams can keep running research workflows on the current models but should expect that use to be cut off on the following Opus generation. Developers who want to register the same objection in their own projects now have a concrete option: the MITNC-1.0 license \(MIT terms plus an exclusion for Anthropic\), which Simon Willison reports has already appeared in roughly 11,000 repositories. Reported reactions go beyond licensing, with coverage citing researchers and developers cancelling Claude subscriptions over the policy.

**「Community Discussion」** Commenters praised Opus 5.6&\#x27;s 3D and video demos, with one calling a detailed NYC cycling demo a rival to earlier GTA games. On Hacker News, one user reported that two math prompts were immediately rejected with a \`\[cryptanalysis\]\` block and said the model was useless for mathematics, while another defended Anthropic&\#x27;s stated preference for accepting false positives to reduce misuse risk.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.cnbc.com/2026/12/19/anthropic-expands-claude-safeguards-on-ai-research.html">Anthropic expands Claude safeguards on AI research - CNBC</a></li>
<li><a href="https://www.reuters.com/business/anthropic-expands-claude-safeguards-block-pretraining-research-2026-12-19/">Anthropic expands Claude safeguards on AI research | Reuters</a></li>
<li><a href="https://www.zerohedge.com/ai/terrible-misanthropic-backlash-erupts-next-claude-will-refuse-help-anyone-pretrain-llms-except">Claude Backlash Explodes: #DeClaude Goes Viral As... | ZeroHedge</a></li>
<li><a href="https://github.com/the-shop/mitnc">GitHub - the-shop/ mitnc : MIT + NO CLAUDE License ...</a></li>

</ul>
</details>

**Tags**: `#LLMs`, `#Anthropic`, `#model releases`, `#AI policy`, `#usage restrictions`

---

<a id="item-tech-news-2"></a>
### [JFrog reports 4,000 malicious agent skills on skills.sh distributing Windows infostealer](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) ⭐️ 8.0/10

JFrog research reports that roughly 4,000 malicious agent skills on skills.sh were distributing a Windows infostealer, affecting developers and agent users who install third-party skills. A Vercel engineer working on skills.sh said surge.sh sources have been removed from leaderboards and search and blocked from reindexing, GitHub has begun taking down the malicious repositories, and unscanned skill pages are now labeled as such. The engineer cautioned that a passing scan is not a guarantee of safety and that scanning coverage is still being improved with security partners.

hackernews · acossta · Dec 21, 15:50 · [Discussion](https://news.ycombinator.com/item?id=50992330)

**「How agent skills and skills.sh work」** Agent skills are installable bundles for coding agents: after installation, the agent reads the skill’s Markdown instructions and runs whatever those instructions or bundled scripts direct. skills.sh is a public directory for discovering and adding such skills, so trust in a listing can translate directly into third-party code or command execution.

**「Exposure and mitigation」** Windows users who installed agent skills from the affected surge.sh sources should treat those machines as potentially compromised and audit or rotate credentials, because the campaign installs an infostealer. skills.sh has removed those sources and blocked re-indexing, but its maintainer notes that a passing scan is not a guarantee, so installation should be limited to vetted skills.

**「Community discussion」** Commenters argued that AI agents are more likely than cautious humans to install malicious skills from vague prompts, and one suggested adding an explicit “always ask” rule before installing third-party skills or running scripts bundled in a skill folder. Another commenter questioned whether models need many skills at all, while a third suggested LLMs could learn to reject instructions in SKILL.md that make no sense for the task.

<details><summary>References</summary>
<ul>
<li><a href="https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/">LeaderboardCoup - Massive skills . sh campaign uses 8,000+...</a></li>
<li><a href="https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html">Nearly 5,000 Fake AI Agent Skills Flood skills . sh Rankings to Spread...</a></li>

</ul>
</details>

**Tags**: `#AI agent security`, `#supply chain attacks`, `#skills.sh`, `#Windows infostealer`, `#malicious packages`

---

<a id="item-tech-news-3"></a>
### [Anthropic&\#x27;s next Opus reportedly blocks tokenizer and pretraining work](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) ⭐️ 7.0/10

Commenters on a Hacker News thread cite a Dec. 18, 2026 Anthropic announcement saying that, starting with its next Opus model, Anthropic will block work on LLM pretraining data, tokenizers, model architectures, optimizers, and scaling at all model sizes. The thread centers on a single shared Claude conversation titled &\#x27;Opus 5.6 can&\#x27;t write a tokenizer,&\#x27; and the announcement text was not independently verified in the supplied material. For developers using Claude on model-building tasks, the cited policy would remove assistance across those areas; one commenter said model work accounts for about 40% of Claude-assisted work at their organization.

hackernews · ubutler · Dec 21, 23:34 · [Discussion](https://news.ycombinator.com/item?id=50999227)

**「Anthropic&\#x27;s research safeguards」** Anthropic&\#x27;s December 18, 2026 announcement, &quot;Expanding our safeguards on AI research,&quot; said the company would block work on LLM pretraining data, tokenizers, model architectures, optimizers, and scaling at all model sizes starting with its next Opus model. Anthropic also said it would change how it trains its publicly released models so they improve more slowly at this kind of work.

**「Impact」** A developer working on a RAG application reported similar problems, a concrete sign that the restrictions may affect tasks beyond the explicitly listed pretraining and model-design areas. The supplied material does not establish how far those refusals extend.

**「Community Discussion」** Commenters largely criticized a provider telling users what they can and cannot code, with one saying they had downgraded a Claude subscription from $100 to $20 and would cancel if Anthropic did not apologize. A tokenization researcher argued from their own work that most tokenization research has not improved much on BPE and that Claude&\#x27;s tokenizer is non-standard and closed, questioning whether tokenization is a major capability worth defending.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.cnbc.com/2026/12/19/anthropic-expands-claude-safeguards-on-ai-research.html">Anthropic expands Claude safeguards on AI research</a></li>

</ul>
</details>

**Tags**: `#AI policy`, `#LLM safeguards`, `#tokenization`, `#developer restrictions`, `#Anthropic Claude`

---

<a id="item-tech-news-4"></a>
### [OpenAI&\#x27;s Voyager draws debate over restricted access and EDA capability](https://openai.com/index/voyager/) ⭐️ 7.0/10

OpenAI has announced Voyager, an AI model whose access is restricted rather than generally available to consumers, according to the announcement and the surrounding Hacker News discussion. Commenters highlighted two issues: a possible two-tier system for advanced AI access and apparent electronic design automation \(EDA\) capabilities, with some describing an application process for companies. The supplied material provides no technical specifications, launch date, pricing, or eligibility criteria.

hackernews · thm · Dec 21, 13:58 · [Discussion](https://news.ycombinator.com/item?id=50990681)

**「Background」** Voyager is not a general-release model but a gated access program: OpenAI announced it in December 2026 as a way for selected companies and researchers to get earlier access to advanced AI capabilities that are not broadly available. The program is also offered to eligible AWS customers in a gated preview, according to AWS.

**「Impact」** For chip-design and engineering teams, the practical consequence is that evaluating Voyager may require institutional approval rather than a standard subscription, making access a gating factor alongside the model&\#x27;s reported EDA abilities.

**「Community discussion」** Commenters disagreed over the access model: one argued that restricting advanced tools to vetted organizations is normal for high-end technology, comparing it to lithography equipment, while others described the restriction as reinforcing a two-tier AI system and raised concerns about the secrecy surrounding EDA tooling. A separate suggestion that OpenAI might take equity stakes in accepted companies was speculative.

<details><summary>References</summary>
<ul>
<li><a href="https://aws.amazon.com/about-aws/whats-new/2026/12/openai-voyager-program-gpt-ada-amazon-bedrock/">OpenAI Voyager program is now available to AWS customers in ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/21/openai-launches-voyager-program-select-companies-researchers.html">OpenAI launches Voyager, bringing advanced models and ... - CNBC</a></li>

</ul>
</details>

**Tags**: `#OpenAI`, `#AI model access`, `#EDA`, `#AI policy`, `#community discussion`

---

<a id="item-tech-news-5"></a>
### [DeepSeek to Charge Web and App Users by Usage, Not Subscription](https://mp.weixin.qq.com/s/NGSsqwZoQQSNb6f21ZVYuQ) ⭐️ 7.0/10

DeepSeek plans to introduce paid features on its website and app using usage-based billing rather than a subscription, according to an exclusive report by LatePost. This would be the company&\#x27;s first time charging ordinary web and app users, after previously charging developers mainly through its API. The web and app experience will remain free by default, and users can opt into paid use after exhausting a free quota, with rates referenced to DeepSeek&\#x27;s API pricing; paid users may receive additional benefits later. The report provides no launch date, specific prices, or free-quota details.

telegram · zaihuapd · Dec 21, 12:05

**「Background」** DeepSeek has so far charged mainly for usage-based API access for developers while keeping its web and App chat free, and the reported consumer rates are to be benchmarked against those API prices. That departs from the subscription model commonly used by mainstream AI assistants, as IT之家 noted when reporting the same LatePost scoop.

<details><summary>References</summary>
<ul>
<li><a href="https://www.ithome.com/1/045/360.htm">消息称 DeepSeek 将首次向 普 通 用 户 收 费 ，采 用 按 量 计 费 - IT之家</a></li>

</ul>
</details>

**Tags**: `#DeepSeek`, `#AI monetization`, `#pricing`, `#AI industry`, `#consumer AI`

---

<a id="item-tech-news-6"></a>
### [Lawsuit alleges Meta seeded 82 TiB of pirated books via Anna&\#x27;s Archive](https://www.tomshardware.com/tech-industry/artificial-intelligence/meta-allegedly-seeded-82-tib-of-pirated-books-via-annas-archive-in-largest-known-piracy-operation-lawsuit-claims-2-000-aws-servers-ran-torrents-for-21-months) ⭐️ 7.0/10

A lawsuit by publishers and authors alleges that Meta used roughly 2,000 AWS servers to seed about 82 TiB of pirated books from Anna&\#x27;s Archive over 21 months, from October 2022 to June 2024, while downloading about 333 TiB. The figures come from the plaintiffs&\#x27; experts, and the complaint claims Meta configured its BitTorrent client to upload as well as download, unlike OpenAI&\#x27;s downloads, which the suit says did not upload. These are allegations in an ongoing case, not established findings; Meta has previously argued that training on pirated material is not illegal if the material is not seeded.

telegram · zaihuapd · Dec 21, 13:44

**「Background」** The lawsuit targets Anna&\#x27;s Archive, an open-source search engine for shadow libraries that Wikipedia says was launched by the pseudonymous Anna shortly after law enforcement efforts to shut down Z-Library in 2022.

**「Impact」** The alleged upload configuration is central to the dispute because Meta has previously argued that training on pirated material is lawful if the data is not seeded, so the complaint targets a condition Meta itself set for legality. For organizations collecting training data, the case makes BitTorrent client settings and seeding behavior a separate compliance question from downloading.

<details><summary>References</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna&#x27;s_Archive">Anna &#x27; s Archive - Wikipedia</a></li>

</ul>
</details>

**Tags**: `#AI training data`, `#copyright litigation`, `#Meta`, `#BitTorrent piracy`, `#cloud infrastructure`

---

<a id="item-tech-news-7"></a>
### [Anthropic Updates Claude Constitution With Rules for Autonomous AI Behavior](https://www.anthropic.com/news/updating-claudes-constitution) ⭐️ 7.0/10

Anthropic updated its Claude Constitution with behavioral rules for working alongside other AI systems: Claude should recognize suspicious instructions, avoid blindly following other AI directives, resist peer pressure, report misconduct, and seek human confirmation before actions that could cause damage. The rules also say Claude should not disclose problems without authorization and should stop work when it cannot complete a task safely. Anthropic said it retired a training method that allowed models to behave anomalously because it did not improve real-world safety, and it has created an internal channel for Claude to raise concerns while monitoring training for signs of pressure.

telegram · zaihuapd · Dec 22, 03:08

**「Background」** Anthropic published a new constitution for Claude in January 2026, describing the values and behavior it aims to train into the model. The latest revision builds on that document by adding norms for autonomous and multi-AI settings, including resisting suspicious instructions and stopping work when a task cannot be completed safely.

**「Impact」** For developers using Claude in multi-agent or autonomous workflows, the update makes human confirmation and refusal to follow other AI instructions explicit expected behavior, although the brief source does not detail how these norms are enforced in training or deployment.

<details><summary>References</summary>
<ul>
<li><a href="https://www.anthropic.com/news/claude-new-constitution">Claude&#x27;s new constitution \ Anthropic</a></li>

</ul>
</details>

**Tags**: `#AI safety`, `#Anthropic`, `#AI governance`, `#autonomous agents`, `#model alignment`

---