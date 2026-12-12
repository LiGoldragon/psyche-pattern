---
description: A thread that works as a command does.
dependencies: []
---

```mermaid
flowchart TB
    q["Question: what is wanted, in a line"] -- "is taken by" --> t["the gathering thread"]
    t -- "hands it whole to" --> s["a Luna subagent, one to each request"]
    s -- "finds where it lies and copies" --> p["each passage, exact, under the file it is from"]
    s -- "does not find" --> n["named as not found"]
    p -- "into" --> f["one file, in a temporary directory, with nothing of its own added: no summary, no choice"]
    n -- "into" --> f
    f -- "its path, sent by the thread as" --> r["Result"]
```
