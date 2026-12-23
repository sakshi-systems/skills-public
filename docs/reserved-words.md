> This document changes only when every head of the team agrees; the person is one of those voices, not above them.

# Reserved words — the shared vocabulary of the sakshi system

A project family this size needs a fixed vocabulary: one set of concepts, each with exactly one name, none named twice. This file is that vocabulary's registry — it aligns the names and meanings of concepts shared across skills, skill descriptions and system docs, so they speak with one voice. What is **reserved** is the *meaning*, not the spelling: each entry binds a concept to its one name, and the name to its one concept. The terms themselves are ordinary English, written by ordinary prose rules — capitalized where a sentence capitalizes, hyphenated where English hyphenates. A term is not a token, and no text is ever swept for its typography.

It is a **contract** with a precise scope: **the product we author — skill bodies, skill descriptions, and the docs that specify the system — calls each concept by its registry name**: no synonyms, no repurposing. Working text the system produces at runtime (plans, plan-reviews, reviews) and the free prose inside individual roadmaps and specs is ordinary language — the vocabulary sharpens it, never polices it — and what the system *reads* is mapped by context, never bound: a user may type "milestone", and the agent maps it to the intended meaning, as it already does well. Where the vocabulary binds and where it is only available is its own discipline — [using-the-language](using-the-language.md); a reserved word is never banned from working text.

The rule is bidirectional: **one meaning, one word** — a concept is never named two ways — and **one word, one meaning** — a reserved word is never repurposed for another concept.

An idea's importance or novelty alone does not make it part of that shared language. Rulings and working arrangements local to a conversation remain part of its context; naming them there does not turn them into registry entries.

A term takes a qualifier only when the qualifier does work — resolving a collision ("spec" → "task spec" / "governing spec") or telling apart members of a family sharing a stem ("skill description" / "skill description field"). A word already unambiguous within the set stays single (leaf, map, walk, seam); length is spent only where it buys disambiguation.

**Fixed-form strings are a different axis.** Names a machine resolves — skill and directory names (`task-rescue`), file paths, frontmatter fields (`loads:`, `description:`), and the protocol tokens a program scans (`PLAN_REVIEW_PASS`, `## Deferred observations`) — are identifiers, not vocabulary: they stay byte-exact because code depends on the characters, whatever the surrounding prose does. The discipline is in [using-the-language](using-the-language.md) § "Protocol tokens are a different axis".

The registry is not a second home for meanings. It fixes the **name** of a concept — which must recur — and points to the name's one home, where the fact is defined; it indexes names, it never re-homes facts. This is the vocabulary rule applied to the vocabulary itself: reinforce the word, never copy the fact.

## Roadmap artifacts

Home — `roadmap-engine` format.

- **direction** — a `## <Name>` section grouping phases under one goal and preamble.
- **phase** — a `### Phase N` header with a prose intro; the strategic tier; produced by `roadmap-outline`.
- **task** — an `N.M` entry; atomic, one reason to revert; produced by `roadmap-decompose`.
- **contract line** — the ~600-char task line in the roadmap.
- **task spec** — one task's full specification file under `.ai-factory/specs/`, written through `note`, referenced by the contract line's tag.
- **two-tier** — a contract line plus its task spec: two levels of one task.
- **governing spec** — a phase's spec, named on the phase header; the authority every reader of the phase conforms to — the meaning of what the system *must* do, written before code, code implements it. Lives in `docs/`. Home — [skill-cycle](sakshi-harness/skill-cycle.md), `aif-docs`.

## Entry maps

Home — global CLAUDE.md § "Grounding claims", [context-tree](philosophy/context-tree.md).

- **ROADMAP** — `.ai-factory/ROADMAP.md`, the project's time axis.
- **ARCHITECTURE** — `.ai-factory/ARCHITECTURE.md`: module boundaries, the chosen pattern, compacted history.
- **seam** — the `[x]`/`[ ]` boundary; where the project lives now; the entry aim.
- **stratum** — an `[x]` line is a layer of history describing the moment of its own planning; a later line on the same surface supersedes an earlier one.
- **Features** — the `## Features` section in ARCHITECTURE.md: compacted history anchored to commit hashes. Home — `roadmap-prune`, `aif-architecture`.

## Grounding

Home — global CLAUDE.md § "Grounding claims", [context-tree](philosophy/context-tree.md).

- **leaf** — the code at the end of a branch; a walk reaches ground truth only here, never at a doc.
- **ground truth** — the actual present behavior, read from code; the authority on what the system *does* — a description of it drifts, code does not (distinct from the governing spec, the authority on what the system *must* do).
- **map** — your branches one layer deep, raised at entry.
- **walk** — the descent along a branch to its leaf at the moment you act on it.
- **one home per fact** — a fact has one home; its second home is a link, never a copy.
- **decay** — raised context ages back into a description; re-read the leaf fresh before acting.

## Skill graph

Home — [skills, scenarios and mechanisms](skills-scenarios-and-mechanisms.md), [skill-graph](sakshi-harness/skill-graph.md).

- **engine** — in the skills, shared content that several lenses load: a format, or a philosophy taking part in different lenses (as `polymorphism-philosophy` does). It holds no mechanics, order or counting. Home — [skills, scenarios and mechanisms](skills-scenarios-and-mechanisms.md).
- **lens** — a skill a head loads at the moment of a judgment: a vector of perception, what to read and what to ask; it holds no order of acts and no counting, and it may load engines. Home — [skills, scenarios and mechanisms](skills-scenarios-and-mechanisms.md).
- **skill description** — a skill's `description:` frontmatter field; the always-loaded atom Claude reads in the skills manifest to decide when to invoke.
- **skill description field** — all skill descriptions loaded at once as one layer of the system prompt. Home — [skill-description-field](skill-description-field.md).
- **abstraction level** — how far a statement sits above the thing it describes; skill descriptions held at an even abstraction level are a condition of the field's coherence.
- **`loads:`** — the frontmatter edge declaration on the calling skill; the forward graph.
- **folder style** — a destination folder's settled style, read before writing into it.

## Tests

Home — `test-philosophy`.

- **silent failure** — a surface that on a wrong result keeps running and produces wrong output with no signal → test it.
- **loud failure** — fails loudly (compiler, exception, DI, 4xx/5xx) → skip the test.

## Agent runtimes

Home — [Architect runtimes](architect-runtimes.md).

- **agent runtime** — the execution environment in which an agent carries out its turns.

## Orchestrator

Home — `orchestrator/docs/shared-services/signals.md`, `orchestrator/docs/shared-services/run-data.md`, `orchestrator/docs/shared-services/resume.md`, [skill-cycle](sakshi-harness/skill-cycle.md), `orchestrator/docs/concepts/outcomes.md`, `orchestrator/.ai-factory/ARCHITECTURE.md`.

- **orchestrator run** — one CLI invocation running a scenario or a script command until it ends or stops.
- **orchestrator** — the CLI that runs a project's roadmap by its script engine or its scenario engine; its own code judges nothing, every judgment in a run being a role's or a head's.
- **script engine** — the orchestrator's task flow held in its own code, run by its script commands.
- **scenario engine** — the orchestrator's engine that carries out a declared scenario's steps, started by `orchestrator run`.
- **shared services** — the services both engines of the orchestrator rest on.
- **task's record** — what the orchestrator keeps of one task.
- **PASS signal** — `PLAN_REVIEW_PASS` / `REVIEW_PASS`, a stage's pass marker.
- **deferred observations** — review remarks left unresolved. The heading a program scans, `## Deferred observations`, is a protocol token.
- **prune · rescue** — operations: fold `[x]` tasks into Features; repair a task that did not converge to the depth of its root cause.
- **failure** — a step exhausted its attempt budget without its result: a review cycle without a PASS signal; a verdict about the work.
- **halt** — the run stops for a cause outside the review cycle (a resource, an infrastructure fault, an operator); not a judgment about the work.
- **escalation** — an agent stops the run before its budget is spent because its mandated output cannot honestly be produced without a decision outside its authority; also carries no verdict about the work, but the cause is the agent's own recognized boundary, never an external one — the distinction from halt.

## Scenarios and mechanisms

Home — [skills, scenarios and mechanisms](skills-scenarios-and-mechanisms.md).

- **scenario** — a declared file of ordered steps the orchestrator runs: who is called, in what order, with what bound and template; it judges nothing of its own, and where a step needs judgment it calls a head or a role of the run, a head bringing its skill.
- **mechanism** — code of the orchestrator or of Sakshi, the same for every project, that holds no order a project declares and judges nothing; changed only by a release of that code.

## Work scopes

Home — [paired-loop](paired-loop.md#the-builders-pipeline), [skill-cycle](sakshi-harness/skill-cycle.md#спринт).

- **pipeline** — a builder-owned range of phases prepared, executed and closed as a whole.
- **sprint** — a larger version-oriented goal, typically spanning weeks, that may contain several pipelines.

## Multiuser

Home — [multiuser-roadmaps](philosophy/multiuser-roadmaps.md), `roadmap-engine` format.

- **named roadmap** — `.ai-factory/roadmaps/<user-slug>.md`, one developer's buffer.
- **owner line** — `> Owner: <email>`, the first line; the single writer.
- **slug** — the local-part of `git config user.email`.
- **grove** — a family of repositories under one coordinating root. Home — [context-grove](philosophy/context-grove.md).

## Paired loop

Home — `agent-architect`, `editor` (`src/agents/editor.md`), `explorer` (`src/agents/explorer.md`).

- **architect** — the plan-and-review persona: reasons, decides, drafts work-orders, checks what landed.
- **editor** — the builder's hand: the persistent subagent the builder spawns on first contact and keeps for the session; applies the edits ordered to it, reads independently, and reports back by fact.
- **explorer** — the persistent hand of every head but the builder: reads wide, reports facts with their anchors, gives no verdict, and writes only its own snapshot.

## Roles at birth

Home — the family root's `CLAUDE.md`, its `seeds/` entry.

- **seed** — a role at birth: one instruction file with none of our skills, from which Sakshi raises that role.

## Looking back

Home — [retrospective](philosophy/retrospective.md).

- **retrospective** — the system's looking back at its own record from a height above one step, for the structure the project is turning into and how it changed; not yet fully defined.

## Where the registry itself is normed

Names here are pointers; the facts live at their homes. The vocabulary rule the registry grows from is in [skill-description-field](skill-description-field.md) ("Weight through repetition"); one home per fact and grounding are in the global CLAUDE.md § "Grounding claims" and [context-tree](philosophy/context-tree.md).
