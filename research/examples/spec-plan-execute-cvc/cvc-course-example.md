---
title: CVC course example. Spec, plan, execute in retrospect
status: draft
canonical: false
audience: teacher
---

# CVC course example. Spec, plan, execute in retrospect

This is not a coding-task demo. It is a retrospective for the Critical Vibe Coding repository, from current knowledge of its goals, structure, sessions, and assessment path.

Anchors: [START-HERE](../../../START-HERE.md) · [course outline](../../../course/overview/course-outline.md) · [minimum path](../../../course/PROJECT-WORK/01_minimum-path.md) · [Session 05](../../../course/SESSIONS/05-community-and-records.md)

## 1) Spec for the CVC course

**Goal.** Run an eight-session Interface Cultures seminar on living and working with AI in media-art practice. Screen-free discussion stays central. Technical notes support practice. They do not force one stack.

**Assessed work.** Personal manifesto (no required product). Student-designed agentic production system on the [minimum path](../../../course/PROJECT-WORK/01_minimum-path.md): knowledge store, access boundary, model endpoint, tool set, verification, provenance, critical reflection. One group input presentation. Final in Session 08: architecture, one use, short reflection.

**In scope.** Public course pack under `course/`, root entry pages (`README`, `AGENTS`, `START-HERE`, `SEMINAR`), overview pages, eight session notes, theory, practice, project-work, templates, references, research notes, archive of canceled material.

**Out of scope for assessment.** Hermes as required install. Purchase. Phone sync, Discord, MCP, local GPU as mandatory. Private teacher-only files.

**Success checks.** Students can find assessments early from START-HERE and the outline. Session plans match the live order. Link checker and course-map generator stay honest about paths.

## 2) Plan for the CVC course

1. Keep README and AGENTS at repo top. Place START-HERE and SEMINAR at the same entry layer.  
2. Move overview pages to `course/overview/` and put `course-map.md` there. Update generators.  
3. Make assessments visible early in START-HERE and near the top of the outline. Leave Sebastian's assessment wording untouched.  
4. Rebuild Session 05 around check-in, forum options, optional pitches, danger input, assessments plus spec-plan-execution, optional Kanban and Academic-AI, handwritten manifesto.  
5. Archive the community-agent deck. Do not delete it.  
6. Add this research example under `research/examples/spec-plan-execute-cvc/` without changing the live presentation yet.  
7. Run `generate-course-map.py --check` (regenerate if STALE) and `check-course-links.py --strict`. Fix new breaks. Stop after three failed repairs on the same check.

## 3) Execute for the CVC course

Execution is the repo work itself: path moves, stubs, Session 05 rewrite, archive move, research folder creation, script path updates, then verification.  
Do not invent calendar dates beyond the minutes named in the Session 05 plan.  
Do not commit in the worker run that only edits working files when the human asked for no commit.  
When a presentation changes later, update the deck in a separate step. This research folder stays the worked example until then.
