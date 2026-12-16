---
description: A newtype, a struct, an enum, a vector, and a type declared where it is used; each with a datom that fits it.
dependencies: [vision:ethos-syntax:0, vision:datom-syntax:0]
---

Everything is a type, positioned.

A newtype:

```ethos
Types
[ LockId.Integer ]
```

```datom
42
```

A struct:

```ethos
  InputLimits.{ RequestNodes ReaderNodes MaximumDepth }
  RequestNodes.Integer
  ReaderNodes.Integer
  MaximumDepth.Integer
```

```datom
{ 4096 4096 4096 }
```

An enum:

```ethos
  Current.[ Awake.FlowId Asleep Unknown ]
```

```datom
Awake.d8980c
```

```datom
Asleep
```

Its variants are ordered by seniority, the first most senior.

A vector declaration:

```ethos
Types
[ Topic.String
  Topics.⟦ Topic ⟧ ]
```

Or:

```ethos
Types
[ Topics.⟦ Topic.String ⟧ ]
```

```datom
[ ethos datom nexus ]
```

A map, sorted by key:

```ethos
Locks.⦃ LockName.String LockId.Integer ⦄
```

```datom
⦃ build.42 deploy.43 ⦄
```

Declared where it is used:

```ethos
Types
[ Address.{
    Street.String
    City.String
    PostalCode.String } ]
```

```datom
{ «12 Rue de la Paix» Paris 75002 }
```

```mermaid
flowchart TB
    t["a type"] -- "used once" --> i["declared where it is used"]
    t -- "used in more than one place" --> n["declared once, and named"]
    i -- "nested past about three deep" --> l["comes from a Library"]
```

A variant named for a declared type carries it:

```ethos
Types
[ FilePath.String
  SyntaxError.⟦ FilePath ⟧
  GenerationFailure.[ SyntaxError Unwritable ] ]
```

```datom
SyntaxError.[ library.ethos signal.ethos ]
```

Or declares what it carries:

```ethos
Types
[ FilePath.String
  GenerationFailure.[
    SyntaxError.⟦ FilePath ⟧
    Unwritable.{ FilePath String } ] ]
```

```datom
Unwritable.{ library.ethos «the disk is full» }
```

Refused, an enum of one variant:

```ethos
Types
[ Reply.[ Accepted ] ]
```

Refused, a head that only wraps a named type:

```ethos
Types
[ Said.{ Context.String Verbatim.String }
  Living.Said ]
```

Wanted, the type used by its name:

```ethos
Types
[ Living.{ Context.String Verbatim.String }
  Request.[ Living Order.String ] ]
```

```datom
Living.{ «context» «verbatim» }
```

The code we design composes structs; a tuple appears only at a contact point that requires it, and in its one declared case, the newtype.
