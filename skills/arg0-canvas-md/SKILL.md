---
name: arg0-canvas-md
description: Read and edit Arg0 .canvas.md whiteboard files safely — ## @canvas YAML blocks, node/edge schema, layout coordinates, and surgical diff-based editing that never regenerates the board. Use when adding, moving, or connecting nodes in any *.canvas.md file.
---

<!-- arg0-official: arg0-canvas-md v1 -->

# Arg0 `.canvas.md` editing

A `.canvas.md` file is **layout data, not prose**. Most of its bytes are
coordinates and style metadata — treat it like a drawing, not a document.

## The minimal grammar

````markdown
---
title: "My Board"
type: "canvas"
---

# My Board

## @canvas main

```yaml
canvas:
  background: dots            # dots | grid | none
  nodes:
    - id: n-a1
      type: card              # required: id, type, x, y
      x: 80
      y: 120
      width: 260              # defaults exist: card/rect 260x140,
      height: 140             #   sticky 200x200, text 160x32
      title: "Step 1"         # card/group/frame header
      text: "body text"
      fill: "#dbeafe"
    - id: n-b2
      type: sticky
      x: 480
      y: 120
      text: "Step 2"
      color: yellow           # sticky palette name or #hex
  edges:
    - id: e-1
      from: n-a1              # must reference existing node ids —
      to: n-b2                #   dangling edges are dropped
      label: "next"
      style: elbow            # solid | dashed | elbow | straight
```
````

- One file = one document. Each `## @canvas <name>` heading opens a board whose
  body is a ```` ```yaml ```` fenced block with a `canvas:` root (bare
  `nodes:`/`edges:` also parses). Free markdown around blocks is ignored.
- **Node required fields:** `id`, `type`, `x`, `y`. Everything else is optional
  (`title`, `text`, `color`, `fill`, `stroke`, `radius`, `locked`, `group`,
  `parent`, `src`, `file`, `url`, `points`, …). Types include `card`, `sticky`,
  `text`, `rect`, `pill`, `ellipse`, `diamond`, `image`, `file`, `link`,
  `frame`, `group`, `ink`, `web` and more — keep whatever the file uses.
- **Edge required fields:** `id`, `from`, `to`. Optional `label`, `style`,
  `arrow`, `arrowStart`, `fromSide`/`toSide`, `color`, `labelPos`.
- `defaults:` under `canvas:` sets board-wide node/edge styling — don't repeat
  it per node.

## Reading — never slurp the whole file

Boards grow to thousands of lines of coordinate noise. Read selectively:

1. **List boards:** grep for `^## @canvas` headings only.
2. **List nodes:** grep `^\s+- id:` (or `type:`) to get ids + types, not bodies.
3. **Read one node:** find its `- id: <target>` line and read only that list
   item (up to the next `- id:` at the same indent).
4. **Locate a region:** grep the `x:`/`y:` values of neighboring nodes instead
   of loading every coordinate.

Only open the full YAML block when you genuinely need the whole layout — and
never copy the whole file into a reply.

## Editing — surgical diffs only

- **Add a node:** append one `- id:` list item under `nodes:` at the same
  indent. Give it a fresh unique id (`n-xxxx`, `e-xxxx` for edges — check it's
  not already in the file; never reuse or renumber existing ids).
- **Move a node:** change only its `x:`/`y:` values.
- **Connect:** add one `- id:` edge under `edges:`; `from`/`to` must be real
  node ids or the edge is silently dropped.
- **Coordinates:** YOU choose them. Read neighboring nodes' `x:`/`y:`/width and
  place the new node continuing the pattern — typical rhythm is a loose grid
  (multiples of ~40px) with 60–100px gaps. Never overlap boxes; never shift
  other nodes to make room unless asked.
- **Remove:** delete exactly that list item — plus edges that reference it
  (they'd dangle anyway, but leaving them is untidy).

## Editing rules — do not break the file

- **Unknown fields are legal and must be preserved.** The app's parser keeps
  only known keys — if you regenerate the YAML from a parsed model, fields you
  didn't know about (`map:`, `platform:`, `cap:`, future keys) are destroyed.
  Edit the YAML *text*, only the lines you're changing.
- Never reformat the file: no re-indent, no re-sorting nodes, no comment
  cleanup, no key reordering. A byte-level minimal diff is correct; a prettier
  file is not.
- Don't touch `map:`/`platform:`/`cap:` on generated nodes — they're scanner
  provenance, not content.
- `.appmap.md` files share this grammar but are *generated artifacts* — don't
  hand-edit them; edit the `.canvas.md`.
- Keep frontmatter (`type: canvas`) and the `## @canvas` headings intact —
  they're how the file is detected.
- Node `text:`/`title:` is content; every other field is layout metadata. When
  asked to "change the text", change `text:` — not `x`, `width`, or `color`.

## Good vs. bad

**Good** — one new node appended, matching the file's spacing:
```yaml
    - id: n-7f3a
      type: sticky
      x: 480
      y: 120
      text: "Follow up with design"
      color: yellow
```

**Bad** — regenerated board: every node re-emitted in "cleaner" order,
custom fields gone, ids reassigned to `n1`, `n2`, `n3`…

**Good** — connect two existing nodes:
```yaml
    - id: e-2
      from: n-a1
      to: n-7f3a
      style: elbow
```

**Bad** — edge to `to: signup` when the node id is `n-a1` (edge silently
dropped), or an edge with no `id:`.

**Good** — moving a node:
```yaml
    - id: n-a1
      type: card
      x: 240        # was 80 — only this line changed
      y: 120
      width: 260
      height: 140
      title: "Step 1"
```

**Bad** — "fixing" the layout: shifting all nodes onto a strict grid,
deleting `locked:`/`group:` fields that seemed decorative, or rewriting
`color: yellow` into a hex code.
