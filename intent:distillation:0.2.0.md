---
module: intent:distillation:0.2.0
role: Direction
---

```mermaid
flowchart TB
    n["a representation he agreed with, or the part of it a notice names, sent to be distilled"] -- "its head names a module that stands" --> r["the faculty that distills it puts it in that module's place"]
    n -- "its head names a module that does not stand yet" --> w["that faculty makes the module"]
    n -- "another module that already stands holds the same thing" --> o["that faculty removes it from that other module"]
    r -- "then" --> c["makes sure the threads that should load it do"]
    w -- "then" --> a["assigns it to the threads that should load it"]
```
