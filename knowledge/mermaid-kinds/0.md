---
module: knowledge:mermaid-kinds:0
description: The kinds of Mermaid chart no loaded module uses yet, each with an example.
---

A kind leaves this module once a module a design thread loads uses it.

Suggested elsewhere, so not shown here:

| kind | used for | suggested in |
|---|---|---|
| `flowchart` | parts that act on each other, choices | most modules |
| `block-beta` | things stacked, like bricks | vision:rewind:0 |
| `gitGraph` | a line that branches from a point | vision:rewind:0 |
| `xychart-beta` | measurements | strategy:rewind:0 |
| `stateDiagram-v2` | the states of a thing, and what moves it | intent:psyche-purification:0 |
| `sequenceDiagram` | who sends what to whom, in order | vision:assistance-use:0 |
| `erDiagram` | how many of one belong to another | vision:faculty-design:0 |

## timeline

What happened to one thing, in order. The versions of a module:

```mermaid
timeline
    title vision flow-nexus
    0.3.1 : first landed
    0.3.2 : the description is shortened
    0.4.0 : effort is set per model
    1.0.0 : the Flow Nexus is designed anew
```

## mindmap

A topic and what hangs under it. The order of the thinking machine:

```mermaid
mindmap
  root((the thinking machine))
    psyche
      designs the tools
    mind
      makes the tools
    field
      uses the tools
      keeps the system running
```

## classDiagram

What a thing is made of. A representation:

```mermaid
classDiagram
    class Representation
    class Head {
        Type
        Name
        Role
        Domain
    }
    class Block {
        Flowchart
        Code
    }
    Representation *-- Head : has one
    Representation *-- Block : has many
```

## kanban

Things waiting, sorted by where they stand. Design files:

```mermaid
kanban
  posted[Posted, no word yet]
    p1[horizon-what-nix-receives]
    p2[nexus-versions]
  amended[Amended, not distilled]
    a1[design-keeping]
    a2[gathering-use]
  distilled[Distilled]
    d1[single-minded-thread]
```

## quadrantChart

Things placed by two measures. Which file to take up first:

```mermaid
quadrantChart
    title Which file to take up first
    x-axis Little waits on it --> Much waits on it
    y-axis Unsure --> Sure
    quadrant-1 Take up now
    quadrant-2 Land when asked
    quadrant-3 Leave
    quadrant-4 Ask first
    Rewind vision: [0.8, 0.4]
    Notes edit: [0.3, 0.9]
```

## architecture-beta

Running parts and what connects them. How Flow reaches Claude today:

```mermaid
architecture-beta
    group host(server)[Host]
    service flow(server)[Flow Nexus] in host
    service herdr(server)[Herdr] in host
    service claude(server)[Claude Code] in host
    flow:R --> L:herdr
    herdr:R --> L:claude
```

## sankey-beta

How much flows from where to where. The input of one attempt:

```mermaid
sankey-beta

Anchor,Read from cache,20497
New question,Written to cache,73
```

## pie

Shares of a whole. The same attempt:

```mermaid
pie title Input of one attempt
    "read from cache" : 20497
    "written to cache" : 73
```

## gantt

Work laid over time. The minutes allowed to each test, end to end:

```mermaid
gantt
    title Tests, minutes allowed
    dateFormat HH:mm
    axisFormat %H:%M
    vlm1 : t1, 00:00, 30m
    pzro : t2, after t1, 45m
    hp3q : t3, after t2, 45m
    tb96 : t4, after t3, 45m
```

## journey

The steps a person goes through, each scored from 1 to 5. A design turn:

```mermaid
journey
    title A design turn
    section Speaking
      Says an idea: 5: User
      Says it a second time: 1: User
    section Reading
      Reads a long answer in chat: 1: User
      Opens a file from its path: 4: User
      Sees the idea as a chart: 5: User
```

## No use found yet

| kind | used for |
|---|---|
| `packet-beta` | the fields of a packet, by bit |
| `requirementDiagram` | requirements, and what satisfies them |
| `C4Context` | a system, its users and its neighbours |
