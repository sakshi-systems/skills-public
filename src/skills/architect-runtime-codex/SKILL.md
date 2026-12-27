---
name: architect-runtime-codex
description: >-
  Codex native mechanics for the architect↔editor paired loop: how a head or its
  hand reads its own thread id, the locator it writes, how skills and resources
  load, and how a Codex head or hand is reached by a letter.
argument-hint: "[none — loaded by agent-architect or agent-hand]"
user-invocable: false
disable-model-invocation: false
allowed-tools: Read Bash
---

# Architect Runtime — Codex

Load this skill after `architect-editor-engine` is resident, when your known harness is Codex — the common architect (`src/skills/agent-architect`) and the hand (`src/skills/agent-hand`) are its callers, and the engine's § "Resolving installed resources" is the rule that loads it. This is an engine; its callers depend on its exact behavior, and the reverse graph resolves via `` grep -l "architect-runtime-codex" src/skills/*/SKILL.md src/commands/*.md ``. A caller in another harness never loads it.

## Own identity

Read `CODEX_THREAD_ID` from your own execution environment, for example `printenv CODEX_THREAD_ID`. One non-empty value is the session id. Unset or empty is no unique result. A shell that cannot run is an unavailable operation, not a missing result: report it as such, distinct from a read that ran and found nothing. The read is your own; a head's `CODEX_THREAD_ID` never substitutes for its hand's, nor a hand's for its head's.

## Locator

Publish only your own folder's `address.json` under `architect-editor-engine`'s “Locator selection and transition” contract. Build a fresh object from your own nonempty observed `CODEX_THREAD_ID`: `{"session-id": <CODEX_THREAD_ID>, "runtime": "codex"}`. There is no Claude destination field. Do not merge old fields. With no uniquely observed id, report the identity observation and preserve the known locator, or leave it unwritten where there is none yet.

Serialize the complete fresh object with a JSON serializer, such as Python's `json.dump`, into a uniquely named temporary file in your own folder, such as `tempfile.NamedTemporaryFile(mode="w", encoding="utf-8", dir=<own folder>, delete=False)`. Close the completed file before atomically replacing `address.json` with it using `os.replace`. Only after that replacement succeeds, remove that same folder's legacy `address.md` if present. If preparation, serialization or replacement fails, report it, clean up only your temporary file, and preserve the previous published locator and legacy file. If legacy removal fails, report that failure with the valid JSON remaining authoritative. No in-place truncation of the published locator is part of this procedure.

## Loading skills and resources

Use native skill invocation where the harness exposes it; otherwise fall back as `architect-editor-engine` § "Resolving installed resources" states. The question facility for a genuinely marginal fork is to ask the user directly in the reply.

## How a head of this runtime is reached

A sender reaching a Codex head reads this section alone.

Dispatch with the native argv `codex queue --thread <session-id> --message <text>`, without `--resume`, using the recipient's fresh `session-id` and the text as one uninterpolated argument. A letter too long for one argument travels as its path, as `agent-architect` § "Working with another architect" states.

A successful queue is evidence of enqueue, not of the receiver's read or reply. An unavailable or failed dispatch is reported, never rerouted.
