---
title: Research. Records, spec, plan, execution
session: 5
updated: 2026-12-08
status: current
canonical: false
---

# Research. Records, spec, plan, execution

Links for Input 2. The deck does not copy these pages.

## Architecture decision records

- [Michael Nygard, Documenting Architecture Decisions, 15 Nov 2011](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions). Short files. Context, decision, status, consequences. If a decision is reversed, keep the old record and mark it superseded. Numbers are not reused.
- [CoThinker docs/adr](https://github.com/birkschmithuesen/cothinker/tree/main/docs/adr). A folder of records inside a project this class already links.

The class rule for the deck: records are not edited. A new record replaces an old one. Agents follow the record they can read. Nygard still allows the status line of the old file to change to "superseded".

## Spec, plan, execution

- [Superpowers README](https://github.com/obra/superpowers/blob/main/README.md). Workflow named there: brainstorming, then writing-plans, then subagent-driven-development or executing-plans. Hermes install line on that page: `hermes plugins install obra/superpowers --enable`. Not a class requirement.
- [Claude marketplace page](https://claude.com/marketplace/plugins/superpowers). Names the skills library, `/brainstorming`, and `/execute-plan`.
- [Hermes slash commands](https://hermes-agent.nousresearch.com/docs/reference/slash-commands). `/plan` writes `.hermes/plans/` and does not execute.
- [Hermes plan_prompt.py](https://github.com/NousResearch/hermes-agent/blob/53a6ced422214d07255302a5b900c313af3b677a/agent/plan_prompt.py). Says the writing craft is adapted from obra/superpowers. Planning only on that turn.

## Files an agent can read

- [Hermes context files](https://hermes-agent.nousresearch.com/docs/user-guide/features/context-files). `AGENTS.md` is loaded as project instructions.
- [Which file does what](https://hermes-agent.nousresearch.com/docs/user-guide/which-file-does-what).
- [Tips](https://hermes-agent.nousresearch.com/docs/guides/tips). Says to put architecture decisions in `AGENTS.md`.
- No official Hermes ADR command was found in this search.

## Folder examples

- Hermes: `.hermes/plans/` and `~/.hermes/profiles/`.
- OpenClaw, one workspace per agent: [multi-agent](https://docs.openclaw.ai/concepts/multi-agent/).
- Course folder example: [structure example](../../../../../research/software%26DataManagement/Structure%20Example%20for%20a%20shared%20knowledge%20base%20with%20several%20specialised%20agents.md).
