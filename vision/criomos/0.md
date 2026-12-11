---
description: CriomOS, its hosts, fixes, hardware, services, Nix code or desktop.
dependencies: [vision:nix-builds:0]
---

## CriomOS

CriomOS is a declarative operating system: every host is built from its declaration.

A problem in CriomOS is fixed in CriomOS by a proper fix and a proper deploy.
Every hotfix in place is removed and replaced by that fix.

CriomOS is made more modular; an anatomy of it shows what should be taken out. What CriomOS and CriomOS-home share lives in criomos-core, which supersedes CriomOS-lib and exports the namespaces both use.

## Nix code

Every store path in Nix code is the output of evaluating a package, a flake input or an option.

## What Nix declares

Nix sets up the host and the user: programs, units, keys. Cluster data is the data that sets the hosts and the users up. Nix kills and restarts what it changes, so it holds no running state: the owner's working state, the metaflow definitions, the flows and their queues, lives in a Nexus's Matrix and in his datom files, outside Nix. Every running version of a Nexus is declared, one unit per version, and every stateful transition between versions is made outside Nix, by signal.

```mermaid
flowchart TB
    n["Nix"] -- "declares" --> h["the host and the user: programs, units, keys"]
    n -- "declares, one unit per version" --> u["every running version of a Nexus"]
    s["the owner's working state: definitions, flows, queues"] -- "lives outside Nix, in" --> m["a Nexus's Matrix and his datom files"]
    u -- "the transition between versions, by signal" --> m
```

## Hardware

```mermaid
flowchart TB
    h["CriomOS has a hardware type"] -- "so that" --> s["several kinds of hardware are supported: the Librem 5 Linux smartphone among them"]
    h -- "a module" --> g["may be gated on it"]
```

```mermaid
flowchart TB
    c["a computer, in the cluster data"] -- "its model is known" --> t["the model table gives its processor architecture, and everything else"]
    c -- "its model is not known" --> m["what is known of it is set: its processor architecture, at least"]
    m -- "after it boots" --> s["its hardware is scanned: by what tool, and how, is to be determined"]
    s -- "what the scan finds" --> k["becomes what is known of it: it is not scanned again"]
```

```mermaid
flowchart TB
    w["what a computer is: a variant of the interface style"] -- "the formats" --> v["handheld, laptop, paper-size tablet, large tablet"]
    w -- "each" --> d["in high or low pixel density"]
    w -- "written as" --> s["a vector of things, or sections: audio, visual, interface, other interfaces not yet named"]
```

```mermaid
flowchart TB
    x["a fix that only some hardware needs"] -- "in the cluster data" --> a["the chip or part that makes it necessary, on the computers that have it"]
    x -- "in the data Lojix generates for the one node being built" --> b["a boolean"]
    x -- "in CriomOS" --> f["the fix itself, gated on that boolean"]
    x -- "between the first two: by processor, model, and the variant of the model" --> l["a library that looks up the list of hardware, and answers whether the node needs the fix"]
```

### Battery care

Battery care is a capability of a laptop node, declared in the cluster data with its values. The battery is held between two levels while the charger is connected. When a charge begins and the last full charge is older than the configured days, that charge goes to full, which resets the gauge; when the battery reports full, the node discharges it back to the limit with the charger still connected, and holds it there again. Where the hardware cannot discharge while connected, the node returns to holding and the level falls when the charger is next away.

The firmware may forget the levels; they are written again, and read back, at every boot, every resume from any sleep and every connection of the charger. When the service stops, and again when it starts, it returns the battery to charging as the firmware does by itself, so a discharge left unfinished ends at the next start.

In BatteryCare, charging resumes below Resume and stops at Limit, and a charge goes to full when the last full charge is older than FullEvery; a Phase is Holding between Resume and Limit, Calibrating while this charge goes to full, and Returning once full is reached, discharging to Limit with the charger connected.

```ethos
Library
[]
[ Percent.Integer
  Days.Integer
  BatteryCare.{
    Resume.Percent
    Limit.Percent
    FullEvery.Days }
  Phase.[ Holding Calibrating Returning ] ]
[]
[]
```

The datom below is a laptop node in the cluster data, and its names are an example.

```datom
{ laptop
  Laptop
  [ BatteryCare.{ 75 80 30 } ] }
```

```mermaid
flowchart TB
    h["Holding: between Resume and Limit"] -- "a charge begins, the last full charge older than FullEvery" --> c["Calibrating: this charge goes to full"]
    c -- "the battery reports full" --> r["Returning: discharging, charger connected"]
    r -- "the level reaches Limit" --> h
    e["boot, resume, charger connected"] -- "writes the levels again, and reads them back" --> h
```

## Services

A new service lives in CriomOS.
A service is updated by bringing it up at its latest version.

The remote builder serves its store as the cluster's binary cache, a capability of that node declared in the cluster data; every other host substitutes from it first, and compiles nothing the builder holds.

The datom below is the builder node in the cluster data, and its names are an example.

```datom
{ builder
  OnPremise
  [ GitServer RemoteBuilder NixCache ] }
```

## Between events the operating system is silent

CriomOS has no polling of any kind: no timer, no periodic job, no loop that looks. A service acts when something it listens to tells it: a path unit, a socket, a hook, a word from the kernel or from a Nexus. A writer who needs an event he cannot reach brings the need to Psyche, who finds the event; between events the operating system is silent.

## The desktop

```mermaid
flowchart TB
    d["the desktop"] -- "shows" --> a["what he asked for"]
    d -- "runs without" --> t["a tray of applet icons, the network applet among them"]
    p["an application that would place an icon there"] -- "has the icon turned off in" --> s["its own settings, where it has the setting"]
```

The desktop shows what he asked for. It runs without a tray of applet icons, the old style of notification icon: the network applet is not run, and an application that would place an icon there has it turned off in its own settings, where it has the setting.
