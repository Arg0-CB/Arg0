---
title: "Bad — Dangling Edge"
type: "canvas"
---

# Bad — Dangling Edge

## @canvas main

```yaml
canvas:
  nodes:
    - id: n-start
      type: card
      x: 72
      y: 72
      width: 240
      height: 120
      title: "Start"
    - id: n-end
      type: card
      x: 384
      y: 72
      width: 240
      height: 120
      title: "End"
  edges:
    - id: e-broken
      from: n-start
      to: n-missing
```
