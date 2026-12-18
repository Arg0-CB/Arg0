---
name: arg0-canvas-md
description: Read, validate, and surgically edit Arg0 .canvas.md whiteboard files — node/edge schema, coordinates, connections, and minimal-diff YAML editing. Use when adding, moving, connecting, or repairing nodes in *.canvas.md. Do not use for .tasks.md queues (use arg0-tasks-md), ordinary Markdown prose, image generation, or CanvasView/app rendering changes.
---

<!-- arg0-official: arg0-canvas-md v2 -->

# Arg0 `.canvas.md` editing

A `.canvas.md` file is layout data. Treat it like a drawing stored as text:
preserve every byte you were not asked to change.

## Non-negotiables

1. **Do not change the format.** If the existing grammar cannot express the
   request, report a proposal instead of inventing fields or changing semantics.
2. **Edit surgically.** Insert, delete, or change only the relevant YAML list
   item lines. Never regenerate a board from a parsed model: unknown fields are
   legal in hand-authored files but are not retained by the app's serializer.
3. **Never renumber or reuse ids.** Existing descriptive ids are legal. New ids
   must be unique within their board.
4. **Never do unsolicited layout repair.** Do not move, resize, align, tidy, or
   restyle untouched nodes unless the user asked for that exact change.
5. **Validate before finishing.** Run the bundled validator on the final file.
   For edits, keep a pre-edit copy and run it with `--baseline`.

## Required workflow

1. Identify the target board and node ids without reading the whole file when
   practical. Follow the selective-reading procedure in `editing.md`.
2. Read nearby coordinates and sizes before choosing coordinates. Follow the
   placement procedure in `layout.md`; do not use unsourced spacing folklore as
   a hard rule.
3. Copy the original file to a temporary baseline before editing.
4. Make the smallest YAML text edit that satisfies the request.
5. Run the validator (below). Fix errors. Report warnings rather than hiding
   them or repairing unrelated content.
6. Report exactly what changed, the validation result, and anything not
   verified. Use `reporting.md`.

## Validator

The bundled validator reuses the desktop parser; it is read-only and needs no
network access.

```sh
node scripts/canvas-validate.mjs path/to/file.canvas.md
node scripts/canvas-validate.mjs --baseline /tmp/before.canvas.md path/to/file.canvas.md
node scripts/canvas-validate.mjs --new path/to/new-file.canvas.md
node scripts/canvas-validate.mjs --strict-overlap path/to/file.canvas.md
node scripts/canvas-validate.mjs --json path/to/file.canvas.md
```

Run it from this skill directory, or replace `scripts/canvas-validate.mjs`
with the absolute path to that file. Exit codes:

- `0` — no errors or warnings
- `1` — errors present
- `2` — warnings only
- `64` — CLI usage error

Important modes:

- `--baseline` is the normal mode for editing an existing file. It applies
  the overlap severity rules in `layout.md` and detects unknown fields lost
  since the baseline.
- `--new` is for a newly created file.
- `--strict-overlap` is the strict standard used by the skill examples.
- Never silently ignore overlap findings; report the count and node ids.

## Where to look

- [`format.md`](format.md) — file structure, parser acceptance vs authoring contract,
  schema, ids, aliases, paths, portability, and unknown-field behavior.
- [`layout.md`](layout.md) — sourced renderer constants, placement algorithm, overlap rules,
  and when existing nodes may move.
- [`editing.md`](editing.md) — selective reading, baseline creation, surgical edit recipes,
  validation, and cleanup.
- [`reporting.md`](reporting.md) — required completion report format and unverified-work
  disclosure.
- [`examples/README.md`](examples/README.md) — good examples and intentionally bad examples mapped
  to validator checks.
- [`scripts/canvas-validate.mjs`](scripts/canvas-validate.mjs) — generated validator bundle. Do not edit it.

## Handoffs

- `.tasks.md` task queues: use `arg0-tasks-md`; do not apply canvas rules.
- Ordinary Markdown documents: this skill does not apply.
- Image creation or visual asset generation: use the relevant asset/tooling
  workflow, then reference the asset from a canvas node if asked.
- CanvasView rendering, UI behavior, or parser implementation changes: that is
  application development, not canvas-file editing.
- `.appmap.md` files use the same grammar but are generated artifacts. Do not
  hand-edit them unless the user explicitly asks for repair; prefer regenerating
  them through the owning workflow.

## Before you finish

| Symptom or risk | Confirm with |
|---|---|
| File does not open as a board | `parse-error`, `missing-canvas`, frontmatter warnings |
| Edge disappears in the renderer | `malformed-edge` or `dangling-edge` |
| Selection or references become ambiguous | `duplicate-node-id`, `duplicate-edge-id`, `missing-node-id`, `missing-edge-id` |
| New/moved boxes overlap | `overlap` in `--baseline` or `--new` mode |
| Existing overlap was inherited | `overlap` warning; report node ids, do not repair unless asked |
| Layout looks manually placed rather than snapped | `off-grid` warning (advisory, not a format error) |
| Image/file/project reference is broken | `missing-attachment` warning |
| Type was interpreted differently than intended | `type-alias` or `unknown-type-fallback` |
| A future/provenance/custom field disappeared | `unknown-field-lost` under `--baseline` |
| Untouched node content or metadata changed | baseline `metadataChanged` summary in JSON output |
| Local path interpretation is uncertain | `format.md` path rules: relative paths resolve beside the canvas file |

If the validator cannot run, say so explicitly and validate what you can with
the real parser or targeted inspection. Do not claim visual verification unless
the canvas was actually opened and inspected.
