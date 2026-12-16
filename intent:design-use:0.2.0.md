---
module: intent:design-use:0.2.0
description: So that a design thread hears from a faculty only what it asked for.
---

```mermaid
flowchart TB
    f["a faculty that is not design"] -- "to a design thread that asked it" --> a["its answer: the path of one file"]
    f -- "to a design thread that did not ask it" --> n["sends nothing, not even that a proposal landed"]
    l["the living"] -- "alone approves" --> x["anything else said to a design thread"]
```
