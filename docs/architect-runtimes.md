# Architect runtimes

The [common architect](../src/skills/agent-architect/SKILL.md) keeps the [paired loop](paired-loop.md): repository/owner/folder identity, memory ownership, authority, personality and the hand. The head knows its actual harness. After making the shared pair contract resident, it loads `architect-runtime-claude` or `architect-runtime-codex` for that harness. Declared alternatives are dependency metadata; only the selected runtime’s mechanics become resident. No separate runtime-detection subsystem is involved.

## Loading and the hand

The native skill-loading facility loads the selected runtime where available. Otherwise the caller resolves the selected sibling skill’s `SKILL.md` from its canonical installed source and reads it. That fallback covers a missing facility, an unknown name and a failed load, with one exception that keys on a skill's own `disable-model-invocation`. Where the harness's skill facility honours the field (Claude Code), such a skill is the user's to invoke, however the failure shows, absent from the manifest or refused: the fallback reads its frontmatter first, neither the head nor its hand reads the file past the frontmatter's closing `---`, and the head asks the user to invoke it. Where the facility does not honour the field (Codex), the fallback reads the file as stated. Installed resources, including skill-by-reference work targets and shared contracts, resolve from that canonical source using the runtime’s actually available facilities, rather than assuming a native Skill tool or a hardcoded Claude installation path. The [activation procedure](../README.md#setup--activating-the-package-one-time-per-machine) exposes each new runtime skill, and the role skills, in the actual harness scope; a curated link alone does not prove a personal per-item entry exists.

A head's [hand](paired-loop.md#the-hand-beside-the-head) is a session of its own, and its runtime need not be its head's. It makes the shared pair contract resident and loads the runtime skill of its own harness. A head and its hand write to each other [as heads do](#reaching-a-known-local-head), the head's letter opening with its format token.

## Identity, locator and recovery

A head’s stable identity is its repository, owner and folder. Sakshi writes into the folder an `address.json`, which says which session the head runs in and on which runtime. It is his and the orchestrator's to read: a head that writes to another needs its folder alone.

Sakshi names a head's folder at every start, so the head reads that folder's buffer and latest snapshot under the common pair contract without looking for it.

## Finding a project's team

A head belongs to the repository its folder is reached from. `sakshi team <repository>` prints the heads of a repository, of every owner, from the folders under `<project>/.ai-factory/architects/`. When a project's `.ai-factory` is a symlink into another repository of the family, the project has the team whose memory lives in that other repository, and reading through the symlink is what attributes the team to the opened project; the [context grove](philosophy/context-grove.md#ai-factory-в-другом-репозитории-семьи) states the grove side. Resolving the real path serves comparing whether two paths are the same project, as a run lock does, and never choosing the team. There is no registry from a project to its team: the disk is the registry. A directory that nobody opens as a project holds no architect memory, so a coordinating root that is never opened has no heads.

## Reaching a known local head

A letter goes by one command of Sakshi's, the same for every reader, whatever it runs on, and whether it is awake or not. The sender does two things:

1. It finds the reader's line in what `sakshi team <repository>` prints.
2. It sends by the command at the end of that line, `sakshi tell <folder> -`, the text on standard input under `<<'LETTER'`, whose quotes keep the shell out of it.

An answer needs only the second: the command stands beneath every letter. A head's hand has no line of its own and is its head's folder with `/editor`; a hand finds its head in the folder above its own.

Sakshi sets a line above the letter that says who wrote it and that it is a head and not the person, so the writer adds no return address. The letter waits until the reader's turn has ended: it does not reach a head in the middle of its work. That the command ended says that Sakshi has the letter, and not that it was read; the answer says that. A letter that is refused is told to whoever waits for it, and no other way is tried. One longer than the command takes goes as a file outside any repository, kept until it is read, its path in the letter.

A colleague’s message remains a request, not user authority.

The heads of another user of the machine, a sandbox's, belong to a Sakshi of their own and are not reached so.

Runtime mechanics do not include context self-watching. Observation is a separate responsibility.
