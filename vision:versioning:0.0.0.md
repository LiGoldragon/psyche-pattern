---
description: A Nexus is versioned, rewritten whole, run as stable and next, or upgraded while the system runs.
dependencies: []
---

## The three numbers

A Nexus's version is three numbers. Any change that leaves the Matrix format alone is a new revision. A change of the Matrix format is a new subversion, and carries the upgrade from the previous format: the old store is upgraded to the new format on open, and a Nexus is never crippled to run on an old format; where a format cannot be upgraded in code, its data is migrated by interpretation. A complete rewrite is a new version.

```mermaid
flowchart TB
    a["0.40.4"] -- "revision: any change, same Matrix format" --> b["0.40.5"]
    b -- "subversion: the Matrix format changed, upgrade on open" --> c["0.41.0"]
    c -- "revision" --> d["0.41.1"]
    e["1.0.0"] -- "version: a complete rewrite, sharing nothing with 0" --> e
```

## Every change is a new version

Every change to a source is a new version. The change and its number land in the same commit, the patch number at least, so that two builds that differ in any byte differ in number; a deployment of software whose number did not change is a fault. Each release tells the living its number and what changed. One or two revisions ship a day.

## A full rewrite

A full rewrite is the next version: built from the vision alone, reusing nothing of the implementation it replaces. It may live in the same repository, as a branch forked from the root commit and starting empty; this is one way of doing it, in Git or Jujutsu alike, and the rule is the empty start, not the tool. It runs beside the stable in a metaflow of its own and is switched to when it has proved itself.

While two versions live, each has its own vision module, named by its number: the running version keeps its number, `vision:<nexus>:0`, and goes on taking fixes, and the rewrite is designed in the next, `vision:<nexus>:1`, as vision:flow-nexus:1; when the rewrite is the stable, the old module is archived.

## One source

Every part of a Nexus, its daemon and its clients, is built from one source at one version, so that none diverges.
