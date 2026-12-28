---
title: Session 07. Coding with agents across creative stacks
session: 7
status: current
updated: 2026-12-28
canonical: true
---

# Session 07. Coding with agents across creative stacks

Coding with an agent in the stack each student actually uses. *optional extension* for
coding across stacks, CAD/3D, and a bridge to another application. *not required for
assessment.* Any one agent plus one folder meets [minimum path](../PROJECT-WORK/01_minimum-path.md).
The privacy input is required.

Parent: [timeline](../overview/timeline.md) · Rhythm: [course rhythm](../overview/course-rhythm.md) · Previous: [06 danger and ecology of AI](06-danger-and-ecology-of-AI.md)

**Slot:** 10:00 to 12:30 (150 minutes). No break.

## Goals

- Run a student input on privacy: what happens with the data?
- Deliver the assessments block and the spec, plan, ADR and execution path held from Session 06
- Let the agent write code for a real task, in the stack the student uses, then read, test and own it
- Map how prompting and agents change across visual-node, GUI, text code, 3D/CAD and fab (*requirement* from the brief)
- Criteria: when the agent helps and when it wastes time; when to turn it off
- Write by hand, together in the room
- Close with the check-out round and the forecast for Session 08

## Clock

| Clock | Block | Minutes |
|---|---|---|
| **10:00 to 10:05** | News ticker from the archive | 5 |
| **10:05 to 10:25** | Check-in (listen only, standard prompt) | 20 |
| **10:25 to 10:40** | Student input: **privacy, what happens with the data?** | 15 |
| **10:40 to 10:50** | Q&A on the input | 10 |
| **10:50 to 11:15** | Assessments + spec, plan, ADR files (held from Session 06) | 25 |
| **11:15 to 11:30** | Teacher: coding with agents; translation problems across stacks | 15 |
| **11:30 to 12:00** | Studio: one small task in *your* stack, toward the final | 30 |
| **12:00 to 12:15** | Writing room: the manifesto, by hand, in silence | 15 |
| **12:15 to 12:30** | Check-out round, then the forecast for Session 08 | 15 |

## News ticker (5 minutes)

Read the latest AI news from the course news archive in the teacher vault. The lecturer
picks the items before the session. The ticker is an output of the archive.

## Check-in

Standard prompt only: how am I here today? Listen only:
[course rhythm](../overview/course-rhythm.md#1-check-in-every-session).

## Student input: privacy, what happens with the data?

About 15 minutes, then Q&A. Where do prompts, notes, code and files go? Who stores them,
who trains on them, under which terms? What does the EU AI Act say about the system, and
what does the GDPR say about personal data? They are separate. *orientation, not legal
advice:* [eu ai act and datenschutz](../THEORY/05-privacy-regulation/eu-ai-act-and-datenschutz.md#decision-questions).
Also: the cloud-or-local flowchart in [default setup](../PRACTICE/01-harness-and-agents/default-setup.md) §3 ·
archived unit [10 authorship labour platforms](../THEORY/02-labour-authorship/labour.md#retired-session-10-prompts-readings-and-practical).

Bridge to the practical: a coding agent reads your whole project folder. What does it send?

## Assessments and the spec, plan, ADR path

About 25 minutes. Held from Session 06, where it did not fit. Two parts:

- **Assessments:** [course outline](../overview/course-outline.md#planned-assessment)
- **Records, spec, plan, execution:** architecture decision records are one short file per
  decision: context, decision, consequences. Records are not edited; a new record supersedes
  an old one. Then a spec, a plan, and execution.

Deck: [Input 2](lectures/05-community-and-records/Input-2-Records-spec-plan.md) ·
[Speaker notes](lectures/05-community-and-records/Input-2-Records-spec-plan-speaker-notes.md) ·
[Records research](lectures/05-community-and-records/records-spec-plan-research/research.md) ·
Course research example: [spec-plan-execute-cvc](../../research/examples/spec-plan-execute-cvc/README.md)

Hermes writes plans under `.hermes/plans/` and does not run them in that turn.

## Teacher: coding with agents across stacks

About 15 minutes.

- **Coding with an agent:** write the brief (goal, constraints, files, tests), let the agent
  plan, review the diff, run it, commit. Git as the undo button.
- **Verification is not optional.** Every task ends with a check and a short report. Repair
  limit: three failed attempts, then stop. [verification](../PROJECT-WORK/04_verification.md)
- **Translation problems:** natural language to patch, script or constraint solver. File-based
  stacks (code, markdown, OpenSCAD) behave unlike opaque GUIs.
- **Debugging without losing understanding.** *institutional summary (METR 2025):* experienced
  maintainers were about 19% slower with AI on their own large codebases.
  [ai jobs rising tide productivity](../../research/ai-jobs-rising-tide-productivity.md)
- **MCP into live apps:** Blender, Fusion, FreeCAD, OpenSCAD. The three paths are file-based,
  live-session MCP, and generative mesh.
  [what is mcp](../PRACTICE/06-mcp-and-tools/what-is-mcp.md#cad-and-3d-servers-table-from-retired-session-06)
- **Risk of "vibe" without verification** in fabrication. The agent proposes; the student owns
  the cut and the print.

## Studio

About 30 minutes. One small task in the stack the student uses, ideally a piece of the final
project. Log help versus waste in `comparisons/`, and update the provenance note.

Ask the agent for: a short plan first, then one small change, then verification. That order is
in the [prompting guide](../PRACTICE/03-models-and-providers/prompting-guide-for-critical-vibe-coding.md)
sections 5, 6 and 11.

## Writing room

About 15 minutes. The room writes by hand, together, in silence. No agent for this exercise.
The manifesto is required and names no product: [minimum path](../PROJECT-WORK/01_minimum-path.md).

## Check-out

About 15 minutes. The lecturer starts, then each person has 30 seconds. Three questions:

- What did you like about the class?
- What did you not like about the class?
- What do you wish for next time?

The lecturer gives the good and bad check-out first, then the forecast for Session 08. Routine
for every session: [course rhythm](../overview/course-rhythm.md#7-check-out-every-session).

## Homework

- Finish the studio task and bring the result to Session 08.
- Bring your final presentation outline to Session 08.

## Materials

| What | Link |
|---|---|
| Creative tools survey | [ai tools creative processes](../PRACTICE/07-creative-stacks/ai-tools-creative-processes.md) |
| Media art workflows | [media art workflows](../PRACTICE/07-creative-stacks/media-art-workflows.md) |
| MCP + CAD/3D | [what is mcp](../PRACTICE/06-mcp-and-tools/what-is-mcp.md#cad-and-3d-servers-table-from-retired-session-06) |
| Verification | [verification](../PROJECT-WORK/04_verification.md) |
| Prompting guide | [prompting guide](../PRACTICE/03-models-and-providers/prompting-guide-for-critical-vibe-coding.md) |
| Efficient coding setup | [howto hermes efficient coding](../PRACTICE/01-harness-and-agents/howto-hermes-efficient-coding.md) |
| Assessments | [course outline](../overview/course-outline.md#planned-assessment) |
| Spec-plan-execution deck | [Input 2](lectures/05-community-and-records/Input-2-Records-spec-plan.md) |
| Studio time and peer critique | [08 final presentations](08-final-presentations.md). Session 04 is [counter-strategies](04-counter-strategies.md), not a critique session. |
| Jobs / tide research | [ai jobs rising tide productivity](../../research/ai-jobs-rising-tide-productivity.md) |
| EU AI Act, and the GDPR, as separate topics | [eu ai act and datenschutz](../THEORY/05-privacy-regulation/eu-ai-act-and-datenschutz.md#decision-questions) |

## Archive

The earlier proposal page, from 10 November 2026, is kept at
[archive/07-coding-and-creative-stacks-proposal-2026-11-10.md](../../archive/07-coding-and-creative-stacks-proposal-2026-11-10.md).
