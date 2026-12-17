---
description: A newtype, a struct, an enum, a vector, and a type declared where it is used; each with a datom that fits it.
dependencies: [vision:ethos-syntax:0, vision:datom-syntax:0]
---

```mermaid
mindmap
  root((everything is a type, positioned))
    newtype
    struct
    enum
    vector
    map
```

### A newtype

```mermaid
flowchart LR
    l["LevelInterval"] --> m["Milliseconds"] --> i["Integer"] -- "written" --> v["50"]
```

```ethos
Milliseconds.Integer
```

```ethos
LevelInterval.Milliseconds
```

```datom
50
```

### A struct

```mermaid
flowchart LR
    a["1047"] -- "first" --> a1["LogicalDelivery"]
    b["3"] -- "second" --> b1["QueueAttempt"]
    c["553"] -- "third" --> c1["SendOutcome"]
```

```ethos
  ConfigureCounters.{ LogicalDelivery.Integer QueueAttempt.Integer SendOutcome.Integer }
```

```datom
{ 1047 3 553 }
```

### An enum

```mermaid
flowchart LR
    a["Awake"] -- "senior to" --> b["Asleep"] -- "senior to" --> c["Unknown"]
```

```ethos
  Current.[ Awake.FlowId Asleep Unknown ]
```

```datom
Awake.d8980c
```

```datom
Asleep
```

### A vector

```mermaid
flowchart LR
    e["its element type"] -- "declared apart" --> a["Topics.⟦ Topic ⟧"]
    e -- "declared inside" --> b["Topics.⟦ Topic.String ⟧"]
```

```ethos
Types
[ Topic.String
  Topics.⟦ Topic ⟧ ]
```

```ethos
Types
[ Topics.⟦ Topic.String ⟧ ]
```

```datom
[ ethos datom nexus ]
```

### A map

```mermaid
flowchart LR
    k["build"] -- "key" --> a["LockName"]
    v["42"] -- "value" --> b["LockId"]
    e["its entries"] -- "sorted by" --> s["key"]
```

```ethos
Locks.⦃ LockName.String LockId.Integer ⦄
```

```datom
⦃ build.42 deploy.43 ⦄
```

### Declared where it is used

```mermaid
flowchart TB
    t["a type"] -- "used once" --> i["declared where it is used"]
    t -- "used in more than one place" --> n["declared once, and named"]
    i -- "nested past about three deep" --> l["comes from a Library"]
```

```ethos
Types
[ Address.{
    Street.String
    City.String
    PostalCode.String } ]
```

```datom
{ «12 Rue de la Paix» Paris 75002 }
```

### What a variant carries

```mermaid
flowchart LR
    v["a variant"] -- "named for a declared type" --> c["carries it"]
    v -- "a dot, then a type" --> d["declares what it carries"]
```

```ethos
Types
[ FilePath.String
  SyntaxError.⟦ FilePath ⟧
  GenerationFailure.[ SyntaxError Unwritable ] ]
```

```datom
SyntaxError.[ library.ethos signal.ethos ]
```

```ethos
  SendableRequest.[ Order.String
                    Question.String
                    Living.{ Context Verbatim }
                    Result.{ RequestId String }
                    Notice.String
                    Task.AnswerableTask
                    Done.{ RequestId String } ]
```

```datom
Done.{ h29k «/home/li/primary/flows/67d13f/l3f8-energy-baseline.md» }
```

### Refused

```mermaid
flowchart LR
    e["an enum of one variant"] --> r["refused"]
    w["a head that only wraps a named type"] --> r
    w -- "wanted" --> u["the type, used by its name"]
```

### A lone variant

```ethos
  MotherBoard.[ Undefined ]
```

```datom
Rejected.{ …/horizon.ethos { 73 15 } Conceptual.{ [ 1 3 47 1 ] LoneVariant.MotherBoard } }
```

### A wrapper

```ethos
  DatabaseMarker.{ CommitSequence StateDigest }
  AdmissionMarker.DatabaseMarker
```

```datom
Rejected.{ …/signal-lojix/ethos/signal.ethos { 68 19 } Conceptual.{ [ 1 3 44 1 ] Wrapper.{ AdmissionMarker DatabaseMarker } } }
```

### Wanted

```ethos
  ModelEffort.{ Model Effort }
```

```ethos
  ConfigurationChange.[ ModelEffort
```

```datom
ModelEffort.{ Sol Sol.Medium }
```

### Structs, not tuples

```mermaid
flowchart LR
    c["the code we design"] -- "composes" --> s["structs"]
    t["a tuple"] -- "only at" --> p["a contact point that requires it"]
    t -- "only as" --> n["the newtype"]
```
