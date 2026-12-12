---
description: What runs inside a Nexus.
dependencies: []
---

```mermaid
flowchart TB
    o["another Nexus"] -- "Signal" --> ar
    subgraph n["a Nexus: an organization of organisms"]
        subgraph a["an organism"]
            ar["reception organ"]
            am["submatrix organ<br/>what this organism holds durably"]
            ae["emission organ"]
        end
        subgraph b["another organism"]
            br["reception organ"]
            bm["submatrix organ<br/>what this organism holds durably"]
        end
    end
    ar -- "changes only its own" --> am
    ar -- "what is another's to do" --> ae
    ae -- "a request, a thing of its own" --> br
    br -- "changes only its own" --> bm
```
