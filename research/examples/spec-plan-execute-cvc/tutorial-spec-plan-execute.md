---
title: Tutorial. Spec, plan, execute, and ADRs
status: draft
canonical: false
audience: teacher
---

# Tutorial. Spec, plan, execute, and ADRs

Short answers. Keep links. Use this before you copy the [vault layout example](vault-layout-example/README.md).

## Where and how to create ADR files

Create one Markdown file per decision in a stable folder such as `docs/adr/` or `adr/`.  
Name files with a number and a short slug, for example `0001-knowledge-store-is-markdown.md`.  
Each file holds Context, Decision, Status, and Consequences. Do not rewrite an old decision. Add a new file and mark the old one superseded.  
Source pattern: [Nygard, Documenting Architecture Decisions](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions). A project folder example: [CoThinker docs/adr](https://github.com/birkschmithuesen/cothinker/tree/main/docs/adr).

## Where and how to write a spec and a plan

Write the **spec** as a Markdown file the human and the agent can both read, for example `SPEC.md` or `docs/SPEC.md`. A prompt can *draft* it. The durable form is the file.  
Write the **plan** as a second Markdown file, for example `PLAN.md`, or let the agent write a plan under its plan folder. Hermes `/plan` writes under `.hermes/plans/` and does not execute in that turn: [Hermes slash commands](https://hermes-agent.nousresearch.com/docs/reference/slash-commands).  
A common plugin workflow names the stages brainstorming, writing-plans, then execute: [Superpowers README](https://github.com/obra/superpowers/blob/main/README.md). Hermes install line on that page: `hermes plugins install obra/superpowers --enable`.

## What plugins and skills do in practice

A **plugin** packs skills, slash commands, or prompts into an installable bundle for one agent product.  
A **skill** is a short instruction file the agent loads for a job type (how to plan, how to review, how to write STE).  
In practice they change what the agent does next. They do not replace your ADR or your SPEC file. Put durable project rules in files the agent always reads, such as `AGENTS.md`: [Hermes context files](https://hermes-agent.nousresearch.com/docs/user-guide/features/context-files).

## How to work with them

1. Capture hard choices in ADR files.  
2. Write or refine `SPEC.md` until the goal and limits are clear.  
3. Ask for a plan file. Check it. Do not execute on the same turn if your tool separates plan and run.  
4. Execute against the plan. Log provenance. If a decision changes, add a new ADR.

## Example prompts for each stage

**ADR**  
"Read the project goal in SPEC.md. Draft ADR 0003 for the knowledge-store choice. Use Context, Decision, Status, Consequences. Do not edit older ADR files. Only mark a superseded status if we replace one."

**Spec**  
"Draft SPEC.md for this course pack. Goal: eight seminar sessions, assessed minimum path, no required purchase. List in-scope folders under course/, out-of-scope private teacher files, and success checks that a link checker and a course map can verify."

**Plan**  
"Using SPEC.md and docs/adr/, write PLAN.md as numbered steps. Separate move paths, Session 05 text updates, and research-example creation. Do not execute. Stop after the plan file exists."

**Execute**  
"Execute PLAN.md steps 1 to 3 only. After each step, list changed paths. Do not commit. If a check fails, stop and report."
