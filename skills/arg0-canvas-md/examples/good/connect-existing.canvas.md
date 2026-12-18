---
title: "Good — Connect Existing"
type: "canvas"
---

# Good — Connect Existing

## @canvas main

```yaml
canvas:
  background: dots
  nodes:
    - id: n-api
      type: card
      x: 96
      y: 72
      width: 240
      height: 120
      title: "API"
      text: "Receives the request"
    - id: n-cache
      type: card
      x: 432
      y: 48
      width: 240
      height: 120
      title: "Cache"
      text: "Fast path"
    - id: n-db
      type: cylinder
      x: 456
      y: 240
      width: 192
      height: 96
      text: "Database"
      fill: "#d1fae5"
  edges:
    - id: e-api-cache
      from: n-api
      to: n-cache
      label: "check"
      style: elbow
    - id: e-api-db
      from: n-api
      to: n-db
      label: "miss"
      style: elbow
```
