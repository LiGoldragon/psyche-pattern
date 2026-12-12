---
description: So that a question comes back answered.
dependencies: []
---

```mermaid
sequenceDiagram
    participant T as a thread that needs something found out
    participant A as assistance
    T->>A: Task, the question in a line
    Note over A: searches, weighs what it finds, writes one file
    A->>T: Done, the path of the file
```
