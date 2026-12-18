---
title: "Good — Move One Node"
type: "canvas"
---

# Good — Move One Node

## @canvas main

```yaml
canvas:
  background: dots
  nodes:
    - id: n-input
      type: card
      x: 72
      y: 120
      width: 240
      height: 120
      title: "Input"
      text: "User writes a note"
    - id: n-review
      type: card
      x: 384
      y: 120
      width: 240
      height: 120
      title: "Review"
      text: "Only this node was moved onto the row rhythm"
    - id: n-archive
      type: rect
      x: 696
      y: 132
      width: 180
      height: 96
      text: "Archive"
      fill: "#e5e7eb"
  edges:
    - id: e-input-review
      from: n-input
      to: n-review
      style: elbow
    - id: e-review-archive
      from: n-review
      to: n-archive
      style: elbow
```
