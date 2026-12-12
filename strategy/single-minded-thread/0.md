---
module: strategy:single-minded-thread:0
description: How a single-minded thread is made to decide, how its answer is collected, and how an answer that is not acceptable is used.
---

```mermaid
flowchart TB
    t["a turn of the single-minded thread"] -- "it is forced to decide: told" --> o["this, or this, or that: one of them"]
    t -- "when its response is given" --> h["the harness tells: it is connected to"]
    t -- "its response" --> r["taken from the transcript, or something"]
    t -- "until that exists" --> w["the design thread keeps its read and write"]
```

```mermaid
flowchart TB
    n["an answer that is not acceptable"] -- "the living strives to give" --> s["positive guidance"]
    n -- "he says only no" --> x["the most difficult part: how it is interpreted is to be figured out"]
    s -- "with the response, becomes" --> g["the additional content"]
    x -- "with the response, becomes" --> g
```
