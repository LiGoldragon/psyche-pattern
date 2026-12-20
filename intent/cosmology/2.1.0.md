---
module: intent:cosmology:2.1.0
description: Spirit, psyche and soma.
---

### What each does

```mermaid
timeline
    Spirit : considers what is wanted : makes it clear : produces the spiritual
    Psyche : gives form : takes form away : produces the psychic
    Soma : performs the work : keeps running : produces the somatic
```

### Between them

```mermaid
sequenceDiagram
    participant S as spirit
    participant P as psyche
    participant B as soma
    S->>P: moulds
    P->>B: forms
    S->>B: wills
    B-->>P: grounds
    P-->>S: inspires
    B-->>S: disciplines
```

### Two upon the third

```mermaid
quadrantChart
    title Spirit, under the psychic and the somatic
    x-axis Little inspired --> Much inspired
    y-axis Little bound --> Much bound
    quadrant-1 Wisdom
    quadrant-2 Drudgery
    quadrant-3 Idleness
    quadrant-4 Fantasy
```

```mermaid
quadrantChart
    title Psyche, under the spiritual and the somatic
    x-axis Little directed --> Much directed
    y-axis Little grounded --> Much grounded
    quadrant-1 Craft
    quadrant-2 Habit
    quadrant-3 Noise
    quadrant-4 Theory
```

```mermaid
quadrantChart
    title Soma, under the spiritual and the psychic
    x-axis Little formed --> Much formed
    y-axis Little willed --> Much willed
    quadrant-1 Instrument
    quadrant-2 Strain
    quadrant-3 Inert matter
    quadrant-4 Idle machinery
```

### The name of a thread

```types
Domain.Name
Faculty.Name
Aspect.[ Spiritual.Faculty Psychic.Faculty Somatic.Faculty ]
ThreadName.{ Domain Aspect }
```

```datom sketch
{ Cosmology Spiritual.Higher }
```

### A faculty belongs to its aspect

```mermaid
flowchart LR
    subgraph sp["Spiritual"]
        a["Higher"]
    end
    subgraph ps["Psychic"]
        b["Higher"]
    end
    a -. "not the same faculty" .- b
```
