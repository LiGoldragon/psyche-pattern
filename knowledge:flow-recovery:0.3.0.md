---
description: After a reboot or a crash, bring back the Flow Nexus and return each recovered thread to its own native session and FlowId.
dependencies: [knowledge:flow-messaging:0, knowledge:flow-control:0, knowledge:flow-message-replies:0, knowledge:communication-recovery:0]
visibility: legacy-harness
---

## The order

Recovery is Weaving's. When Weaving itself is down, a lone session brings Weaving back first, as below, and hands it the rest. Each step is read back before the next. Until step 6, the restorer sends to no thread.

1. **The boot and the Home.** The running system and Home are the current declaration for the host, and a graphical login is up, because the Herdr server and the Codex app-servers start with it. A boot into an older generation is brought forward by Operation CriomOS activating the current declaration.
2. **The units.** `systemctl --user is-active` reads active for flow-nexus-main, communication-nexus, each Codex app-server that `flow-meta 'Configuration'` names, and the Herdr server, and `systemctl --user --failed` is empty. `systemctl --user cat` shows each unit exactly as the Home declares it. `~/.local/state/nexus/main/current` names the declared Flow package, and `flow --version` agrees.
3. **Flow's record.** `flow 'MetaflowsWithIds'` gives each faculty's standing. At its start Flow records every seat it finds ended as Asleep. `Current` and `Inspect` take the three-field address that `flow-meta 'Configuration'` pairs with the faculty. Each seat's socket link, `~/.local/state/nexus/main/links/<FlowId>.sock`, points at `/run/user/1001/nexus/main/flow.sock` and survives the reboot.
4. **Communication.** Its unit always starts with intake Held. knowledge:communication-recovery reads the intake and settles it. Until then Inbox reads work and posting waits.
5. **The seats to bring back.** These are the seats that were running before the cut: Herdr's `~/.config/herdr/session.json` lists each workspace by faculty, with its pane's agent kind and native session. A seat is brought back only while the laptop is inside the StartingLimits in `/home/li/primary/flows/weaving/settings.datom`.
6. **Each seat, one at a time,** returns to its saved session and FlowId: Direction first, then the rest. When a fresh Direction is already running, Direction's predecessor replaces it at its rest. The restorer writes what the fresh Direction did into a file, closes it with `flow-meta 'Close.<FlowId>'`, and sends the file's path to the resumed Direction in a Notice.
7. **The readback.** Every seat answers `Current.Awake.<FlowId>` with its saved FlowId, `flow 'Queues'` drains, and Communication reads Open. Then Direction tells the living, over Matrix, that the system is back.
8. **The record.** One file holds the times, each seat with its FlowId and pane, what remains open, and each admitted request and answer.

## A Claude seat

Herdr, at its start, reopens each Claude workspace and resumes its session with `claude --resume`, bare of Flow's launch settings. A seat with no such pane gets one by hand. The transcript `~/.claude/projects/<cwd, slashes as dashes>/<session>.jsonl` and the link are present. `flow 'Rehearse.{ <address> Predecessors.1 «x» }'` is a dry run that gives the model, effort and tool flags.

```sh
herdr --session default workspace create --cwd <cwd> --label '<faculty>' --no-focus
herdr --session default agent start claude-<FlowId> --kind claude --pane <pane> --timeout 120000 -- \
  --dangerously-skip-permissions --settings '<hooks to flow-hook on the link>' \
  --remote-control '<faculty>' --name '<faculty>' --resume <session> \
  --strict-mcp-config --mcp-config '<flow-mcp on the link>' <rehearsed flags>
```

`/home/li/primary/flows/48e272/restore-one.sh` is this whole step as one script.

The pane is then seated, and HarnessReset reopens the same session in a new pane with Flow's own system prompt, settings, hooks and pinned harness:

```sh
herdr --session default pane report-agent-session --source herdr:claude --agent claude --agent-session-id <session> <pane>
flow 'Adopt.{ <address> { default <pane> } <session> }'
flow-meta 'ForceAssign.{ <address> { default <pane> } <session> }'
flow-meta 'SetState.{ <FlowId> Resting }'
flow 'HarnessReset.<faculty>'
```

`report-agent-session` tells Herdr the session of a lean seat (`--setting-sources=local`), whose launch leaves out Herdr's own Claude hook. `ForceAssign` answers `ForceAssigned.{ <FlowId> <displaced> [] }` and takes the three-field address. `HarnessReset` takes the two-field faculty and answers `HarnessResetCompleted.<FlowId>`. A reset refused `CloseRefused`, recorded `Failed.CloseUnproven`, is repaired by `report-agent-session`, `ForceAssign`, `SetState` and `HarnessReset` again.

The seat is back when `Current` answers `Awake.<FlowId>`, its process carries `--system-prompt-file` and `--resume <session>`, and `flow-meta 'ReadEvents.<FlowId>'` ends in `Started`.

## A Codex seat

`flow-meta 'Configuration'` names each Codex endpoint, with its client, home and control socket. The saved thread's ID is in that server home's `session_index.jsonl`, and its model and effort are in its rollout. Herdr reopens the workspace as a shell pane labelled for the faculty, and the thread resumes there:

```sh
herdr --session default pane run <pane> "cd <cwd> && <codex client> --remote unix://<socket> --model <model> -c model_reasoning_effort=<effort> -c 'tui.terminal_title=[\"thread-title\"]' -c project_doc_max_bytes=0 -c skills.include_instructions=false resume <thread>"
herdr --session default agent rename <pane> codex-<FlowId>
flow 'Adopt.{ <address> { default <pane> } <thread> }'
flow-meta 'ForceAssign.{ <address> { default <pane> } <thread> }'
flow-meta 'SetState.{ <FlowId> Resting }'
```

The rename names the pane's agent, which `Adopt` requires. A Codex thread whose binding reads `{ None None }` is rebound by `ForceAssign`, and its systemError clears when its next turn ends. The seat is back when `Current` answers `Awake.<FlowId>` and a Notice it sends is accepted.
