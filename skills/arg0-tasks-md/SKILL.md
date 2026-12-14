---
name: arg0-tasks-md
description: "Read and edit Arg0 .tasks.md queue files correctly — checkbox states, indented key:value metadata, Bot assignment and claim rules, needs:/answer: turn-taking, run: dispatch, and human tasks. Use when adding, claiming, updating, or reporting on tasks in any *.tasks.md file."
---

<!-- arg0-official: arg0-tasks-md v2 -->

# Arg0 `.tasks.md` editing

A `.tasks.md` file is a **conversation queue between humans and Bots**, not a
document to regenerate. File order is the queue order. Every reader parses
tolerantly; every writer must edit surgically.

## The minimal grammar

```markdown
- [ ] Call the bank about the wire limit
  agent: human
  They only take calls 9:00-17:00 JST. Account no. is in 1Password.

- [~] Summarize Q4 survey results
  id: task-3    agent: @analyst    run: true
  note: loaded 412 responses, clustering themes

- [-] Deploy to production
  agent: @release-bot
  needs: Confirm the maintenance window — Friday or Saturday?

- [x] Write release notes draft
  agent: @writer
  result: Draft at ./notes/v2.4-draft.md covering all 18 merged PRs
```

**Checkbox states — whose turn it is:**

- `- [ ]` todo — queued, no one owns it
- `- [~]` in progress — **claimed**; the `agent:` value below is the owner
- `- [-]` blocked — parked for the human (usually carrying a `needs:` question)
- `- [x]` done — closed (usually carrying a `result:` report)

**Metadata:** indented `key: value` lines under a checkbox. One pair per line is
canonical; several pairs may share a line separated by 2+ spaces
(`id: t-1    agent: @x`). Known keys: `id`, `priority` (low|medium|high|urgent),
`project`, `section`, `start`, `due` (`YYYY-MM-DD [HH:MM]`), `description`,
`agent`, `mcp` (`[a, b]`), `attach` (`[f1, f2]`), `milestone`, `needs`,
`answer`, `result`, `note`, `run`, `every`, `proposed`, `suggested_by`,
`handoff`, `handoffs`, `workspace`. **Unknown `key: value` lines are valid and
must be preserved** — other tools may have written them.

## Adding a task (v2 minimal)

Append at the **end of the file**. A new task needs only its checkbox title:

```markdown
- [ ] Translate the onboarding emails
  agent: @translator
  Keep the same tone as the English source. Glossary: [terms.md](terms.md)
```

- Optional `agent:` names the executor Bot (conventionally `@name`). The field
  name is kept only for file-format compatibility; it does not mean a raw
  execution engine or runtime configuration. Old files that still name a raw engine remain
  readable as a compatibility fallback, but never write that form for new
  tasks. Indented free-text lines become the description.
- Attachments are ordinary Markdown links/image embeds in the free text, not
  `attach:` metadata.
- **Do NOT write** `id:`, `priority: medium`, a default `due:`, or other
  decoration at creation — ids are minted lazily by the runtime when an edit,
  run, or merge needs one. If you must write an explicit id, first search the
  whole file for that exact id and pick one that does not appear anywhere
  (explicit and auto-assigned ids have collided before).
- Never add `run: true` unless the user asked for execution — it is the
  dispatch flag, not a status.

## Claim rules (ownership)

`[~]` is a claim. Whoever moves a task to `[~]` owns it; `agent:` records the
owning Bot (or `human` for a human task).

- **Never start, edit, or complete another executor's `[~]` task.**
- Only the owner may fold its own claim into `[x]` (with `result:`) or `[-]`
  (with `needs:`). A failed run parks in `[-]` with `note: run failed: …` —
  never silently back to `[ ]`.
- A human may reset an abandoned `[~]` back to `[ ]` — that is the only
  legitimate way a claim transfers.

## Approval / turn-taking

- `needs: <question>` on a `[~]` task → the task becomes `[-]`, flagged for the
  human. The human replies by adding `  answer: <reply>` (and may re-queue with
  `run: true`). A fresh `needs:` clears the consumed `answer:`.
- `proposed: true` marks a Bot-suggested task — it is inert and never
  dispatched until a human accepts (acceptance strips `proposed:`). Pair with
  `suggested_by: @your-name` for provenance.
- `note: <progress>` records a checkpoint while keeping the task `[~]`.
- `handoff: @other-bot` re-assigns `agent:` and re-queues (`run: true`,
  `[ ]`) — use when another executor should continue. After 5 consecutive
  handoffs the task parks for the human.

## Human tasks

`agent: human` is a convention, not a special parser case: a task bound to
`human` must **never** carry `run:` and no Bot should claim it. Route work
there when the task needs the actual person:

- physical world actions (buy, sign, hand-deliver)
- interactive identity checks (CAPTCHA, SMS/bank app verification)
- information only the person knows (passwords, preferences)
- phone calls and counter visits

Keep the task title actionable and put *what the Bot prepared* in the body
(drafted text, the number to call, the checklist).

## Reporting `result:`

`result:` closes a task to `[x]`. It is a record, not a conversation — keep it
to one or two lines (~500 chars max; longer output is truncated). Point at the
artifact instead of inlining it: `result: Wrote ./out/report.md — 3 sections,
sources listed`. For progress that isn't done, use `note:` instead.

## Editing rules — do not break the file

- Touch only the lines belonging to the task you are changing. **Never
  regenerate or reformat the whole file** — formatting normalization destroys
  unknown fields and others' edits.
- Read tolerantly: both compact and one-per-line metadata, `*` bullets, and
  unknown keys exist.
- Preserve unknown `key: value` lines verbatim.
- Do not reorder, delete, or renumber other people's tasks. File order is the
  queue.
- Do not invent a "Done" section or any second status tracker — the checkbox
  is the only state.
- State transitions you may make: claim `[ ]→[~]` (with `agent:`), complete
  `[~]→[x]` (with `result:`), park `[~]→[-]` (with `needs:`), de-queue by
  removing/clearing `run:`. Never rewrite history by editing `result:`/`note:`
  lines that aren't yours.

## Good vs. bad

**Good** — minimal append, owner-bound, free-text body:
```markdown
- [ ] Draft the investor update
  agent: @writer
  Base it on [q4-metrics.md](q4-metrics.md). ~200 words.
```

**Bad** — decoration noise at creation (id, defaults all redundant):
```markdown
- [ ] Draft the investor update
  id: task-7
  priority: medium
  project: General
  due: 2026-12-20 17:00
```

**Good** — parking with a question:
```markdown
- [-] Migrate users to the new plan
  agent: @backend
  needs: 3 accounts have legacy discounts — migrate or grandfather them?
```

**Bad** — silent reset loses the trail:
```markdown
- [ ] Migrate users to the new plan
  agent: @backend
```
*(the `[~]`/`needs:` history was erased; nothing tells the human it was blocked)*

**Good** — closing with an artifact pointer:
```markdown
- [x] Analyze churn cohorts
  agent: @analyst
  result: Wrote ./churn-2026-11.md. Top cause: onboarding drop-off at day 3.
```

**Bad** — dumping the whole report into `result:` (truncated at ~500 chars)
or claiming/completing a task owned by `agent: @other`.
