---
description: What a presentation is, a page the living reads, a review or an account; how its figures, code and change marks are shown.
dependencies: []
---

```ethos sketch
Types
[ Page.{
    Title
    Signature
    ⟦ Section ⟧ }
  Section.{
    ModulePath
    Module
    ⟦ Shown ⟧ }
  Module.[ New Existing ]
  Shown.{ Picture Source Margin }
  Margin.[
    Added
    Removed
    Replaced
    MovedOut
    MovedIn
    Standing ]
  Shade.[ Proposed Landed ] ]
```

```mermaid
flowchart TB
    p["Source"] -- "each unit to" --> v["Visualizer"]
    v -- "draws" --> i["one Picture"]
    i -- "placed by" --> b["Publisher"]
    b -- "publishes" --> g["Page"]
    g -- "announced to" --> l["the living, alone"]
```

```datom
[ { New «a colour of its own» }
  { Added «green margin» }
  { Removed «red margin» }
  { Replaced «red beside green» }
  { MovedOut «purple beside red» }
  { MovedIn «purple beside green» }
  { Standing «no margin» }
  { Proposed «light shade» }
  { Landed «dark shade» } ]
```

```datom
[ { Statement
    «one to three, in the picture, largest» }
  { Title «none above a picture» }
  { Arrow «three words at most» }
  { Source «below its picture» }
  { Once «nothing is read twice» }
  { Signed «names the model that made it» }
  { Text
    «a block of text is never shown to him» } ]
```
