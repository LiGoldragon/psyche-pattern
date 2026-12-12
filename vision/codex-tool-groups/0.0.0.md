---
description: The tools Codex offers a thread.
dependencies: []
---

```datom
{ Codex
  [ { Flow
      [ exec wait send mcp__flow__flow ] }
    { Files
      [ apply_patch view_image ] }
    { FileSearch [] }
    { Shell
      [ exec_command write_stdin ] }
    { Subagents
      [ «collaboration.spawn_agent»
        «collaboration.send_message»
        «collaboration.followup_task»
        «collaboration.wait_agent»
        «collaboration.interrupt_agent»
        «collaboration.list_agents» ] }
    { Background
      [ «clock.sleep» ] }
    { Web
      [ «web.run» ] }
    { Skills [] }
    { Asking
      [ request_user_input
        request_user_input_async
        send_message_to_user_async ] } ] }
```

A Codex thread reads and searches files through its shell alone.
