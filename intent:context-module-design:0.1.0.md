---
module: intent:context-module-design:0.1.0
role: Design
---

## An existing module

```mermaid
sequenceDiagram
    participant D as design
    participant A as assistance
    participant L as the living
    D->>A: Task, copy the current module
    A->>D: Done, the path of the copy
    Note over D: edits the copy
    D->>L: the path of the whole module as it would stand
```
