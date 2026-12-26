---
name: roadmap-prune
description: >-
  Are these finished phases features, and what is each one called? The lens of
  the fold: a phase whose tasks are all done is taken out of the roadmap as a
  whole. Work that is a feature is kept in ARCHITECTURE.md, named by what the
  system can do and anchored to the commit that closed it; internal work gets
  no row. An undisposed deferred observation, read through the orchestrator's
  `show`, blocks the prune, and the run's artifacts go by `sweep`. Use when
  a retrospective has read the finished phases and the roadmap is to be short
  again.
argument-hint: "[path/to/ROADMAP.md]"
allowed-tools: Read Write Edit Bash(git *) Bash(rm *) Bash(orchestrator *) Grep Skill
loads: roadmap-engine committing
disable-model-invocation: false
---

# Roadmap Prune

The fold of finished phases into features: is this work a feature, what is it called, and which commit closed it.

`<root>` is the parent of the `.ai-factory/` folder that holds the target roadmap, the one the argument names; `<roadmap>` is that roadmap's path relative to `.ai-factory/`. Every git read runs in the repository that holds `.ai-factory`, which may not be the project's own, as `git -C <root>/.ai-factory`: pathspecs after `--` are relative to that folder, and `show` of a file takes `<hash>:./<path>`.

## Is it a feature?

Could an end-to-end test be written for this that did not exist before?

- **Yes** — a feature: a new row, or an existing row extended where a scenario already there gains new parameters or coverage. Any verifiable interaction counts: user to system, system to system, system to an external service. A distinct subsystem with a behaviour contract of its own is a feature by the same question.
- **No** — internal: no row and no hash. A refactor, a rename, a cleanup, a doc fix or a dependency update is internal, even where it prepares a later feature.

When it is unclear whether a feature is new or extends one, it extends. The rows already in `## Features` are read before this is asked.

## What is it called?

By what the system can do, in two to five words from the operator's side, never a phase's header. Tasks that deliver one capability are one feature, however many they are. Prefer fewer, larger features, and never merge unrelated ones into a row.

Features stand grouped under the project's own domains, never generic labels. A domain is a bold row with an empty Hashes cell, and **Internal** comes last:

```
| Feature | Hashes |
|---------|--------|
| **<Domain A>** | |
| <What a user can do> | abc1234 |
| <What a user can do, extended> | def5678 9a3bc12 |
| **<Domain B>** | |
| <What service A delivers to service B> | c7d4a88 |
| <What the system does end-to-end> | e1f2a3b |
| **Internal** | |
| Roadmap drop history | 5d1284c |
```

## Which commit closed it?

The commit where the feature's last task was marked `[x]`: a real hash, read from the history of `<roadmap>` and never invented.

It is written into `## Features` in `<root>/.ai-factory/ARCHITECTURE.md`, as a short 7-character hash: appended to an existing row's Hashes cell, separated by a space, or in a new row. Where the file or the section does not exist yet, the prune creates it.

## The table's ledger

**One writer:** where several developers work, a prune runs on the integration branch, after the merges, by one head, since the table and its ledger serve the whole project.

**The header** of the table is a line that is exactly `## Features`, or `## Features (roadmap-prune vN)` with `N` a number; no other heading is it, even one that begins with the same words. `temporal-tree` reads the same header, so the two rules stay the same. A section the prune creates is headed `## Features` alone; a header that already stands is left as it is, with its version or without.

**`Roadmap drop history`** is the only row under **Internal** and always the last. It holds one hash per prune, comma-separated: the snapshot, the last commit in which the roadmap still holds everything that prune removed, never the prune's own commit. One ledger serves every roadmap of the repository, since the snapshot holds all files: `git -C <root>/.ai-factory show <snapshot>:./<roadmap path>` gives any of them as it stood before that prune.

**The snapshot** is `git -C <root>/.ai-factory rev-parse --short HEAD`, taken before the prune's own first change. That commit must hold everything the prune removes, and what the prune rewrites, `ARCHITECTURE.md` among it, must hold no change that is not yet committed. So where `git -C <root>/.ai-factory status --porcelain -- . ':(exclude)architects' ':(exclude)chronicle'` prints anything at that moment, the prune does not begin: say what is uncommitted and stop. `architects/` and `chronicle/` are left out because they are the heads' memory, which a prune neither removes nor rewrites. What an interrupted prune left is finished or restored, never committed to get past the check.

**The assumption:** shared history is not rewritten. A rewrite invalidates every hash in the table.

## A phase goes whole

A prune takes every phase that holds at least one task and whose tasks are all `[x]`. A done task in a phase that still holds an open one waits with its phase, and a task under no phase header is not the prune's work. The user may name a whole phase to keep, never a single line. Where no phase is left to take, say so and stop: a prune that removes nothing writes no snapshot.

## The gate

The deferred observations of each phase being pruned are read through the orchestrator's command `show`, which reports both the dispositions a closure deposited and the markers older reviews carry.

One observation with no disposition blocks the prune whole, and a blocked prune changes nothing. The head hands every undisposed entry to the builder holding those phases, by `agent-architect`'s "Working with another architect", or to the user where there is none: each with the reviewer's text, what it affects and where in the run it stood, with the head's own reading and no verdict. The gate is then read again through `show`; its passing is the proof, never manufactured. The prune promotes, evaluates and disposes of nothing itself.

## The sweep and the deletions

`show` and the orchestrator's command `sweep` find a phase's tasks through the roadmap's lines, and once those lines are gone no command reaches the run's artifacts. So the gate comes first; then the snapshot is taken and `## Features` is written; then `sweep` is called for every phase being pruned; and only when it has answered for all of them, so that what stays is known, do the lines, header, intro, note and specs of the phases it took go. Both commands are called phase by phase for the target roadmap, and their own help says how.

**`sweep`** removes the run's artifacts of a pruned phase. Where it refuses or fails, that phase is not pruned and stays whole: say which phase it is and what the command answered, and bring the rows and hashes already written back to what the swept phases alone give. Where no phase was swept, the snapshot leaves the drop-history row too.

**The phase's files** are the specs its lines' literal `Spec:` tags name and the note its intro's literal `Phase note:` token names, read before any line is deleted. They are found by those tokens and never by a link's position, since an intro may link other files; a missing token names nothing, and no path is guessed. The paths are relative to `<root>` and already begin with `.ai-factory/`. The files are deleted with `rm -f`, never `git rm`. Nothing else is deleted, and no folder is scanned.

**A file the open part of the roadmap still links is kept.** The open part is everything the roadmap retains once the swept phases are gone: the direction preambles and every phase that stays, one `sweep` did not take included, together with the notes and specs that retained text names. Each file the retained text names is read for its links, even one that is itself a pruned phase's file. That is the one layer: a file kept only because one of those links it is not followed further. A link is a path that resolves to the file, from `<root>` or from the linking file's own folder; a bare note number is not a link.

**What is reported:** each file kept, with what links it.

**The roadmap** loses each swept phase's `[x]` lines, its header and its intro together, with nothing in their place, and every other phase stays as it stands. A direction whose last phase goes loses its heading and its preamble. In the same edit `> Highest pruned phase: N` is raised by the rule of [roadmap-engine's Roadmap File Format](../roadmap-engine/SKILL.md#roadmap-file-format).

## The prune's own commit

The prune leaves its changes in the working tree, unstaged, and commits only when the user says to.

The commit follows `committing`'s project scope, including other uncommitted changes of the same project. Compare the top-level paths returned by `git -C <root>/.ai-factory rev-parse --show-toplevel` and `git -C <root> rev-parse --show-toplevel`:

- Equal: stage with `git -C <root>/.ai-factory add -A`.
- Different: stage with `git -C <root>/.ai-factory add -A .`, taking every change within the folder `.ai-factory` resolves to and excluding the rest of its owning repository.

Then make one commit through `git -C <root>/.ai-factory` with the message exactly `Roadmap prune`: no body, no prefix, no co-author line, and no question about the message. By it a prune is found in git.
