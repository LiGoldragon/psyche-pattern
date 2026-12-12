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
{ 42 build }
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
[ Lock.LockRequest Release.LockId ]
[ Locked.Lock Released.Lock ]
[ LockId.Integer
  LockName.String
  FlowId.String
  LockRequest.{ LockName FlowId }
  Lock.{ LockId LockName } ]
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
