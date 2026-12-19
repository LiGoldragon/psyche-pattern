---
description: What is written in each kind of file.
visibility: legacy-harness
---

### A field

```mermaid
flowchart LR
    f["a field"] -- "is" --> t["its type"]
    f -. "no" .-> n["field name"]
    f -. "no" .-> k["keyword"]
```

```ethos
Types
[ Lock.{ LockId.Integer LockName.String } ]
```

### Position

```mermaid
flowchart LR
    a["42"] -- "first" --> b["LockId"]
    c["build"] -- "second" --> d["LockName"]
```

```datom sketch
{ 42 build }
```

### Declared once

```mermaid
flowchart LR
    t["a type"] -- "declared" --> o["once"]
    t -- "used" --> n["by name"]
```

```ethos
Types
[ LockId.Integer
  LockName.String
  Lock.{ LockId LockName } ]
```

### A Signal

```ethos
Signal
[]
[ Lock.LockRequest
  Give.{ LockId FlowId }
  Release.LockId
  ReleaseAll.FlowId
  Observe ]
[ Locked.Lock
  Given.Lock
  Released.Lock
  ReleasedAll.⟦Lock⟧
  Observed.⟦Lock⟧
  Overlapped.Lock
  Faulty.LockPath
  Unknown.LockId ]
[ LockId.Integer
  LockName.String
  FlowId.String
  LockPath.String
  LockReason.String
  LockRequest.{ LockName FlowId ⟦LockPath⟧ LockReason }
  Lock.{ LockId LockName FlowId ⟦LockPath⟧ LockReason } ]
```

### A variant named as a type

```mermaid
flowchart LR
    v["a variant named as a type"] -- "written bare" --> c["carries that type"]
    v -- "a dot, then its own name" --> r["refused"]
```

```ethos
Types
[ LockId.Integer
  LockName.String
  Lock.{ LockId LockName }
  Held.[ Lock Free ] ]
```

```datom sketch
Lock.{ 42 build }
Free
```

### Refused

```ethos
  Roles.{ Vector<RoleDefinition> }
  RolesDocument.[ Roles.Roles ]
```

```datom
Rejected.{ curriculum.ethos { 52 19 } Conceptual.{ [ 1 1 51 1 0 0 ] Payload.Roles } }
```
