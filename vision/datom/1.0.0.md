---
description: Its different forms and uses.
dependencies: []
---

```mermaid
flowchart TB
    b["the brief datom: text a model or a person writes"] -- "read with the Ethos of the data" --> x["the explicit datom: any value, saying what it is"]
    r["a value in Rust, of any type"] -- "says itself as" --> x
    g["a Signal between two Nexuses, a row of a Matrix"] -- "is shown as" --> x
    e["an Ethos: a type is data too"] -- "is written as" --> x
    l["what stands at each layer of Protos"] -- "is written as" --> x
    x -- "printed with its Ethos" --> h["help: how a CLI is used, with no other documentation"]
    x -- "shown as text, as color, as shape" --> u["an interface that inspects and edits a type it was never compiled for"]
    x -- "changed by" --> o["an operation, applied whole or refused: never a broken tree"]
    x -- "translated by the Datom Nexus into" --> f["any other format"]
```

The explicit datom assumes one Ethos, the same whatever the data, and everything is expressed from it:

```ethos.types sketch
TypeName.String
VariantName.String
ExplicitDatom.[
  String.{ TypeName String }
  Integer.{ TypeName Integer }
  Struct.{
    TypeName
    ⟦ ExplicitDatom ⟧ }
  Vector.{
    TypeName
    ⟦ ExplicitDatom ⟧ }
  Variant.{
    TypeName
    VariantName
    Option< ExplicitDatom > } ]
```

Against these types:

```ethos.types sketch
Name.String
Year.Integer
Reviews.Integer
Review.{ Year Reviews }
Role.[ Author Reviewer.Review ]
Person.{ Name Role }
```

`{ Ada Reviewer.{ 2024 17 } }`, read as a Person, is:

```datom sketch
Struct.{
  Person
  [ String.{ Name Ada }
    Variant.{
      Role
      Reviewer
      Some.Struct.{
        Review
        [ Integer.{ Year 2024 }
          Integer.{ Reviews 17 } ] } } ] }
```
