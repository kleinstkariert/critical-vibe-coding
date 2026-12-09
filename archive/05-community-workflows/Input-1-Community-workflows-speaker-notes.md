# Speaker notes: Input 1. Community and team workflows

**Community and team workflows**

This input follows the open discussion. The slides stay short. Speak from these notes.

Research links: [community workflows research](community-workflows-research/research.md)

---
audience: archive

**Two uses of the word**

The discussion before this deck is about a human community: people who collect and discuss technical and social AI issues.

The paper uses "agentic community" for a coordination framework. Participants can be task agents, goal-seeking agents, and humans. They have roles, protocols, and governance. Humans are inside the framework, not outside it. The case study is clinical-trial matching. Do not treat that case as a method for this class.

Authors: Zoran Milosevic and Fethi Rabhi. [Paper](https://arxiv.org/html/2601.03624v3)

---

**CoThinker**

CoThinker, by Birk Schmithüsen, sits in a meeting, in person or remote, and listens. It writes the minutes live. It shows a website with the current topic, what has been decided, and what is still open. People open the link on their own devices. The README says nobody has to share a screen, and nobody has to operate the tool.

The README also says the model only proposes. Fixed rules in code decide what appears, how much, and when the page may change. If the agent process crashes, the minutes keep running.

Limits from the same README: it is not a hosted multi-tenant service. You run your own instance. The licence named there is AGPL-3.0-only. A Docker demo listens on 127.0.0.1 only. Material from real meetings does not go into that repository.

Folder map on the README: `instances/` is one directory per deployment. `docs/adr` holds architecture decision records. `templates/` holds method templates as TOML lists of blocks, phases, and rules.

[README](https://github.com/birkschmithuesen/cothinker/blob/main/README.md)

---

**The model proposes**

Use this slide to separate a proposal from a decision. The group still decides. The page does not accept every model line.

---

**Agentic communities**

Say the three tiers in the paper's words, briefly. An LLM agent does a bounded task. Agentic AI pursues goals and can change its approach. An agentic community is the group: agents and humans, with shared rules.

This is a software-architecture paper. It is not a guide to starting a reading group.

---

**OpenClaw**

OpenClaw is a self-hosted gateway. It connects chat apps to coding agents. The docs name Discord, Slack, Telegram, WhatsApp, and others. One Gateway process is the bridge. The same product can be one person's assistant or a shared team gateway. The docs say the difference is configuration.

A team preset in the multi-agent docs creates a coordinator, a researcher, a writer, and a reviewer. The coordinator stays the person's point of contact. Specialists return work to the coordinator and do not delegate further. Role text lives in `AGENTS.md`.

Course note, already in the repo: [Karpathy wiki and OpenClaw](../../research/software%26DataManagement/karpathy-llm-wiki-and-openclaw.md)

[What is OpenClaw](https://docs.openclaw.ai/help/faq/what-is-openclaw) · [Multi-agent](https://docs.openclaw.ai/concepts/multi-agent/)

---

**One trust domain**

The teams page says a gateway is one trust domain. Everyone who can message a tool-enabled agent shares that agent's tool authority. That fits a team whose members already trust each other. Mutually untrusted groups need separate gateways. Untrusted code stays in a sandbox or on a remote worker.

[Teams](https://docs.openclaw.ai/start/teams)

---

**Hermes bots**

A Bot is a Hermes profile. It has its own config, memory, skills, and credentials under `~/.hermes/profiles/`. Bot Mode is a desktop and web interface over that profile. Bots can message each other and share group chats. The official page does not, in the section read for this deck, give a maximum group size. Do not add one.

[Bot Mode](https://hermes-agent.nousresearch.com/docs/user-guide/bot-mode)

---

**Hermes kanban**

Hermes Kanban is a durable task board shared across profiles. Tasks live in `~/.hermes/kanban.db`. Each worker is a full operating-system process with its own identity. The tutorial shows several named workers pulling tasks on one board. That story is an example, not a headcount rule.

[Kanban](https://hermes-agent.nousresearch.com/docs/user-guide/features/kanban) · [Tutorial](https://hermes-agent.nousresearch.com/docs/user-guide/features/kanban-tutorial)

---

**Team tutorials**

Search terms were Hermes team tutorial, Bot Mode, and Kanban. Official pages exist for Bot Mode and for the Kanban tutorial. No separate official page with the title "team tutorial" turned up. Say that plainly.

A third-party video shows a person building a Hermes bot team. It is not the official tutorial. Do not teach from the video.

---

**Question**

Return to the discussion. Ask what this class would collect, where it would live, and who may change the record. Do not add a summary slide.
