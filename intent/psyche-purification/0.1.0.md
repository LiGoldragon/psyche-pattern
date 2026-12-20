---
module: intent:psyche-purification:0
role: Design
description: What his word on a representation decides.
---

```mermaid
stateDiagram-v2
    [*] --> Read
    Read --> Distilled: he says to distill it, or a part of it
    Read --> Changed: he amends it, or where it goes
    Changed --> Read: he reads it again
    Read --> Kept: he says nothing of it
    Read --> Removed: he refuses it
    Distilled --> [*]
    Removed --> [*]
```

```mermaid
flowchart TB
    d["design has it distilled"] -- "all of it" --> l["as the module named at its head"]
    d -- "a part of it" --> p["its notice names the part, and the faculty that distills it takes it from the file"]
```

```mermaid
flowchart TB
    g["it stays in its file"] -- "he says nothing of it" --> k["named in the handover as not commented on"]
```
