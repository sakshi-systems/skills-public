# Changelog

Every release of the skills, newest first. Each entry has the same two parts. **What to do on upgrade** says what a release asks of whoever uses the skills; it is always there, and says "Nothing" where a release asks nothing. **What changed** says what the release is.

Every step under "What to do on upgrade" is a list line that begins with one of two markers, saying where the step is made:
- `**machine**`: once on each machine, in the install or in a session already open there;
- `**project**`: in each project, in its `.ai-factory` or in how its people call the skills.

## v0.20.0 — 2027-01-02

The skills no longer teach a head how to write to another. [Sakshi](https://github.com/sakshi-systems/orchestrator-public) gives every head and hand he holds on Claude or Codex a tool for it, `tell`, and explains it himself. This release goes out together with `sakshi-v0.11.0`, which brings the tool.

There is also one kind of roadmap now, `.ai-factory/roadmaps/<slug>.md`, as in the orchestrator since its `v4.0.0`.

**How far this was tried.** On one Mac, with one head on Claude, one on Codex and a hand on Claude for each. They had started on the older skills, which teach the old ways, and then read these. Each head wrote to the other and was answered, and each gave its hand an order that was carried out and reported, all by the tool. Not tried: a head that starts on these skills alone, and a hand on Codex. What does not concern letters was only read, by several agents, against what it replaces.

**What to do on upgrade**

- **machine** — Have `sakshi-v0.11.0` first, with `sakshi setup` called and Sakshi restarted, as [its entry](https://github.com/sakshi-systems/orchestrator-public/blob/main/CHANGELOG-sakshi.md) has it. Do it for each user of the machine whose heads load these skills. The heads have to be on his list: `sakshi hold` puts one there. A head outside it, or under an older Sakshi, has no such tool, and nothing tells it any more how to write to another. If you have no Sakshi, or cannot update him now, stay on v0.19.0.
- **machine** — If you use the orchestrator, have `v4.0.0` or newer before you take this release, and `v5.0.0` where a run of yours calls a head. An older one reads the roadmap in `.ai-factory/ROADMAP.md`, and the skills no longer write there. From `v5.0.0` a run reaches a head through Sakshi, also one that is asleep.
- **project** — If the project still has `.ai-factory/ROADMAP.md`, move it. With the orchestrator, do it as [its `v4.0.0`](https://github.com/sakshi-systems/orchestrator-public/blob/main/CHANGELOG.md) has it. Without it:
  1. Make the folder `.ai-factory/roadmaps/` and call `git -C .ai-factory mv ROADMAP.md roadmaps/<slug>.md`, which works also where `.ai-factory` is a link into another repository. For a person `<slug>` is what the skills' `src/skills/roadmap-engine/scripts/user-slug.sh` prints when you call it from the project, and for a team it is the team's name. Where a roadmap of that name is there already, take a team's name for the old one.
  2. Make `> Owner: <your email or your team>` its first line.
  3. Put right what names the old file, your project's `CLAUDE.md` first.

  The specs you have stay where they are and are still found. New ones go to `.ai-factory/specs/<slug>/`.
- **project** — If a head's buffer says how it writes to others, by `SendMessage`, by `codex queue` or by an address in `address.json`, have the head take that out for the heads Sakshi holds. It would follow its own note instead of the tool. What it says of a head he does not hold stays: that one is written to as before.
- **project** — If a razor's buffer holds its old question under `## Architect personality`, whether a thing is superfluous or should exist at all, have it take that out: the skill has the questions now.

A head that is working now keeps the old skills in mind until its next start or compaction. If it then looks in a skill for how to reach another head, it finds nothing there, but it has the tool already. Letters sent the old way still arrive.

**What changed**

- **How a letter is sent stands in no skill.** The sections on how a head of each runtime is reached are gone, and so is the one on letters between a head and its hand. What a skill still says is what only it can: that a head's order to its hand opens with `REPORT-ONLY` or `APPLY-EDIT`, that every letter is answered, and how much another head's word weighs.
- **A letter by the tool waits until its reader's turn has ended.** One by `SendMessage` can reach a head on Claude in the middle of its work.
- **The writer no longer names itself.** Above a letter by the tool Sakshi sets a line that says which head wrote it and that it is not from you.
- **Heads and hands no longer write their `address.json`.** Sakshi does.
- **`architect-runtime-claude` and `architect-runtime-codex` are down to a few lines each,** on how skills are loaded and how you are asked a question.
- **The razor is a lazy programmer, as Larry Wall meant it:** it will do more today to have less work later. Its first question is what here will have to be untangled or mended later, and no longer what is superfluous. Whether a head invented a thing it asked before too. Now only your order answers that, or what your order needs, and the razor looks for it in your own messages. A file or the code no longer counts. It still asks, where guards and explanations gather round a thing, whether the choice that makes them necessary is needed at all, before it looks at any of them. Gone from the skill are the same question asked of everything, whether it should exist at all, that each cut names where its purpose goes, and that a ruling of yours holds for its case alone.
- **[The page on the retrospective](docs/philosophy/retrospective.md)** says what one leaves since the orchestrator's `v3.2.0`: one text of what the project and the team have become, with the numbers of the stretch beside it. Each head's view stands in it as its own, and what several saw is said once. The skill `retrospective` is the same.
- **Every roadmap has the same form:** its first line names its owner, and its specs lie in a folder of its name. It can be a team's as well as a person's. The global `CLAUDE.md` says so too. The skills know no separate roadmap for tests any more, neither `ROADMAP_TESTS.md` nor one that ends in `-tests.md`.

## v0.19.0 — 2026-12-28

A head's hand is now a session of its own, which [Sakshi](https://github.com/sakshi-systems/orchestrator-public) holds beside the head. It has a folder and an address, it is compacted and started again as a head is, and you can write to it in its window. The head no longer raises a subagent, remembers its handle and replaces it.

A head also starts in six lines now. Where its folder is, which roles it has and where its hand is, it hears from Sakshi and no longer works out for itself. So from this release on a head needs Sakshi.

**How far this was tried.** The skills were read by several agents against what they replace. Two hands, an editor and an explorer, were started by them by hand in a throwaway project: each knew which one it was, the editor carried out an order, the explorer declined it and reported, and each wrote a snapshot when asked. A head on Claude that `sakshi-v0.7.0` holds went through the short start after a compaction and had its folder, its roles and its memory. Not tried yet: a hand that Sakshi holds and that starts by these skills.

**What to do on upgrade**

- **machine** — If you do not run Sakshi, stay on v0.18.0. A head started without him is told no folder, and it no longer looks for one.
- **machine** — Have `sakshi-v0.7.0` or newer before you take this release. It tells a head its folder and its roles, and its command `sakshi team` is how a head now finds another head.
- **machine** — If you have heads outside Sakshi, give each to him before you start it again: close its session where it runs, then call `sakshi hold <the head's folder> --session <its id> --runtime <runtime> --model <model> --effort <effort> --role <role>`. A line `Role:` in a head's buffer is no longer read, so name its roles here.
- **machine** — Install `sakshi-v0.8.0` right after this release, in the same go and not before it, and follow its own entry: it gives each head its hand. Between the two a head has no hand, and a builder drafts and changes files through it. If you cannot install it now, stay on v0.18.0, where a head raises its hand for itself.
- **machine** — If your `~/.claude/agents` is a link to our `active/agents`, remove the link: the folder is gone, and the link leads nowhere. If it is a folder of your own, remove the links `editor.md` and `explorer.md` from it.
- **machine** — If your `~/.claude/skills` or `~/.codex/skills` holds one link for each skill, add `agent-hand`. A link to the whole `active/skills` folder needs nothing.
- **project** — Call `sakshi team <repository>` and see that each head has its roles. Where one is missing, give it by `sakshi hold <the head's folder> --role <role>`, with every role the head has.
- **project** — If a head's buffer records the handle of its hand, have the head take that entry out, and a line `Role:` with it. The handle leads to a subagent the skills no longer know; where a hand is, the head is told at its start.

The snapshots of earlier hands, in the folder `editor/` of each head, stay where they are. The new hand takes the latest of them as its own memory.

**What changed**

- **`agent-hand`** is a new skill, the start of a hand. Sakshi calls it, or you do; a head does not. There are still two kinds, and the roles of the head say which one it is: the hand of a builder, or of a head with no role, is the editor and makes the changes it is ordered to make. Every other head's hand is the explorer, which reads and reports and changes nothing. The two agent definitions, `editor` and `explorer`, are gone.
- **Head and hand write each other letters,** as two heads do, so they can run on different runtimes. An order from its own head is the hand's work, code included. What you write to a hand yourself is your word, as with any head.
- **What a hand runs on is no longer written in the skills.** The model and the effort stood in the two definitions and in the Codex skill; they are a setting of Sakshi's, `hand`, since `sakshi-v0.8.0`.
- **`agent-architect` is much shorter.** It no longer searches for a head's folder, asks you for a role or reads the old address file `address.md`. What only a builder does has moved into `architect-role-builder`: ordering a change from the hand, calling the other heads in a conversation, and going through the tasks with you.
- **The builder drafts a step with its hand, and the other heads read the draft.** Before, the head and its hand each read the same thing on their own and then compared.
- **The refactorer is called at a retrospective alone,** and now declines any other call and says why. What it has read along the way it no longer sees from outside.
- **The set-up no longer lays hooks into your Claude settings.** The line with your slug and the line after a compaction come with Sakshi, since `sakshi-v0.7.0`. What you have laid already can stay: it still serves the sessions you open in a terminal.
- **The set-up no longer asks for `idleCompaction` either.** A Claude head that Sakshi holds is started with `DISABLE_AUTO_COMPACT=1`, which turns that compaction off for it. If you have set the key, leave it: it still guards the sessions you keep in Zed without Sakshi.
- **[The list of reserved words](docs/reserved-words.md)** has an entry for "head", a session with a folder and a memory of its own, and opens with its rule in a few lines.
- **[The page on the cycle](docs/sakshi-harness/skill-cycle.md)** keeps the order of the steps, and for what a step reads and asks it links to the skill of that step.

## v0.18.0 — 2026-12-27

A head's buffer becomes small, and what no longer fits has a place to go. Heavy work goes through the head's hand, so that you can talk with the head while it runs. And when a team's readers are called to a step is no longer written in the skills: the scenario that runs the step says it.

**What to do on upgrade**

- **machine** — If you use our global `CLAUDE.md`, know that your agents no longer run tests at all, not even once before a pull request: that is left to your CI. If a project has no CI, or you want the tests run there, say so in the `CLAUDE.md` of that project. A session that is already open keeps the old rule until you start it again.
- **machine** — The global `CLAUDE.md` no longer forbids comments in code that name a phase, a task or a file of `.ai-factory`. The orchestrator's implementer keeps that rule by its own prompt. If your agents write code without the orchestrator and you want the rule, put it into your project's `CLAUDE.md`.
- **project** — If you wrote something of your own into one of the entries of a head's buffer that begin with "Standing entry", move it out before the head starts next. At its start a head now removes every such entry that our template no longer has. This time that is "what a spec holds", "the hand's window" and "the pair reads a judgment target". The old heading `## Current thread` goes as well, after the head has moved what is still owed under it to `## Ledger`. Nothing else of the buffer is removed.

**What changed**

- **A buffer holds what nothing else would remind a head of.** A decision of yours stands in it as its rule, with a pointer to where your words are recorded; where a project records none, your words stay in the buffer. The template a new buffer is made from is shorter, and two of its headings are gone.
- **What a buffer has too much of goes into a snapshot.** The head presses it out of the buffer, says so in the snapshot's first line, and then cuts the buffer. It is numbered like any other snapshot, and a start still reads the latest one and the buffer.
- **Heavy work goes through the hand,** and a builder's draft is written through it too. A head whose buffer names a hand goes on with it after a compaction, and no longer says that it works alone.
- **The skills no longer say that the other heads are called before a step is written.** Who is called to which step stays as it was, and so does it that each reads from its own height.
- **`task-rescue` has one more sentence:** a case nobody has met is not built for. A rescue used to answer such a case with a mechanism, and the next review found something wrong with the mechanism.
- **At a retrospective the builder reads the other heads' snapshots and removes none.** The orchestrator's scenario removes them.
- **`---PR---` in a roadmap has a meaning in the format:** it ends a group of phases, and when the work reaches it, the group is complete and its code goes to review.

## v0.17.0 — 2026-12-26

A team can now look back over its closed work before it is cleaned away. The skill `retrospective` says how to look, and a new role, the refactorer, looks at what the code has become. The scenario `retrospective` of [the orchestrator](https://github.com/sakshi-systems/orchestrator-public) v1.3.0 calls both by their names.

Cleaning the memory is no longer a skill's work. The orchestrator's new scenario `prune` does it, and the skill `roadmap-prune` keeps what needs judgment: what is a feature, what it is called, and which handoffs and notes have done their work.

**What to do on upgrade**

- **machine** — Take this release before you run `retrospective` or `prune` of the orchestrator v1.3.0. They call the skills and the role as they are here.
- **machine** — If your `~/.claude/skills` or `~/.codex/skills` holds one link for each skill, add two: `retrospective` and `architect-role-refactorer`. A link to the whole `active/skills` folder needs nothing.
- **machine** — If you prune by `/roadmap-prune` today, install the orchestrator at v1.3.0 or later. The skill alone removes nothing any more: call it in a chat, and you get rows in the features table and a memory as full as before. If you stay on an older orchestrator, stay on v0.16.0 of the skills for as long as you prune.
- **project** — Prune by `orchestrator-launch run prune /path/to/project` from now on. It needs a `builder` in the scenario settings of the project; where you have no head for it, a model can play it. [Its page](https://github.com/sakshi-systems/orchestrator-public/blob/main/docs/scenario-engine/prune-scenario.md) has the whole of it. As before, one person prunes, on the development branch and after the merges, since the features table and everybody's roadmaps are written in one commit. Before the first time, know what is different:
  - it takes every roadmap of the project, everybody's, where the skill took the one you named;
  - it also removes the rescue reports of the pruned phases, the entries of the chronicle and every head's snapshots but the latest;
  - it does not wait until every open remark of a review is settled, and it asks you nothing before it commits and pushes;
  - only what is in git is removed, so everything can be read again, and `.ai-factory` has to be in git for that.
- **project** — Make a retrospective before you prune, or the experience in what you clean away goes unread. The orchestrator's `retrospective` does both. By hand, call `/retrospective`, have the text written into the project's `.ai-factory/retrospectives/<user-slug>/`, where the scenario puts it too, and then start the prune.
- **project** — If you want a refactorer, start a new head and give it the role: the line `Role: refactorer` in its buffer, or `--role refactorer` where Sakshi holds it. The heads you have need no change.

**What changed**

- **`retrospective` is a way of looking and no procedure.** The closed work is read as a whole and from what was written then, not from what an agent remembers. It asks what the project has become, what came back, where the road turned, and what would be missed once it is gone. It asks for no lesson: a stretch where nothing repeated is an answer too.
- **The refactorer sees technical debt:** what was once done the cheap way, and who pays for it now. It is called at a retrospective and at no other step, so the reasons each step had do not cloud its eye. It gives an opinion of its own, "not yet" among the answers, and does not set out to rebuild the project.
- **At a retrospective the builder may read other heads' snapshots:** those of the heads that are not called to it, and it cleans them with the rest. Nobody reads another head's buffer, as before.
- **`roadmap-prune` is a lens now.** It holds three questions and no procedure: is this a feature, what is it called, has this handoff or note done its work. Finding the commits, removing the files and committing are the scenario's. An undisposed remark no longer stops a prune, so the builder settles each one when a phase is closed; after a prune it can be met only in git.
- **The features table has a file of its own,** `.ai-factory/FEATURES.md`, so an agent that reads `ARCHITECTURE.md` at its start no longer reads the project's whole history with it. There is nothing to move by hand: the next prune takes the table out of `ARCHITECTURE.md` whole and leaves a link, and until then `temporal-tree` finds it where it stands. `aif-architecture` no longer keeps an empty section for it.
- **[The page on the retrospective](docs/philosophy/retrospective.md)** says what one is, who reads, what comes of it and when it is held. It used to say that this was not yet defined.

## v0.16.0 — 2026-12-26

One new skill, `roadmap-outline-fine`, looks at a phase once more after its tasks are written and says whether it is really several smaller phases. The scenarios `decompose` and `ticket` of [the orchestrator](https://github.com/sakshi-systems/orchestrator-public) v1.2.0 call it by its name.

**What to do on upgrade**

- **machine** — Take this release before you run `decompose` or `ticket` of the orchestrator v1.2.0. Nothing refuses if the skill is missing: the run goes on, and that step is answered without it.
- **machine** — If your `~/.claude/skills` or `~/.codex/skills` holds one link for each skill, add one for `roadmap-outline-fine`. A link to the whole `active/skills` folder needs nothing.
- **machine** — If you use our global `CLAUDE.md`, know that your agents now run the tests once, before a pull request, and not while they develop. If you want them run more often, say so in the `CLAUDE.md` of your project. A session that is already open keeps the old rule until you start it again.

**What changed**

- **`roadmap-outline-fine` reads a phase through its tasks.** The later tasks of a phase are written by guessing the code that the earlier ones will leave. Where they only move code, the guess holds. Where each changes the logic, it does not, and the skill names the finer phases: the first keeps its tasks. The tasks already written for the others are deleted with their spec files, and what such a phase rests on stays in its note; each gets new tasks once the phase before it has landed. Call it after `/roadmap-decompose` and before `/roadmap-decompose-skeleton`. The planning chain in the global `CLAUDE.md` now names it there.
- **The global `CLAUDE.md` says when the tests are run:** once, before a pull request, by whoever opens it. There are two exceptions: a large refactoring, where they are run as often as it needs, and a step whose work is the tests themselves.
- **A task taken out of the roadmap takes its spec with it.** `roadmap-engine` said this of a whole phase alone, and now says it of a single open task too.

## v0.15.0 — 2026-12-24

A head that Sakshi holds now knows who it is from the moment it starts. [Sakshi](https://github.com/sakshi-systems/orchestrator-public) is the process that keeps a head's session alive and shows it in Zed, and this is the first version of the skills that works with him.

**What to do on upgrade**

If you do not use Sakshi, there is nothing to do: a head that is told nothing at its start finds its folder and its role as before.

- **machine** — If you use Sakshi, or are about to, take this release before he holds a head. He tells the head its folder and roles in a line at its start, and the skills of v0.14.0 and older do not act on it.
- **project** — When you give a head to Sakshi, name its roles in the command, one `--role` for each: `sakshi hold <folder> --model <model> --effort <effort> --role builder`. The model and the effort are required only while the head is not on his list yet. He does not read the `Role:` line in the head's buffer. Without `--role` he tells the head that no role is recorded, and the head then works with none, whatever its buffer says.

**What changed**

- **A head takes the folder it is told.** `agent-architect` reads the line `Your folder: … Your roles: …` and goes to that folder, without searching for its session's id. So a new session of an existing head goes on with that head's memory. Before, such a session set up a new head. If the folder has no buffer yet, the head creates it there.
- **A head takes the roles it is told.** They take precedence over a `Role:` line in its buffer, and the head removes that line itself. The question under `## Architect personality` stays. Where the record of the roles cannot be read, the head says so, names the file and guesses nothing.
- **The buffer's template says it too:** a head told its roles at its start carries no `Role:` line.

## v0.14.0 — 2026-12-23

**What to do on upgrade**

- **machine** — If you use `roadmap-prune`, `task-rescue` or `architect-role-builder`, install the orchestrator at v0.23.0 or later first. These skills no longer open the files a run leaves. They read and change a run's data through the commands `orchestrator show`, `rollback`, `sweep` and `dispose`, and without them a prune, a rescue and the closure of a phase cannot be done. If you run the orchestrator at v1.0.0, take this release with it: its `orchestrator run implement` calls a head to rescue a stopped task, and the `task-rescue` of v0.13.0 deletes the run's files by hand, which breaks such a task.
- **machine** — If your `~/.claude` or `~/.codex` holds one link for each skill, command or agent, remove the two that now lead nowhere: the skill `orchestrator-artifacts` and the command `command-pin-gaps`. A link to the whole `active/` folder needs nothing.
- **machine** — In a session that is already open, load `task-rescue`, `architect-role-builder` and `roadmap-prune` again before a rescue, the closure of a phase or a prune: a session keeps the text it loaded before, and the old text works on the run's files directly. An open razor, navigator or architecture head loads its role skill again too, since the question it reads with has changed. Before any head commits, it loads `committing` again.
- **machine** — If something of yours calls `orchestrator-artifacts` or `/command-pin-gaps`, take the call out. What the first described is in the orchestrator's own reference, `docs/shared-services/reference/run-data.md`. The two questions of the second are asked by `roadmap-decompose`.
- **project** — Name the roadmap and say what you want when you start `/roadmap-outline` or `/roadmap-decompose`. They no longer look for "my roadmap", check the owner line against your git email, choose a test roadmap by the words of the request, or offer a menu of modes. Ask for a draft, a reading of what stands, or the change itself.
- **project** — If a head other than the builder commits in your team, hand that to the builder. `committing` now names the builder as the one head that commits, every head's memory with it, because two heads committing in one tree collide.
- **project** — Look at a roadmap whose tasks stand under no phase. `roadmap-prune` now takes only whole phases, each with every task done, and leaves such tasks alone. To have them pruned, put them under a phase header. A finished task in a phase that still has an open one waits for its phase.
- **project** — Look at the heading of the features table in `.ai-factory/ARCHITECTURE.md`. It has to be exactly `## Features` or `## Features (roadmap-prune vN)`. A longer heading that only begins with these words used to be found and is not any more, by `roadmap-prune` or by `temporal-tree`: the prune would start a second table.
- **project** — If that table is from an early version, its row `Roadmap drop history` is no longer rebuilt from the git history. Let v0.13.0 make one more prune before you upgrade if you want it rebuilt, or leave the row as it is.
- **project** — Before a prune, commit what it removes or rewrites. It does not begin while anything in `.ai-factory` is uncommitted, except in `architects/` and `chronicle/`.

**What changed**

- **The planning skills are lenses.** `roadmap-outline` and `roadmap-decompose` say what to read and what to ask, and nothing of modes, menus or the order of steps. `roadmap-decompose` asks four things of a task: whether it can be cut further and still make sense, whether it has one reason to be reverted, whether whoever builds it from its text alone would have to invent, and whether it can be built on the code that exists.
- **`roadmap-engine` is the format and only that:** the shape of the roadmap file, its numbers and marker lines, the task line, the task's spec and the phase's note.
- **The skills of the razor, the navigator and the architecture head open with their question.** The razor asks whether a thing should exist at all, what in it is superfluous, and whether somebody invented it. The navigator holds where the user is going, in the user's own words, and also asks it of everything that has landed and stands open together; it places the release marker, says when a release is due and writes the release's entry. The architecture head reads every step it is called to and not the decomposition alone. None of the three is told any more that it writes nothing.
- **Whose hand is whose.** The builder's hand is the editor, which writes. Every other head's is the explorer, which reads widely and reports facts; the architecture head had no hand before. `agent-architect` says it once, where a head raises its hand, and the role skills name none.
- **One head commits.** In a team that is the builder. Another head leaves what it changed uncommitted and says so.
- **The other heads are called before a step is written.** The builder brings them the step's question and what it rests on, not a finished text to approve. `agent-architect` and `architect-role-builder` now say what `docs/paired-loop.md` says.
- **`task-rescue` asks what the stopped task lacked.** It reads every round through `show`, writes its report before it repairs anything, and takes the task back through `rollback`. The head repairs the spec and the code it keeps, and leaves the plan to the run. Before any rollback it saves each review remark that is still true.
- **A phase is closed through commands.** The builder reads the phase's deferred observations with `show` and records each decision with `dispose`, instead of writing marks into the review files. `show` still reads the marks written there before, so nothing is lost or decided twice.
- **`roadmap-prune` asks whether finished work is a feature and what to call it.** An observation nobody has decided on blocks it, and the run's files are removed by `sweep` before the roadmap's lines go. It keeps a spec or a note that the open part of the roadmap still links.
- **A new page, [A skill is a lens](docs/a-skill-is-a-lens.md),** holds what the skills are now cut by: a skill sharpens what an agent sees and does not prescribe what it does. It also says what this leaves to an agent that works in a conversation, where no scenario holds the order for it.
- **Not everything is cut yet.** `agent-architect`, `architect-editor-engine`, the two runtime skills, `committing`, `note`, `roadmap-outline-deep`, `roadmap-decompose-skeleton` and most of `architect-role-builder` still hold steps and procedures.
