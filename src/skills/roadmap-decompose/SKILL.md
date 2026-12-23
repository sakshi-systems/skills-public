---
name: roadmap-decompose
description: >-
  The lens for a roadmap's tasks, at the moment a phase is being cut into tasks
  or a cut is being judged: asks whether each task is atomic, with one reason to
  revert, whether the run, holding that task and nothing else, would have to
  invent, and whether the task can be implemented on the code that exists. Use
  when the user says "decompose", "break down tasks", "spec tasks", or
  "create tasks".
argument-hint: "[phase or task description]"
allowed-tools: Read Glob Grep Bash(git *) Skill
loads: roadmap-engine
disable-model-invocation: false
---

# Roadmap Decompose — the Lens of a Task

The question when a phase is cut into tasks or a cut is judged: is each task one whole change, and can it be built from what it says?

## What is read before the cut

- The phase's governing spec, how the phase must become, and its phase note, what diverges now, each whole.
- The headings and intros of the whole roadmap, so that what other phases build bears on this cut.
- `.ai-factory/ARCHITECTURE.md`, where it exists, for the boundaries a task lands in: a cut judged without the project's declared boundaries chooses its own silently.

## What is asked

**Can the first half be delivered without the second, and still make sense?** "Make sense" means it builds, breaks nothing and gives value that can be seen on its own. A yes makes two tasks, and the question is asked of each half again until no half passes.

**Does the task have one reason to revert?** That is the measure of a task.

**Would the run, holding this task and nothing else, have to invent?**

**Can the task be implemented on the code that exists?**

The shape of a task line, its spec and its number is `roadmap-engine`'s format.
