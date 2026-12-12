---
description: Dialects in layers, building on each other.
dependencies: []
---

```mermaid
flowchart BT
    p["Protos"] --> pd["proto-datom"]
    pd --> d["Datom"]
    pd --> pe["proto-Ethos"]
    pe --> e["the core Ethos dialects: types, traits, implementations, library"]
    e -- "a superset of them" --> n["the Nexus Ethos dialects: signal, matrix, emission, organization"]
```

An Ethos dialect is a meta type, and the extension of its file.
