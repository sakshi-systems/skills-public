---
name: roadmap-outline
description: >-
  The lens for a roadmap's phases, at the moment a phase is being shaped or a
  drafted phase is being judged: asks whether each phase is one capability the
  system gains, whether its note carries what the phase rests on, and which open
  phases and tasks the direction being laid contradicts. Use when the user says
  "roadmap", "project plan", or "what to build next".
argument-hint: "[project vision or requirements]"
allowed-tools: Read Glob Grep Bash(git *) Skill
loads: roadmap-engine
disable-model-invocation: false
---

# Roadmap Outline — the Lens of a Phase

The question when a phase is shaped or judged: what capability does the system gain?

## What is read

- The roadmap's map: its phase headings and intros and its open `[ ]` task lines.
- The direction being laid.
- `.ai-factory/ARCHITECTURE.md`, where it exists, for the boundaries a phase moves in: a phase judged without the project's declared boundaries chooses its own silently.

## What is asked

**Is this phase one capability the system gains?** Findings that share only a source, a review or an incident, are no ground to join two phases: they split into as many phases as the capabilities they touch.

**Does its note carry what the phase rests on?** A phase note carries the gate, the problem today, the key contracts and pinned decisions the phase rests on, and the user's words where they are the reason, whole, never compressed.

**What does the direction contradict?** The open phases and open tasks are read against the direction being laid. What it contradicts, or will later remove, is proposed for deletion or rewriting.

The shape of a phase, its note and its numbers is `roadmap-engine`'s format.
