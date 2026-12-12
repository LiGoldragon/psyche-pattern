---
description: So that a path has one writer at a time.
dependencies: []
---

## Deployment

Orchestrate is deployed unconditionally, in the home, for every
user. A deployment of orchestrate includes orchestrate-meta.

## A shared path is locked before it is edited

```mermaid
flowchart TB
    e["a thread about to edit"] -- "its own directory" --> w["it writes freely"]
    e -- "a shared path, its whole write set: Lock.LockRequest" --> l["Locked.Lock"]
    l -- "editing ends: Release.LockId" --> r["Released.Lock"]
    l -- "the work passes to another thread, the committer among them: Give.{ LockId FlowId }" --> g["Given.Lock"]
    g -- "its work ends: Release.LockId" --> r
    x["a thread that is gone"] -- "its locks, by whoever finds them: ReleaseAll.FlowId" --> a["ReleasedAll.⟦Lock⟧"]
```

| **held** | **asked** | **answered** |
|---|---|---|
| **`/example/source`** | **`/example/source/signal.ethos`** | **`Overlapped.Lock`** |
| **`/example/source/signal.ethos`** | **`/example/source`** | **`Overlapped.Lock`** |
| **`/example/source`, by the thread asking** | **`/example/source`** | **`Overlapped.Lock`** |
| **`/example/source/signal.ethos`** | **`/example/source/matrix.ethos`** | **`Locked.Lock`** |
| | **`source/signal.ethos`** | **`Faulty.LockPath`** |
| | **`/example/source/../matrix.ethos`** | **`Faulty.LockPath`** |
| | **`/example/source`, twice** | **`Locked.Lock`** |
| | **no path** | **`Locked.Lock`** |

```ethos sketch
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
  ReleasedAll.⟦ Lock ⟧
  Observed.⟦ Lock ⟧
  Overlapped.Lock
  Faulty.LockPath
  Unknown.LockId ]
[ LockId.Integer
  LockName.String
  FlowId.String
  LockPath.String
  LockReason.String
  LockRequest.{
    LockName
    FlowId
    ⟦ LockPath ⟧
    LockReason }
  Lock.{
    LockId
    LockName
    FlowId
    ⟦ LockPath ⟧
    LockReason } ]
```

```ethos sketch
Matrix
[ orchestrate:[ Lock LockId ] ]
[ Locks.{
    ⟦ Lock ⟧
    LockId } ]
```

```datom
Give.{ 2188 e613ba }
ReleaseAll.93ed8c
```
