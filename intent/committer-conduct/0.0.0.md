---
description: From the changes that are there to the branch pushed.
dependencies: []
---

```mermaid
flowchart TB
    k["a Task: a repository, its beads, a note if there is one"] -- "holding the lock it was given" --> s["the committer reads the changes that are there"]
    s -- "a note came" --> n["the message is made from the note"]
    s -- "no note came" --> b["the message is made from the beads and the changes"]
    n --> c["one commit: its message names the beads, and carries no signature"]
    b --> c
    c -- "always" --> p["the branch the worktree is on is pushed"]
    p -- "it is still to merge" --> g["it is merged"]
    p -- "it is not" --> r["the skills the threads load are made again, and seen to match what was pushed"]
    g --> r
    r --> d["Release, and Done: what was committed, in words, and no hash"]
```
