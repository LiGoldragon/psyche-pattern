---
description: After a reboot or a crash, bring back the Flow Nexus and return each recovered thread to its own native session and FlowId.
dependencies: [knowledge:flow-messaging:0, knowledge:flow-control:0]
visibility: skill
---

## The Nexus

Use the Flow place declared for the host. Bring up its Herdr session, the Codex app-servers it uses, and its Flow user unit. If the boot selected an older Home generation, activate the current declaration for that place. Check the unit with `systemctl --user is-active "$flow_unit"` and use the ordinary and meta clients from its current Flow package.

## Reading the threads

`flow 'MetaflowsWithIds'` lists faculties and their recorded standing. Read the seat with `Current` and `Inspect`, using the three-field address that `flow-meta 'Configuration'` pairs with the faculty.

```sh
flow "Current.$address"
flow-meta "Inspect.$address"
```

On startup Flow can record a seat found ended as Asleep. A Send for pane delivery to a stopped seat answers `Down` before admission; a replacement already under way can receive for its predecessor. Eligible work can begin a turn in a running seat at rest. Restore the seat first; check that `Current` answers `Awake.<FlowId>` for the expected FlowId before sending work.

## A Codex thread

`flow-meta 'Configuration'` names the Codex endpoints, with client, home and control socket. Use the endpoint that holds the saved thread. Read its native thread ID from that server home's `session_index.jsonl` and its model and effort from its rollout.

Resume in a shell pane in the configured Herdr session, labelled for the faculty. Use the Herdr client and configuration of that session. The angle-bracketed fields below stand for the saved thread and the selected pane and endpoint.

```sh
herdr --session <session> pane run <pane> "cd <cwd> && <codex client> --remote unix://<socket> --model <model> -c model_reasoning_effort=<effort> -c 'tui.terminal_title=[\"thread-title\"]' -c project_doc_max_bytes=0 -c skills.include_instructions=false resume <thread>"
herdr --session <session> agent rename <pane> codex-<FlowId>
```

### Seating a resumed thread

`Adopt` needs a named Herdr agent and the exact native session. For a seat recorded ended, `ForceAssign` records the resumed seat anew. Require `ForceAssigned.{ <FlowId> None [] }` with the saved FlowId, then record the idle harness as Resting.

```sh
flow 'Adopt.{ <address> { <session> <pane> } <native session id> }'
flow-meta 'ForceAssign.{ <address> { <session> <pane> } <native session id> }'
flow-meta 'SetState.{ <FlowId> Resting }'
```

An accepted Notice from the recovered thread checks its send path.

## A Claude thread

For a thread still recorded Awake that Herdr has resumed on a new terminal in the recorded Herdr session, `Rebind` records its present pane route and leaves the harness running:

```sh
flow-meta "Rebind.{ $address Pane.$pane }"
```

For a seat recorded ended, resume its saved Claude session with `claude --resume` in the configured Herdr session. Confirm that Herdr reports the exact Claude session for the pane, then seat the resumed thread as above.

On the user's word, `HarnessReset` selects the seated thread by faculty and reopens its existing session in a new pane with Flow's launch settings, hooks and pinned harness; its conversation continues. Here `faculty` holds the two-field faculty Datom.

```sh
flow-meta "HarnessReset.$faculty"
```
