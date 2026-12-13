---
module: intent:representation:0.1.0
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
  MarkdownFrontMatter.{
    Module
    LoadedBy
    Dependencies.⟦ Module ⟧
    Option<Description> }
  Title.String
  Block.[
    Visualization.String
    Code.String ]
  Titled.{ Option<Title> Block }
  Edit.{
    State.⟦ Titled ⟧
    NewState.⟦ Titled ⟧ }
  Body.[
    Whole.⟦ Titled ⟧
    Edits.⟦ Edit ⟧ ]
  Representation.{ MarkdownFrontMatter Body } ]
```

## Part

```mermaid
kanban
  data[Data]
    d1[code]
    d2[alone when a visualization would repeat it]
  concept[Structure of a concept]
    c1[Ethos]
  parts[Parts acting or cases]
    p1[visualization]
  phrases[Phrases]
    t1[brief title]
    t2[or inside a visualization]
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
