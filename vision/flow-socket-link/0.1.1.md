---
description: How the hook and the MCP server of a flow reach the Flow Nexus that holds it.
---

```ethos sketch
Types
[ SocketPath.String
  SocketLink.{
    FlowId
    Path.SocketPath
    Target.SocketPath } ]
```

```mermaid
flowchart TB
    n["the Flow Nexus, launching a flow"] -- "creates" --> k["SocketLink: a symbolic link at Path, to Target, its own socket"]
    n -- "starts the harness with Path as the socket of" --> h["the hook and the MCP server"]
    h -- "at each call, connect to Path anew and reach" --> t["the Flow Nexus at Target"]
```
