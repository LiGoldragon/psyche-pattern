---
description: The kinds of file, the sections of each, and what each generates for a Nexus.
dependencies: [vision:ethos-syntax:0, vision:ethos-traits:0]
---

```mermaid
flowchart TB
    n["a Nexus"] -- "says" --> s["Signal"]
    n -- "remembers" --> m["Matrix"]
    n -- "sends where it has no Signal contract" --> e["Emission"]
    l["Library"] -- "holds what they share" --> n
    s -- "exports" --> sx["signal:[ Input Output ]"]
    e -- "exports" --> ex["emission:[ Emission Outcome ]"]
    m -- "exports" --> mx["matrix:"]
    e -- "imports" --> sx
    s -- "its inputs are" --> a["Answerable"]
    s -- "its outputs are" --> d["Deliverable"]
    m -- "its records are" --> me["Memorizable"]
    e -- "its emissions are" --> et["Emittable"]
```

In the standard library, tentative:

```ethos
Traits
[ Answerable.{
    []
    [ Answer ]
    []
    [] }
  Deliverable.{
    []
    [ Destination ]
    []
    [ destination.[ Destination ] ] }
  Memorizable.[]
  Emittable.{
    []
    [ Outcome ]
    []
    [ emit.[ Outcome ] ] } ]
```

```mermaid
flowchart TB
    i["an input"] -- "names" --> o["the one output that answers it, sent at once"]
    u["an output no input names"] -- "is" --> r["a reaction"]
    c["an emission"] -- "is one call, and yields" --> k["its Outcome: what the translator observed"]
```

```mermaid
flowchart TB
    f["one file"] -- "is" --> m["one Rust module"]
    f -- "is" --> n["one namespace"]
    f -- "opens with" --> h["its root's head, which says the sections that follow, by position"]
    h -- "first section, in every root" --> i["its imports"]
```

A file, as it is written:

```ethos
Library
[ :protos:String ]
[ Record.{ String Integer } ]
[]
[]
```

As it is read:

```ethos
Library.{
  [ :protos:String ]
  [ Record.{ String Integer } ]
  []
  [] }
```

The sections of Matrix and of Emission, tentative; Library and Signal stand in the syntax module:

```ethos
Types
[ Matrix.{
    ⟦ Import ⟧
    ⟦ Declaration ⟧ }
  Emission.{
    ⟦ Import ⟧
    Emissions.⟦ Variant ⟧
    Outcomes.⟦ Variant ⟧
    ⟦ Declaration ⟧ } ]
```

One head, two places:

```mermaid
flowchart TB
    h["Release.LockId"] -- "in a Signal's inputs" --> v["a variant of Input, carrying a LockId"]
    k["LockId.Integer"] -- "in the types" --> t["a newtype"]
```

A part of a design, shown alone:

```ethos
Types
[ Record.{ String Integer } ]
```

```ethos
Traits
[ Summarizable.[
    summarize.[ String ] ] ]
```

```ethos
SelfContainedLibrary
[ Record.{ String Integer } ]
[ Summarizable.[
    summarize.[ String ] ] ]
[ Record.[ Summarizable ] ]
```

An ethos file is unversioned data, as datom is; what is versioned is versioned in a manifest.

A Matrix carries, for each version, the upgrade from the previous format: the very edit the type needs.
