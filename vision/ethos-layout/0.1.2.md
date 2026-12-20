---
description: Where the spaces and the line breaks go.
dependencies: [vision:ethos-syntax:0]
---

Canonical:

```ethos
Library
[ :protos:[ Extent Separator ] ]
[ Structural_Error.{ Extent
                     :protos:Problem }
  Error.[ Structural.Structural_Error
          Conceptual.{ ⟦ Integer ⟧ Problem } ]
  Problem.[ Root
            Arity.{ Integer Integer }
            Expected.Form
            Separator
            Name.String
            Collision.String
            Undeclared.String
            Cycle.String
            Yield
            Empty
            Depth
            Role.String
            Intrinsic.String
            Case.String
            Renamed.String
            Wrapper.{ String String }
            DuplicateField.String
            Unpaired.String
            LoneVariant.String
            Placement.String
            Unborn.String
            Ungivable.String
            Carrying.String
            MapKey.String
            UnknownNamespace.String
            UnknownName.{ String String } ]
  Form.[ File Section Import Name Declaration Variant Reference Constraint Trait Capability Constant Association Process ]
  Location.{ Line Column }
  Line.Integer
  Column.Integer ]
[]
[]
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
[ Structural_Error.{ Extent protos:Problem }
  Error.[ Structural.Structural_Error  Conceptual.{ Vector<Integer> Problem } ]
```
