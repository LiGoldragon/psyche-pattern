---
description: So that nothing piles up.
dependencies: []
---

```mermaid
flowchart TB
    t["its own timer, at a rhythm that varies"] -- "wakes" --> h["the heartbeat"]
    h -- "looks over the whole system" --> r["what it finds"]
    r -- "a thing is blocked, piling up, or going too fast" --> m["it wakes a thread that can mend it"]
    r -- "a thread or a harness is left with nothing to do" --> x["it makes sure it is taken down"]
    r -- "all is well" --> q["it says nothing"]
```

The heartbeat is the only polling there is: a thinking machine waking to check that everything is still happening.
