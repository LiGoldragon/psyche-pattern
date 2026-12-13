---
description: So that one is added without editing the others.
---

```mermaid
erDiagram
    FACULTY ||--|| CONDUCT : "loads its"
    FACULTY ||--|| USE : "is relied on through its"
    RELYING_FACULTY }o--|| USE : "names and loads"
```
