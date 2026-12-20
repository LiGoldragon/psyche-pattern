---
module: intent:design:2.4.0
role: Design
---

### Design

```mermaid
flowchart TB
    h["the living's words: his alone, where a thread relays them"] --> d["design"]
    s["the handover a thread is started with"] -- "what it leaves open" --> d
    d -- "represents them, in the module that holds the concept or a new one" --> r["representations"]
    d -- "answers in chat" --> p["response"]
    p -- "the living comments" --> h
    d -- "he says distill it: one notice" --> n["direction"]
    d -- "what is off its topic" --> n
```

### Response

```mermaid
kanban
  chat[In chat]
    c1[the answer to a question he asked, in a line]
    c2[the paths made or changed this turn, each on its own line]
  file[In the file alone]
    f1[what a representation holds]
    f2[what was found, done or sent]
```
