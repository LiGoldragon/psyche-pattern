---
description: A regular Herdr session, named by four random characters.
dependencies: []
---

```mermaid
flowchart TB
    c["a Herdr session is wanted: the first, one to test in, one to migrate to"] -- "one small command mints a name of four random characters, and starts a regular session under it" --> s["the session"]
    s -- "the command sets its name in the Flow Nexus, as configuration" --> f["every thread runs in it"]
    s -- "the Flow Nexus is upgraded" --> k["the session is kept, and its name"]
```
