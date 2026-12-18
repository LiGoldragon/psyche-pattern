---
description: After a reboot or a crash, Communication's held intake is read, and resumed or settled.
dependencies: [knowledge:secrets:0]
visibility: legacy-harness
---

## The intake

The Home's communication-nexus unit starts with `COMMUNICATION_INITIAL_INTAKE=Held`, so every start leaves intake Held. The running package's meta client reads it:

```sh
env XDG_CONFIG_HOME=/home/li/.local/state/nexus/main/direction-matrix/xdg <package>/bin/communication-meta ReadIntake
```

| Reading | What follows |
|---|---|
| `IntakeRead.{ Open [ … ] [] CheckpointKept [] }` | Intake runs; a `MatrixBatch` in the first list is an ordinary admitted call. |
| `IntakeRead.{ Held [] [] CheckpointKept [] }` | Weaving calls `ResumeIntake` once and reads Open. |
| `IntakeRead.{ Held [] [ { <call> MatrixBatch } ] CheckpointKept [] }` | A call the cut interrupted: the settlement below. |

While intake is Held, Inbox reads answer and posting waits.

## The settlement of an interrupted call

Weaving runs it, once, on Direction's or the living's approval. Code Communication supplies, in one runbook: the published package carrying `communication-reconcile`; the approval basis, with the expected logical census and the typed boundary of the call; and the GET-only room reader with its private scope.

1. **Ready.** The Home declares the adopting package, so the next start selects it, Held. The reader runs once before the stop.
2. **Seal.** The unit stops once. The closed store `~/.local/state/nexus/main/communication.matrix` is copied with `cp -a` to `communication-fallback/communication.matrix.<version>-<bead>-closed`, mode 0400, and its BLAKE3 recorded.
3. **Proof on copies.** The logical census of a disposable 0600 copy equals the expected one. `communication-reconcile 'Inspect.{ «<seal>» <call> }'` equals the expected boundary apart from the seal's own BLAKE3. The approval is the basis with the seal's BLAKE3 and the census appended; its BLAKE3 is the approval word.
4. **Reconcile.** `communication-reconcile 'Reconcile.{ «<seal>» «<output>» «<approval>» { <boundary> <approval word> } }'` answers `Reconciled.…`. Run again on the output, it answers `AlreadyReconciled` and writes nothing.
5. **Adopt.** The output is copied beside the live store, mode 0600, moved over it with `mv -T`, and the unit started. The readback is Held with nothing unsettled, `CheckpointKept`, and `Show` as before.
6. **Fresh read.** The reader writes to a new file: a complete visible partition, the room unchanged during the read, the same author events with the same contents and relations, and none after the held cursor.
7. **Resume.** `ResumeIntake`, once, answers `IntakeResumed.{ Open … }`, and ReadIntake reads Open.

Each step passes before the next; at a mismatch the cut stops with intake Held, and the evidence goes to Code Communication. Once intake resumes, the reconciled store stands, and each seal is evidence only.

## The room reader

It reads room history over HTTPS GET, with `/messages`, room state and `whoami`. The daemon's token passes from `gopass show -o <entry>` straight into its stdin, where `<entry>` is the GoPass entry that `communication-meta Show` names after `AccessToken.`. The entry's `login` and `homeserver` fields give the account and the origin, and the configured Living gives the author. Its output, and every log of the cut, hold statuses and digests only.

`/home/li/primary/flows/48e272/xizd/` holds the cut of 15 December as scripts (`reader.sh`, `cut.sh`, `compare.sh`, `resume.sh`) with its receipt.
