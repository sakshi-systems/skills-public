# retrospective — the distillation of a project's memory

The family's artifacts, the roadmap with its history in git, the rescue reports, the chronicle and the heads' memory, are a record of what was done and what it took. An agent learns nothing between sessions, so the system learns in text. A **retrospective** is the reading of that record: the team reads everything that is closed, writes down what the project and the team have become, and then removes what it read. «Ретро чистит всю поверхность памяти. И сжимает в свои файлы. Это дистилляция памяти.»

## Who reads

Every head of the team reads, alone and by its own question, before it sees what another has written. A return that is blurred inside its task is sharp in a row of them, so the reading is made from above one step, over the whole stretch; the skill [`retrospective`](../../src/skills/retrospective/SKILL.md) holds that look. Among the readers is the refactorer, who is called at a retrospective and at no step before it: having taken no part in the steps, it sees what the code has become, and its [question](../../src/skills/architect-role-refactorer/SKILL.md) is technical debt. The snapshots of heads that take no part, another team's in the same memory among them, are read by the builder.

## What comes of it

One text of what the project and the team have become over the stretch, with the stretch's numbers beside it. It is close to the heads' readings laid together: every head's view stands in it as its own, what several saw is said once, and each head confirms that nothing important of its reading is lost. No conclusion is owed and none is prescribed: «просто сделанный ретро влияет на то что дальше происходит. Даже без спец выводов.»

## A fold, not everything

What is worth keeping is a fold: what changed, and why. Everything is not kept, because a reader handed everything has nothing to read. A search alone returns fragments to a reader who already knows what to ask; a fold is the shape of the history a reader can take in whole. So a retrospective always ends with the prune, and the next one begins where that prune stood. What is removed has been committed first, so it stays in git.

## When one is held

When the memory has grown so far that the heads read past it. The team agrees on the moment, now or after a phase it names. It is not held after each phase, since that would only pour tokens through an agent.

The order of its steps, who calls whom and the files it leaves are a scenario's: [the retrospective scenario](https://github.com/sakshi-systems/orchestrator-public/blob/main/docs/scenario-engine/retrospective-scenario.md).
