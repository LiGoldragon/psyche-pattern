---
description: Direction, one area, and the routing of context and messages within it.
dependencies: []
---

```mermaid
classDiagram
    class Direction {
        one area
        routes context and messages within it
    }
    class System["Direction System"] {
        a thread is started or refreshed
        a module is distilled
        a cost is measured
    }
    class Design["Direction Design"] {
        an idea of his is talked over
        a subject goes to its design thread
    }
    Direction <|-- System
    Direction <|-- Design
```
