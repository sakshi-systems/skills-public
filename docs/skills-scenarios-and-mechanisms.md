# Skills, scenarios and mechanisms — the four layers and their seams

The skills and the orchestrator are built on four layers, each told by what it knows. Where something crosses from one layer into the next it sits on a seam, and the same seams are met again and again: «Это основополагающие швы на которых мы строим движок сценариев и то, как должны урезаться скилы. И мы постоянно натыкаемся на одни и те же подводные камни.» The words are the [registry](reserved-words.md)'s; the scenario engine itself is its own page.

## The layers

| Layer | Knows | Never knows |
|---|---|---|
| **The scenario engine** | steps, cycles, outcomes, deposits, where the run stands | any word of the domain: task, phase, roadmap |
| **Commands** | the domain: the roadmap, a task's line, the `[x]`, a task's record, git | the order of steps, who calls them |
| **The scenario** | the order: which commands and roles, when, on which outcome | how a command does its work |
| **Judgment**: a head with its skill, a role with its prompt | the plan, the review, the rescue, the dispositions | the run's machinery |

The scenario engine and the commands are both **mechanisms**: code of the orchestrator or of Sakshi, the same for every project, changed only by a release. A scenario is a file a project may replace by one of the same name, so it changes without a release. A skill is a lens, a vector of perception: «Любой скилл по сути - должен быть линзой, вектором восприятия.» The skills' own word **engine** is something else: shared content that several lenses load, a format or a philosophy, holding no order and no counting.

Each layer has one reason to change: a lens when the judgment changes, a scenario when the order changes, a command when the domain's form changes, the scenario engine when a construct is missing. His words: «Как только у вещи две причины меняться, правка ради одной ломает другую.» A thing that would change for two of these reasons sits on a seam, and each seam has its question.

## The seams

**A lens and the scenario's mechanics.** Does it sharpen what the head perceives, or script what it does? An order of acts, a count, a command's options belong to the scenario or to the command, never to a lens. The closure of a phase splits on it: the scenario calls the closure when a phase is done; how the head reads and disposes of its observations is its skill; and nothing checks the head afterwards (phase closure).

**The scenario and a command.** Would changing who is called, or when, need a release? Then a scenario's choice sits in code. The other way, the scenario never learns how a command works: setting the `[x]` and reading a task's line are the commands' (`next-task`, `start-task`, `land`), and the scenario only names them.

**A command and the scenario engine.** Which layer may know this domain word? The scenario engine knows none: whether a task is done is a command's fact, never the engine's. An engine that marked a task done when the run passed the task scenario's last step would have to know what kind of step it stands on: «движок узнаёт о типе шага в сценарии?» A setting that turns planning off so the spec becomes the plan is the same seam, since the engine would have to know what planning produces; a team that wants no planning writes its own scenario instead, and the scenario is the setting: «нельзя настройкой выключить этап планирования. А если хочешь выключить - напиши свой сценарий».

**The scenario engine and the script engine.** Beside the four layers lies the seam between the orchestrator's two engines, neither of which imports the other. Is this true of any order of steps, or only of the script flow's? "A task's record is done with its `[x]`" holds where nothing follows `land`, as in the script engine, and not in a scenario where the closure follows it.
