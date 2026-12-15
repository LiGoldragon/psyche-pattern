---
module: vision:spiritual-context:0.1.0
role: Direction, Design
description: The kinds of context spirit produces.
---

```mermaid
mindmap
  root((spiritual context))
    Notion
      raw
      spoken
      unjudged
    Concept
      formed
      named
      weighed
    Vision
      whole
      clear
      wanted
    Intent
      guiding
      broad
      lasting
```

### Each step is his judgment

```mermaid
stateDiagram-v2
    direction LR
    [*] --> Notion
    Notion --> Concept
    Concept --> Vision
    Vision --> Intent
```
