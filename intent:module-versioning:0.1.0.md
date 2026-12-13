---
module: intent:module-versioning:0.1.0
description: For the faculties that design modules.
---

```mermaid
flowchart TB
    n["a new module"] -- "starts at" --> z["0.1.0"]
    c["a module changes"] -- "how a thing is said: the description is shortened" --> r["the revision moves: 0.3.2"]
    c -- "what is wanted: effort is set per model" --> s["the subversion moves: 0.4.0"]
    c -- "the whole design, begun again: the Flow Nexus is designed anew, the cosmology is named anew" --> v["the version moves: 1.0.0"]
    v -- "so that" --> k["what was built from the version before still agrees with its terminology"]
```
