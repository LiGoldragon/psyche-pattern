---
description: Given or taken whole.
dependencies: []
---

```ethos
Library
[ flow:[ HarnessName ] ]
[ ToolGroup.[
    Flow
    Files
    FileSearch
    Shell
    Subagents
    Background
    Web
    Skills
    Asking ]
  ToolName.String
  Group.{
    ToolGroup
    ⟦ ToolName ⟧ }
  HarnessTools.{
    HarnessName
    ⟦ Group ⟧ }
  ToolGroups.⟦ ToolGroup ⟧ ]
[]
[]
```

A tool in no group is taken from every thread, where the harness allows.

A purified faculty:

```datom
[ Flow Files ]
```
