---
name: roadmap-prune
description: >-
  Are these finished phases features, what is each one called, and has this
  handoff or note done its work? The lens of the prune, for what a project's
  memory keeps of the work it lets go: a feature stays in FEATURES.md, named by
  what the system can do; internal work gets no row. The orchestrator's
  scenario `prune` calls it and removes the rest. Use when finished phases are
  folded into features.
argument-hint: "[none — the whole memory is read]"
allowed-tools: Read Write Edit Grep Glob Bash
disable-model-invocation: false
---

# Roadmap Prune — the Lens of What Stays

A prune takes out of a project's memory what has done its work, and this lens is for what stays. It judges and removes no phase: the orchestrator's scenario `prune` calls it and removes the rest, and without that run the memory is not pruned.

What is read is every closed phase of the memory, whoever's roadmap it stands in.

## Is it a feature?

Could an end-to-end test be written for this that did not exist before?

- **Yes** — a feature: a new row, or an existing row extended where a scenario already there gains new parameters or coverage. Any verifiable interaction counts: user to system, system to system, system to an external service. A distinct subsystem with a behaviour contract of its own is a feature by the same question.
- **No** — internal, and it gets no row. A refactor, a rename, a cleanup, a doc fix or a dependency update is internal, even where it prepares a later feature.

When it is unclear whether a feature is new or extends one, it extends. The rows already in the features table are read before this is asked.

## What is it called?

By what the system can do, in two to five words from the operator's side, never a phase's header. Tasks that deliver one capability are one feature, however many they are, and so are phases. Prefer fewer, larger features, and never merge unrelated ones into a row.

Features stand grouped under the project's own domains, never generic labels.

A row says where its feature came from: the phases that made it, the earliest first.

## Has this handoff or note done its work?

What would be asked again, or go wrong, if it were gone? A mark that a handoff was processed says that it was read, not that its work is done.
