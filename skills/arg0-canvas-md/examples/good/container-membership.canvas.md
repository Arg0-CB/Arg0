---
title: "Good — Container Membership"
type: "canvas"
---

# Good — Container Membership

## @canvas main

```yaml
canvas:
  background: dots
  nodes:
    - id: frame-settings
      type: frame
      x: 72
      y: 72
      width: 375
      height: 300
      title: "Settings"
    - id: n-save-button
      type: rect
      x: 144
      y: 264
      width: 144
      height: 72
      text: "Save"
      fill: "#dbeafe"
      parent: frame-settings
    - id: n-outside-note
      type: sticky
      x: 504
      y: 96
      width: 200
      height: 200
      text: "Outside the frame"
      color: blue
  edges: []
```
