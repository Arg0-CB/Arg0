---
title: "Bad — Aliases and Unknown Type"
type: "canvas"
---

# Bad — Aliases and Unknown Type

## @canvas main

```yaml
canvas:
  nodes:
    - id: n-alias
      type: note
      left: 72
      top: 72
      width: 200
      height: 200
      content: "Alias input parses, but is not canonical output"
    - id: n-unknown
      type: widget
      x: 360
      y: 72
      width: 240
      height: 120
      title: "Unknown type falls back to card"
  edges: []
```
