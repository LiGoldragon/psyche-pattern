---
description: A newtype, a struct, an enum, a vector, and a type declared where it is used; each with a datom that fits it.
dependencies: [vision:ethos-syntax:0, vision:datom-syntax:0]
---

Everything is a type, positioned.

A newtype:

```ethos
Milliseconds.Integer
```

```ethos
LevelInterval.Milliseconds
```

```datom
50
```

A struct:

```ethos
  ConfigureCounters.{ LogicalDelivery.Integer QueueAttempt.Integer SendOutcome.Integer }
```

```datom
{ 1047 3 553 }
```

An enum:

```ethos
  Current.[ Awake.FlowId Asleep Unknown ]
```

```datom
Awake.d8980c
```

```datom
Asleep
```

Its variants are ordered by seniority, the first most senior.

A vector declaration:

```ethos
Types
[ Topic.String
  Topics.⟦ Topic ⟧ ]
```

Or:

```ethos
Types
[ Topics.⟦ Topic.String ⟧ ]
```

```datom
[ ethos datom nexus ]
```

A map, sorted by key:

```ethos
Locks.⦃ LockName.String LockId.Integer ⦄
```

```datom
⦃ build.42 deploy.43 ⦄
```

Declared where it is used:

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

```mermaid
flowchart TB
    t["a type"] -- "used once" --> i["declared where it is used"]
    t -- "used in more than one place" --> n["declared once, and named"]
    i -- "nested past about three deep" --> l["comes from a Library"]
```

A variant named for a declared type carries it:

```ethos
Types
[ FilePath.String
  SyntaxError.⟦ FilePath ⟧
  GenerationFailure.[ SyntaxError Unwritable ] ]
```

```datom
SyntaxError.[ library.ethos signal.ethos ]
```

Or declares what it carries:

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

Refused, an enum of one variant:

```ethos
  MotherBoard.[ Undefined ]
```

```datom
Rejected.{ …/horizon.ethos { 73 15 } Conceptual.{ [ 1 3 47 1 ] LoneVariant.MotherBoard } }
```

Refused, a head that only wraps a named type:

```ethos
  DatabaseMarker.{ CommitSequence StateDigest }
  AdmissionMarker.DatabaseMarker
```

```datom
Rejected.{ …/signal-lojix/ethos/signal.ethos { 68 19 } Conceptual.{ [ 1 3 44 1 ] Wrapper.{ AdmissionMarker DatabaseMarker } } }
```

Wanted, the type used by its name:

```ethos
  ModelEffort.{ Model Effort }
```

```ethos
  ConfigurationChange.[ ModelEffort
```

```datom
ModelEffort.{ Sol Sol.Medium }
```

The code we design composes structs; a tuple appears only at a contact point that requires it, and in its one declared case, the newtype.
