---
module: rationale:rewind:0
description: Why an attempt is a copy of the anchor, why what changes comes after it, and why the system collects the response.
---

```mermaid
flowchart TB
    w["a thread is to be tried again from the same point"] -- "the one conversation is rewound" --> o["done at a keyboard, by a person, and saved only by the next prompt"]
    w -- "each try is a copy, cut at the point" --> k["done by a program: the point is not changed by any try"]
    k -- "so" --> s["it is tried over and over, and every try is kept"]
```

```mermaid
flowchart TB
    c["the handover: what changes from one attempt to the next"] -- "put inside the anchor" --> n["the anchor is another text: it is paid for whole again"]
    c -- "put after the anchor" --> y["the anchor is the same text, to the letter: read from cache while the cache lives"]
    y -- "a rewound conversation is not itself read from cache" --> m["so what was read from cache is measured at each attempt, not assumed"]
```

```mermaid
flowchart TB
    a["where the anchor ends"] -- "in messages that ask no answer" --> n["a new handover, and the anchor is paid for whole again"]
    a -- "in a reply of the machine" --> y["a new handover, and only the handover is paid for"]
```

```mermaid
flowchart TB
    r["the response of an attempt"] -- "the thread files it itself" --> w["the thread keeps its read and write: a second behavior"]
    r -- "the system collects it" --> o["the thread only answers: one task and one behavior, by rationale:single-minded-thread:0"]
```

```mermaid
flowchart TB
    f["an attempt that did not answer"] -- "passed on as a response" --> b["feedback is given on nothing, and the handover is made from it"]
    f -- "said as failed" --> g["the same attempt is asked again, with the same handover"]
```
