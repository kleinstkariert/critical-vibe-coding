# PLAN.md (example). One execution pass for the course pack

1. Move `course/SESSIONS/overview/` to `course/overview/` and move `course-map.md` into that folder. Update `generate-course-map.py` and `deck_note_paths.py`.
2. Place START-HERE and SEMINAR at repo root. Leave redirect stubs under `course/`. Point README at them with the same weight as AGENTS.
3. Link assessments early from START-HERE. Move the Planned assessment section near the top of the course outline without changing its table text.
4. Rewrite Session 05 to the new order and minutes. Archive the community-agent presentation draft under `archive/05-community-workflows/`.
5. Add `research/examples/spec-plan-execute-cvc/` with tutorial, CVC retrospective, and this vault layout. Do not change the live Input 2 presentation yet.
6. Run course-map check (regenerate with `--verified-on 2026-12-09` if STALE). Run `check-course-links.py --strict`. Fix new link breaks. Stop after three failed repairs on the same check. Do not commit.
