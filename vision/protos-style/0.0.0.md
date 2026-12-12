---
description: How Protos is written to be read.
dependencies: [vision:protos:0]
---

A self-describing name is how a thing is known, unambiguously.

```protos sketch
Types
[ PrettyPrintingMode.[
    HorizontalRoomLimited
    HorizontalRoomPlentiful ] ]
```

HorizontalRoomLimited: two spaces

```protos sketch
Types
[ Name.String
  Delimiter.{
    Name
    OpeningDelimiter.Character
    ClosingDelimiter.Character } ]
```

HorizontalRoomPlentiful: one line

```protos sketch
Types
[ Name.String
  Delimiter.{
    Name
    OpeningDelimiter.Character
    ClosingDelimiter.Character } ]
```
