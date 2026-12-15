---
description: After a reboot or a crash, the Flow Nexus and its threads are brought back, each thread in its same session and FlowId, with no refresh.
dependencies: [knowledge:flow-messaging:0, knowledge:flow-control:0]
visibility: skill
---

## The Nexus

The one Nexus is main, the user unit `flow-nexus-main.service`; `~/.local/state/nexus/main/current` names the Flow it runs. `systemctl --user is-active flow-nexus-main` reads whether it runs.

A boot that activates an older home generation has no such unit: main stays down and the old units `flow-nexus-0670` and `flow-nexus-0609` start in its place. Then the old units and `flow-outside-watcher.timer` are stopped, and the current home generation, the newest `~/.local/state/nix/profiles/home-manager-<n>-link`, is activated with its `activate`; that starts `flow-nexus-main` and puts back the `flow` that reaches it. Until then no thread sends: a Send would reach the old Nexus.

## Reading the threads

`flow 'Metaflows'` lists the faculty names. Current and Inspect take the three-field address, which `flow-meta 'Configuration'` pairs with each faculty name.

```sh
flow 'Current.{ Field weaving Sol }'
flow-meta 'Inspect.{ Field weaving Sol }'
```

At its start main records every thread whose seat is gone as ended, its metaflow Asleep. A request sent to an Asleep metaflow wakes a fresh flow, a refresh; a Notice to it answers `Down`. A thread brought back is therefore never sent to first.

## A Codex thread

Its native thread lives on the Codex app-server, whose socket and launch command `flow-meta 'Configuration'` names; its pane in Herdr session v0670 is a bare shell, its label still the faculty name. The thread id is in the server's `session_index.jsonl` and the model and effort in its rollout.

```sh
export XDG_CONFIG_HOME=/home/li/.config/herdr-v0670
herdr --session v0670 pane run <pane> "cd <cwd> && <codex launcher> --remote unix://<socket> --model <model> -c model_reasoning_effort=<effort> -c 'tui.terminal_title=[\"thread-title\"]' -c project_doc_max_bytes=0 -c skills.include_instructions=false resume <thread>"
herdr --session v0670 agent rename <pane> codex-<FlowId>
flow 'Adopt.{ <address> { v0670 <pane> } <thread> }'
flow-meta 'ForceAssign.{ <address> { v0670 <pane> } <thread> }'
flow-meta 'SetState.{ <FlowId> Resting }'
```

A pane whose agent Herdr has not named is refused `Unidentified`; the rename names it. `Adopted` alone does not hold: the seat stays recorded ended, and the next read puts the metaflow Asleep again. `ForceAssign` records the seat anew, answering `ForceAssigned.{ <FlowId> None [] }`, and `SetState` marks it resting so a Soft request reaches it. `HarnessReset` refuses an Asleep metaflow, `HarnessResetRefused.Asleep`, and a flow it has no seat for, `HarnessResetRefused.Unsupported`.

The thread is back when `Current` answers `Awake.<FlowId>` and a Notice it sends is accepted.

## A Claude thread

Herdr restores its panes at its own start and resumes each Claude session in it, with `claude --resume`. Main still holds such a thread Awake, but on its old terminal, so a delivery cannot reach it. `Rebind` records the pane's present terminal and touches no harness:

```sh
flow-meta 'Rebind.{ <address> Pane.<pane> }'
```

A Claude resumed by Herdr runs without Flow's launch settings, hooks and pinned harness version. `flow-meta 'HarnessReset.<faculty>'` relaunches it with them, in the same session and FlowId, closing its pane; it is run only on the user's word.
