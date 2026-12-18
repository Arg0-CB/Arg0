---
title: "Bad — Missing Required Fields"
type: "canvas"
---

# Bad — Missing Required Fields

## @canvas main

```yaml
canvas:
  nodes:
    - id: n-incomplete
      type: card
      x: 72
      width: 240
      height: 120
      title: "No y coordinate"
  edges:
    - id: e-incomplete
      from: n-incomplete
```
