---
description: The Listener with a key that begins, a key that ends, and the level of the microphone sent as it is measured.
---

In Listener 2 the Listener's work is declared in a Process root.

```ethos sketch
Process
[ listener:[
    JobId
    Ready
    Hearing
    Handing
    Capture
    Stop
    Erase
    Capturing
    Stopped
    Erased ]
  listener:signal:[
    Begin
    BeginCustom
    End
    Cancel
    Recall
    RecallJob
    Retranscribe
    Jobs
    History
    Subscribe
    Levels
    Began
    Ended
    Unchanged
    Cancelled
    Recalled
    Retranscribing
    Subscribed
    Level ]
  listener:meta:[
    Configure
    Configured
    Configuration
    Remember
    Remembered ]
  listener:matrix:[
    Admit
    Seal
    Drop
    Requeue
    Record
    Finish
    Prune
    Last
    Find
    Pending
    Recollect
    Apply
    Settings
    Import ] ]
[ Begin.{ BeginCustom }
  BeginCustom.{
    Admit.[
      Fresh.{
        Capture.[
          Begun.{ Began Prune Erase }
          NoMicrophone.Drop
          Unwritable.Drop ] }
      Running.Unchanged ] }
  End.{
    Seal.[
      Running.{ Stop Ended Hear Settle }
      Idle.Unchanged ] }
  Cancel.{ Drop Stop Cancelled }
  Recall.{ Last Hand Recalled }
  RecallJob.{ Find Hand Recalled }
  Retranscribe.{
    Requeue
    Retranscribing
    Hear
    Settle }
  Jobs.{ Pending Jobs }
  History.{ Recollect History }
  Subscribe.{ Pending Subscribed }
  Levels.{ Level }
  Configure.{ Apply Configured }
  Configuration.{ Settings Configuration }
  Remember.{ Import Remembered }
  Settle.{
    Record.[ Deliverable.Deliver Nothing ] }
  Deliver.{
    Hand
    Finish.[ Deliverable.Deliver Nothing ] } ]
[ Hear.JobId Hand.Ready Capture Stop Erase ]
[ Hearing Handing Capturing Stopped Erased ]
[]
```

Settle and Deliver are smaller pieces of work, and Deliver names itself: it goes on for as long as a text is deliverable. Where an input and its output bear one name, Jobs, History, Configuration, the head is the input and the last position the output.

### The keys of a desktop

| key | request |
|---|---|
| Mod+C | `Begin` |
| Mod+V | `End` |
| Mod+Ctrl+C | `Cancel` |
| Mod+Alt+V | `Recall` |

### The level

```ethos sketch
Types
[ Level.Integer ]
```

```mermaid
flowchart TB
    c["Capture, while it runs"] -- "each configured interval: the loudest of it" --> l["Level"]
    l -- "the newest" --> s["whoever asked for Levels"]
```

### A status bar

```mermaid
flowchart TB
    j["Subscribed"] --> lab["its label"]
    l["Level"] --> bars["its bars, moving as sound flows"]
```

### Hear

```rust
impl Operable for Hear {
    type Outcome = Hearing;
    async fn operate(self, scope: &Scope) -> Hearing {
        let Hear(job_id) = self;
        let trial = scope.run(Tries(job_id.clone())).await;
        let mut tries = Vec::new();
        for backend in trial.backend_vector {
            let backend_name = backend.backend_name.clone();
            let transcribe = Transcribe { job_id: job_id.clone(), backend, term_vector: trial.term_vector.clone() };
            let failing = match scope.send(transcribe).await {
                Ok(Transcription::Heard(heard)) => {
                    let transcript = Transcript { backend_name, provider_id_option: heard.provider_id_option, text: heard.text };
                    return Hearing::Heard(Heard_Data { transcript, try_vector: tries });
                }
                Ok(Transcription::Failure(failure)) => Failing::Failure(failure),
                Err(unobserved) => Failing::Unobserved(unobserved),
            };
            let failed = Try { backend_name, failing };
            scope.send(Notify(Notice::BackendFailed(failed.clone()))).await.ok();
            tries.push(failed);
        }
        scope.send(Notify(Notice::Exhausted(job_id))).await.ok();
        Hearing::Exhausted(tries)
    }
}
```
