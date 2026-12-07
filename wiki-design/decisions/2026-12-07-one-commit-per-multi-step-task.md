---
type: decision
tags: [workflow, commits, ingest]
sources: [session:ingest-ads-tile, wiki-design/decisions/2026-11-05-trim-workflow-overhead.md]
defines: []
---
# One commit for a multi-step task

## Context
Since the [workflow trim](2026-11-05-trim-workflow-overhead.md), an agent on a branch other than `main` commits each finished operation without asking. During an in-depth ingest this produced a commit after every section read, plus separate commits for side tasks raised along the way (a folder refactor, a background note, a stub), about a dozen commits for one task. The maintainer asked that a task known in advance to have many steps, such as an in-depth ingest, be committed once, when the whole task is finished.

## Decision
- **Multi-step tasks:** when a task is known from the start to take many steps (an in-depth ingest; any task the maintainer frames as one job with several parts), the agent keeps its edits uncommitted while it works and makes one commit when the task is finished. The commit body lists the parts the task covered. Side tasks the maintainer adds during the job go into the same commit.
- **Single operations:** unchanged. On a branch other than `main`, a self-contained operation (one note, one fix) is committed when it is done, without asking.
- **Unchanged:** on `main` commit only when asked; merging and pushing wait for the maintainer; lint still gates the commit.

## Why
- The maintainer reads the history per task; one commit per section or side step adds noise without adding a check, since lint runs before the final commit anyway.
- Trade-off: edits left uncommitted in a worktree are lost if the worktree is deleted before the task ends. The maintainer accepted this in asking for the change.
- Amends the "Commits on branches need no request" rule of the [workflow trim](2026-11-05-trim-workflow-overhead.md) for multi-step tasks only.
