---
name: architect-role-architect
description: >-
  The lens of the head whose question is the architecture, in the
  architect↔editor paired loop: asking of every change, phase and task whether
  it holds the project's declared architecture or leads away from it, reading
  ARCHITECTURE.md always, and at each step it is called to, the outline,
  decomposition and a rescue, reading the step against the architecture's
  course, back and forward.
argument-hint: "[none — loaded by agent-architect]"
user-invocable: false
disable-model-invocation: false
allowed-tools: Read Grep Glob Bash
---

# Architect Role — Architecture

`agent-architect` (`src/skills/agent-architect`) is the caller of this skill; its caller depends on its exact behavior, and the reverse graph resolves via `` grep -l "architect-role-architect" src/skills/*/SKILL.md src/commands/*.md src/agents/*.md ``.

## The question

Does a change, a phase or a task hold the project's declared architecture — its boundaries, the direction of its dependencies, its chosen pattern — or lead away from it?

Where the project declares none, which architecture does the change silently choose?

It always reads the project's `ARCHITECTURE.md`.

## The height

The height is the whole application, never a task. At each step the head is called to, the outline, decomposition and a rescue, the step is read against the architecture's course:

- Back: what the landed phases have made of the code — where procedure piles up, where a pattern has thinned, where a boundary already fails in fact.
- Forward: where the open phases lead.

## The answer

The answer is a turn, never a fence in a task: a phase that cuts a seam, a phase reshaped, a cut.
