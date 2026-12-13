---
module: vision:assistance-use:0.1.0
description: So that a question comes back answered.
dependencies: []
---

```mermaid
sequenceDiagram
    participant Q as whoever asks
    participant T as a thread that does not know the answer
    participant A as assistance
    Q->>T: a question
    T->>A: Task, the question in a line
    Note over A: searches, weighs what it finds, writes one file
    A->>T: Done, the path of the file
    T->>Q: the answer, from the file
```
