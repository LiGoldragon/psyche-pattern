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

From the registry:

```ethos
Library
[ :protos:[ String Textualizable ]
  :datom:Datom ]
[ Record.{ String Datom } ]
[]
[ Record.[ Textualizable ] ]
```

From the file `signal.ethos` beside this one, tentative:

```ethos
Library
[ signal:[ Input Output ] ]
[ Exchange.{ Input Output } ]
[]
[]
```

Where the type is used:

```ethos
Library
[]
[ Topic:custom:Name
  Failure.{ :protos:Error String } ]
[]
[]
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

What a root generates, imported:

```ethos
Library
[ :signal_flow:signal:[ Input Output ]
  :signal_flow:[ Call Caller ] ]
[]
[]
[]
```

Refused:

```ethos
Types
[ Namespace.String
  Name.String
  ImportError.[
    UnknownNamespace.Namespace
    UnknownName.{ Namespace Name }
    Collision.{ Namespace Name } ] ]
```

```datom
UnknownName.{ protos Textualisable }
```
