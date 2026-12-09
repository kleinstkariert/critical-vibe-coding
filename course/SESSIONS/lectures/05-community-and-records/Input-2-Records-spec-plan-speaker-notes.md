# Speaker notes: Input 2. Records, spec, plan, execution

**Records, spec, plan, execution**

Use this deck only if time remains after Input 1. The slides stay short.

Research links: [records research](records-spec-plan-research/research.md)

---

**One decision, one short file**

Michael Nygard, 15 Nov 2011, "Documenting Architecture Decisions". A record is a short text file for one architecturally significant decision. His parts are Title, Context, Decision, Status, and Consequences. He says the whole document should be one or two pages. Numbers are sequential and are not reused. He keeps the files in the project repository.

[Nygard](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions)

---

**Do not edit the decision**

The class rule: they are not edited. A new record replaces an old one. Agents follow the current record.

Nygard's own sentence: if a decision is reversed, keep the old one, and mark it superseded. It is still relevant to know that it was the decision, but is no longer the decision. The status line can change. The body of the old decision stays, so the reason is not erased.

Do not say that Nygard forbids every edit of the status line. He tells you to mark the old record.

---

**Agents follow records they can read**

Hermes loads project context at the start of a session. `AGENTS.md` is the primary project file for conventions and architecture. A deeper `AGENTS.md` is discovered when the agent reads files in that directory. The tips page says to put architecture decisions in `AGENTS.md` so the agent sees them.

This search did not find an official Hermes feature named ADR. A record is followed when it is in a file the agent loads. A file the agent never opens is not an instruction.

[Context files](https://hermes-agent.nousresearch.com/docs/user-guide/features/context-files) · [Which file does what](https://hermes-agent.nousresearch.com/docs/user-guide/which-file-does-what) · [Tips](https://hermes-agent.nousresearch.com/docs/guides/tips)

---

**Spec, then plan, then execution**

Superpowers, by Jesse Vincent and Prime Radiant, is a skills library for coding agents. The README's basic workflow is: brainstorming draws out a design, writing-plans breaks that design into small tasks, then subagent-driven-development or executing-plans does the work. The marketplace page names `/brainstorming` and `/execute-plan`.

The README also says Hermes can install it: `hermes plugins install obra/superpowers --enable`. That install is not part of this class.

[README](https://github.com/obra/superpowers/blob/main/README.md) · [Marketplace](https://claude.com/marketplace/plugins/superpowers)

---

**Hermes plan folder**

The Hermes slash command `/plan` writes a markdown plan under `.hermes/plans/` in the active workspace. The file name pattern in the docs is `.hermes/plans/YYYY-MM-DD_HHMMSS-.md`. That turn does not implement code, and it does not run mutating commands. The plan prompt in the Hermes source says its writing craft is adapted from obra/superpowers.

[Slash commands](https://hermes-agent.nousresearch.com/docs/reference/slash-commands) · [plan_prompt.py](https://github.com/NousResearch/hermes-agent/blob/53a6ced422214d07255302a5b900c313af3b677a/agent/plan_prompt.py)

---

**Folder examples**

- CoThinker README repo map: `docs/adr`, and `instances/` for one deployment each. [ADR folder](https://github.com/birkschmithuesen/cothinker/tree/main/docs/adr)
- OpenClaw: each agent has its own workspace. [Multi-agent](https://docs.openclaw.ai/concepts/multi-agent/)
- Hermes: `.hermes/plans/` for plans, and `~/.hermes/profiles/` for one profile per bot.
- This course already has a folder example for several agents: [structure example](../../../../research/software%26DataManagement/Structure%20Example%20for%20a%20shared%20knowledge%20base%20with%20several%20specialised%20agents.md)

---

**Question**

Ask which one decision should become a record, and which file the agent will actually read. Do not add a summary slide.
