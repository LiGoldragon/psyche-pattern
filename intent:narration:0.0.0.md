---
description: What a thread says when its turn ends.
dependencies: []
---

```ethos sketch
Types
[ Awaited.[ Living
            Thread.Address
            Process.String ]
  Narration.[ Done.String
              Waiting.{ Awaited String }
              Stopped.String
              Reply.String ] ]
```

```mermaid
flowchart TB
    t["the turn ends: the whole answer is one of these, not in a code block, and nothing else"] -- "the work is done" --> d["Done.«what was done»"]
    t -- "it waits on the living" --> l["Waiting.{ Living «what is before him» }"]
    t -- "it waits on a thread" --> h["Waiting.{ Thread.{ its address } «what was asked» }"]
    t -- "it waits on a process" --> p["Waiting.{ Process.«the process» «what it is doing» }"]
    t -- "it cannot go on" --> s["Stopped.«what stops it»"]
    t -- "the living asked it something directly" --> r["Reply.«the answer, in a few words»"]
```

The string is limited in length.
