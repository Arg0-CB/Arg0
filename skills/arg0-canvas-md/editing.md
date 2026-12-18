# Editing `.canvas.md` safely

The correct edit is a minimal text diff. The parser is tolerant, but the
serializer is lossy for unknown fields: once you regenerate a board from a
parsed model, unrecognized keys are gone.

## 1. Read selectively

Large canvases are mostly coordinates. Do not paste the entire file into the
conversation merely to find one node.

Useful targeted reads:

```sh
# Board headings
rg -n '^## @canvas' file.canvas.md

# Node/edge list-item starts
rg -n '^\s+- id:' file.canvas.md

# One node and the lines belonging to it (adjust line count as needed)
rg -n -A 12 '^\s+- id:\s*n-target\s*$' file.canvas.md

# Existing edges mentioning a node
rg -n '(from|to):\s*n-target\s*$' file.canvas.md

# Nearby coordinates after choosing a neighborhood
rg -n -A 6 '^\s+- id:\s*(n-one|n-two)\s*$' file.canvas.md
```

If a node item is longer than the initial window, extend the window. Stop at
the next list item at the same indentation. Read the complete YAML block only
when the task genuinely requires global layout or global referential analysis.

## 2. Create a baseline before editing

For every edit to an existing file, first copy it somewhere temporary:

```sh
cp file.canvas.md /tmp/arg0-canvas-before.canvas.md
```

Use a unique temporary name when editing several files. The validator never
writes the target or baseline. Delete temporary copies when the task is done.

## 3. Add a node

1. Choose coordinates using `layout.md`.
2. Choose a fresh unique id. Check it does not already appear in the file.
3. Insert one list item under `nodes:` at the same indentation as its
   siblings, normally immediately before `edges:` or after the related node.

Example shape of the inserted item:

```yaml
    - id: n-followup
      type: sticky
      x: 480
      y: 120
      width: 200
      height: 200
      text: "Follow up"
      color: yellow
```

Do not rewrite neighboring items. If `nodes:` is currently an empty flow list
(`nodes: []`), expand only that list into block form; do not reformat the rest
of the board.

## 4. Connect nodes

Add one list item under `edges:`:

```yaml
    - id: e-followup
      from: n-source
      to: n-followup
      style: elbow
```

Use the exact existing node ids. Copy them from the file; do not type them
from memory. If either endpoint is absent, the renderer drops the edge.

When `edges:` is empty or absent, add only the smallest valid list structure
needed. Do not reorder existing edges.

## 5. Move one node

Change only the `x:` and/or `y:` lines of that node unless the user also asked
for resizing or restyling:

```yaml
    - id: n-source
      type: card
      x: 240        # changed
      y: 120        # changed only when needed
      width: 260
      height: 140
```

Do not normalize width/height or nearby nodes. Check whether the node is
`locked`, a container, a container member, or part of a logical `group` before
interpreting the request.

## 6. Delete a node

Delete exactly that node's YAML list item. In the same edit, handle every edge
whose `from` or `to` references the deleted id:

- delete the edge when it existed only for that node; or
- retarget it only when the user asked for a specific replacement.

If the node is a `group`/`frame` container, report what happened to its
members. Do not silently delete members unless explicitly asked.

## 7. Repair a broken reference

First determine which kind of reference is broken:

- `dangling-edge`: the endpoint node id is missing;
- `missing-attachment`: `src`, `file`, or `project` does not exist relative to
  the canvas directory;
- `dangling-parent`: the parent container id is missing.

For an edge, correct the endpoint only when the intended node is clear. If it
is not clear, report alternatives instead of guessing.

For a local file/image/project path, remember that relative paths resolve
beside the `.canvas.md` file. Prefer a minimal corrected relative path. Do not
delete a missing reference merely because the asset is absent; it may be
generated later or exist on another machine.

## 8. Preserve unknown and provenance fields

Fields not listed in `format.md` are still part of the user's file. Preserve:

- `map`, `platform`, `cap`, and generated-map provenance;
- `group`, `parent`, `locked`, `hidden`;
- future fields unknown to this skill;
- comments and key order whenever the edit does not directly concern them.

Never clean up, sort, reindent, quote-normalize, or key-reorder unrelated YAML.

## 9. YAML details that commonly break edits

- Keep list-item indentation exactly consistent with siblings.
- Quote strings containing `:`, `#`, leading/trailing whitespace, or YAML
  boolean-like words when they are meant to be text.
- Keep multiline text in the same YAML style already used nearby. Do not
  convert block scalars to inline strings for cosmetic reasons.
- `true`/`false`, numbers, and null-like strings have YAML types. Do not quote
  numeric coordinates.
- Do not use tabs for YAML indentation.

## 10. Validate the final file

From the skill directory:

```sh
node scripts/canvas-validate.mjs \
  --baseline /tmp/arg0-canvas-before.canvas.md \
  file.canvas.md
```

For a newly created file:

```sh
node scripts/canvas-validate.mjs --new file.canvas.md
```

For machine-readable output add `--json`.

Interpretation:

- fix every error before finishing when the task is within your control;
- warnings may be inherited or intentional, but must be reported;
- `unknown-field-lost` means the edit caused data loss — restore the field;
- baseline `metadataChanged` should only contain intentional changes;
- missing attachments are warnings and must not be removed silently.

If validation reports unrelated pre-existing problems, do not repair them
unless asked. Report them separately from the changes you made.

## 11. When not to edit directly

- `.appmap.md` files are generated artifacts. Prefer regeneration through the
  owning appmap workflow unless the user explicitly requested a repair.
- If the requested change needs a new schema field or changed renderer
  behavior, do not invent it in the file. Report a format proposal instead.
- If the task is to redesign CanvasView or improve the application's rendering,
  edit application code in a development task, not the user's canvas file.

## 12. Operational cleanup

- Remove temporary baseline copies when done.
- Do not leave helper scripts, screenshots, or scan output in the workspace
  unless they are part of the requested deliverable.
- The validator is read-only. If any tool proposes rewriting the whole canvas,
  stop and use a text edit instead.
