---
description: A capability, its receiver, its inputs and its yield; what identifies a trait; which type bears it.
dependencies: [vision:ethos-syntax:0]
---

Trait is the word for the bearer of capabilities, the same word in ethos and in Rust.

A simple trait:

```ethos
Library
[ :std:Serializable ]
[ SinkError.[ Closed Full ] ]
[ Fillable.[
    push!{
      [ Serializable ]
      [ Result< Integer SinkError > ] }
    drain![
      ⟦ String ⟧ ]
    create:[ Self ] ] ]
[]
```

```mermaid
flowchart TB
    c["a capability: its head, then"] -- "a dot" --> s["takes self"]
    c -- "an exclamation mark" --> m["takes mutable self"]
    c -- "a colon" --> n["takes no self"]
    c -- "a bracket" --> y["its yield, one type"]
    c -- "a brace" --> i["its inputs in a bracket, then its yield in a bracket"]
    i -- "each input is" --> t["a trait: push takes any Serializable"]
```

A complex trait:

```ethos
Library
[ :std:Serializable ]
[]
[ Fillable.[
    create:[ Self ] ]
  Streamable.{
    [ Fillable ]
    [ Item< Serializable > ]
    [ CAPACITY.Integer ]
    [ next![
        Option< Item > ] ] } ]
[]
```

```mermaid
flowchart TB
    t["a complex trait: a brace after the dot"] -- "first bracket" --> a["its supertraits"]
    t -- "second" --> b["its associated types, each with its constraints"]
    t -- "third" --> c["its constants, in upper case"]
    t -- "fourth" --> d["its capabilities"]
```

A trait's identity, its name and its constraints:

```ethos
Library
[ :std:[ Clonable Sendable Serializable ] ]
[]
[ Processable< [ Clonable Sendable ]
    Serializable >.[] ]
[]
```

Two heads that differ in a constraint are two traits.

A type bears its traits:

```ethos
Library
[]
[ Sink.{ String Integer } ]
[ Summarizable.[
    summarize.[ String ] ]
  Fillable.[
    create:[ Self ] ] ]
[ Sink.[ Summarizable Fillable ] ]
```

Interactions, the term for trait implementations, use the type itself in all cases.

Traits are qualifier-named: Runnable, Textualizable, Structural, Embodied.

The verbs Rust imposes, Write and Read among them, are tolerated until ethos is the authored language.
