---
title: Local runtimes in depth
date: 2026-12-02
tags:
  - course
  - models
  - local
  - privacy
  - licences
audience: student
status: current
canonical: true
last_verified: 2026-12-02
---

# Local runtimes in depth

This page supports economic, structural and political agency when you run models on hardware you control. It is the deep companion to [howto local models](howto-local-models.md). Hermes Desktop Local Models stays the class primary path. Use this page when you choose Ollama, LM Studio, llama.cpp or vLLM, or when you need privacy and licence facts.

## Privacy

**Hermes Desktop Local Models.** After the model file is on disk, inference stays on your machine. No account is required for that path. Source: Hermes local-models docs: https://hermes-agent.nousresearch.com/docs/user-guide/local-models (*vendor documentation*, checked 2 Dec 2026).

**Ollama, local vs cloud.** Ollama’s privacy policy says: when you run locally, Ollama does not see your prompts. When you use **cloud-hosted** models, Ollama processes prompts and responses to provide the service. Source: https://ollama.com/privacy (*vendor documentation*, checked 2 Dec 2026).

**LM Studio, local vs cloud.** LM Studio’s app privacy policy says local models keep messages and documents on the device. **Cloud Services** (cloud models, web search) process user requests off the device. Source: https://lmstudio.ai/privacy (*vendor documentation*, checked 2 Dec 2026).

**LAN bind.** Ollama defaults to `127.0.0.1:11434` (this computer only). If you set `OLLAMA_HOST` to `0.0.0.0` (or another non-loopback bind), other machines on the network can send prompts to your server. Source: https://docs.ollama.com/faq (*vendor documentation*, checked 2 Dec 2026). Whether your firewall blocks that port: *not verified* on class machines.

Treat “local” as private only when you stay on a local engine and do not open the API to the network. Cloud product modes and LAN bind are separate choices.

Local-first software: a design approach that aims to keep user data under user control. https://www.inkandswitch.com/essay/local-first/

## Context defaults

Ollama sets a default context length from detected GPU memory (*vendor documentation*, https://docs.ollama.com/context-length, checked 2 Dec 2026):

| Detected VRAM | Default context |
|---|---|
| under 24 GiB | 4,096 tokens |
| 24 to 48 GiB | 32,768 tokens |
| 48 GiB or more | 262,144 tokens |

Hermes needs at least **64,000** tokens of context for agent work with tools. It rejects smaller windows at start (*vendor documentation*, Hermes providers / local guides, checked for class on 25 Nov 2026). On a typical student card under 24 GiB, Ollama’s default is 4K. Raise it before you serve, for example `OLLAMA_CONTEXT_LENGTH=64000`, then check with `ollama ps`. Steps: [howto local models](howto-local-models.md) · [install why](../01-harness-and-agents/install-why.md).

Larger context uses more memory. Exact VRAM cost at 64K on class hardware: *not verified*.

## Runtimes

One job line each. Not a server course.

| Runtime | Job |
|---|---|
| **Ollama** | Terminal and local API for one person on one machine. Pull a model, serve on `localhost`, call it from code or Hermes. |
| **LM Studio** | Desktop app: browse, download, chat, optional local server. Prefer when you want buttons instead of a terminal. |
| **llama.cpp** | Engine and tools for GGUF files when you need full control, unusual hardware, or to embed inference yourself. |
| **vLLM** | High-throughput serving on a shared GPU server (many callers). Not the default laptop path. |

Plain-language comparison (external): https://www.systemdesign.academy/local-llm (*unverified lead* for class hardware). Hermes wiring: [howto local models](howto-local-models.md).

## Memory

Class picker: use the VRAM tier tables in [howto local models](howto-local-models.md) and [model types and local model tiers](model-types-and-local-model-tiers.md). Prefer Hermes fit labels when Desktop Local Models shows them.

Rough rule of thumb from public inference guides (*not verified* on class Windows/Linux demo cards):

- about **0.6 GB per billion parameters** at 4-bit
- about **1.1 GB per billion parameters** at 8-bit

Then leave headroom for the operating system and for context (KV cache). A long 64K window can need more memory than the weight file alone. Source pattern: System Design Academy local-LLM guide https://www.systemdesign.academy/local-llm (*external guide*, checked 2 Dec 2026). Do not treat these ratios as a promise for every family or quant.

## Licenses

Licences shape who may study, change, redistribute or sell the runtime. That is political and economic agency, not an install click.

| Tool | Licence (as claimed by vendors / project pages) | What that means in practice |
|---|---|---|
| Ollama | MIT (*open source*) | You may use, change and redistribute under MIT terms, including for work. You can fork and ship your own build if you keep the licence notice. |
| llama.cpp | MIT (*open source*) | Same MIT freedom for the engine and its tools. Many apps wrap it. |
| vLLM | Apache 2.0 (*open source*) | You may use, change and redistribute under Apache 2.0, including commercial use, with attribution and patent terms in that licence. |
| LM Studio | Proprietary (free for personal and work use per vendor terms; source not open) | You may run the app under their terms. You do not get the right to study or fork the full app source. The vendor can change terms, features or pricing. |

Sources to re-check before you rely on a licence claim: Ollama / llama.cpp / vLLM repository licence files; LM Studio terms (https://lmstudio.ai/). Exact licence files and “free for work” wording: *not verified* line-by-line on 2 Dec 2026 beyond project and academy summaries. Model **weights** have separate licences (Apache, OpenMDW, custom). Runtime licence ≠ weight licence.

Open runtimes let a class, lab or artist collective keep a stack when a vendor product changes. Proprietary apps can still be useful. Know which lock-in you accept.

## Sources, checked 2 Dec 2026

- Hermes local models: https://hermes-agent.nousresearch.com/docs/user-guide/local-models
- Ollama privacy: https://ollama.com/privacy
- Ollama context length: https://docs.ollama.com/context-length
- Ollama FAQ (host / network): https://docs.ollama.com/faq
- LM Studio privacy: https://lmstudio.ai/privacy
- System Design Academy local LLM: https://www.systemdesign.academy/local-llm
- Class how-to: [howto local models](howto-local-models.md)
- Why / Hermes needs: [install why](../01-harness-and-agents/install-why.md)
