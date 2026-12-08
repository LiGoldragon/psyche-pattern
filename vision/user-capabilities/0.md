---
description: What a user turns on for themself on one node.
dependencies: []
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
{ example-node
  ssh-ed25519-example
  example-keygrip
  [ AgentStack NexusDevelopment ] }
```
