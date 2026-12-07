# Wiki conventions (read before editing)

An LLM-maintained wiki on physical AI (robots that perceive and act in the physical world), with initial focus on vision-language-action (VLA) models, for the SoftHier-VLA project ([decision 0013](wiki-design/decisions/0013-scope-and-no-derived-content.md)). You (the agent) own the wiki: you write and maintain it, the human curates sources and asks questions. The point is **compounding**: what the sources say is recorded once in linked, structured notes and kept current, not re-read from raw sources on every question. Notes state what sources say and how things relate; they do not derive estimates, solutions or design implications unless the user asks. The exception is two logs, `memories/status/` and `memories/patches/`, where the project's own results may appear, each claim labelled and sourced ([status and patch logs](wiki-design/decisions/2026-11-12-status-and-patch-logs.md)).

## Architecture
| Layer | Where | Rule |
|---|---|---|
| Sources | raw files (PDFs, data) you are given; `resources/<topic>/` holds one faithful note per source (topics: models, surveys, serving, compression, rk3588, hardware; add a topic folder when a catalog nears its limit) | Raw files are immutable: read, never modify. Source notes: correct errors, don't editorialize. **A source note records what the source says (summary, claims with section/figure refs, caveats) and never discusses SoftHier-VLA**: no "relevance", "implications" or links into `knowledge/` ([decision 0010](wiki-design/decisions/0010-resources-stay-project-neutral.md)) |
| Glossary (project side) | `glossary/` (grouped term definitions: scope `field`, `convention`, `project`) | Definitions only, no numbers or findings. The plugin lists the names of convention and project terms at session start and sessions read definitions on demand with `wiki.py glossary "<term>"` ([decision 0012](wiki-design/decisions/0012-glossary-with-on-demand-lookup.md)) |
| Wiki (project side) | `knowledge/` (topic notes: what the sources say and how the parts relate, cited; no derived estimates or implications), `memories/decisions/` (project decisions), `memories/status/` (project status log) and `memories/patches/` (log of changes to upstream infrastructure): the only two folders with derived content, every claim labelled `measured`, `estimate` or `inference`, linked to its commit-pinned source, marked superseded rather than deleted | You maintain it; every note cross-linked and cited; the only place project discussion lives |
| Wiki design (wiki side) | `wiki-design/decisions/` (decisions about the wiki), `wiki-design/runbooks/`, `tools/` | Kept apart from project content ([decision 0009](wiki-design/decisions/0009-separate-project-knowledge-from-wiki-design.md)); changed only by wiki-development sessions |
| Schema | this file, `tools/templates/`, `tools/wiki.py` (lint) | Follow it; propose changes via a decision record |

Every folder has two short summary files: `_abstract.md` (≤256 chars, the one-glance summary of what the folder is for, not what is in it; also called L0) and `_overview.md` (≤4000 chars, also the *catalog*: every note gets a line `- [Title](file.md) — one-line summary`; also called L1). Read these first, open the full notes (L2) only when needed. The layering comes from OpenViking. **Git is the log**; zvec is the search index that finds related notes by meaning.

## Note format (enforced by `check`)
```
---
type: concept | entity | paper | decision | runbook | comparison | status | patch
tags: [a, b]
sources: [url, wiki-path, or session:<name>]   # required non-empty for concept/entity/paper/status/patch
---
# Title
## <required sections for the type>
```
Required `##` sections: concept/entity → `Summary`; paper → `Summary`, `Key claims`; decision → `Context`, `Decision`, `Why`; runbook → `Steps`; glossary → `Summary`, `Terms` (a table `Term | Meaning | Scope | Defined in`); comparison → `Summary`, `Comparison` (a table; use for analysed questions such as design trade-offs); status → `Summary`, `Evidence`, and patch → `Summary`, `Patches`, each a table with a `Label` column (`measured`, `estimate` or `inference`) and a `Source` column with a link in every row (patch rows also start with a finding ID such as `F13`), plus frontmatter `evidence:` (labels used); status entries may carry `follows:` and `superseded_by:`. These two types live only in `memories/status/` and `memories/patches/` and are the only types allowed there ([status and patch logs](wiki-design/decisions/2026-11-12-status-and-patch-logs.md)). Scaffold with `tools/wiki.py new <type> <path> "<Title>"`. Rules: one topic per note; claim first; short paragraphs/lists; relative links to related notes; no dates in files (git records them); no `TODO` left behind; never invent facts — cite `sources:`; use plain words over jargon, and define any unavoidable term the first time it appears ([decision 0006](wiki-design/decisions/0006-rename-folder-summary-files-and-plain-language.md)).

**Writing style ([decision 0014](wiki-design/decisions/0014-note-writing-style.md)).** Structure before detail: `## Summary` states the claim and the note's layout, then the diagram, then details. Use tables for items with attributes (papers, options, choices, comparisons). Label evidence: say what was checked and against what, mark unchecked items, and write no "iff", "always" or "only" unless a source says it. Keep sections short and put unresolved points in `## Open questions`. Note text stays English because the search model (`bge-small-en-v1.5`) is English-only.

**Diagrams ([decision 0007](wiki-design/decisions/0007-ascii-diagrams-as-logic-check.md)).** A note whose content has structure (pipeline, timeline, tiers, decision tree, taxonomy, dataflow) carries one ```` ```text ```` ASCII diagram, usually right after `## Summary`: plain ASCII, ≤80 columns, ~25 lines, no line starting with `#`. The diagram adds no claim and no number the text lacks; text and diagram change in the same edit. Show the parts (boxes), the data between them (labelled arrows with sizes) and what repeats (a drawn xN loop, once-per-call vs per-step); build boxed layouts with `tools/diagram.py` ([decision 0011](wiki-design/decisions/0011-diagrams-show-parts-data-and-repetition.md)). Drawing it is a second check on the prose: if a case is missing, an arrow contradicts a sentence, or quantities do not add up, fix the text from the cited source and say so in the commit body. Not for tables of numbers, `resources/` notes, or `_abstract.md`/`_overview.md`.

**Tables ([decision 0008](wiki-design/decisions/0008-obsidian-padded-tables.md)).** Store pipe tables padded the way Obsidian does (the maintainer views the wiki there, and it would otherwise rewrite them). After editing a table run `tools/wiki.py fmt`; `check` warns `TABLEFMT` otherwise.

## The three operations
- **Ingest** a source → follow `wiki-design/runbooks/ingest-a-source.md`. First ask the user which mode: **brainstorming** (you ingest and distil automatically) or **in-depth** (you lead them through the source section by section while they read it beside the session) ([decision 0015](wiki-design/decisions/0015-ingest-modes-brainstorm-or-in-depth.md)). Then tell the user the key takeaways and what you plan to touch. One source touches several notes (often 10–15): source note, the knowledge notes it informs, cross-links, catalog entries, decisions.
- **Query** → `find "<question>"` (hybrid semantic + keyword), `ls`/`tree` to browse, read L0/L1 then the L2 hits. Answer from the wiki and cite `wiki://` URIs. If the answer is a valuable summary of what sources say, **file it back** as a note (a good answer that stays in chat is lost).
- **Lint** → `tools/wiki.py health` (or the `wiki-health` subagent); procedure in `wiki-design/runbooks/review-wiki-health.md`. Covers duplicates, contradictions, stale claims superseded by newer sources, orphans, concepts that deserve their own page, and data gaps. Run after large ingests and periodically.

## zvec is for what `ls`/`grep` can't do
`find` — meaning-based retrieval (its scores are rank-fusion values ≈0.03 max, only their order matters; `related`/`health` print cosine similarities) ("how do we split GEMM across tiles" matches notes that never say "split"). `related <note>` — nearest-neighbour notes, flagged `NOT LINKED`: use it on every ingest to find where to cross-link. `health` — near-duplicate detection (`NEARDUP`) across notes. Use `grep`/`ls` for exact strings and paths; use zvec for similarity, overlap, and missing links.

## Commands (`tools/wiki.py`, venv active)
| Command | Purpose |
|---|---|
| `find "<q>" [-n N] [--layer L0\|L1\|L2] [--under <dir>] [--width N]` | Hybrid search (snippets truncated; `--width` widens; open the file for detail) |
| `related <note> [-n N]` | Similar notes, `linked` / `NOT LINKED` |
| `ls [<dir>] [-d N]` / `tree [<dir>] [-d N]` | Browse with L0 abstracts |
| `new <type> <path> "<Title>"` | Scaffold a note from `tools/templates/` |
| `index` | Sync the search index with the files (incremental) |
| `check [--strict]` | Fast structural lint, no model: folder summary files (missing, empty, stale, too long), frontmatter, sections, links, catalog, diagrams (`DIAGRAM`: over 80 columns or non-ASCII), table padding (`TABLEFMT` warning), unfilled template comments, orphans, TODOs, exact duplicates |
| `health [--strict] [--dup-threshold 0.93] [--candidates]` | `index` + `check` + zvec near-duplicate detection; `--candidates` also lists related-but-distinct pairs to read for contradictions |
| `glossary --az` | Write `glossary/a-to-z.md`, the generated A to Z index of all terms; `check` reports `GLOSSARYINDEX` when it is stale |
| `glossary ["<term>"] [--names] [--scope S]` | Look up glossary definitions on demand; `--names` lists term names (what the plugin shows at session start), `--scope field\|convention\|project` filters |
| `fmt [--check]` | Pad all pipe tables like Obsidian (whitespace only, idempotent); `--check` just reports |
| `commit <op> "<subject>" [--source URL]... [--body ... \| --body-file F] [--dry-run] [-- <paths>]` | Lint-gated commit with structured message; with `-- <paths>` (wiki-relative) only those paths are committed |
| `log [-n N] [--op OP] [--path P] [--pages]` / `history <note>` | Read the change log back from git |
| `setup` | One-time: create `.venv`, install deps, build the index, enable the hook (works from any cwd, e.g. `softhier_vla_wiki/tools/wiki.py setup`) |
| `install-hooks` | Enable the `commit-msg` hook that enforces the format below |

## Write workflow (every insert / update / delete)
1. Edit notes. A decision that introduces or redefines a term lists it in its `defines:` frontmatter and adds a project row to `glossary/project-terms.md` in the same commit (`check` reports `DEFINES`); a source that brings a new standard term adds a `field` row to the right glossary group. After glossary edits run `glossary --az` to regenerate the A to Z index. Glossary rows are definitions only: no measured or derived numbers, examples or findings (`check` reports `GLOSSARY`). Add the note's catalog line to its directory's `_overview.md`. `_abstract.md` states the folder's scope, never a list of its children or a count, so it changes only when the scope does.
2. `fmt` (if you touched a table) → `check`. `STALE` is a warning for a folder whose notes changed while its summary files did not: reread its catalog line and move on if it is still right. Parents are not flagged; edit a parent's summary only when its scope changed.
3. `index` → `health`; no errors, and every warning read (`NEARDUP`: merge or cross-link; `ORPHAN`: link via `related`).
4. **Delete** = remove the file, its catalog line, and links to it (`check` finds the rest).
5. Commit (op: `ingest` = a new external source; `update` = new/changed knowledge or decisions from our own work; `delete`; `lint` = health fixes; `refactor` = restructuring; `init` = first commit). `tools/wiki.py commit <op> "<subject>"`, adding `-- <paths>` when other changes in the tree are not yours. On a branch other than `main` (such as a worktree branch) commit each finished operation without asking, except that a task known to have many steps (such as an in-depth ingest) is committed once, when it is finished ([decision](wiki-design/decisions/2026-12-07-one-commit-per-multi-step-task.md)); on `main`, commit only when the user asks. Merging into `main` and pushing always wait for the user.

## Git as the log
One logical operation = one commit; the message is the dated record. Format (enforced by hook + `commit`):
```
wiki(<ingest|update|delete|lint|refactor|init>): <imperative subject>

<optional why>

Date: YYYY-MM-DD
Op: ingest
Pages: A knowledge/x.md; M resources/y.md
Sources: <url>; <url>
```
`commit` fills `Date`/`Op`/`Pages`/`Sources` for you and refuses if `check` has errors. Read back: `log --op ingest`, `log --pages`, `history knowledge/x.md`, or plain `git log --grep '^wiki('`. Never put dates inside notes.

## Two ways this wiki is used
The Claude Code plugin in `tools/claude-plugin/` (see README) makes parent-repo sessions aware of the wiki: a SessionStart hook adds a short pointer (what the wiki holds, the names of its local terms, where decisions and knowledge live, and the `ls`/`find`/`glossary` commands) so a session reveals definitions and notes on demand instead of loading them, and a `softhier-wiki:wiki` skill covers consulting and filing back.

- **Wiki-development session** (started in this repo): improves the schema/tooling, runs `wiki-health`, curates structure. Writes to the wiki side (`wiki-design/`, `tools/`, `CLAUDE.md`). The `wiki-health` subagent (`.claude/agents/`) is discoverable only from here.
- **Working session in the parent repo** (this repo is its `softhier_vla_wiki/` submodule): queries the wiki and files updates while doing other work (e.g. design plans). Writes only to the project side: `resources/`, `knowledge/`, project decisions in `memories/decisions/` (new ones named `YYYY-MM-DD-<slug>.md`; the older numbered wiki-design decisions are cited as "wiki-design decision NNNN"), and the status and patch logs in `memories/status/` and `memories/patches/`. It uses the runbooks but does not edit `wiki-design/`. **First use on a fresh checkout:** run `softhier_vla_wiki/tools/wiki.py setup` once (venv + deps + index + hook; downloads the embedding model). Afterwards run the tool by path, no activation needed: `softhier_vla_wiki/tools/wiki.py find "…"` (it re-execs into `.venv`). Read this file first; paths in commands are wiki-relative (`knowledge/x.md`). Commits go into the submodule (`softhier_vla_wiki/tools/wiki.py commit …`); the parent then shows the submodule as modified — bumping its pointer is the user's call.

## Working memory (mnemon)
The store is `softhier-vla` (set in `.claude/settings.json`). These rules override the global mnemon guide for this project:
- Recall only when the request depends on earlier sessions (a preference, an open thread, a past conclusion), not on every message.
- Store only user preferences, open questions and one-line pointers to wiki notes. Never store branch, commit, patch-file or reading-progress state: git and the files record it, and it goes stale within a session.
- Write directly with `mnemon remember ... --store softhier-vla`; no memory sub-agent.

## Setup
```bash
tools/wiki.py setup   # venv + deps + index + commit hook; first run downloads the embedding model (~130 MB)
```
`.venv/` and `.index/` are git-ignored (a git worktree without its own `.venv` uses the main checkout's); `raw/` (also git-ignored) caches fetched source text (`tools/arxiv.py <id> --raw`), so a resumed session need not fetch it again; `.index/` is a rebuildable cache (`rm -rf .index && tools/wiki.py index`). Each folder's summary files are `_abstract.md` and `_overview.md` (`cat <dir>/_abstract.md`); they carry no frontmatter.
