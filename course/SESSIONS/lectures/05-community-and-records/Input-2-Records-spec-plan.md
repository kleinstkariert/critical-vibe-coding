---
title: Session 05. Input 2. Records, spec, plan, execution
session: 5
format: obsidian-slides
slot: if time
css: cvc-slides
status: current
canonical: true
---

# Records, spec, plan, execution

Notes: [Input-2-Records-spec-plan-speaker-notes.md](Input-2-Records-spec-plan-speaker-notes.md)

---

# One decision, one short file

An architecture decision record.

Context. Decision. Consequences.

[Nygard, 2011](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions)

---

# Do not edit the decision

A new record replaces an old one.

The old file stays. Mark it superseded.

[Nygard, 2011](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions)

---

# Agents follow records they can read

Hermes loads `AGENTS.md` into the session.

This search did not find a Hermes command that stores these records.

[Context files](https://hermes-agent.nousresearch.com/docs/user-guide/features/context-files)

---

# Spec, then plan, then execution

Draw out a design.

Write a plan.

Execute the plan.

[Superpowers](https://github.com/obra/superpowers/blob/main/README.md)

---

# Hermes plan folder

`/plan` writes `.hermes/plans/` and does not execute.

[Slash commands](https://hermes-agent.nousresearch.com/docs/reference/slash-commands)

---

# Folder examples

CoThinker: `docs/adr` and `instances/`

OpenClaw: one workspace per agent

Hermes: `.hermes/plans/` and one profile per bot

---

# Question

Which decision in your project should be a record, and which file will the agent read?
