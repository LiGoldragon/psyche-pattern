---
description: The file ethos-zero checks itself against.
dependencies: []
---

```ethos
Library
[ :protos:Textualizable ]
[ Name.String
  Word.String
  Import.{
    Namespace.⟦ Word ⟧
    ⟦ Name ⟧ }
  Declaration.{ Name Type }
  Variant.{
    Name
    Option< Type > }
  Type.[
    Name
    Import
    Declaration
    Struct.⟦ Type ⟧
    Enum.⟦ Variant ⟧
    Vector.Type
    Applied.{
      Name
      ⟦ Type ⟧ } ]
  Bound.⟦ Name ⟧
  Receiver.[ Shared Mutable Absent ]
  Capability.{
    Word
    Receiver
    ⟦ Type ⟧
    Type }
  AssociatedType.{ Name Bound }
  Constant.{ Name Type }
  Trait.{
    Name
    ⟦ Bound ⟧
    Bound
    ⟦ AssociatedType ⟧
    ⟦ Constant ⟧
    ⟦ Capability ⟧ }
  Association.{ Name Bound }
  Library.{
    ⟦ Import ⟧
    ⟦ Declaration ⟧
    ⟦ Trait ⟧
    ⟦ Association ⟧ }
  Signal.{
    ⟦ Import ⟧
    Inputs.⟦ Variant ⟧
    Outputs.⟦ Variant ⟧
    ⟦ Declaration ⟧ }
  Ethos.[ Library Signal ]
  Refusal.[
    Import
    Collision.Name
    LoneVariant.Declaration
    Wrapper.Declaration
    Unreadable ] ]
[ Checkable.[
    check.[
      ⟦ Refusal ⟧ ] ]
  Readable.[
    read:{
      [ Textualizable ]
      [ Result< Self Refusal > ] } ]
  Expandable.[
    expand![
      ⟦ Refusal ⟧ ] ]
  Rooted.{
    [ Checkable Readable ]
    [ Generated< Textualizable > ]
    [ SECTIONS.Integer ]
    [ generate.[
        Result< Generated Refusal > ] ] } ]
[ Library.[ Rooted Expandable ]
  Signal.[ Rooted Expandable ]
  Ethos.[ Checkable Readable Textualizable ] ]
```
