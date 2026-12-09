---
title: Example vault layout for spec, plan, and ADRs
status: draft
canonical: false
audience: teacher
---

# Example vault layout for spec, plan, and ADRs

Copy this tree into a personal vault or LLM Wiki later. Paths here are relative to this folder.

```text
vault-layout-example/
  README.md
  AGENTS.md
  SPEC.md
  PLAN.md
  docs/
    adr/
      0001-assessed-system-is-tool-neutral.md
      0002-eight-session-seminar-structure.md
      0003-session-05-records-over-community-agent.md
```

## What each file is for

| File | Role |
|---|---|
| `AGENTS.md` | Short rules the agent loads every time |
| `SPEC.md` | Durable goal and limits |
| `PLAN.md` | Ordered steps for one execution pass |
| `docs/adr/*.md` | One decision per file |

Related course pages: [minimum path](../../../../course/PROJECT-WORK/01_minimum-path.md) · [llm wiki standard files](../../../../course/PRACTICE/02-knowledge-bases/llm-wiki-standard-files.md) · [Nygard ADR pattern](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
