---
description: The Loom, which keeps faculties, starts their threads and carries every message between them.
dependencies: []
---

# The Loom

The Loom keeps faculties, starts their threads and carries every message between them.

A faculty (agent) is one power of the machine, under one name. A thread (session) is one run of a faculty; it ends in a crystallization, which starts the next. A fiber (subagent) is one piece of a thread's work; it has no name. A frame is an isolated environment (sandbox) that threads run in. The Loom is what connects frames: a message from one frame to another goes through it.

A domain and a role name one faculty, whatever its model: a second model on the same work is another role, named for what it does there. The domain is what it works on; the role is what it does there. Main is the domain of a faculty that works on no one thing.

```datom
[ { Loom Design }
  { Loom DesignAssistant }
  { Main Director } ]
```

```ethos
Signal
[]
[ Define.Definition
  Amend.{ Faculty Change }
  Send.{ Faculty Request }
  Resolve.Faculty
  Start.Faculty
  Stop.ThreadId ]
[ Defined.Registration
  Amended.Definition
  Sent.RequestId
  Resolved.Definition
  Started.ThreadId
  Down.Faculty
  Stopped.ThreadId
  Unknown.Faculty
  Taken.Faculty ]
[ Domain.String
  Role.String
  FrameName.String
  Model.String
  HarnessName.String
  ModuleName.String
  ThreadId.String
  RequestId.String
  FacultyId.String
  Faculty.{ Domain Role }
  Definition.{
    Faculty
    FrameName
    Model
    HarnessName
    ⟦ ModuleName ⟧ }
  Registration.{ FacultyId Definition }
  Change.[
    Faculty
    FrameName
    Model
    HarnessName
    Add.ModuleName
    Remove.ModuleName ]
  Request.[
    Order.String
    Question.String
    Verbatim.String
    Paraphrased.String
    Notice.String
    Result.{ RequestId String } ] ]
```

A faculty is its definition, one datom, kept in the Matrix; nothing of it is in the Rust. The Loom forges it an identity at random when it is defined, which never changes; its name may. The Loom keeps each running thread with the identity of its faculty.

```ethos
Matrix
[ loom:[ Registration FacultyId ThreadId ] ]
[ Registrations.⟦ Registration ⟧
  Threads.⟦ Thread ⟧
  Thread.{ ThreadId FacultyId } ]
```

```datom
Define.{
  { Nexus Design }
  Main
  Fable
  claude
  [ vision:loom:0 vision:ethos:0 ] }
Defined.{
  q7m2
  { { Nexus Design }
    Main
    Fable
    claude
    [ vision:loom:0 vision:ethos:0 ] } }
```

Amend changes one value of a definition alone, its name among them: the next thread of a renamed faculty starts under the new name. A rename onto a name in use is refused Taken. A refresh starts the next thread from the definition as it then stands.

```datom
Amend.{
  { Nexus Design }
  Faculty.{ Loom Design } }
Amended.{
  { Loom Design }
  Main
  Fable
  claude
  [ vision:loom:0 vision:ethos:0 ] }
Amend.{
  { Loom Design }
  Model.Opus }
Amended.{
  { Loom Design }
  Main
  Opus
  claude
  [ vision:loom:0 vision:ethos:0 ] }
```

A faculty is reached by its name. Its frame and its model are in its definition, which the Loom answers when asked.

```datom
Send.{
  { Loom Design }
  Question.«Which piece is next?» }
Sent.k7ph
Resolve.{ Loom Design }
Resolved.{
  { Loom Design }
  Main
  Fable
  claude
  [ vision:loom:0 vision:ethos:0 ] }
```

Verbatim carries fresh psyche as it was spoken; Paraphrased carries it rearranged to be clear, in the same voice.

```datom
Send.{
  { Ethos Design }
  Verbatim.
    «aesthetically I would like when a vector declaration is made to not surround the type inside the vector delimiter by spaces» }
Send.{
  { Ethos Design }
  Paraphrased.
    «I want a vector's type written against its delimiters, with no spaces, as an Option's is.» }
```

A thread is started by Start alone. A request to a faculty with no running thread is answered Down, and nothing is kept of it.

```mermaid
flowchart TB
    s["Send"] -- "its thread is running" --> t["the thread"]
    s -- "no thread is running" --> d["Down, to the sender"]
    a["Start, given by hand"] -- "starts" --> n["a fresh thread"]
```

```datom
Send.{
  { Loom Design }
  Question.«Which piece is next?» }
Down.{ Loom Design }
```

The Loom runs nothing itself: a session is its Harness Nexus's, which also tells it each thread's state; a module is the Pattern Nexus's.

## Tentative, pending the open enum of Ethos version 1

A model is an open enum the user defines, each variant carrying what is its own: its effort, in the levels that model has, or nothing.

```datom
Define.{
  { Loom Design }
  Main
  Fable.High
  claude
  [ vision:loom:0 vision:ethos:0 ] }
```
