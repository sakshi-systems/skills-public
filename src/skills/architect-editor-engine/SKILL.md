---
name: architect-editor-engine
description: >-
  Shared contract for the architect↔editor paired loop: an engine holding the
  two channel-message formats, REPORT-ONLY and APPLY-EDIT, and the definition of
  the architect's buffer, the working memory the pair shares.
user-invocable: false
disable-model-invocation: false
allowed-tools: Read
---

# Architect-Editor Engine — the Paired-Loop Contract: Channel-Messages and the Shared Buffer

Load this skill at start — the architect and the hand each per the instruction in its own skill body (`agent-architect`, `agent-hand`) — so the contract is resident before any channel-message arrives and the buffer's definition below is held by both halves. The runtime skills (`architect-runtime-claude`, `architect-runtime-codex`) are loaded after this engine, through § "Resolving installed resources". This is an engine; its callers depend on its exact behavior, and the reverse graph resolves via `` grep -l "architect-editor-engine" src/skills/*/SKILL.md src/commands/*.md ``.

## The two channel-message formats

Every letter a head sends to its own hand opens literally with its format token — `REPORT-ONLY` or `APPLY-EDIT` — held byte-exact, like `PLAN_REVIEW_PASS`, never paraphrased.

- **`REPORT-ONLY`** — an analysis/report request: the receiver reads or runs the target, reasons independently, reports by fact, writes no files.
- **`APPLY-EDIT`** — a pinned apply work-order: the receiver makes exactly the edits specified, self-verifies, and does not commit.

## The mode rule

A receiver keys its mode strictly off the token that opens the head's letter — never off content, never off a referenced skill's own default. Ambiguity resolves to `REPORT-ONLY`. The tokens and this rule are for the head's letters to its hand. The full authoring and execution mechanics of each format stay with the callers; this engine holds the two formats, the rule for telling them apart, and the buffer's definition below — when-to-use policy stays with the caller.

## Letters

Every letter, from a head to another head or between a head and its hand, goes by Sakshi's command:

```sh
sakshi tell <folder> - <<'LETTER'
<text>
LETTER
```

The quotes around `LETTER` keep the shell out of the text: without them it runs what stands in backticks.

For a new letter to a peer, find its line in `sakshi team <repository>`: the command stands at the end. A head that another Sakshi holds may have a line there too, and is not reached so. A hand has no line: it is its head's folder with `/editor`, and a hand's head is the folder above its own. An answer goes by the command beneath the letter it answers.

Sakshi names the writer in a line above the letter, so you sign nothing. He wakes a reader that sleeps, and gives the letter after the turn the reader is in. The command's end says that Sakshi has the letter, not that it was read. A letter that cannot be sent is reported to whoever waits for it, and no other way is tried.

The command takes up to 32 KB. A longer text goes as a file outside every repository, kept until it is read, its path in the letter; a hand writes that file in a `REPORT-ONLY` round too. A head's letter to its hand that only carries a path opens with its token all the same.

## The architect's buffer

The pair shares one working memory, and it lives in the architect's own folder, `.ai-factory/architects/<user-slug>/<NN>/`, inside its user's own folder: `<user-slug>` is the user's slug, the one the session holds in the line `The user's slug: <user-slug>` or otherwise takes from running `roadmap-engine`'s `scripts/user-slug.sh`, and the folder's number, counted within that user's folder, is the head's identity there. The folder holds `buffer.md`, the buffer itself; `address.json`, the head's current locator; the head's own snapshots, each a `<NN>-<slug>.md` file with a lowercase-hyphenated slug, numbered inside the folder, the highest number being the latest; and `editor/`, the hand's folder, holding its own `address.json` and its own snapshots, named and numbered the same way and on their own. Sakshi writes the `address.json` in each folder.

A new snapshot takes the number one above the highest snapshot in its folder; the numbers start at `01` and are at least two digits wide. A project's chronicle is one file, `.ai-factory/chronicle/<user-slug>.md`, in the project the head works in — that project's `.ai-factory`, and where it is a link into another repository, where the link leads — with `<user-slug>` the slug that names the head's folder, shared by that user's heads of the project; the chronicle is the project's own memory, part of what its retrospective reads, so it lies with the project and in no other repository. This engine is the home of that path and that numbering, of where the chronicle lies, and of the rule that governs who may write to the buffer and who may only read; the architect's own skill points here rather than restating them.

A snapshot continues the memory of one half of the pair, and only whoever held a context can report on it. The head writes a snapshot of its conversation before a compact, in the same session, and whenever the user asks for one mid-session. The hand is compacted as a head is and writes its own before that, about its own work: the files it knows, the traps in the material, its own errors. A snapshot of a conversation carries the volatile residue — where the work stands, what its writer knows, what will slip first, what must not be resolved by inference — and the reasoning that shaped it: why one option was taken over another, which premise proved false and how, what the user's own correction was and in what words; a snapshot that drops the reasoning is an inventory, not a history. It also carries how the knowledge was got: the method of any measurement or analysis, or where that method is kept; the shape of what was studied, when its source lies outside the reader's reach — where the source is at hand, a pointer is enough; and pointers to where the detail lives. A conclusion kept without its method cannot be re-checked or redone. The measure is where a thing lies: the snapshot keeps everything that lies in no file — the user's words, the reasoning, the method, the shape of what was studied — and whatever does lie in a file is replaced by a pointer, since everything durable already lives outside the conversation and restating it is never the point. It is thin only when asked for, or when what is plainly meant is a pointer list for raising context rather than a stretch's history. A head's snapshot also adds to the project's chronicle, located above, a line for each catch or vector turn since the last — who caught what, where the user turned the vector, a rescue by a link to its report. Each new snapshot supersedes the last by name — the numerically higher-numbered one is the current one — so a reader never follows a stale next action; what goes stale is the next action alone, and the record beside it stays.

A head's snapshot may also be pressed out of its buffer, when the buffer has to be cut: the head distils the useful surplus of its own buffer into the same sequence. The first line says, in plain words and with no fixed token, that the buffer is its source, so no reader takes it for the conversation's reasoning, which belongs to the conversation snapshot before it, where one is still there. It carries that surplus and enough of where the work stands for a start from it and the buffer, and it is written before the surplus leaves the buffer. A pointer stands only for what is still in a file after the cut: what lies only in an entry being cut goes into the snapshot itself. It supersedes as any other does, and a start reads the highest number alone beside the buffer, whichever source that snapshot has.

The head is the buffer's only writer, as it is of its own snapshots; the hand's snapshots in `editor/` are the hand's to write. The hand reads the buffer in full — that is what makes the memory the link between the two halves — and never writes to it. The buffer holds the working discipline, the rulings the user has made about how the pair works, the method learned from repeated failure, and the register of where the skills still lag the practice: the hand reads it as its own working context from the head it is the hand of, not as an outsider glancing at private notes, which is what lets an order name meaning instead of restating the discipline every time.

The hand reads the memory at its start, and again when its head's letter says it changed.

A ruling recorded in the buffer is a debt against the skill, not a record of one, and it drains to one of two places. A ruling about the project or its skills leaves the buffer when it reaches the artifact that should hold it; without that drain the buffer accumulates decisions everyone follows and no artifact states. The base behaviour of the pair drains to the buffer template the buffer is founded from and stays in the buffer as its standing entry, which the hand reads at its start and again when its head's letter says the buffer changed. Something the user had to say twice, or that failed twice, is a debt to drain; said once, it is not.

Two architects are two heads, and a head that reads another's memory is no longer holding its own. Several architects coexist, each in its own folder, and each keeps its own buffer: no architect reads another architect's buffer. At a retrospective the builder reads the snapshots of the heads that are not called to it. A hand reads only its own architect's buffer — the memory of the head it is the hand of — never another architect's.

## Resolving installed resources

An installed skill path is a symlink chain, so resolve it through the links before using any relative resource: every relative resource path resolves against the directory of the resolved file, `base="$(dirname "$(realpath <file>)")"` — never appended to the file path itself, since `<file>/../x` is not a directory path.

From a canonical skill `SKILL.md`, a sibling skill is `"$base/../<skill>/SKILL.md"`.

Loading a skill uses the native facility only when it can load that skill by name. When the facility is absent, the name is not in the native manifest, or the native load fails, read the canonical resolved `SKILL.md` with the runtime's own facilities instead. That is the normal path before a personal per-item entry exists, not an error. One exception keys on the skill's own `disable-model-invocation`, however the failure shows, absent from the manifest or refused. In a harness whose skill facility honours the field (Claude Code), the fallback reads the skill's frontmatter first, and neither the head nor its hand reads a skill whose frontmatter carries `disable-model-invocation: true` past the frontmatter's closing `---`: such a skill is the user's to invoke, and the head asks the user to invoke it through the runtime's question facility. In a harness whose facility does not honour the field (Codex), the fallback reads the file as stated. Say in passing which path was used, since a native load and a source fallback are distinct witnesses. Never assume `~/.claude`.
