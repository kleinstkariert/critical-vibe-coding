---
title: Critical Vibe Coding. Course outline
date: 2026-10-18
updated: 2026-11-10
tags:
  - course
  - outline
status: current
canonical: true
---

# Critical Vibe Coding: course outline

Interface Cultures · short public / syllabus sheet. Full session notes: [timeline](timeline.md). Labels: *requirement* | *todo*.

A personal manifesto on how you want to use AI in your practice is required. It names no product. Session 01 introduces it. You develop it through the course and hand it in at the end. It is not a week-1 deliverable. Also required: [minimum path](../PROJECT-WORK/01_minimum-path.md) and the student input presentations.
The technical object is a student-designed agentic production system. Hermes is one *reference implementation*. The class install is a *demonstration*. It is *not required for assessment*. Claude Code, Cursor, OpenCode, a local script, or another agent are valid systems. No purchase is required. Alternatives are allowed.

*Inspired in form by* [HKUST AMCC6500, Critical AI and Artistic Creation](https://amc.hkust.edu.hk/upload/2026-27%20Fall%20Course%20Info/AMCC6500I-Course_Outline.pdf) *(Giannoutakis)*: weekly topic + one-line cover, not a copy of their themes.

---

## Planned assessment

| Assessment                      | What                                                                                                                                                                                           | % evaluation |
| ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ |
| Personal manifesto              | How you want to use AI in your practice. Develop it through the course. Hand it in at the end. I will not grade the content, only the existence. So you get full points just by handing it in. | 20           |
| Midpoint                        | Short concept of what you plan to hand in. Elevator pitch style. ([minimum path](../PROJECT-WORK/01_minimum-path.md)).                                                                         | 5            |
| Final presentation (Session 08) | Architecture walkthrough + one artistic/research use + short critical reflection + spec - plan - execution                                                                                     | 15           |
| Student input                   | One group input (Sessions 02, 03, 05, 06 or 07)                                                                                                                                                | 5            |
| Seminar participation           | general attendance and activity, personal evaluation                                                                                                                                           | 55           |

---

## Course description

Hands-on seminar: students build and run a personal LLM-agent setup while unpacking the political and economic forces that make these tools feel inevitable. Prompting is the entry into creative coding, node/GUI tools, text frameworks and **3D/CAD** applications, each needing different translation and debugging habits.

"Vibe coding" is not taught as a frictionless shortcut. The course asks when AI helps, when it wastes time, which models and infrastructures fit a task, and how authorship, labour, platform dependency and ecology shift when an **agent** sits between you and the stack. The agent itself is treated as interface material for media-art practice, not only as a means to an output.

**Eight sessions**, each **10:00 to 12:00** (120 min, short break). Each opens with a **listen-only check-in**. Session 04 used a different check-in: name your counter strategies to cope with AI. In Sessions 02, 03, 05, 06 and 07 a student group (about 15 min) brings a **humanities** question; the teacher leads **technical practice** after. Full rhythm + clocks: [course rhythm](course-rhythm.md). Session 04 was counter-strategies and structures, not a project-presentation session. Final (Session 08): **working personal setup** + critical reflection. The setup that assessment uses is [minimum path](../PROJECT-WORK/01_minimum-path.md).

*requirement (brief):* visual/node environments, GUI tools, text coding and 3D/CAD; criteria for useful versus unnecessary AI; proprietary cloud versus local/open infra; shared space for hopes, fears and authorship questions.

---

## Learning outcomes

Students will be able to:

1. Run a personal agent (default: Hermes + Obsidian / LLM Wiki) with a clear knowledge store and at least one external tool path (MCP or equivalent).
2. Choose and justify models, tools and infrastructures for a given creative task, including when **not** to use AI.
3. Translate prompts across stacks (code, node, CAD/3D) and document where the agent helps and where it fails.
4. Articulate authorship, labour, platform and ecological questions in relation to their own practice.
5. Present the **setup** (architecture + one artistic/research use) as the main deliverable, not a polished exhibition by default.

Outcome 1 names a *reference implementation*. It is not the assessed architecture. Coding agents and other agents are valid systems. The assessed parts are in [minimum path](../PROJECT-WORK/01_minimum-path.md): knowledge store, access boundary, model endpoint, tool set, verification method, provenance, and critical reflection. The manifesto is also required. Outcome 3, across code, node, and CAD/3D, is an *optional extension*.

---

## Weekly schedule (session map)

| Week | Topic | Student input | What this session covers |
|---|---|---|---|
| 1 | Welcome + landscape | (groups choose topics) | Outdoor check-in; LLMs and agents; drivers, visions, fears, regulation; economy and the bubble; ecology; labour; media-art workflows; default setup. [01 welcome and landscape](../SESSIONS/01-welcome-and-landscape.md) · [01 welcome landscape lecture](../SESSIONS/lectures/01-welcome-landscape-lecture.md) |
| 2 | Harness, wiki architecture, model landscape, **install Hermes** | Flattening | **Agent = Model + Harness**, LLM Wiki / Obsidian structure, what students can use; Hermes install with a free-to-use hosted endpoint. [02 agent harness and wiki architecture](../SESSIONS/02-agent-harness-and-wiki-architecture.md) · [what is harness](../PRACTICE/01-harness-and-agents/what-is-harness.md) |
| 3 | Practical install (optional join-in), hardware and prompting as reading | Closed versus open weights as power | Ready-made (Apple/Spark), DIY GPU / multi-GPU split, locally runnable models versus RAM; prompting; chat versus reasoning. [03 practical install](../SESSIONS/03-practical-install.md) · [install windows](../PRACTICE/01-harness-and-agents/install-windows.md) · [install linux](../PRACTICE/01-harness-and-agents/install-linux.md) · [install mac](../PRACTICE/01-harness-and-agents/install-mac.md) · [howto local llm hardware](../PRACTICE/04-local-and-cloud/howto-local-llm-hardware.md) · [Prompting Guide for Critical Vibe Coding](../PRACTICE/03-models-and-providers/prompting-guide-for-critical-vibe-coding.md) |
| 4 | Counter-strategies and structures | none | Check-in: name your counter strategies to cope with AI. Input 1: counter-strategies. Input 2: folders, sandbox, VM, systems. [04 counter-strategies](../SESSIONS/04-counter-strategies.md) · [Input 1](../SESSIONS/lectures/04-counter-strategies/Input-1-Counter-strategies.md) · [Input 2](../SESSIONS/lectures/04-counter-strategies/Input-2-Agent-system.md) |
| 5 | Community, pitches, and records (**did not run**, lecturer ill) | How dangerous is AI really? | Plan kept as a record. Its danger input, pitches and community question moved to Session 06. [05 community and records](../SESSIONS/05-community-and-records.md) · [Input 2](../SESSIONS/lectures/05-community-and-records/Input-2-Records-spec-plan.md) |
| 6 | Danger and ecology of AI (10:00 to 12:30, no break) | How dangerous is AI really? then the ecology of AI | News ticker; check-in; community question and suggestions; input 1 with Q&A; input 2 with Q&A; elevator pitches; handwritten writing room; check-out and forecast. Agent as interface is deferred to a replacement date. [06 danger and ecology of AI](../SESSIONS/06-danger-and-ecology-of-AI.md) |
| 7 | Spec, plan, ADR and execution (10:00 to 12:30, no break) | Privacy: what happens with the data? | Assessments and the spec, plan, ADR path (held from Session 06); project structure as harness structure; studio: write a spec, one ADR and a plan; handwritten writing room; check-out. [07 spec, plan, ADR and execution](../SESSIONS/07-spec-plan-adr-execution.md) |
| 8 | **Final presentations** (*proposal*) | none | Architecture + use + reflection; closing check-in. [08 final presentations](../SESSIONS/08-final-presentations.md) |

Rhythm and student groups: [course rhythm](course-rhythm.md). Tables the eight sessions still use are in the [timeline appendix](timeline.md#where-the-old-13-session-plan-went).

---

## Software and platforms (default stack)

*reference implementation. Optional extension. Not required for assessment.* This table is one Hermes example. The assessed system is [minimum path](../PROJECT-WORK/01_minimum-path.md). Coding agents and other agents are valid systems.

| Role | Default | Notes |
|---|---|---|
| Agent | [Hermes Agent](https://hermes-agent.nousresearch.com/docs/) (MIT) | Not the Hermes 4 chat models. Installed in Session 02 |
| Free-to-use hosted endpoint | NVIDIA Nemotron 3 Ultra via OpenRouter | Openly distributed materials (OpenMDW-1.1). Rate-limited. Prompts may be logged. Too large for most student machines. The route is a hosted cloud service. [default setup](../PRACTICE/01-harness-and-agents/default-setup.md) §4 |
| Notes / wiki | [Obsidian](https://obsidian.md/) + LLM Wiki habit | Phone sync via personal cloud (e.g. Nextcloud) |
| Harness concept | Agent = Model + Harness | [what is harness](../PRACTICE/01-harness-and-agents/what-is-harness.md) · Session 02 |
| Protocol for apps | [MCP](https://modelcontextprotocol.io/) (Model Context Protocol) | Calendar, browser, **CAD/3D**, etc. Practice note, not Session 05. Permissions and capability boundary: [what is mcp](../PRACTICE/06-mcp-and-tools/what-is-mcp.md#permissions-and-capability-boundary). |
| Optional | Discord bridge; Nextcloud Context Agent (one MCP) | Not required student infra |

Install guides: [Windows](../PRACTICE/01-harness-and-agents/install-windows.md) · [macOS](../PRACTICE/01-harness-and-agents/install-mac.md) · [Linux](../PRACTICE/01-harness-and-agents/install-linux.md) · [howto obsidian setup and sync](../PRACTICE/02-knowledge-bases/howto-obsidian-setup-and-sync.md) · optional [howto silverbullet setup and sync](../PRACTICE/02-knowledge-bases/howto-silverbullet-setup-and-sync.md)

Creative AI tool survey (extra): [ai tools creative processes](../PRACTICE/07-creative-stacks/ai-tools-creative-processes.md)

Local hardware (Session 03): [local gpu hardware for llms](../../research/software&DataManagement/local-gpu-hardware-for-llms.md) · [howto local llm hardware](../PRACTICE/04-local-and-cloud/howto-local-llm-hardware.md)

Class rhythm: [course rhythm](course-rhythm.md)

---

## Core readings (short)

Full list: [references](../REFERENCES/bibliography.md).

| Theme | Starter |
|---|---|
| LLM Wiki method | [Karpathy, `llm-wiki.md` gist](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) · what structure improves: [llm wiki standard files](../PRACTICE/02-knowledge-bases/llm-wiki-standard-files.md#what-structure-improves) |
| Political economy / bubble | [bubble economy](../THEORY/01-political-economy/bubble-economy.md) · research note [ai bubble productivity datacenter](../../research/ai-bubble-productivity-datacenter.md); Tooze / BIS as cited there; Verdegem, *Dismantling AI capitalism* (2022) |
| Authorship & labour | [labour](../THEORY/02-labour-authorship/labour.md) · jobs evidence [ai jobs rising tide productivity](../../research/ai-jobs-rising-tide-productivity.md) |
| Flattening, AI and patriarchy | [flattening and the norm](../THEORY/04-bias-flattening/flattening-and-the-norm.md) |
| Ecology / data centres / when not | [ecology](../THEORY/03-ecology-infrastructure/ecology.md) · [data centers energy ecology economy](../../research/data-centers-energy-ecology-economy.md); IEA; Be Smart overview video |
| Local hardware / open weights | Session 03 + [local gpu hardware for llms](../../research/software&DataManagement/local-gpu-hardware-for-llms.md) · [howto local llm hardware](../PRACTICE/04-local-and-cloud/howto-local-llm-hardware.md) |

Peer-course patterns (not required texts): HKUST AMCC6500; Birkbeck Critical and Creative AI; HM Munich *Our Br00d*. See [timeline](timeline.md#peer-courses-web-research-2026-10-18).

---

## Still open (*todo*)

- Exact calendar, room, ECTS
- Session 08 (proposal: finals)
- Student group size for the five input slots
- Model cost guidance for students
- Whether a shared class wiki sits beside personal vaults
