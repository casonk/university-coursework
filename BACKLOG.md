# BACKLOG.md

Portfolio backlog for this repository. Pending items are candidates for execution —
manually or via crew-chief. Entries sourced from archility audit are tagged
`[archility:YYYY-MM-DD]`; manual entries use `[manual:YYYY-MM-DD]`.

The archility twice-weekly job populates this file automatically via `archility audit --write-backlog`.
To execute a backlog item with crew-chief: `crew-chief agent "Work on item: <item text>"`.
Mark items `[x]` when complete and move them to Done.

## Pending

- [ ] [manual:2026-10-15] **Ask GitHub Support to purge pre-rewrite commits** — this
  repository's published history was rewritten (most recently on 2026-10-15,
  to remove per-commit AI attribution trailers). GitHub keeps serving the old
  commits to anyone with a hash, and through the read-only `refs/pull/*` refs
  of earlier pull requests, until Support garbage-collects them. The request
  is filed once for the whole portfolio from traction-control's backlog; mark
  this done when an old hash returns 404 here. Never push an old clone's
  history back.
  Reproduced 2026-12-23: old trailer commits are still served through `refs/pull/*`.
  1 commit(s) on `main` dated after the rewrite (newest 2026-10-18) also carry
  trailers. **Requires human:** file the portfolio-wide GitHub Support purge request, and decide
  whether to rewrite `main` again to drop the newer trailers.

## In Progress

## Done

- [x] [manual:2026-12-23] **Run CI jobs only when relevant files change.** No change needed: CI here is short lint or validation, so a detection job would cost as much as it skips.
- [x] Add Holly High School under the OCC branch in the course mindmap, showing dual enrollment and zero direct UM-Flint transfer credits [manual:2026-04-27]
- [x] Add a syllabus-based course description to `CSC580-Advanced_Software_Engineering/README.md` [manual:2026-04-24]

- [x] Standardize assignment file naming convention to `konzer_cason_COURSE_type_N` across all 23 courses — 229 files renamed, 10 bibliography references updated in `.tex` files [manual:2026-04-25]
- [x] Generate `docs/course-timeline.drawio` — Gantt chart of all 24 UM-Flint courses across 12 semesters (Fall 2020 → Winter 2024), grouped by CSC/CIS, MTH, ECN/INB; sourced from official transcript [manual:2026-04-25]
- [x] Generate `docs/course-mindmap.tex` / `.pdf` / `.png` — TikZ mindmap of full curriculum: BS Mathematics (Applied Math, CS Minor, Econ & Business) and MS Computer Science (Info Systems, Core CS, Advanced Apps) [manual:2026-04-26]

- [x] Create gitignored `transcripts/courses.json` covering all 37 UM-Flint institution-credit courses (24 with repo folders + 13 without); rewrite `scripts/gen_timeline.py` to load from JSON, add GEN group, and dim bars for non-repo courses; update mindmap to include CSC 570/592 and add General Ed branch to BS [manual:2026-04-26]

- [x] Expand `transcripts/courses.json` to all 55 courses across 3 institutions (37 UMF + 14 Westminster + 6 OCC); add "Trnsfr" column to timeline for transfer credits; update `gen_timeline.py` with institution-specific bar colors; add Pre-University branch to mindmap (WSTR/OCC sub-nodes); add grades and per-group GPAs to mindmap leaf nodes [manual:2026-04-26]

- [x] OCR-extract all 5 transcripts to `transcripts/transcript_*_ocr.md`; create structured individual transcript JSON files (`holly_hs.json`, `occ.json`, `westminster.json`, `umflint_ug.json`, `umflint_ms.json`); fix data inconsistency — BUS 110 and MTH 305 moved from erroneous HS group to OCC (confirmed via official UMF transcript); Holly High School contributes 0 direct UMF transfer credits (dual enrollment → OCC); OCC total corrected from 15 cr to 23 cr [manual:2026-04-27]

- [x] Centralize LaTeX templates from `CSC565/TeMpLaTeX` and `CSC575/TeMpLaTeX` to repo-root `_templates/latex/` with course-agnostic placeholders [manual:2026-04-24]
- [x] Create `_templates/pm/` pointing to CSC580 PM template collection [manual:2026-04-24]
- [x] Rename `TeMpLaTeX/` → `Templates/` in CSC565 and CSC575 [manual:2026-04-24]
- [x] Rename `WorkShop/` → `Workshop/` in CSC575 [manual:2026-04-24]
- [x] Rename `Assignments/` → `HW/` in CSC580 [manual:2026-04-24]
- [x] Fix exam/final folder casing: `EXAM/` → `Exam/` (MTH375), `Exams/` → `Exam/` (MTH372), `FINAL/` → `Final/` (MTH357) [manual:2026-04-24]
- [x] Split `MTH470/HW+EXAM/` into separate `HW/` and `Exam/` subdirectories [manual:2026-04-25]
- [x] Batch rename `Acalog ACMS™_ course Information.pdf` → `course-information.pdf` across 23 courses [manual:2026-04-25]
- [x] Normalize `.PNG` → `.png` for 32 uppercase-extension image files, update `.tex` references [manual:2026-04-25]
