---
module: vision:nexus:1.2.0
description: The general architecture of a Nexus.
---

### Three dialects of Ethos

```mermaid
mindmap
  root((a Nexus))
    Signal
    Matrix
    Emission
```

### The Source Nexus, whole

```ethos
Signal
[ nexus:[ Unobserved ] ]
[ Track.{ Repository Reference } ]
[ Tracked.Revision
  Unresolved.Integer
  Unobserved ]
[ Git.String
  Repository.String
  Reference.String
  Revision.String ]
```

```ethos
Matrix
[ source:[ Repository Reference Revision ] ]
[ Pins.⟦ Pin ⟧
  Pin.{ Repository Reference Revision } ]
```

```ethos
Emission
[ source:[ Git Repository Reference Revision ] ]
[ Resolve.{ Git Repository Reference } ]
[ Resolution.[
    Resolved.Revision
    Unresolved.Integer ] ]
[]
```

### The Source Nexus, tracking

```mermaid
flowchart TB
    t["Signal, an input: Track.{ Repository Reference }"] --> r["Emission: Resolve.{ Git Repository Reference }"]
    r -- "its outcome: Resolved.Revision" --> p["Matrix: Pin.{ Repository Reference Revision }, kept in Pins"]
    p --> o["Signal, an output: Tracked.Revision"]
    r -- "its outcome: Unresolved.Integer" --> u["Signal, an output: Unresolved.Integer"]
    r -- "no outcome" --> n["Signal, an output: Unobserved"]
```

### The translator holds every word

```sh
source 'Track.{ «https://example.org/ethos.git» main }'
Tracked.4f2a9c1
```

```mermaid
sequenceDiagram
    participant C as the CLI
    participant T as the translator, a program beside the Nexus
    participant N as the Nexus
    participant G as git
    Note over N: holds no string
    C->>T: Track, a datom
    T->>N: Track, an input
    N->>T: Resolve, an emission
    T->>G: its call
    G-->>T: what returned
    T-->>N: Resolution, its outcome
    N-->>T: Tracked, an output
    T-->>C: Tracked, a datom
```

### A translator is three things

```mermaid
flowchart LR
    l["the translator library, the same for every Nexus"] --> t["the translator of the Source Nexus"]
    e["the Emission of the Source Nexus, in Ethos"] -- "generates" --> g["its code"]
    g --> t
    f["one function for each emission: emit, for Resolve"] --> t
```

```rust
impl Emittable for Resolve {
    type Outcome = Resolution;
    fn emit(&self) -> Resolution { self.git.remote_revision(&self.repository, &self.reference) }
}
```

### A command line is a typed value

```ethos
Types
[ Program.String
  Verb.[ List Show ]
  Argument.[ Name.String Quiet ]
  Command.{
    Program
    Verb
    ⟦ Argument ⟧ } ]
```

```datom
Command.{
  «/example/bin/tool»
  Show
  [ Name.«notes» Quiet ] }
```

### How an emission ends

```ethos
Types
[ Rejection.[ Unadmitted Undecodable ]
  Unobserved.[
    Unsubmitted
    Rejected.Rejection
    Unanswered ] ]
```

```mermaid
flowchart TB
    e["an emission"] -- "its call returned" --> o["its own outcome"]
    e -- "no translator took it" --> u["Unsubmitted: nothing was done"]
    e -- "the translator refused it before the call" --> r["Rejected: nothing was done"]
    e -- "the connection closed before the outcome" --> a["Unanswered: the call may have been made"]
```

### How a Nexus starts

```mermaid
timeline
    before the start : its configuration is written in datom : it is compiled into a signal file
    at the start : the Nexus reads that file : it reads no datom : it reads nothing from the environment
```

### One datom to the CLI, one value to the meta CLI

```sh
source 'Track.{ «https://example.org/ethos.git» main }'
source-meta 'Configure.Git.«/example/bin/git»'
```

### A value set on meta

```mermaid
sequenceDiagram
    participant M as the meta CLI
    participant N as the Nexus
    participant T as the translator
    M->>N: Configure.Git, on meta
    Note over N: kept in the Matrix
    N->>T: Resolve, with Git inside it
    Note over T: keeps nothing
```

### Between two Nexuses

```mermaid
sequenceDiagram
    participant A as a Nexus
    participant B as another Nexus
    A->>B: dials one connection, and sends Signal
    B-->>A: answers in Signal, on that connection
    Note over A,B: never text
```
