---
description: Where the spaces and the line breaks go.
dependencies: [vision:ethos-syntax:0]
---

Canonical:

```ethos
Types
[ Name.String
  Word.String
  Import.{
    Namespace.⟦ Word ⟧
    ⟦ Name ⟧ }
  Receiver.[ Shared Mutable Absent ] ]
```

```mermaid
flowchart TB
    b["a bracket or a brace, not empty"] -- "takes" --> s["a space inside, at both ends"]
    w["a white bracket"] -- "takes" --> t["none"]
    l["a structure of leaves alone"] -- "sits on" --> o["one line"]
    d["a structure whose element has a next layer"] -- "hangs its elements" --> a["beneath the first, aligned"]
    a -- "and closes" --> c["at the end of its last element's line"]
```

Read the same, and not canonical:

```ethos
Types
[ Name.String
  Word.String
  Import.{
    Namespace.⟦ Word ⟧
    ⟦ Name ⟧ }
  Receiver.[ Shared Mutable Absent ] ]
```
