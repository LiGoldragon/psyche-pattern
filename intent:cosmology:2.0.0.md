---
module: intent:cosmology:2.0.0
description: Spirit, psyche and soma.
---

### What each does

```mermaid
timeline
    The spiritual : begins : considers what is wanted, until it is clear
    The psychic : gives form : makes what is wanted
    The somatic : operates the body : maintains the body
```

### What each produces

```mermaid
flowchart LR
    sl["the spiritual"] -- "produces" --> sp["spirit"]
    ps["the psychic"] -- "produces" --> py["psyche"]
    so["the somatic"] -- "produces" --> sm["soma"]
    sp -- "moulds" --> py
    py -- "moulds" --> sm
```

### The name of a thread

```types
Domain.Name
Faculty.Name
Aspect.[ Spirit.Faculty Psyche.Faculty Soma.Faculty ]
ThreadName.{ Domain Aspect }
```

```datom sketch
{ Cosmology Spirit.Higher }
```

### A faculty belongs to its aspect

```mermaid
flowchart LR
    subgraph sp["Spirit"]
        a["Higher"]
    end
    subgraph ps["Psyche"]
        b["Higher"]
    end
    a -. "not the same faculty" .- b
```
