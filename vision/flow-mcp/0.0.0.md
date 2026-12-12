---
description: The Nexus, as a harness sees it.
dependencies: []
---

One flow MCP runs beside each thread, started by its harness. The thread calls its one tool with a flow datom, the same it would give the flow command. The server sends that input to the Flow Nexus in Signal, inside a FromFlowId that carries the thread's FlowId, and returns the answer as a datom.

```ethos
Library
[ :signal_flow:signal:[ Input Output ] ]
[ FlowId.String
  FromFlowId.{ FlowId Input } ]
[]
[]
```

FromFlowId holds any one input of the Flow Nexus's regular Signal. The Nexus reads the sender's address from the binding of the FlowId; a FlowId with no binding is answered UnknownFlow, an output of that Signal.

| harness | how the server knows its thread |
|---|---|
| Claude | Claude gives it the identifier of its session when it starts it |
| Codex | Codex names the thread on every call |

The server shortens that identifier to the FlowId, and the full identifier goes no further.

The Flow Nexus finds the server of a thread by its FlowId.

```mermaid
flowchart TB
    h["the harness"] -- "the identifier of the session" --> m["its flow MCP"]
    t["a thread"] -- "a flow datom, to the one tool" --> m
    m -- "FromFlowId.{ FlowId Input }, in Signal" --> n["Flow Nexus"]
    n -- "FlowId bound: the Output of that input" --> m
    n -- "FlowId not bound: UnknownFlow.FlowId" --> m
    m -- "the answer, as a datom" --> t
```

flow-meta MCP does the same for the meta Signal.
