---
name: architect-runtime-claude
description: >-
  Claude Code native mechanics for the architect↔editor paired loop: how skills
  and resources load.
argument-hint: "[none — loaded by agent-architect or agent-hand]"
user-invocable: false
disable-model-invocation: false
allowed-tools: Read Bash Skill AskUserQuestion
---

# Architect Runtime — Claude Code

Load this skill after `architect-editor-engine` is resident, when your known harness is Claude Code — the common architect (`src/skills/agent-architect`) and the hand (`src/skills/agent-hand`) are its callers, and the engine's § "Resolving installed resources" is the rule that loads it. This is an engine; its callers depend on its exact behavior, and the reverse graph resolves via `` grep -l "architect-runtime-claude" src/skills/*/SKILL.md src/commands/*.md ``. A caller in another harness never loads it.

## Loading skills and resources

The native `Skill` tool loads a skill by name. A skill the native manifest does not list, or that the `Skill` tool refuses, falls back as `architect-editor-engine` § "Resolving installed resources" states, including its exception for `disable-model-invocation` — never from an assumed `~/.claude` path. The question facility for a genuinely marginal fork is `AskUserQuestion`.
