---
module: intent:representation:0.6.0
role: Design
---

## Made of

```ethos sketch
Types
[ Type.String
  Name.String
  Version.Integer
  Subversion.Integer
  Revision.Integer
  Number.{ Version Subversion Revision }
  Module.{ Type Name Number }
  Role.String
  Topic.String
  LoadedBy.[ Role Topic ]
  Description.String
  ProgramName.String
  ProgramVersion.String
  ReadFrom.{ ProgramName ProgramVersion }
  Dependencies.⟦ Module ⟧
  MarkdownFrontMatter.{
    Module
    LoadedBy
    Option<Dependencies>
    Option<Description>
    Option<ReadFrom> }
  Title.String
  Block.[
    Visualization.String
    Code.String ]
  Titled.{ Option<Title> Block }
  Body.⟦ Titled ⟧
  FlowDirectory.String
  Subject.String
  Path.{ FlowDirectory Subject }
  Representation.{ Path MarkdownFrontMatter Body } ]
```

## Part

```mermaid
kanban
  data[Data]
    d1[code]
  concept[Structure of a concept]
    c1[Ethos]
  parts[Parts acting or cases]
    p1[visualization]
  phrases[Phrases]
    t1[brief title]
    t2[or inside a visualization]
    t3[no random id and no hash]
  all[Everything in it]
    e1[is said once, in the name or the description or one part]
    e2[says what a thing is]
```

## Visualization

```mermaid
mindmap
  root((visualization))
    kanban
      a thing and its cases
    mind map
      a thing and its kinds or its parts
    flowchart
      parts acting on each other
      a box naming a thing drawn below
    state diagram
      states and what moves between them
    sequence diagram
      who sends what in order
```

## Holds

```mermaid
kanban
  wanted[What is wanted]
    w1[one kind]
  open[A choice is open]
    o1[the ways it can go]
```

## Made and edited

```mermaid
stateDiagram-v2
    [*] --> Copied: it changes a module
    [*] --> Written: it is new
    Copied --> Written: the copy is edited, whole as it would stand
    Written --> Shown: its path, in a response
    Shown --> Written: the living comments
    Shown --> [*]: the living's word decides
```
