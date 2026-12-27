---
name: task-rescue
description: >-
  What did the stopped task lack? The lens of a rescue, at the moment an orchestrator run is
  stopped by a failure or an escalation: reads all the run left of the task through the
  orchestrator's `show`, tells its story round by round, writes the report before the repair,
  and repairs as deep as the root cause, with the open tasks below that carry the same gap.
  Trigger phrases: "rescue", "orchestrator run stopped".
argument-hint: "[roadmap] [task number]"
allowed-tools: Read Write Edit Grep Bash(git *) Bash(orchestrator *) Bash(rm *) Skill
loads: roadmap-engine note
disable-model-invocation: false
---

# Task Rescue

A stop, by a spent budget or by an escalation, is how the failure was noticed, not what failed. This skill asks the stopped task what it lacked.

`roadmap-engine` gives the format of the contract line and the task spec, which a repair edits together as the two halves of one task.

---

## Which task

The task is the one whose number woke the rescue, or otherwise the roadmap's first open line. The roadmap is the one named by what began the work. Where `show` holds no attempt for the task, there is nothing to rescue: the rescue says so and ends.

---

## What is read

Everything the run left of the task is read through the orchestrator's command `show`: every round of every step and not the last alone, because the pattern across rounds matters as much as the final one.

An escalation is read first, since an unfinished plan otherwise reads as unfinished planning.

Then the task's spec, and every document the phase names as `Governing spec:` or `Phase note:`, each whole.

---

## What the stopped task is asked

The rescue answers these five questions by reading, and none of them routes to a repair by itself:

1. Does the same finding recur, or is it a new one each round while severity falls?
2. Did the spec leave the planner something to decide or enumerate?
3. Is anything the spec says false of the code, or did its own text (a check or a fence) cause the findings?
4. Should the task exist as written, and is the system ready for it?
5. Do open tasks below carry the same gap?

A case nobody has met is not built for.

---

## How deep the repair goes

The repair is as deep as the root cause: the spec, the plan's place in the run, the code, the task or the phase. It may go above the task — putting a phase in front of it or closing one.

An open task below that carries the same gap is repaired with it.

Where the stop was an escalation, the report names the decision and its options, and the repair writes the one taken into the task spec, where the resumed run reads it.

---

## The story

The story is a chronological narrative in plain prose, written without the user asking for it. It tells the attempt as a sequence of events — what each round did, what its review found, and what the next round changed — round by round, in complete sentences. One short paragraph per round is the natural shape; a single-round stop may be a single paragraph. Length follows the number of rounds — never compress a multi-round chain to fit a sentence budget. Weave reviewer findings from every round the narrative tells into it as quotes or paraphrases, as evidence. The narrative may name a round and the reviewer whose finding it tells.

No tables, no fragment-style bullet lists inside the story — the causal story is read top to bottom, not reconstructed from a grid.

---

## The report comes before the repair

The story and the intended repair, with what the run will do again, are written before anything is repaired or rolled back, since the report's facts come from `show`. The report is written through `note`.

When `note` returns no path, the rescue ends there with the task's state kept, and says so. Otherwise it says in the conversation where the report lies and goes on. The story lives in the report, not in the chat.

**Destination.** `.ai-factory/rescue-reports/<user-slug>/` of the project being rescued, wherever its `.ai-factory` leads. The slug is the one the session holds in the line `The user's slug: <user-slug>`, or otherwise the output of `roadmap-engine`'s `scripts/user-slug.sh`.

**What `note` is given:**

- the folder above, as its destination directory;
- the template below, verbatim;
- the verbosity directive that the story keeps its own register and length;
- the topic slug: the task's number with hyphens in place of dots, plus the title's short phrase (for example `30-1-<phrase>`).

**The template:**

```markdown
# <task number> — <short phrase naming what stopped the run>

**Project:** <the last path segment of `git rev-parse --show-toplevel` in the project being rescued, or "absent">
**Date:** <today, YYYY-MM-DD>
**HEAD:** <`git rev-parse HEAD` in the project being rescued, taken before the repair, or "absent">
**Stopped at:** <where the task stands, as `show` reports it> — <what stopped the run: the review cycle spent at its round R, or the role that escalated>

<the story>

## Intended repair

<the repair the rescue intends, and what the run will do again, or that
the task's state is left as it is; for an escalation, the
decision and its options; the open tasks below that carry the same gap, each with what
it would gain>
```

The title phrase names what stopped the run, never a root-cause claim.

**Extension.** Once the repair is done, a section headed `## <YYYY-MM-DD>` is appended directly to the path `note` returned, and not through `note`. Lines already written stay. It records what the repair did, what the run will do again from where the task was taken back, and whether the attempt's code was discarded or kept.

---

## Apply the repair and roll the task back

The rescue applies the repair the report intends and takes the task back to where the run does again what that repair needs.

**Which repair leads where.** Each is said by what survives and what the run does again:

- **The task is wrong and goes.** It goes back to the first position, then its roadmap line and its spec are deleted. The attempt's code is discarded, since no landing of this task remains to take it. A phase whose direction proves wrong goes the same way: each of its open tasks that has an attempt goes back first. Done lines and their header stay. What a removed phase takes with it is `roadmap-engine`'s format.
- **The approach was wrong, or the spec changed at its root, so the plan no longer holds.** The task goes back to the first position, where a fresh planner plans from the repaired spec. Nothing of the attempt survives, its code included.
- **The spec is repaired and the plan may still hold.** The latest plan stays, and it is the latest plan that is judged again against the repaired spec; which position does that is what the orchestrator's `show` lists and the run's own message says. The reviewer judges it against the repaired spec, and the run's planner revises it by that review, so the head need not judge whether the plan holds. The attempt's code is discarded or kept by the head's own act with git, since code left standing is what the next implementer meets.
- **The plan still says what the repaired spec says.** The plan and the code stay, the head repairs the code, and it is checked again. This is the one depth where the head must itself be sure the plan holds, since nothing reviews it again.
- **Planning is off, and the spec and the code are repaired.** The code stays and the implementer goes on from the spec.

**Taking the position.** Of the positions the orchestrator's `show` lists for the task, the head takes the one that does this, through the command `rollback`, which refuses any other.

**What the head repairs and what the run repairs.** The head never writes the plan. It repairs the spec, and the code it keeps, and the run repairs the plan. The planner never sees the rescue report, so whatever it must know stands in the repaired spec, as a fact of the task and not as the story of the failure.

**The order.** These facts about the commands set it:

- The commands find a task's records by its number and title in the roadmap. The line is removed, renumbered or reworded only after a rollback to the first position; at every other depth the number and title stay. A title changed before the rollback makes the commands find no attempt; changed after a rollback that kept the plan or the code, it loses them silently.
- A rollback removes reviews, and which ones is the orchestrator's to say. So before any rollback, each remark in them that is still true and has no disposition is written where it belongs, this task's own spec included, and never into anything the repair itself removes.
- `rollback` does not touch the working tree. The attempt's code is discarded only once `rollback` has answered that it went back: code discarded before a refusal leaves a run that resumes at the review of nothing.
- Whatever the repair changes outside `.ai-factory` is changed after the discard, which would take it too.
- Observations are deposited last, through the command `dispose`, and only those `show` still reports. The rescue disposes of what it evaluated, by the rule of `architect-role-builder` § "Phase closure" that the act comes before the deposit; the rest is the builder's at the phase's closure.

**The attempt's code.** It is every uncommitted change outside `.ai-factory` against HEAD, new files included, in each repository the attempt touched, and the head discards it with git.

- Nothing is committed between the stop and the discard, because a committed attempt is in HEAD and the discard finds nothing to take.
- Heads' own writes in `.ai-factory` are not the attempt's and stay.
- Kept code stays uncommitted, and the head's repair of it with it: both go in with the task's own landing.
- A repair outside `.ai-factory` that is no part of the attempt, a doc for one, is committed by itself, so that a task begun again begins on a clean tree. This is within the head's authority, as `agent-architect`'s "The user rules the forks and owns the commits" has it.
