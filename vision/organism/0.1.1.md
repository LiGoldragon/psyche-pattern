---
description: The organism, the unit of the organic runtime, which replaces the actor.
---

| organ | is |
|---|---|
| Receptor | receives signals, and answers them |
| Emitter | sends what nobody asked for |
| Matrix | what the organism holds |

A meta-organism is an organism whose organs are organisms.
## The organism file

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

```ethos sketch
Matrix
[ :orchestrate:[ Lock LockId ]
  :nexus:[ ConfigurationState ]
  :meta:[ TextBudget ] ]
[ Locks.{ ⟦Lock⟧ LockId }
  Metadata.ConfigurationState<Settings> ]
[]
[]
[ Settings.Option<TextBudget> ]
```

```ethos sketch
Organism
[ :lock:signal:[ Input Output ]
  :lock:[ Locks ] ]
[ Input Output ]
[]
[ Locks ]
[]
```

| position | holds |
|---|---|
| 1 | imports |
| 2 | the receptor: what it takes, then what it answers |
| 3 | the emitter: here nothing |
| 4 | the matrix |
| 5 | the organs: here none |
## Held and saturated

```mermaid
flowchart TB
    s["a sender"] -- "finds no room in" --> r["a saturated receptor"]
    s -- "is held until" --> t["the receptor takes a signal out"]
```

| term | is |
|---|---|
| Saturated | a receptor with no room left |
| Held | a sender whose signal has no room |
