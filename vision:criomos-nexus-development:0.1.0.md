---
description: Several versions run at once, and none disturbs another.
dependencies: [vision:user-capabilities:0]
---

## Units side by side

```mermaid
flowchart TB
    d["the declaration"] -- "one unit per version" --> a["flow-nexus-0.60.6"]
    d -- "one unit per version" --> b["flow-nexus-0.61.2"]
    w["flow, a wrapper"] -- "points at" --> a
    n["flow-next, a wrapper"] -- "points at" --> b
    f["a flow"] -- "calls a version by its CLI, flow-0.60.6" --> a
    f -- "or a wrapper" --> w
    x["a version with problems"] -- "is removed; another is added" --> d
```

Every version of a Nexus is its own declared unit, on its own sockets and store, and as many run at once as are wanted, since they are cheap to run. Each unit and its raw CLI are named by the component and the version: the service `flow-nexus-0.60.6`, the CLI `flow-0.60.6`, so a binary's name says exactly what version it is. The bare names are wrappers: `flow` points at one version and `flow-next` at another. A switch changes a wrapper alone, and every unit keeps running. A flow calls a version by its CLI. Which flow runs on which version is state, moved by signal, outside the declaration. A version that proves to have problems is removed from the declaration and another added; the versions beside it keep running.

Every Nexus is deployed this way; Flow stands here as the example.

```sh
flow-0.60.6 'Send.{ … }'
flow 'Send.{ … }'
```

The first command is this version, and the second is the one the wrapper points at.

## The declaration

A user's entry for a node, in the Horizon, carries the capability that enables Nexus development there.

Home declares, in one place, the versions that run and what each bare name points at. Tentative:

```nix
{ user, ... }:
{
  criomosHome.nexus.flow = {
    enable = user.hasEnabled.nexusDevelopment;
    versions = [ "0.60.6" "0.61.2" ];
    wrappers = {
      flow = "0.60.6";
      flow-next = "0.61.2";
    };
  };
}
```

Each version yields the unit `flow-nexus-0.60.6` and the CLI `flow-0.60.6`; each wrapper yields a link to one CLI.

## What an activation restarts

An activation compares each unit's file in the new generation with the one in the old. A unit whose file is the same is left running; one whose file changed is restarted; one that is gone is stopped; a new one is started. A unit's file names the store path of its own version and nothing of the others, so adding a version, removing one or repointing a wrapper leaves every other unit's file as it was.
