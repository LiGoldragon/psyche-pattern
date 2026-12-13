---
module: knowledge:message-delivery:0.1.0
loadedBy: FlowZero
dependencies: []
description: Message sending mechanics, Flow Nexus 0.102.8.
---

## A message, from admission to answer

```mermaid
stateDiagram-v2
    [*] --> Queued: admitted, and the sender answered SendAccepted
    Queued --> Attempting: the receiver can take it
    Attempting --> Queued: the write is refused, a draft in the composer
    Attempting --> Delivered: Presented or Transported
    Attempting --> Uncertain: neither is seen
    Uncertain --> Read: a Result or Done names its id
```

## What each state proves

```mermaid
kanban
  queued[Queued]
    q1[the Nexus holds it and nobody has seen it]
  presented[Delivered as Presented]
    p1[Claude: its hook reports the exact prompt submitted]
    p2[Codex: a turn started, the text not compared]
  transported[Delivered as Transported]
    t1[the pane took it, not proven the conversation did]
  uncertain[Uncertain]
    u1[nothing seen, and it is not resent]
  read[Read, or ReadBy filled]
    r1[the one proof it was read]
```

## What the sender can see

```mermaid
flowchart TB
    s["the sending thread"] -- "the reply to Send, once" --> q["Queued, or Down"]
    s -- "a later query, through its flow tool" --> f["SnapshotSends is refused as no flow input"]
    c["the Nexus code"] -- "ObserveSender, ObserveSends, SnapshotSends" --> r["the recorded state: Presented and Transported both read Delivered"]
    o["the operator, at the meta client"] -- "DebugDelivery" --> d["the state, a receipt, ReadBy"]
```
