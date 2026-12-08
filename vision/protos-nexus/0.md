---
description: The Nexus that holds the signs.
dependencies: []
---

```ethos sketch
Signal
[]
[ Assign.SigilGlyph ]
[ Assigned.SigilGlyph Taken.Sigil ]
[ Sigil.( Linking Binding )
  Glyph.Character
  SigilGlyph.{ Sigil Glyph } ]
```

```ethos sketch
Matrix
[ protos:[ Sigil Glyph ] ]
[ SigilGlyphs.⦃ Sigil Glyph ⦄ ]
```

```mermaid
flowchart TB
    m0["Matrix state: ⦃ Linking.@ Binding.$ ⦄"] -- "Input: Assign.{ Linking # }" --> m1["new Matrix state: ⦃ Linking.# Binding.$ ⦄"]
    m1 --> a["Output: Assigned.{ Linking # }"]
    m0 -- "Input: Assign.{ Linking $ }" --> x["Output: Taken.Binding"]
```
