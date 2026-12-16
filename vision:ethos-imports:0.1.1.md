---
description: Where a name comes from when the file does not declare it.
dependencies: [vision:ethos-syntax:0]
---

```mermaid
flowchart TB
    i["an import"] -- "opens with a colon" --> r["the registry"]
    i -- "opens with a word" --> f["a file, found from the file that imports"]
    r -- "resolved while the file is read" --> n["the name"]
    f -- "resolved while the file is read" --> n
    r -- "unresolved" --> e["refused, before any Rust exists"]
    f -- "unresolved" --> e
```

The registry, tentative:

```ethos
Types
[ Namespace.String
  Path.String
  Entry.{ Namespace Path }
  Registry.⟦ Entry ⟧ ]
```

```datom
[ { protos /example/protos/library.ethos }
  { datom /example/datom/library.ethos } ]
```
