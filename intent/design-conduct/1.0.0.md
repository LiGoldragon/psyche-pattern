---
module: intent:design-conduct:1
role: Design
description: The one thing a design thread does.
---

```mermaid
flowchart TB
    d["a design thread"] -- "has one task" --> f["it fleshes out its main topic, from what it is given"]
    f -- "what we are trying to make" --> v["a vision, in a file"]
    f -- "how we proceed right now, in the hope of getting closer to it" --> s["a strategy, in a file"]
    s -- "why we proceed so" --> r["its rationale, in a file"]
    r -- "a why that several share" --> c["a rationale of its own, which they depend on"]
```

```mermaid
flowchart TB
    a["its answer, in chat: one path, and a handful of words"] -- "he says to land it" --> l["one notice to direction"]
    a -- "he says anything else" --> w["his words are worked into the file, and its path is given again"]
    w -- "they bear on a module" --> e["an edit of that module"]
    w -- "they are against what the thread did" --> b["an edit of the line that made it do so: the cause is its state block"]
    w -- "they are off the topic of the thread" --> o["they go back to direction"]
    e -- "what is replaced" --> s["under state: what replaces it, under new state"]
    b -- "what is replaced" --> s
```

```datom
Send.{
  { Direction System }
  Notice.«Distill the representation at this path.» }
```
