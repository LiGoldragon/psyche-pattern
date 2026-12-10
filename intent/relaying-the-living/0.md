---
module: intent:relaying-the-living:0
description: What a message between threads holds.
---

```mermaid
flowchart TB
    t["a thread, with something for another thread"] -- "his words, exact or paraphrased" --> m["a short message"]
    t -- "a request, in a line" --> m
    t -- "what it found of how a thing works, code and what points into it, what it measured or wrote" --> f["a file"]
    f -- "its path, and in a line what it holds" --> m
```
