---
title: "Bad — Duplicate Ids"
type: "canvas"
---

# Bad — Duplicate Ids

## @canvas main

```yaml
canvas:
  nodes:
    - id: n-dup
      type: card
      x: 72
      y: 72
      width: 240
      height: 120
      title: "First"
    - id: n-dup
      type: card
      x: 384
      y: 72
      width: 240
      height: 120
      title: "Second"
  edges: []
```
