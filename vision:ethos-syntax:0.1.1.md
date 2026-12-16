---
description: What is written in each kind of file.
visibility: skill
---

A field is its type, with no field name and no keyword:

```ethos
Types
[ Lock.{ LockId.Integer LockName.String } ]
```

The position says which is which:

```datom sketch
{ 4096 4096 4096 }
```

Each declared once and used by name:

```ethos
Types
[ LockId.Integer
  LockName.String
  Lock.{ LockId LockName } ]
```



A Signal:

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

## A variant named as a type carries that type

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

## Refused

```ethos
Types
[ Held.[ Lock.Lock Free ] ]
```
