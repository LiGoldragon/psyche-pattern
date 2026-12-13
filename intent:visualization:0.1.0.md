---
module: intent:visualization:0.1.0
description: Which chart shows which concept, and what each can hold.
---

## Kanban

```mermaid
kanban
  c1[By standing]
    s1[waiting, underway, done]
    s2[posted, amended, distilled]
    s3[asked, answered]
  c2[By owner]
    o1[of the living, of the machine]
    o2[each faculty]
  c3[By kind]
    k1[data, concept, parts acting, phrases]
    k2[question, order, fault, idea]
  c4[By place]
    p1[in chat, in file]
    p2[at start, at end]
  c5[By fate]
    f1[kept, changed, removed]
    f2[sent on, held back]
  c6[By size]
    z1[glance, read, study, quarry]
```

## Mind map

```mermaid
mindmap
  root((thing))
    kinds
      design, direction, assistance
    parts
      front matter, body
    properties
      path, size, name
    actions
      knows, routes, asks
    needs
      modules, handover
    comments
      by the living
      by a thread
    open questions
    likeness
      organ of body
```

## Flowchart

```mermaid
flowchart TB
    r["request"] --> c{"clear"}
    c -- "no" --> q["question back"]
    q --> r
    c -- "yes" --> k{"known"}
    k -- "yes" --> a["answer"]
    k -- "no" --> s{"size"}
    subgraph w["finding out"]
        s -- "small" --> d["looked up alone"]
        s -- "large" --> h["helper"]
        h -- "long label" --> f{"found"}
    end
    d --> a
    f -- "yes" --> a
    f -- "no" --> g["guess, marked"]
    a --> j{"judged"}
    g --> j
    j -- "good" --> p["kept"]
    j -- "partly" --> e["edited"]
    j -- "bad" --> x["dropped"]
    e --> j
```

## What makes a flowchart

```mermaid
mindmap
  root((flowchart))
    two steps or more
    one fork or more
    subject in the title above
```

## Long label

```mermaid
mindmap
  root((long label))
    chart of its own
    titled with the few words of the label
```

## State diagram

```mermaid
stateDiagram-v2
    [*] --> Proposed: request
    Proposed --> Underway: decision
    Underway --> Waiting: need of another
    Waiting --> Underway: answer
    Waiting --> Abandoned: timeout
    Underway --> Done: completion
    Underway --> Refused: fault
    Refused --> Proposed: retry
    Done --> [*]
    state Underway {
        [*] --> Reading
        Reading --> Making
        Making --> Checking
        Checking --> Making: shortfall
    }
```

## What a state can be

```mermaid
mindmap
  root((state))
    stage of life
      drafted, shown, approved
    mode
      awake, asleep, at rest
    fullness
      empty, filling, full
    certainty
      unknown, guessed, verified
    standing with another
      asked, promised, owed
```

## Sequence diagram

```mermaid
sequenceDiagram
    participant W as who wants
    participant A as who is asked
    participant H as helper
    participant K as keeper
    W->>A: order
    A-->>W: taken
    A->>H: question
    H-->>A: answer
    Note over A: work done alone
    loop until right
        A->>W: attempt
        W-->>A: correction
    end
    alt success
        A-->>W: result
    else failure
        A-->>W: refusal and why
    end
    par at once
        A->>H: notice
    and
        A->>K: record
    end
```

## Timeline

```mermaid
timeline
    title thing through time
    begins : proposed : named
    grows : part added : part renamed
    doubted : fault found : part removed
    turns : whole begun again
    settles : approved : relied on
    ends : replaced : deleted
```
