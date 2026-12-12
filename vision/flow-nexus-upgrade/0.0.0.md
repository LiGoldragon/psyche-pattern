---
description: So that the Flow Nexus is changed while its flows run.
dependencies: []
---

```mermaid
flowchart TB
    r["Register.{ Address Session }, on the meta socket of Flow Nexus B"] -- "Flow Nexus B records the flow, and makes its own socket the Target of its SocketLink" --> b["the next call of the hook or the MCP server reaches Flow Nexus B"]
    r -- "the harness is" --> n["not restarted, not refreshed, not woken"]
    r -- "Flow Nexus A is" --> x["left as it was, its record of the flow kept"]
```

```mermaid
flowchart TB
    v["RegisterVisitor.{ Address Session }, on the meta socket of either Flow Nexus"] -- "that Nexus records the thread as a visitor" --> m["the thread sends there, and is sent to there"]
    v -- "that Nexus never" --> n["refreshes the thread, or takes it down for being idle"]
    h["the Nexus the thread was started in"] -- "refreshes it" --> s["its next thread, a visitor nowhere"]
    s -- "still needed there: RegisterVisitor again, by hand" --> v
```

```ethos
Signal
[ flow:[ Address FlowId ] ]
[ Register.{ Address Session }
  RegisterVisitor.{ Address Session } ]
[ Registered.FlowId VisitorRegistered.FlowId ]
[ Session.String ]
```

```datom
Register.{
  { Psyche system Fable }
  4f2a9c1e }
Registered.831cdf
```

```datom
RegisterVisitor.{
  { Psyche system Fable }
  4f2a9c1e }
VisitorRegistered.831cdf
```
