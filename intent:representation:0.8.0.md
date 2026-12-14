---
module: intent:representation:0.8.0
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
  Representation.{ MarkdownFrontMatter Body } ]
```

## Part

```mermaid
kanban
  data[Data]
    d1[code]
  concept[Structure of a concept]
    c1[Ethos]
  parts[Parts acting or cases]
    p1[visualization, of the kind that fits]
    p2[kanban, mind map, flowchart, state diagram, sequence diagram, timeline]
  phrases[Phrases]
    t1[brief title]
  all[Everything in it]
    e1[is said once, in the name or the description or one part]
  changed[A module changed]
    m1[shown whole]
```
