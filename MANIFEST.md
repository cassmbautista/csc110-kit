# CSC110 Kit — MANIFEST

**Version:** 2026-12-02.0055

## What's new
- **/demo-prep** now prepares the presentation as a *build story*: live demo, your classes at a glance (linked to
  GitHub), 2–3 steering moments each tied to the class it produced and a CSC110 concept, and your data. Its practice
  Q&A uses the three graded areas: Architecture, Your data, Steering → concepts.
- **Slide Deck Outline** and **Deliverables & Rubrics** reference docs updated to match Canvas.
- New **/update-kit** skill: next time, just type `/update-kit`.

## What to copy (and nothing else)
| From this repo | To the student's project |
|---|---|
| `skills/<name>/` (every folder in `skills/`) | `.claude/skills/<name>/` (replace the folder) |
| `reference/<file>` (every file in `reference/`) | `docs/reference/<file>` (replace the file) |

Never change `src/`, `test/`, `data/`, `CLAUDE.md`, `.claude/settings.json`, or the student's own docs
(`docs/01-proposal.md` … `docs/final-writeup.md`, `docs/steering-log.md`, `docs/decisions.md`, `docs/concept-map.md`,
`docs/demo-script.md`, `docs/slides-content.md`, `docs/glossary.md`, `docs/prototype/`, `docs/images/`).

## How to update (for Claude, when a student asks)
1. `git status --short`. If there are uncommitted changes, suggest `/checkpoint` first.
2. This repo should already be cloned to a temp folder OUTSIDE the project. Copy only what the table above lists.
3. Show `git status --short` and `git diff --stat`, and summarize "What's new" in plain words.
4. `git add .claude/skills docs/reference`, `git commit -m "Update CSC110 kit to 2026-12-02.0055"`, `git push`.
   No steering-log entry for this.
5. Delete the temp folder. Tell the student: "Kit updated ✅. Type `/clear` so the new skills load in a fresh chat."
