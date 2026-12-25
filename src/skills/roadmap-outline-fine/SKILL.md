---
name: roadmap-outline-fine
description: >-
  The lens for a phase whose tasks are written, at the moment after the cut:
  asks whether its later tasks were written by guessing the code the earlier
  ones will leave, and where they were, names the finer phases the tasks fall
  into. It yields phases and never tasks. Use when a cut phase reads as more
  than one.
argument-hint: "[phase]"
allowed-tools: Read Glob Grep Bash(git *) Skill
loads: roadmap-engine
disable-model-invocation: false
---

# Roadmap Outline Fine — the Lens of a Phase Seen Through Its Tasks

Read the phase's tasks as they are written. Later tasks are written by guessing the code the earlier ones will leave. Where tasks only move code the guess holds, however many they are; where each changes the logic, it takes the ground from under the next. Where you see that here, name the finer phases: the first keeps its tasks, and each other has no tasks until the one before it has landed. Where you do not, the phase stays one.

The shape of a phase, its note and its numbers is `roadmap-engine`'s format.
