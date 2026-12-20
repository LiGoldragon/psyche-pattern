---
module: vision:exchange:0.1.0
role: Exchange, Design
description: Fast, where design is deep.
---

```ethos sketch
Types
[ Domain.Name
  Exchange.Domain
  Design.{ Domain Option<Exchange> } ]
```

### A thread asks

```mermaid
sequenceDiagram
    participant O as a thread with a question
    participant X as Exchange
    participant T as the design thread's transcripts
    participant D as the design thread
    O->>X: the question
    alt Exchange knows
        X-->>O: the answer
    else it was said before
        X->>T: searches
        T-->>X: what was said
        X-->>O: the answer
    else it was never asked
        X->>D: poses the question
        D-->>X: the answer
        X-->>O: the answer
    end
```

### The living thinks aloud

```mermaid
sequenceDiagram
    participant L as the living
    participant X as Exchange
    participant D as the design thread
    loop quick back and forth
        L->>X: a thought
        X-->>L: an answer
    end
    X->>D: the idea, once there is enough of it
```
