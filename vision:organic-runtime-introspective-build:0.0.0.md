---
description: So that a running Nexus can be watched.
dependencies: []
---

```mermaid
flowchart TB
    b["the build"] -- "introspective: generates the reporting code at" --> p["every signal received, every signal sent, every change of memory, every birth and death, every sender held"]
    b -- "ordinary: holds none of that code" --> n["nothing to pay"]
    s["the start of the Nexus"] -- "sets, once" --> w["one value: what is to be reported"]
    p -- "looks up" --> w
    w -- "wanted: reports, and never waits" --> r["one receiver"]
    w -- "not wanted" --> x["nothing is sent"]
```
