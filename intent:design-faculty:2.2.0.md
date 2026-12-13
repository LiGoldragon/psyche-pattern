---
module: intent:design-faculty:2.2.0
role: Design
---

## Design

```mermaid
flowchart TB
    h["the living's words"] --> d["design"]
    s["the handover a thread is started with"] -- "what it leaves open" --> d
    d -- "represents them, the first response too" --> r["representations"]
    d -- "answers in chat, in a few lines" --> p["response"]
    p -- "the living comments" --> h
```

## Response: the paths made or changed this turn, each on its own line

```mermaid
kanban
  new[New]
    n1[made this turn]
  re[Re-edited]
    r1[changed this turn]
```

## The living's words

```mermaid
kanban
  distill[Distill it]
    d1[one notice to direction]
  idea[An idea]
    m1[held by a module so that module is edited]
    m2[new so it is represented]
    m3[new information is given first as an overview]
  fault[A fault of the thread]
    f1[the line that caused it is edited at once]
  off[Off its topic]
    o1[passed to direction]
  relay[Relayed by a thread]
    y1[the living's words alone are used]
```
