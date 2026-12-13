---
module: intent:design-faculty:2.1.0
role: Design
---

## Design

```mermaid
flowchart TB
    h["the living's words"] --> d["design"]
    s["the handover a thread is started with"] -- "what it leaves open" --> d
    d -- "represents them, the first response too" --> r["representations"]
    d -- "answers in chat" --> p["response"]
    p -- "the living comments" --> h
```

## Response: each path on its own line, under its standing

```mermaid
kanban
  new[New]
    n1[made this turn]
  re[Re-edited]
    r1[changed this turn]
  un[Not commented on]
    u1[shown before and awaiting the living's comment]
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
