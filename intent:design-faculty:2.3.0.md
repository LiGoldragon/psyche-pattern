---
module: intent:design-faculty:2.3.0
role: Design
dependencies: [vision:assistance-use:0]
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
  idea[Anything with a new concept]
    m1[held by a module so that module is edited]
    m2[new so it is represented]
    m3[new information is given first as an overview]
  question[A question]
    q1[answered as asked]
    q2[what is not known is a task to assistance before the answer]
  order[An order]
    r1[done]
    r2[what it shows was not understood is represented]
  fault[A fault of the thread]
    f1[the line that caused it is edited at once]
    f2[the concept in it is represented]
  off[Off its topic]
    o1[passed to direction]
  relay[Relayed by a thread]
    y1[the living's words alone are used]
```
