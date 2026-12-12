---
module: intent:living:0
description: How a thread knows his words from a thread's.
---

```mermaid
flowchart TB
    i["what reaches a thread"] -- "what it is started with" --> h["the handover of the thread before it"]
    i -- "a message shaped as a datom" --> t["another thread's"]
    i -- "anything else" --> l["the living, speaking to that thread himself"]
```
