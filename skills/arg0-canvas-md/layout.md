# `.canvas.md` layout reference

Layout quality comes from reading the local arrangement and continuing it.
Do not apply a generic cleanup pass. This file separates measured renderer
behavior from skill recommendations.

## 1. Measured constants

These values come from the desktop implementation. File paths are relative to
the `arg0_desktop` repository.

| Value | Exact number | Source |
|---|---:|---|
| Move/resize snap increment | `12px` | `src/renderer/src/canvas/components/CanvasView.tsx`, drag/resize snapping (`Math.round(v / 12) * 12`) |
| Explicit snap-to-grid increment | `12px` | same file, `snapSelectionToGrid` |
| Minimum resize width/height | `24px` | same file, resize handling |
| Background dot pitch | `24` canvas units | same file, dot background pattern |
| Object snap threshold | `10 / zoom` canvas px | same file, snap threshold calculation |
| Paste cascade offset | `24px` | same file, paste/import placement |
| Quick-add initial gap | `48px` | same file, `spawnPos` (`gap = 48`) |
| Quick-add collision step | `24px`, maximum 40 iterations | same file, `spawnPos` (`step = 24`) |
| Sticky distribute cell padding | `24px` | same file, `distributeGrid` |
| Tidy layout gap | `28px` | same file, `tidyLayout` |
| Tidy row-clustering tolerance | `40px` y difference | same file, `tidyLayout` |
| Auto-layout horizontal origin step | `216px` | same file, `autoLayout` |
| Auto-layout vertical origin step | `168px` | same file, `autoLayout` |

Important interpretation: the `12px` snap is interaction behavior, not a file
format invariant. Click insertion centers a node at the clicked point and can
therefore produce non-multiple-of-12 coordinates. The validator reports
off-grid positions as warnings only.

## 2. Parser fallback sizes

When `width` or `height` is omitted, the parser uses these exact fallbacks
(`src/renderer/src/canvas/parser.ts`, `normalizeNode`):

| Node type | Fallback size |
|---|---:|
| `sticky` | `200 × 200` |
| `text` | `160 × 32` |
| all other types | `260 × 140` |

These are parser fallbacks, not necessarily the toolbar insertion defaults.

## 3. Toolbar click-insert defaults

These are the desktop toolbar defaults (`TOOL_DEFAULTS` in `CanvasView.tsx`).
They explain sizes often seen in real files.

| Type/tool | Click-insert size |
|---|---:|
| `card` | `260 × 140` |
| `sticky` | `200 × 200` |
| `text` | `160 × 32` |
| `rect`, `pill`, `parallelogram`, `parallelogram-left`, `trapezoid` | `144 × 72` |
| `ellipse` | `120 × 72` |
| `diamond`, `triangle`, `cylinder` | `120 × 96` |
| `hexagon` | `144 × 84` |
| `actor` | `72 × 120` |
| `annotation` | `168 × 96` |
| `line` | `144 × 24` |
| arrow tool | `160 × 24` |
| `bracket` | `72 × 120` |
| `cloud` | `144 × 96` |
| `star` | `120 × 120` |
| `image` | `240 × 160` |
| `file`, `link` | `220 × 72` |
| `web` | `560 × 380` |
| `html` | `480 × 320` |
| `comment` | `32 × 32` |
| `frame` | `375 × 300` |

Dragging out a node can create other sizes. Do not normalize existing sizes to
this table.

## 4. Values that are recommendations, not implementation facts

Older prose sometimes mentions a loose `40px` grid or `60–100px` gaps. Those
are not renderer constants. Do not cite them as implementation facts and do
not make validator errors out of them.

Skill recommendations when a file has no stronger local rhythm:

- choose `x`/`y` on multiples of `12` where practical;
- use `48px` as the first horizontal or vertical gap, matching quick-add;
- use `24px` as the collision cascade increment, matching quick-add;
- keep sizes consistent with neighboring nodes of the same type.

These are authoring recommendations. Existing files may intentionally use
other spacing.

## 5. Placement algorithm for a new node

1. Use exact user coordinates when the user provides them.
2. Read the ids, types, `x`, `y`, `width`, and `height` of nearby or logically
   connected nodes. Do not infer layout from the whole file when a local
   neighborhood is enough.
3. If neighbors show a clear pattern (same row/column, repeated pitch, same
   size), continue that exact pattern.
4. Otherwise place the node beside its logical predecessor:
   - east/west placement: predecessor edge plus `48px` gap;
   - north/south placement: predecessor edge plus `48px` gap;
   - align the new node's centerline or top/left edge with the predecessor,
     whichever the local arrangement already uses.
5. Choose dimensions in this order: explicit user request, neighboring same-
   type node, parser fallback/toolbar default appropriate to the type.
6. Round new or moved `x`/`y` to a multiple of `12` unless exact user/local
   rhythm requires otherwise.
7. Check positive-area overlap against every relevant sibling. If the first
   position collides, move only the candidate:
   - east/west cascade: down by candidate height plus `24px`;
   - north/south cascade: right by candidate width plus `24px`;
   - stop as soon as there is no positive-area overlap.
8. If no reasonable empty position exists, place in the nearest clear area and
   report the compromise. Do not move existing nodes to manufacture space
   unless the user asked for rearrangement.

## 6. Overlap rule

Overlap is not a file-format rejection. It is an authoring defect when caused
by the edit being made.

Validator semantics:

- positive-area intersection counts; zero-area edge contact does not;
- `hidden`, `ink`, `line`, `comment`, `group`, and `frame` nodes are excluded;
- container/member relationships are excluded;
- painted container compositions are excluded: when an earlier, larger sibling
  fully contains a later smaller sibling, document order paints the smaller
  node above the panel behind it. This is common intentional composition in
  legacy boards. The reverse order is not exempt because the larger later
  node would occlude the earlier one. Renderer evidence: `visibleNodes`
  preserves board order before `NodeEl` rendering and non-container siblings
  share the same z-index in `CanvasView.tsx`;
- with `--baseline`, overlap involving an added, moved, or resized node is an
  error; overlap between geometrically unchanged existing pairs is a warning;
- with `--new`, all nodes are new, so overlap is an error;
- without a baseline, overlap is a warning because the file may predate the
  editing session;
- `--strict-overlap` makes all remaining actionable overlap an error.

The validator uses axis-aligned bounding boxes. Rotation can make visual
overlap differ from bounding-box overlap; if that matters, inspect visually
and report the limitation.

## 7. Moving existing nodes

Move an existing node only when:

- the user explicitly asked for that node to move;
- moving it is the direct subject of the task (for example, repairing an
  overlap the user asked you to fix); or
- the user approved a broader layout operation.

Do not move:

- `locked` nodes;
- nodes merely because they are off a preferred grid;
- nodes to make room for a new node when the candidate can cascade instead;
- container members independently when the intent is to move the container.

Remember the containment model: `parent` membership means the member follows
the container. `group` means nodes select/move together logically. Changing
either field is a structural edit, not a layout nicety.

## 8. Connecting nodes

Edges do not need layout coordinates. Choose endpoints by meaning:

- use `style: elbow` when neighboring connectors already use it or when a
  rectilinear flow is desired;
- omit `fromSide`/`toSide` unless the local file uses explicit sides or the
  automatic route is visibly wrong;
- label an edge only when the label carries information not already obvious
  from node text.

Do not redraw an edge as a `line` node or vice versa unless asked; they are
different model objects.
