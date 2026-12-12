---
description: So that no matter what a thread runs, it cannot kill the machine.
dependencies: []
---

```mermaid
flowchart TB
    m["the machine's memory, and likewise its swap"] -- "UserShare, the big part of the golden cut: 62 of 100" --> u["user.slice: all that a logged-in user runs"]
    m -- "the big part of what is left: 23 of 100" --> r["the reserve: the kernel"]
    m -- "SystemShare, the small part of what is left: 15 of 100" --> s["system.slice: the machine's own services"]
    u --> d["the desktop"]
    u --> h["Herdr, every thread, every command of a thread"]
    s --> n["the Nix daemon and its builds"]
    s --> o["ssh, logging"]
```

```ethos
Library
[]
[ Percent.Integer
  MemoryCeiling.{
    UserShare.Percent
    SystemShare.Percent } ]
[]
[]
```

The default:

```datom
{ 62 15 }
```

A node's own, in the cluster data; its names are an example:

```datom
{ laptop
  Laptop
  [ MemoryCeiling.{ 60 20 } ] }
```

```mermaid
flowchart TB
    g["everything that runs on the machine counts under a ceiling of memory and swap, with a reserve left to the machine itself"] -- "a process grows until the ceiling is reached" --> k["the kernel kills one process, the largest: the one that grew"]
    k -- "going on after a kill is the machine's default" --> t["Herdr, every thread and everything else go on"]
```

| Declared in CriomOS | Does |
|---|---|
| on `user.slice`, `MemoryMax` and `MemorySwapMax`, from UserShare | the ceiling of all that the users run |
| on `system.slice`, the same, from SystemShare | the ceiling of the system's services, the Nix daemon among them |
| for the machine and for every user, `DefaultOOMPolicy=continue` | a service that loses a process goes on, unless that process is its main one |
