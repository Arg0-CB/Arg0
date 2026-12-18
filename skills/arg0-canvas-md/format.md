# `.canvas.md` format reference

This document describes the existing Arg0 format. It is not a proposal for a
new schema. When implementation behavior and older prose disagree, the desktop
parser is the authority for what the app accepts, and this skill's authoring
contract is the authority for what an agent should write.

## Using this reference

This file can be given to an agent as the portable format specification. Save
well-formed output as `*.canvas.md` inside an Arg0 workspace to open it as a
whiteboard. For operational editing rules, also use `editing.md` and
`layout.md`; format knowledge alone does not make whole-file regeneration safe.

## 1. File detection and structure

- Canvas files use the `.canvas.md` extension. Generated app-screen maps use
  `.appmap.md` and the same board grammar.
- Frontmatter is conventional YAML frontmatter. Author `type: "canvas"` for
  whiteboards and `type: "appmap"` for generated maps. The desktop file-type
  check itself is extension-based, but omitting the type makes intent unclear
  and triggers a validator warning.
- A board starts at a level-two heading:

  ```markdown
  ## @canvas main
  ```

- The board body is a fenced block using ```` ```yaml ``, ```` ```yml ``, or a
  bare ```` ``` ```` fence.
- The YAML may either have a `canvas:` root mapping or be a bare mapping with
  top-level `nodes:` and `edges:`.
- A file may contain multiple boards. Free Markdown outside board YAML is not
  canvas data and is ignored by the canvas parser.
- `canvas.background` may be `dots`, `grid`, or `none`; invalid or missing
  values fall back to `dots`.
- `canvas.defaults` may contain per-type default node styling. Do not copy
  those values onto every node.

Minimal skeleton:

```yaml
canvas:
  background: dots
  nodes: []
  edges: []
```

## 2. Parser acceptance vs authoring contract

The parser is deliberately tolerant. Tolerance is for reading existing files,
not permission to write incomplete files.

| Field | Parser behavior when absent | Authoring contract |
|---|---|---|
| node `id` | generates an in-memory id | required |
| node `type` | defaults to `card` | required |
| node `x` / `y` | defaults to `0` | required |
| node `width` / `height` | type-dependent fallback | optional, but write explicit sizes when layout matters |
| edge `id` | generates an in-memory id | required |
| edge `from` / `to` | edge is dropped when either is absent | required |

The validator enforces the authoring contract even when the parser would
accept a shorter file.

## 3. Ids

- Node and edge ids are YAML strings. They must be unique within their board.
- Desktop-generated ids normally look like `n-<8 uuid chars>` and
  `e-<8 uuid chars>`, but existing descriptive ids such as `card-1` or
  `edge-1` are legal. Do not rewrite them.
- Recommended portable id characters are letters, digits, hyphen, and
  underscore, starting with a letter. Other YAML strings parse but receive a
  validator warning.
- Never renumber existing ids to make them look cleaner. Never reuse a deleted
  id in the same editing operation; edges or external notes may still refer to
  it.

## 4. Node types

Desktop-native types:

- Content: `card`, `sticky`, `text`, `image`, `file`, `link`
- Shapes: `rect`, `pill`, `ellipse`, `diamond`, `parallelogram`,
  `parallelogram-left`, `trapezoid`, `triangle`, `hexagon`, `cylinder`,
  `actor`, `annotation`, `bracket`, `cloud`, `star`
- Connective/freehand node forms: `line`, `ink`
- Containers: `frame`, `group`
- Desktop-rich embedded content: `web`, `comment`, `html`

Portability note: `web`, `comment`, and `html` are desktop-native rich types.
Other Arg0 surfaces may degrade them to simpler cards/links or may not provide
their interactive behavior. Use the simpler portable types when the file is
intended for the lowest common denominator.

### Type aliases

The parser folds these aliases. Write canonical types in new or edited files;
alias use is a validator warning.

| Alias | Canonical type |
|---|---|
| `note`, `memo`, `postit`, `sticky-note`, `stickynote` | `sticky` |
| `box`, `rectangle`, `square`, `shape` | `rect` |
| `circle`, `oval` | `ellipse` |
| `img`, `photo`, `picture` | `image` |
| `url`, `website` | `link` |
| `txt`, `label` | `text` |

An unrecognized type is not rejected; it falls back to `card`. The validator
warns because this is rarely intentional.

## 5. Node geometry and containment

- `x` and `y` are absolute canvas coordinates in pixels, origin at the canvas
  plane's top-left conceptual origin. They are not viewport-relative.
- `width` and `height` are positive pixel dimensions when present.
- Parser fallback sizes are exactly:
  - `sticky`: `200 × 200`
  - `text`: `160 × 32`
  - every other node type: `260 × 140`
- A node with `parent` still stores absolute `x`/`y` coordinates. `parent`
  means container membership: moving the container moves its members.
- Valid visual containers are `group` and `frame` nodes. The desktop evaluates
  membership by the member center point. When authoring a `parent`, ensure the
  member's center lies inside the container bounds.
- `group` is different from `parent`: `group` is a logical selection/movement
  id shared by nodes; it does not imply containment.
- `rotation` is any numeric angle in degrees. The parser normalizes it into
  the `0..360` range; it is not limited to quarter turns.
- `opacity` is clamped to `0..1`.
- `hidden` removes a node from normal rendering/selection behavior. `locked`
  prevents normal selection/move/resize/edit interactions. Preserve both.

## 6. Node content and style fields

Canonical optional fields include:

| Field | Meaning |
|---|---|
| `title` | card/group/frame header text |
| `text` | body text, label, comment-thread text, or HTML source depending on type |
| `color` | sticky palette name or CSS-ish color string used by the renderer |
| `fill` | shape fill |
| `stroke` | border/stroke color |
| `strokeWidth` | stroke width number |
| `radius` | corner radius |
| `deco` | shape decoration: `fill`, `border`, `dashed`, `outline`, `rough` |
| `fontSize` | text size in px |
| `textColor` | body/label color |
| `titleColor` | card title-strip color |
| `textAlign` | `left`, `center`, or `right` |
| `fontWeight` | numeric font weight |

Sticky palette names currently include `yellow`, `pink`, `green`, `blue`,
`purple`, and `gray`. Do not rewrite an existing palette name or color merely
to normalize style.

## 7. Media, file, link, and web fields

| Field | Meaning |
|---|---|
| `src` | image/media source: URL, data URI, absolute path, or relative path |
| `file` | target file for a `file` node |
| `url` | external URL for `link`, or page URL for `web` |
| `project` | project directory declaration for a `web` node |
| `serve` | web serving mode: `dev`, `static`, `native`, or `auto` |
| `cmd` | explicit serve command for a `web` project |
| `map` | generated-map provenance tag |
| `platform` | generated-map platform label |
| `cap` | capture-condition override/reference metadata |
| `els`, `views` | legacy capture payloads; preserve but do not author casually |

Relative `src`, `file`, and project-directory references are resolved relative
to the directory containing the `.canvas.md` file, not relative to the agent's
current working directory or the workspace root. References beginning with
`http`, `data:`, `file://`, or `/` are already absolute/remote forms.

Missing local references are warnings, never a reason to delete the reference.
The file may intentionally point at an asset that is generated later.

## 8. Frame children, lines, and ink

`frame` and `group` nodes may carry `children` using the design-frame child
subset. Child coordinates are frame-local. Child types are `rect`, `ellipse`,
`text`, `image`, `button`, `input`, and `line`, with child-specific fields such
as `fill`, `stroke`, `strokeWidth`, `radius`, `opacity`, `text`,
`placeholder`, `fontSize`, `fontWeight`, `color`, `align`, and `src`.

`clip: false` disables frame clipping; clipping is otherwise the default.

`line` nodes may carry `points` as two endpoints (`"x1,y1 x2,y2"`) relative to
the line node's bounding box, plus endpoint glyphs. Without `points`, a line
renders as a horizontal rule at mid-height.

`ink` nodes carry freehand `points` as `"x,y x,y …"` in node-relative
coordinates. Optional `pressures` is a comma-separated `0..1` series matching
point order.

Node and edge endpoint glyph vocabulary is:

```text
none | arrow | open-arrow | circle | diamond | square | bar | crow
```

## 9. Edges

Authoring-required fields:

```yaml
- id: e-example
  from: n-source
  to: n-target
```

Optional canonical fields:

| Field | Meaning |
|---|---|
| `label` | connector caption |
| `style` | `solid`, `dashed`, `elbow`, or `straight` |
| `arrow` | target arrowhead; default true |
| `arrowStart` | source arrowhead; default false |
| `fromSide`, `toSide` | `top`, `right`, `bottom`, `left`; automatic when omitted |
| `fromAnchorX`, `fromAnchorY`, `toAnchorX`, `toAnchorY` | normalized border attachment coordinates, clamped `0..1` |
| `color` | connector color |
| `fromEndpoint`, `toEndpoint` | endpoint glyph vocabulary above |
| `labelBackground` | whether the label has a background |
| `labelPos` | label position along connector, `0..1`, default `0.5` |

Edges whose `from` or `to` references a missing node are dropped from the
rendered board and produce parser/validator errors. When deleting a node,
delete or intentionally retarget its incident edges in the same minimal edit.

### Edge aliases

The parser accepts `source`, `target`, `fromNode`, `toNode`, `start`, `end`,
`sourceSide`, `targetSide`, and label aliases `text`, `name`, `title`. Write
canonical field names in authored output.

## 10. Field aliases on nodes

The parser accepts these aliases:

| Alias | Canonical field |
|---|---|
| `left`, `top` | `x`, `y` |
| `w`, `h` | `width`, `height` |
| `name`, `heading`, `label` | `title` |
| `content`, `body`, `description` | `text` |
| `image`, `href` | `src` |

Aliases are compatibility input, not canonical output. The validator warns.

## 11. Unknown fields

Unknown fields are not a validation error. They may be scanner provenance,
experimental metadata, or fields understood by another surface.

However, the parsed in-memory model and the serializer preserve only known
keys. Therefore:

- unknown fields survive direct YAML text edits;
- unknown fields are lost by parse → regenerate/serialize round trips;
- a baseline validation failure (`unknown-field-lost`) means data loss and is
  an error.

Never strip unknown fields because they look unused. Never move them onto
another node. Preserve key order and indentation where practical.


## 12. Complete example

````markdown
---
title: "Onboarding Flow"
type: "canvas"
---

# Onboarding Flow

## @canvas main

```yaml
canvas:
  background: dots
  nodes:
    - id: n-signup
      type: pill
      x: 72
      y: 132
      width: 160
      height: 64
      text: "Sign up"
      fill: "#dbeafe"
    - id: n-verify
      type: diamond
      x: 336
      y: 120
      width: 180
      height: 100
      text: "Email verified?"
      fill: "#fef3c7"
    - id: n-dashboard
      type: rect
      x: 612
      y: 120
      width: 220
      height: 120
      title: "Dashboard"
      radius: 8
      fill: "#d1fae5"
  edges:
    - id: e-signup-verify
      from: n-signup
      to: n-verify
    - id: e-verify-dashboard
      from: n-verify
      to: n-dashboard
      label: "yes"
      style: elbow
```
````

## 13. What is not defined here

- There is no format-level grid invariant. Snap values are interaction
  behavior described in `layout.md`.
- There is no automatic group padding constant. Container bounds are exactly
  the container node's width and height.
- There is no general renderer prohibition on overlapping nodes. Overlap is an
  authoring-quality rule enforced by the validator, not a file-format error.
- `.appmap.md` registry semantics outside the board grammar belong to the
  appmap tooling, not this skill.
