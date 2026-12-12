---
module: intent:representation:0
role: Design
description: What a representation is, what it is made from, and how it is written.
---

```ethos sketch
Types
[ Head.{
    Option<Type>
    Option<Name>
    Option<Role>
    Option<Domain> }
  Title.String
  Block.[
    Visualization.String
    Code.String ]
  Representation.{
    Head
    ⟦ { Option<Title> Block } ⟧ } ]
```

```mermaid
flowchart TB
    w["his words"] -- "bear on an idea a module already holds" --> m["that module, with his words worked into it"]
    w -- "bear on an idea no module holds" --> n["his idea, given back structured and concise"]
    g["new information, with no high-level view of it loaded"] -- "is given first as" --> v["the high-level view"]
    m -- "is written as" --> r["a Representation, in a file: its Head is where design suggests it goes"]
    n -- "is written as" --> r
    v -- "is written as" --> r
```

```mermaid
flowchart TB
    w["a part of what is represented"] -- "is data of a type" --> c["code: Ethos, a datom, a command"]
    w -- "is a concept with a structure" --> e["Ethos, though no runtime is meant for it"]
    w -- "has parts that act on each other" --> f["a visualization: the kind of Mermaid that fits it"]
    w -- "is phrases" --> p["text: in a visualization, or a brief title above a block. A code block holds none"]
```

```mermaid
flowchart TB
    f["a visualization"] -- "it does not say what it shows" --> t["a brief title or subtitle above it"]
    f -- "a box for what is said, sent or kept" --> k["its code, in a block"]
    k -- "it does not say what it is" --> tt["a brief title above it: state, new state"]
    k -- "it says all the visualization says" --> a["the code alone: the visualization is left out"]
```

```mermaid
flowchart TB
    s["a part that fits in one sentence"] --> q["too little to stand alone"]
    l["a visualization that would be one line of boxes, with no choice in it"] --> q
    q -- "a visualization or code stands where it belongs" --> m["worked into that, the module read whole again"]
    q -- "its place is not known" --> h["questions to him, until it is fleshed out into a proper visualization"]
```

```mermaid
flowchart TB
    n["a representation needs what it does not hold"] -- "a module holds it" --> m["it names that module: no path"]
    n -- "a representation not yet distilled holds it" --> h["it names the module at that one's head: no path"]
    n -- "neither" --> x["it holds it itself"]
```

```
vision:organism:1
```

```mermaid
flowchart TB
    w["what a design thread writes"] -- "in a file" --> r["a representation: visualizations and code, under a head"]
    w -- "in chat" --> p["the path of the file it changed, whole and alone on its line, and in a line what it is for"]
```

```mermaid
flowchart TB
    c["a visualization"] -- "more than four boxes side by side" --> w["it is split"]
    w -- "it has several roots" --> s["one visualization to each root"]
    w -- "it has one root" --> d["a series: each takes up a box of the one before"]
    c -- "a big box, or a long note: it can overflow where it is rendered" --> b["it is cut down, or becomes a visualization"]
```
