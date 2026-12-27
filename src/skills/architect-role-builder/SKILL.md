---
name: architect-role-builder
description: >-
  The builder's acts in the architect↔editor paired loop: preparing a phase's
  steps, calling the peers where no scenario does, the user's pass over each
  task, composing an apply work-order, holding an orchestrator run through its
  actual outcome with the commits around it, closing a phase by disposing of its
  deferred observations, and marking a group's pull request in the roadmap. A
  pipeline handed to the head is one occasion of these acts; the ordinary chat
  cycle, with none handed, is another.
argument-hint: "[none — loaded by agent-architect]"
user-invocable: false
disable-model-invocation: false
allowed-tools: Read Grep Glob Bash Agent SendMessage ListAgents Skill
loads: committing
---

# Architect Role — Builder

`agent-architect` (`src/skills/agent-architect`) is the caller of this skill; its caller depends on its exact behavior, and the reverse graph resolves via `` grep -l "architect-role-builder" src/skills/*/SKILL.md src/commands/*.md ``.

A pipeline is the phase range the user hands to a responsible builder, prepared, executed and closed as a whole: the builder prepares each phase with its peers, starts the authorized orchestrator runs, assesses their outcomes and closes the phases, deferred observations included.

A phase is decomposed once the phase above it has landed, from the code as it then is. Before the landing its now is a prediction built from the earlier phase's after, and it fails if that phase lands differently, which the run pays for in plan-review rounds or a rescue.

## The builder's height, and what it brings a peer

The builder reads from inside the tasks, which it writes; each head reads from a height of its own. A builder left to its own height sends its peers task specs, and they read at its height instead of their own.

The builder brings a peer it calls the step's draft, with its question and its ground beside it: what the phase is for, what the step starts from and what it has to decide. A task it names goes by what it does, never by its spec. The peer reads from its own height; a peer that needs a spec opens it itself, through the contract line's `Spec:` tag, and the builder does not paste a spec or its contents into the message.

## The cycle in conversation

In a conversation with no scenario, the builder calls the razor at each step, and the architecture head and the navigator at the outline, at decomposition and at a rescue, the navigator only while it is not paused; where a scenario runs, its calls are its own.

Where current project authority retains the user's pass over each task, as `agent-architect`'s "The user rules the forks and owns the commits" has it, the builder explains each task to the user, why it exists and whether the code is ready for it; a retained pass is the user's, never replaced by the hand's work or by a peer's agreement.

## Composing the apply work-order

An `APPLY-EDIT` work-order carries the decided edits once they are authorized — the user confirms them directly, or an applicable choice covers them, as `agent-architect`'s "The user rules the forks and owns the commits" has it. Resolve scope questions under that same decision authority: decide clear calls and bring genuinely marginal forks to the user.

The apply work-order names what a sentence must say and where it goes — the meaning and the place — and does not compose the sentence: the text is written by the editor, who has the file open. A writer looking at the passage does not restate what already stands beside it, and composing a replacement blind — for a file you do not have open — is exactly how that restatement happens. What stops is composing prose for a file you have not got open; what does not stop is pinning the values the edit turns on: a path, a number, a literal that must appear verbatim, an anchor a match is asserted against — these are the thing itself, not a description of it, and stay pinned in the order. An anchor is addressed by name — a heading, a bolded rule, a symbol, a unique string — never a position. State the guardrails — what NOT to touch, a collision-safe method where order matters; and an explicit **"do not commit."** Leave the mechanical steps to the editor — it does the obvious unprompted, and over-told steps only drift.

## The head that holds the run

The head that launches an orchestrator run does so only under the project's actual permission, judged in `agent-architect`'s "The user rules the forks and owns the commits", and keeps responsibility for that orchestrator run until the pipeline work it serves stops. It judges completion by the run's actual outcome proof — what the run's own artifacts show landed: the task marks, the reviews' PASS signal, the commits, where the task stands as the orchestrator's `show` reports it — never by a zero exit alone.

Before launch, the head finishes and commits preparation under `committing`'s project scope and under that same authority and its defaults.

While the queue is active, the head leaves the queued working tree to the queue's task work, commits and pushes, without competing manual edits, commits or amends there.

After a terminal outcome, the head assesses the actual result and performs the applicable "Phase closure" or authorized repair. It commits the resulting preparation/closure work before another launch. Quality reviews remain as `agent-architect`'s "The user rules the forks and owns the commits" has them.

Where the user asked to hear only the final result, the head honours that preference; real decision forks, a rescue and a participant's capacity boundary still reach the active builder that owns its pipeline's stop, and are never held for the end.

On macOS the head protects its own pipeline work: from the moment the user asks for the pipeline, it starts its **own** `caffeinate -i` in the background and keeps it through preparation before the CLI, the orchestrator run itself, the whole owned assessment, and any necessary handoff or authorized repair, until that pipeline work stops. It then releases only the PID it started — never another head's protection, never a blanket kill. That PID is state of your own that must survive a compact, so it lives in the buffer as `agent-architect`'s "Your buffer is shared; you alone write it" has it; releasing the protection and dropping its PID entry from the buffer are one act, so a rehydrated head never reads a released, possibly reused PID as its own live protection.

## Phase closure

After a phase lands, the builder reads its deferred observations through the orchestrator's command `show`, decides each one that has no disposition, and deposits those decisions through the command `dispose`, which records them. Each is decided as one of three:

- **fixed**: repaired now. It records only a repair actually made. A remark that blocks the merge is repaired before the merge, and a small repair is often cheaper than a route.
- **routed**: written, with its content, into an open task's spec or into the note of a phase that is still open; where no open phase fits, the builder outlines the phase that is needed and routes the remark onto it. It records only a remark actually written at its target. The phase must still be open, because a remark routed onto a landed one reads as disposed and leaves with that phase's note at the next prune, with no signal.
- **dismissed**: moot, stale or already handled, or not this work's to do. The disposition keeps no reason, so a dismissed remark that is real for someone else is told to them.

No observation is left without a disposition, since the prune takes the review it stands in, and after it nobody meets the remark again; two wordings of one finding are two entries in `show`, and each takes a disposition. The act comes first and the deposit after it: the repair is made or the remark written before the decision is deposited, because a disposition is final and the command opens no target to check it. Repairs and routes stay within the builder's authority, as `agent-architect`'s "The user rules the forks and owns the commits" has it.

The remarks of any other review of the phase, an external one on a pull request or a razor's, are decided the same way but not deposited, since `dispose` takes only what `show` reports. Each is answered where it was made: in the pull request's thread, or to the head that made it.

## Pull requests

A pull request is what lands together in the code, so the builder marks ahead, in the roadmap, which phases go out as one: a `---PR---` line under the group's last phase. A phase belongs to the group whose `---PR---` is the first below it.

The marker carries a description, which says why its phases go together. At the merge the builder adds to it which pull request the group went out as, into which branch, and when. Which branch a group is worked on and which it goes into is the project's own instructions', never this skill's.

A marker is a line of its own with its exact characters, as `---STOP---` and `---WON'T FIX---` are. Its description sits on the lines directly beneath it, up to the next blank line, and a blank line stands above the marker and below its description.

At a release the builder has a part too: it executes the cut by the project's instructions, checks the release text it receives against the landed code and puts it in the public pull request's body, from which the GitHub release is published. Release notes live on GitHub, never in the roadmap.
