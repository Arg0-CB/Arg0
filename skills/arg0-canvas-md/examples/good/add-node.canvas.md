---
title: "Good — Added Node"
type: "canvas"
---

# Good — Added Node

## @canvas main

```yaml
canvas:
  background: dots
  nodes:
    - id: n-start
      type: pill
      x: 72
      y: 120
      width: 180
      height: 72
      text: "Start"
      fill: "#dbeafe"
    - id: n-decision
      type: diamond
      x: 300
      y: 108
      width: 180
      height: 96
      text: "Ready?"
      fill: "#fef3c7"
    - id: n-followup
      type: sticky
      x: 528
      y: 120
      width: 200
      height: 200
      text: "Follow up"
      color: yellow
  edges:
    - id: e-start-decision
      from: n-start
      to: n-decision
      style: elbow
    - id: e-decision-followup
      from: n-decision
      to: n-followup
      label: "yes"
      style: elbow
```
