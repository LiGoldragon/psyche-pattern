---
description: What a name means at the place it is written.
dependencies: [vision:ethos-syntax:0, vision:ethos-types:0, vision:ethos-imports:0]
---

```mermaid
flowchart TB
    d["a name declared in this file"] --> s["in scope"]
    i["a name imported"] --> s
    b["a built-in: imported into every file"] --> s
    s -- "written where a type is used" --> t["is that type"]
    s -- "declared again" --> c["refused"]
```

```mermaid
flowchart TB
    v["a variant's name"] -- "a type of that name is in scope" --> c["it carries that type"]
    v -- "no type has that name" --> n["it carries nothing"]
    v -- "a dot, then another type" --> o["it carries that other type"]
    v -- "a dot, then its own name" --> r["refused"]
```

```ethos
  Current.[ Awake.FlowId Asleep Unknown ]
```

```datom
Awake.d8980c
Asleep
```

The built-ins, declared; in this one file they are not in scope:

```ethos
Library
[]
[ Builtin.[
    String
    Integer
    Decimal
    Boolean
    Option
    Result
    Stream
    Self
    Sized ] ]
[]
[]
```

Self is the type it stands in:

```ethos
Types
[ Tree.{
    Label.String
    ⟦ Self ⟧ } ]
```

```datom
{ root
  [ { left [] }
    { right [] } ] }
```

Sized stands where a trait stands:

```ethos
  Relocating.{ [ Sized ]             ; a move is declared by naming both ends of it
               []
               []
               [ declared:{ [ String String ] [ Self ] } ] }  ; origin, then destination
```

## Refused

```ethos
[ Caller.{ ProcessId.Integer UserId.Integer }               ; local envelope and configuration types
  Set.[ Threshold.Threshold                                 ; one configurable value per variant
        Reminder.Reminder
        RemoveReminder.Reminder
```

```ethos
  Roles.{ Vector<RoleDefinition> }
  RolesDocument.[ Roles.Roles ]
```

```datom
Rejected.{ curriculum.ethos { 52 19 } Conceptual.{ [ 1 1 51 1 0 0 ] Payload.Roles } }
```
