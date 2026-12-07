---
description: Consult and update the SoftHier-VLA project wiki (the softhier_vla_wiki/ submodule). Use when you need what the project already knows or decided: terms and definitions, VLA and physical-AI concepts and techniques, source findings, past decisions; before design or planning work, and when a session produces a decision, a new term or a finding worth keeping.
---
# Project wiki

The wiki is the git submodule `softhier_vla_wiki/`: typed Markdown notes with tiered summaries, searchable with zvec. Run its tool by path from the project root (no venv activation): `softhier_vla_wiki/tools/wiki.py <command>`. If it says zvec is missing, run `softhier_vla_wiki/tools/wiki.py setup` once.

## Consult (before designing or deciding)
0. The session-start pointer lists terms this project defines locally. They override general knowledge: before using one, run `softhier_vla_wiki/tools/wiki.py glossary "<term>"` (or read `softhier_vla_wiki/glossary/`). Reveal only what the task needs: `ls <dir>` for one-line summaries, `find` for search. If you define a new term while designing, record it (see File back).
1. `softhier_vla_wiki/tools/wiki.py find "<question in plain words>"`; add `--under knowledge` or `--layer L0` to narrow. Browse with `ls <dir>`.
2. Read the L0/L1 hits first, open L2 notes only as needed. Prefer wiki content over guessing; cite `wiki://` URIs in plans.
3. Say plainly when the wiki has nothing relevant.

## File back (after a decision or finding)
Durable outcomes belong in the wiki, not only in chat:
1. `softhier_vla_wiki/tools/wiki.py new decision|concept|comparison|status|patch <path> "<Title>"`, fill it fully. Put project decisions in `memories/decisions/YYYY-MM-DD-<slug>.md`, topic notes in `knowledge/`, and new sources in `resources/<topic>/`. Notes state what sources say; derived estimates, inferences and design implications are written only when the user asks (wiki-design decision 0013). The exception is the project's own results: a status entry in `memories/status/` (`new status`, titled by theme) or a row in a patch log in `memories/patches/` (`new patch`, keyed by finding ID), every claim labelled `measured`, `estimate` or `inference` and linked to its commit-pinned source, outdated entries marked superseded rather than deleted (rules in each folder's `_overview.md`). To ingest a source, follow `softhier_vla_wiki/wiki-design/runbooks/ingest-a-source.md` (mode choice, reading the source, project-neutral source notes). Do not write to `wiki-design/` (that is about the wiki itself). Link related notes (`related <note>` shows candidates).
2. If a decision introduces or redefines a term, list it in the decision's `defines:` frontmatter and add a project row (`Term | Meaning | project | Defined in`) to `softhier_vla_wiki/glossary/project-terms.md` in the same commit; definitions only, no numbers or findings.
3. Where a note has structure (pipeline, tiers, timeline, decision tree), include one small ASCII diagram that shows the parts, the data between them (labelled arrows with sizes) and what repeats, matches the prose and adds no new claims (`softhier_vla_wiki/tools/diagram.py` builds aligned boxes); if drawing it exposes a gap in the text, fix the text (wiki `CLAUDE.md`, wiki-design decision 0007).
4. Writing style (wiki-design decision 0014): structure before detail (claim and layout in `## Summary`, then the diagram, then details); tables for items with attributes (papers, options, choices, comparisons); label evidence (say what was checked and against what, mark unchecked items, no "iff/always/only" unless sourced); short sections; unresolved points in `## Open questions`. Note text stays English (the search model is English-only); chat replies follow the user's language preference.
5. Run `softhier_vla_wiki/tools/wiki.py fmt` if you wrote a table (padded like Obsidian, decision 0008).
6. Add the catalog line to the directory's `_overview.md`, then `index`, `health` until clean.
7. Commit inside the submodule only when the user asks, unless you work on a branch other than `main` (there commit each finished operation, but a multi-step task such as an in-depth ingest only once, when it is finished): `softhier_vla_wiki/tools/wiki.py commit update "<subject>" -- <wiki-relative paths you changed>`. Never bump the parent's submodule pointer unasked.

Full conventions (note types, folder summary files, commit format, health review): `softhier_vla_wiki/CLAUDE.md`.
