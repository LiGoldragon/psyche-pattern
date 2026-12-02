---
description: An enum that also takes a word minted where it is written; a concept, with no syntax yet.
dependencies: [vision:ethos-types:0]
---

```mermaid
flowchart TB
    a["a word in an open enum's position"] -- "capitalized" --> b["a fixed variant"]
    a -- "uncapitalized" --> c["a camel ID, written bare, with no variant head"]
    b -- "is" --> e["a value of the open enum"]
    c -- "is" --> e
    c -- "is checked, long term, as" --> d["a word-based camel-case identifier"]
```

The same mechanism carries an object that is represented unconventionally, such as a word-based hash.
