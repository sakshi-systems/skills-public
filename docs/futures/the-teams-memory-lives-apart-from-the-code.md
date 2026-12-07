# The team's memory lives apart from the code

This document describes an undetermined possible future: nothing runs it and nothing is planned. It holds ideas, not a governing spec, and no other document leans on it.

A team that builds a project keeps a memory of its own, and today that memory lies in the project's `.ai-factory` folder, beside the code or linked into another repository as the operator lays it. This document is about where the memory lies and what the folder is called. Whose the memory is, and who may look into it, is the question of [In a paid Sakshi the team's memory is ours](in-a-paid-sakshi-the-teams-memory-is-ours.md).

## What the user sees

In the user's words:

«Роадмап - это часть нашей памяти. По нему мы делаем ретроспективу так же как по памяти головы. Вся папка аи-фактори - видимо должна симлинкаться всегда . Либо это гит-сабмодуль. Потому что один репо на всю память хорсиса - мне тоже не нравится. Это вроде удобно, но в то же время странно, потому что память разных голов смешивается в одном репо, комиты разных голов в куче лежат. Представляю какой сложной может стать ретроспектива в такой памяти..»

«сабмодули мне всегда не нравились, как функционал гита. Потому что я их никогда не понимал, как они работают. Теперь начал понимать больше и они начали нравиться мне ещё меньше. Значит симлинк - наш единый принятый вариант памяти. И пора аи-фактори уже переименовать в .sakshi . Будет частью нашего переезда памяти.»

«да, таск и план откатывается. И заметь - позже мы вытащим рескью отчёты в память проекта - это тоже память, которая не откатывается никогда»

«не должен. Проектов не так много, можно вручную подготовить проект под новый движок.»

«постепенно переедем везде , это не сейчас. В какой то момент сделаем, это не критично.»

The link is the one accepted form of the memory and `.sakshi` its name; when the move happens is not decided.

## Memory moves forward, and code returns

Memory kept inside the code's repository rolls back with the code. A reset of the code to an earlier point takes the heads' memory and the roadmap with it, and the team forgets exactly why it rolled back. Memory only moves forward, while code branches and returns, so the two cannot share one history.

The orchestrator's own rollback of a task is not this. It takes one unfinished task's plan, reviews and run records back with the task, and that is right, because those belong to the task and not to the team's memory.

## One memory over many branches

Memory kept outside the code also lets the code live on two branches at once, over one memory. The branches never cross, and the memory over them is unharmed. In the user's words:

«Что хорошо - память у нас снаружи и код может быть в двух ветках не пересекаясь и память не пострадает.»

«эта возможность работать с разными ветками имея одну память над ними … В том подходе есть свои удобства, но вот с разными ветками там пришлось бы свою память и свой роадмап самим с собой мёржить - а это смертельная дыра с повторением номеров фаз и прочими бесконечными проблемами.»

Memory kept inside the code would have to be merged with itself, the roadmap included, and the numbers of phases would repeat across the branches.

## What the memory is

The heads' buffers and snapshots are memory. So are the roadmap and the task specs: a [retrospective](../philosophy/retrospective.md) reads the roadmap as it reads a head's memory. The rescue reports and the chronicle are the project's memory too, and in this shape they are never rolled back either.

## The shape

The whole memory folder is always a symlink into a repository of its own, one for each project. It is not one repository for all of an organisation's projects, where the commits of different heads lie in a heap and a retrospective over such a memory becomes hard to read, and it is not a git submodule.

## The name

The folder is named `.sakshi`; `.ai-factory` is the name it carries today. The change of name belongs to the move of the memory.

## The move

The engine knows only the new name, with no period in which it reads both. The projects are few, and each is prepared by hand for the new engine. Projects outside the family move gradually, at some point, and it is not critical.
