---
description: So that the faculties are seen at a glance.
dependencies: []
---

```ethos
Signal
[ flow:[ Faculty FlowId ] ]
[ Metaflows MetaflowsWithIds ]
[ Listed.⟦ Faculty ⟧
  ListedWithIds.⟦ Metaflow ⟧ ]
[ State.[ Awake.FlowId Asleep ]
  Metaflow.{ Faculty State } ]
```

```datom
Metaflows
Listed.[
  Design.System
  Design.EthosOne
  Design.NexusOne
  Design.FlowZero
  Operation.CriomOS
  Operation.Heartbeat ]
```

```datom
MetaflowsWithIds
ListedWithIds.[
  { Design.System Awake.bd9c59 }
  { Design.FlowZero Asleep }
  { Operation.Heartbeat Awake.6e1da2 } ]
```
