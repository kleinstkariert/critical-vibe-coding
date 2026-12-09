---
audience: archive
title: Research. Community and team workflows
session: 5
updated: 2026-12-08
status: deprecated
canonical: false
---

# Research. Community and team workflows

Links for Input 1. The deck does not copy these pages.

## Human community and meeting tools

- [CoThinker README](https://github.com/birkschmithuesen/cothinker/blob/main/README.md). A meeting listener. Live minutes. A page for the current topic, decisions, and open questions. The model proposes. Code decides what is shown. Not a hosted multi-tenant service. Licence named in the README: AGPL-3.0-only.
- [CoThinker repo map](https://github.com/birkschmithuesen/cothinker/blob/main/README.md). `instances/` is one directory per deployment. `docs/adr` holds decision records. `templates/` holds method templates.
- [CoThinker ADR folder](https://github.com/birkschmithuesen/cothinker/tree/main/docs/adr).

## A paper that uses the word community

- [Architecting Agentic Communities using Design Patterns](https://arxiv.org/html/2601.03624v3), Zoran Milosevic and Fethi Rabhi, arXiv:2601.03624v3. Three tiers: LLM agents, agentic AI, and agentic communities. A community here is a governed set of agents and humans. The case study is clinical-trial matching. This is not a guide to a student reading group.
- Abstract listing: https://arxiv.org/abs/2601.03624

## OpenClaw

- [What is OpenClaw](https://docs.openclaw.ai/help/faq/what-is-openclaw). Self-hosted gateway from chat apps to agents. A team can share one gateway. One gateway is one trust domain.
- [Multi-agent routing](https://docs.openclaw.ai/concepts/multi-agent/). Isolated agents in one Gateway. A team preset creates a coordinator, a researcher, a writer, and a reviewer. Role text is in `AGENTS.md`.
- [Teams](https://docs.openclaw.ai/start/teams). Shared sessions, owners, and the trust-domain limit.
- Course note already in this repo: [Karpathy wiki and OpenClaw](../../../research/software%26DataManagement/karpathy-llm-wiki-and-openclaw.md).

## Hermes

- [Bot Mode](https://hermes-agent.nousresearch.com/docs/user-guide/bot-mode). A Bot is a profile. Bots can message each other and join group chats.
- [Kanban](https://hermes-agent.nousresearch.com/docs/user-guide/features/kanban). A shared board. One operating-system process per worker. Database: `~/.hermes/kanban.db`.
- [Kanban tutorial](https://hermes-agent.nousresearch.com/docs/user-guide/features/kanban-tutorial). An official tutorial for several named workers. This search did not find a further official page titled as a team tutorial.

## What this search did not use

A third-party video about Hermes bot teams was found and not used as a source for the slides.
