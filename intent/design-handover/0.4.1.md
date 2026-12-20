---
module: intent:design-handover:0.4.1
role: Design
description: An index of each file still relevant and still to land, under its context kind.
dependencies: [intent:context-kinds:1]
---

```ethos sketch
Types
[ FlowId.String
  Description.String
  File.{ Name Description }
  Aspect.[ Spirit Psyche Soma ]
  Kind.Name
  OfKind.{ Kind ⟦ File ⟧ }
  OfAspect.{ Aspect ⟦ OfKind ⟧ }
  Own.⟦ OfAspect ⟧
  Carried.{ FlowId ⟦ OfAspect ⟧ }
  Handover.{ Own ⟦ Carried ⟧ } ]
```

```markdown
# Aspect

## Kind

- **Name** Description

# FlowId

## Aspect

### Kind

- **Name** Description
```
