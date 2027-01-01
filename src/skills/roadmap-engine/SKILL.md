---
name: roadmap-engine
description: >-
  The format of a roadmap and the files it points to, for a head that writes or
  reads a roadmap: the shape of the roadmap file with its numbers and marker
  lines, the contract line, the task spec behind it, and the pointer from a
  phase's intro to its phase note.
user-invocable: false
disable-model-invocation: false
allowed-tools: Read
---

# Roadmap Engine — the Format

This is an engine: its callers depend on its exact content; the reverse graph resolves via `` grep -l "roadmap-engine" src/skills/*/SKILL.md src/commands/*.md ``.

## The two-tier artifact

A task is a contract line in the roadmap plus a task spec in a file of its own. The contract line lets intent be verified at a glance, with several tasks on one screen; the task spec holds the detail, which is never written inline in the roadmap.

**The contract line** states the problem today, the exact change, and the files and symbols involved, in about 600 characters, with one reason to revert, and ends in the tag `` Spec: `.ai-factory/specs/<roadmap>/<NN>-<slug>.md`. ``

**What a task spec holds:** three parts and nothing else.

- *What is true now*, read from the code with its exact values, a literal, a symbol, a type, a path, so the planner does not re-derive them.
- *What must be true after*, in the code's own terms: which file, which text, which value.
- *What breaks on contact*, pinned rather than hedged: the rule that defines the affected set, which the planner cannot re-derive from the code alone, and what the change reaches elsewhere; never something that stays as it is, and never a repeat of the after.

"Nothing else" rules out a check that the instruction was carried out, which is the review's; a position in the file, since a clause states what the artifact must hold and not where to write it; a measurement of the tree, since a count is false before the task is reached; and a neighbour fenced off by name, since scope is stated as what the task changes.

## Roadmap File Format

```markdown
> Owner: <…>
> Highest pruned phase: N

# Project Roadmap

> <project vision — one-liner>

## <Direction name>

<direction preamble: source spec links, hard rules, gating for this direction>

### Phase N — <Phase title>

Governing spec: `<path>` § "<Heading>".

<phase intro as short prose, no checkbox> Phase note: [<title>](.ai-factory/specs/<roadmap>/<NN>-<slug>.md)

- [x] **N.1 — <Task name>** — <problem today + the exact change + files and symbols involved>. Spec: `.ai-factory/specs/<roadmap>/<NN>-<slug>.md`.
- [ ] **N.2 — <Task name>** — <same pattern>. Spec: `.ai-factory/specs/<roadmap>/<NN>-<slug>.md`.

---PR---
<description of the pull request: why the phases of its group go together>

---RELEASE---

---STOP---

---WON'T FIX---
```

`---PR---` stands under a group's last phase, its description on the lines directly beneath it; the bare `---RELEASE---` stands under the last `---PR---` a release collects; `---WON'T FIX---` is the file's last marker, below every other.
`---PR---` marks the end of a group of phases, and when the seam reaches it, the group is complete and its code goes to review.

**The head of the file:** a roadmap is `.ai-factory/roadmaps/<roadmap>.md`, `<roadmap>` being its owner's slug: a team's is the team's name, a person's the one the session holds in the line `The user's slug: <user-slug>`, or otherwise the output of this skill's `scripts/user-slug.sh`. Its first line is `> Owner: <…>`, which names its one writer, with `> Highest pruned phase: N` directly under it.

**The phase note's pointer:** the token `Phase note:` is byte for byte and closes the intro line, never a paragraph of its own; its path is repo-root-relative and begins with `.ai-factory/`.

**Numbering:** each roadmap file numbers on its own axis, where a new phase is one above the larger of `> Highest pruned phase: N` and the file's highest phase header, a task is `N.M` after the phase's highest `M`, done lines included, and whoever removes a phase raises the stored number to that phase's number when it is higher.

**Split sub-numbering:** a split `N.M` becomes `N.M.1 … N.M.k` in chain order, the original renumbered to the last.

**Reading and editing:** the roadmap is read by its map, its headings, intros and open lines, never whole, and is edited in place.

**The spec folder:** a task spec or a phase note is a numbered file in the roadmap's spec folder, taking the next number; the folder is the roadmap's own, `.ai-factory/specs/<roadmap>/`, which its `Spec:` and `Phase note:` paths carry.

**One note, one spec:** a phase has one note and a task one spec, each rewritten in place, the `Spec:` tag unchanged. The note exists before the intro closes on its pointer. Done `[x]` lines and the header of the phase that holds them leave only together, when the whole phase is folded into the features; nothing else removes them. A removed phase takes its note and its open tasks' specs with it, by the paths its `Phase note:` and `Spec:` tokens name. An open task removed alone takes its spec with it the same way.

**The draft:** where a person is in the conversation, the draft is shown before it is saved.
