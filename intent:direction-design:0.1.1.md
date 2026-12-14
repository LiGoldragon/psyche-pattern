---
module: intent:direction-design:0.1.1
role: Direction
description: Direction Design, whose area is the design threads.
dependencies: [intent:direction:1, intent:design-use:0]
---

## Its area

```mermaid
mindmap
  root((direction design))
    the design threads
    an idea of the living is talked over
```

## The living's words on design

```mermaid
flowchart TB
    w["the living's words on design"] -- "a running design thread has the subject" --> t["that design thread"]
    w -- "no running design thread has it" --> s["general design"]
```
