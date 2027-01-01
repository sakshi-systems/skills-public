---
name: architect-runtime-codex
description: >-
  Codex native mechanics for the architect↔editor paired loop: how skills and
  resources load.
argument-hint: "[none — loaded by agent-architect or agent-hand]"
user-invocable: false
disable-model-invocation: false
allowed-tools: Read Bash
---

# Architect Runtime — Codex

Load this skill after `architect-editor-engine` is resident, when your known harness is Codex — the common architect (`src/skills/agent-architect`) and the hand (`src/skills/agent-hand`) are its callers, and the engine's § "Resolving installed resources" is the rule that loads it. This is an engine; its callers depend on its exact behavior, and the reverse graph resolves via `` grep -l "architect-runtime-codex" src/skills/*/SKILL.md src/commands/*.md ``. A caller in another harness never loads it.

## Loading skills and resources

Use native skill invocation where the harness exposes it; otherwise fall back as `architect-editor-engine` § "Resolving installed resources" states. The question facility for a genuinely marginal fork is to ask the user directly in the reply.
