---
description: What a user turns on for themself on one node.
---

```ethos sketch
Types
[ UserCapability.[
    AgentStack
    CodexCandidate
    StableCodex
    NexusDevelopment ]
  UserPubKey.{
    NodeName
    SshPubKey
    Keygrip
    ⟦ UserCapability ⟧ } ]
```

A user's entry for one node, in the cluster data. Tentative:

```datom
{ ouranos AAAAC3NzaC1lZDI1NTE5AAAAIHEtxRF2wjSD1DzlYCW9BivOsz9X0P95msrbXvGATy/p 7FAFE190D2C749B222B249E54E5A7AD71C1BDDBD [ AgentStack CodexCandidate ] }
```
