---
module: vision:rewind:0
description: A thread is rewound after every response, so its conversation holds only the start and the good blocks.
---

## The stack, at a try

```mermaid
block-beta
    columns 3
    r["response"] nr["what the machine answers: meat, fluff, or both"] xr["removed by the rewind"]
    q["question"] nq["the prompt that points at what to flesh out next"] xq["removed by the rewind"]
    h["handover"] nh["feedback on the try before, reconcentrated"] xh["removed by the rewind"]
    a["anchor point: the top of the good blocks, where a rewind cuts"]:3
    g2["good block 2"] ng["meat: the wanted part of an earlier response"] kg2["stays"]
    g1["good block 1"] space kg1["stays"]
    s["start"] ns["what the thread was started with"] ks["stays"]
    style r fill:#ffd
    style q fill:#ffd
    style h fill:#ffd
    style g2 fill:#cfc
    style g1 fill:#cfc
    style s fill:#cfc
```

## The stack, after a response with meat

```mermaid
block-beta
    columns 3
    q2["next question"] n1["a new direction: the old question is gone"] x1["removed by the next rewind"]
    a["anchor point: moved up"]:3
    g3["good block 3"] n2["the meat, cut from the response"] k3["stays"]
    g2["good block 2"] space k2["stays"]
    g1["good block 1"] space k1["stays"]
    s["start"] space k0["stays"]
    style q2 fill:#ffd
    style g3 fill:#cfc
    style g2 fill:#cfc
    style g1 fill:#cfc
    style s fill:#cfc
```

## What becomes of a response

```mermaid
flowchart TB
    r["response"] -- "all of it is wanted" --> m["meat: the whole response"]
    r -- "part of it is wanted" --> c["meat: cut out, and the fluff thrown away"]
    r -- "none of it is wanted" --> f["no meat: the feedback is reconcentrated into the handover"]
    m --> w["rewind"]
    c --> w
    f --> w
```

```mermaid
flowchart TB
    w["after the rewind"] -- "there is meat" --> g["it is stacked as a good block, and the anchor point moves above it"]
    g -- "then" --> q["a new question is placed on top"]
    w -- "there is no meat" --> h["the handover is placed, then the same question again"]
```

## Three tries

```mermaid
gitGraph
    commit id: "start"
    commit id: "good block 1"
    branch try1
    commit id: "question A"
    commit id: "response: no meat"
    checkout main
    branch try2
    commit id: "handover, question A"
    commit id: "response: meat and fluff"
    checkout main
    commit id: "good block 2: the meat"
    branch try3
    commit id: "question B"
```

## The kinds

```ethos sketch
Types
[ Start.String
  Meat.String
  Fluff.String
  Question.String
  Handover.String
  GoodBlock.Meat
  Response.[
    AllMeat.Meat
    MeatAndFluff.{ Meat Fluff }
    NoMeat.Fluff ]
  Stack.{ Start ⟦GoodBlock⟧ }
  Try.{ Stack Option< Handover > Question } ]
```
