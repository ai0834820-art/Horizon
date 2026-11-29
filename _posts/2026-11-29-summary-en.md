---
layout: default
title: "Horizon Summary: 2026-11-29 (EN)"
date: 2026-11-29
lang: en
---

> From 25 items, 4 important content pieces were selected

---

**Technology News**
1. [Reported malware in Hugging Face GGUF models reached 2,400 victims](#item-tech-news-1) ⭐️ 8.0/10
2. [Gmail will end &\#x27;Send as&\#x27; for third-party addresses in January 2027](#item-tech-news-2) ⭐️ 7.0/10
3. [Code-driven AI illustrations prove more editable than image-model output](#item-tech-news-3) ⭐️ 7.0/10
4. [Google reportedly to require MCP, not REST APIs, for Workspace AI agents](#item-tech-news-4) ⭐️ 7.0/10

---

## Technology News

<a id="item-tech-news-1"></a>
### [Reported malware in Hugging Face GGUF models reached 2,400 victims](https://malspark.com/blog/malicious-gguf-models-hugging-face/) ⭐️ 8.0/10

A report claims that malicious GGUF-format LLM models on Hugging Face reached 2,400 victims, raising model supply-chain and sandboxing concerns for people who download and run open-weight models. The available item provides no technical write-up, affected model names, timeline, or independent confirmation, so the reported victim count and exact infection mechanism remain unverified. The incident is framed as a risk in model distribution rather than a conventional software dependency, but the evidence supplied here does not establish how a payload was delivered or what it did.

hackernews · homarp · Nov 28, 11:57 · [Discussion](https://news.ycombinator.com/item?id=50676752)

**「Context」** GGUF files bundle model weights with metadata that local inference software reads, including the chat template that formats prompts. That means a model download can carry runtime instructions as well as weights; coverage of the incident describes poisoned chat templates and, in two models, a Windows program appended after the weights.

**「What GGUF users should check before running a model」** Because this attack lives in the GGUF file&\#x27;s \`tokenizer.chat\_template\` Jinja2 metadata rather than in the model weights, users should inspect that field and compare it against the template published by the original model creator before running inference; any divergence is the reported red flag. Scanners such as gguf-radar are available to check for poisoned chat templates and hidden payloads without executing the model, and can rebuild a clean GGUF file while leaving the weights unchanged. Since the weight file can remain untouched while the template carries the payload, running downloaded models in a sandbox remains a necessary layer rather than a substitute for auditing the metadata.

**「Community discussion」** Commenters debated whether the incident represents a model-level attack or merely insecure deployment: one argued that the exploit used the chat template and did not require an inference-engine bug or sandbox escape, while another asked whether the malware was confined to a metadata file rather than poisoned weights. A separate commenter said they isolate llama.cpp in a VM and warned that maliciously quantized or trained models are an underappreciated risk.

<details><summary>References</summary>
<ul>
<li><a href="https://explainx.ai/blog/gguf-malware-hugging-face-chat-template-gguf-radar-november-2026">GGUF Malware: 5 Models, 2,428 HF Downloads (Nov 2026 ...</a></li>
<li><a href="https://brandefense.io/security-news/malicious-gguf-models-hugging-face/">Malicious GGUF Models: Hidden Payloads - Brandefense</a></li>
<li><a href="https://dev.to/alessandro_pignati/the-silent-hijack-why-your-gguf-chat-templates-are-a-security-time-bomb-p9g">The Silent Hijack: Why Your GGUF Chat Templates ... - DEV Community</a></li>
<li><a href="https://github.com/Root0ne/gguf-radar">GitHub - Root0ne/ gguf -radar: Checks LLM model files for hidden...</a></li>
<li><a href="https://labs.cloudsecurityalliance.org/research/csa-research-note-model-poisoning-self-hosted-llm-stealer-20/">Model Poisoning: Credential Exfiltration in Self-Hosted LLM ...</a></li>

</ul>
</details>

**Tags**: `#AI supply chain security`, `#Hugging Face`, `#GGUF models`, `#LLM security`, `#malware`

---

<a id="item-tech-news-2"></a>
### [Gmail will end &\#x27;Send as&\#x27; for third-party addresses in January 2027](https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing) ⭐️ 7.0/10

Google plans to end Gmail&\#x27;s &quot;Send as&quot; support for third-party addresses in January 2027, according to its support page as quoted in the discussion. After that, users will no longer be able to send mail from work aliases or non-Gmail accounts through Gmail on the web or mobile; the quoted announcement excerpt does not describe replacement or migration options. The change affects people who use Gmail as a hub for custom-domain or other external addresses, and it is an announced removal rather than a shipped change.

hackernews · tombakerbuilds · Nov 28, 20:07 · [Discussion](https://news.ycombinator.com/item?id=50681509)

**「What &quot;Send as&quot; was」** Gmail&\#x27;s &quot;Send as&quot; feature let users add an address they own — a work alias or a non-Gmail account — verify ownership of it, and then compose mail that appeared to come from that address without leaving Gmail. Google&\#x27;s support page describes the January 2027 change specifically as the end of third-party email account support, not of sending from a Gmail address itself.

**「Who loses out, and the workaround」** Anyone using Gmail&\#x27;s web or mobile interface as a hub for a work alias or another provider&\#x27;s address loses outbound mail from that address when the change takes effect in January 2027; Google&\#x27;s support page indicates Gmail-to-Gmail aliases and Google Workspace &quot;Send as&quot; configurations are not part of the cutoff. The practical workaround is to keep the existing mailbox or forwarding host and send through a desktop or mobile client that manages its own identities, rather than through Gmail itself — a migration path that commenters describe as the reason they are finally leaving the web interface.

**「Community Discussion」** Commenters describe pairing Gmail&\#x27;s &quot;Send as&quot; with Cloudflare Email Routing for custom addresses and say they are unsure where to migrate; one says the change will finally push them to a non-webmail client such as Thunderbird. Another questions Google&\#x27;s timing by arguing that keeping users in its ecosystem is more valuable than ever, while a separate commenter notes that messages sent through &quot;Send as&quot; were still sent through or associated with the Gmail account.

<details><summary>References</summary>
<ul>
<li><a href="https://support.google.com/mail/answer/17101213?hl=en">Learn about changes to third - party email account support in Gmail ...</a></li>
<li><a href="https://support.google.com/mail/answer/17101213?hl=en-tt">Learn about changes to third - party email account support in Gmail ...</a></li>
<li><a href="https://support.google.com/mail/answer/17101213?hl=en">Learn about changes to third-party email account support in Gmail</a></li>
<li><a href="https://shipmail.to/blog/gmail-send-as-ending-january-2027">Gmail &quot;Send as&quot; Ends in January 2027: Migration Guide</a></li>

</ul>
</details>

**Tags**: `#gmail`, `#google`, `#email`, `#platform-policy`, `#ecosystem-lock-in`

---

<a id="item-tech-news-3"></a>
### [Code-driven AI illustrations prove more editable than image-model output](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐️ 7.0/10

Simon Willison argues that illustrations produced as code by text-output LLMs are often more useful than bitmap image-model outputs because the results remain editable and iterable. He demonstrates with Gemini 4 Neon in AI Studio, iterating on an SVG poster for the Kākāpō recovery project; because AI Studio does not render SVGs, he pasted screenshots back to the model to catch layout errors. The poster&\#x27;s population figures were checked and found correct, and the SVG can be edited directly as text or opened in Inkscape, Adobe Illustrator, or Boxy SVG. Willison says image models still suit photorealistic work and notes Ideogram 4.0&\#x27;s claimed JSON-based bounding-box layout control, but argues code-driven output fits diagrams, posters, UI, visualizations, and game assets.

rss · Simon Willison · Nov 28, 17:45

**「Earlier context: raster image models」** Conventional text-to-image tools have the model emit pixel data directly; Stable Diffusion, DALL·E and Midjourney established that pattern. Over roughly the previous 15 months, LLM-driven variants such as Google&\#x27;s Nano Banana and OpenAI&\#x27;s ChatGPT Images improved multi-turn editing and detail preservation, but their output remains a flat bitmap rather than a file a person can open and modify element by element.

**「Impact」** Designers and developers can treat a generated SVG as a normal vector asset: edit its text directly or open it in Inkscape, Illustrator, or Boxy SVG, then ask the model for further code changes rather than regenerating a flat bitmap. The workflow still needs an external rendering-and-review step when the chat interface cannot display SVG, as in AI Studio.

**Tags**: `#LLMs`, `#AI-generated images`, `#SVG`, `#code generation`, `#design workflows`

---

<a id="item-tech-news-4"></a>
### [Google reportedly to require MCP, not REST APIs, for Workspace AI agents](https://www.theinformation.com/articles/google-triggers-backlash-changes-agent-access-gmail-apps) ⭐️ 7.0/10

Google reportedly plans to require AI agents to connect to Gmail and the rest of Workspace through MCP servers rather than calling REST APIs directly, starting next February. The change would move agents&\#x27; access point for reading users&\#x27; email and documents onto Google&\#x27;s MCP servers across the Workspace suite. The Information reported noticeable developer opposition, and the account provided no official Google documentation or migration details.

telegram · zaihuapd · Nov 29, 03:00

**「Background」** Google had already made eight Workspace MCP servers generally available on 24 November and added a new clause to its API terms covering AI-agent access. The policy sets technical enforcement from 1 February 2027, when AI agents that call Workspace REST APIs directly will be limited to Standard Tier quotas regardless of their billing tier.

**「Quota impact for direct API agents」** Developers whose AI agents keep calling Workspace REST APIs directly will be limited to Standard Tier quotas regardless of their paid Workspace tier starting February 1, 2027, according to Google Workspace quota documentation. High-volume agent integrations therefore need to move to Workspace MCP servers or plan for reduced throughput.

<details><summary>References</summary>
<ul>
<li><a href="https://techstackups.com/articles/google-workspace-ai-agents-mcp/">Google Will Make AI Agents Use Its Workspace MCP Servers .</a></li>
<li><a href="https://workspaceupdates.googleblog.com/?m=1">Google Workspace Updates</a></li>
<li><a href="https://developers.google.com/workspace/guides/quota-pricing">Understand Google Workspace API and MCP server pricing and...</a></li>
<li><a href="https://developers.google.com/workspace/guides/quota-pricing">Understand Google Workspace API and MCP server pricing and...</a></li>
<li><a href="https://techstackups.com/articles/google-workspace-ai-agents-mcp/">Google Will Make AI Agents Use Its Workspace MCP Servers.</a></li>

</ul>
</details>

**Tags**: `#Google Workspace`, `#MCP`, `#AI agents`, `#API policy`, `#developer ecosystem`

---