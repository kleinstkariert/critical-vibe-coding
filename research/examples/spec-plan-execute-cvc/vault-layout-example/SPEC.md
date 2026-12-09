# SPEC.md (example). Critical Vibe Coding course pack

## Goal

Maintain a public eight-session seminar pack for Critical Vibe Coding. Students leave with a personal manifesto, a tool-neutral agentic production system on the minimum path, and one group input.

## Users

- Enrolled students
- Peer readers of the public pack
- Agents that edit the repository under AGENTS.md

## In scope

- Root entry: README, AGENTS, START-HERE, SEMINAR
- `course/overview/` for outline, rhythm, timeline, brief, course map
- Eight session notes and lecture materials
- Theory, practice, project-work, templates, references
- Research notes and archive of canceled drafts

## Out of scope

- Required paid tools
- Hermes as the only assessed system
- Private teacher-only notes outside the published pack

## Constraints

- Assessments stay easy to find
- Sebastian's edited assessment wording stays as written
- No em dashes in new agent-written course text
- Link checker and course-map generator must match real paths

## Success

- A student opening START-HERE reaches assessments in one or two clicks
- Session 05 matches the live order for the next class
- `python course/scripts/generate-course-map.py --check` and `python course/scripts/check-course-links.py --strict` pass for new breaks, with known pre-existing deck-image failures reported only
