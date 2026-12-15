---
description: The Flow Nexus — the Nexus that launches, names, tracks and ends flows and carries every message between them — or a permaflow, a message, a side flow, a hook or the Capsule.
dependencies: [vision:flow-nexus-messaging:0, vision:flow-mcp:0, vision:faculty-name:0, vision:faculty-list:0]
---

## What it does

```mermaid
flowchart TB
    a["Address: Aspect, Topic, Model"] -- "{ Psyche core Fable }" --> f["one permaflow"]
    a -- "{ Mind core Opus }, { Psyche core Astra }" --> g["any model in any aspect"]
```

```mermaid
flowchart TB
    a["a Flow Nexus"] -- "carries every message between" --> x["the flows it holds"]
    b["another Flow Nexus"] -- "carries every message between" --> y["the flows it holds"]
    t["a thread, of any faculty"] -- "never designs" --> g["a bridge that joins two nexuses"]
```

The Flow Nexus sets up and starts a model flow: its working
directory, system prompt, training files and instruction prompt.

The Flow Nexus is the Nexus that manages flows. A flow is one run of a permaflow; the component is named for what it manages. A flow the living asks for is launched, properly and surely. The Flow Nexus holds the lock on flows.

The Flow Nexus is for starting flows cheaply: clean flows, specialized flows and refreshed flows, each with a clean on-point context, which yields higher-quality output. A flow is taken down as easily as it is started. Starting flows is the cornerstone of the system.

A flow runs one model, linear and very limited. An agent is a whole being, a lot more than that. Many flows, properly structured and orchestrated, together resemble a synthetic intelligence, synthesized from human knowledge and mathematical probability.

The Capsule is the component that makes where a flow runs. Its first embodiment is the semi-sandbox: only the credential files are copied, everything else is recreated, with its own sockets and store, running light models.

Herdr is one backend of the Capsule, the component that gives a flow its place to run; the backend may be exchanged.

The Flow Nexus manages permaflows. A permaflow is one address, { Aspect Topic Model }, that continues through several flows one after another; the flow is its current run. The default topic is core: the permanent topic, the thing that keeps the machine going, the last topic to stand.

A topic is an open enum: the constant topics, core among them, are fixed, and the users and the machine extend the set with camelCase identifiers.

A topic's name is a camelCase identifier, uncapitalized. A flow's id is the hash of the harness's session id, kept to six characters and lengthened when two collide, so a transcript is found from the flow id. Every call to the Flow Nexus is identified by the calling process. Anybody may call the Flow Nexus, a flow for its own refresh among them: because the CLI checks the calling process, a flow refreshes itself safely.

In the chat a flow is named by its permaflow, and the flow id almost disappears from it; the id is for the ledger and for finding the transcript.

A flow that starts fresh reads everything its work needs before it works. Its predecessor's crystallization spares it that reading. A down permaflow stays down until Start; requests rejected as Down are not part of its next start.

The Flow Nexus exposes everything from the harness, the bare input: a flow is started, stopped and sent a message through the Flow Nexus, the one send path.

The flow that finishes messages the flow that needs to know.

## Starting flows

A Nexus component decides the system prompt and everything about a
launch, replacing the harness's subagents with specialized harnesses
launched with specialized system prompts.

The address names the model, Fable, Opus, Sonnet, Haiku, Astra, Sol, Luna or Terra, in every aspect: a Psyche core Astra and a Mind core Fable are both addresses. A launch names the permaflow, the context modules composed into its prompts, and a brief of a small paragraph; the Nexus composes the prompt from its module registry.

The Flow Nexus's configuration holds, for each permaflow, its purpose, beside its modules; the Flow Nexus composes them with the brief into the first prompt, and the instruction for the first response belongs to that composition.

A fresh flow's first prompt carries the context modules relevant to it, of any kind except spirit and intent, which sit in the system prompt.

```mermaid
flowchart TB
    a["Flow"] -- "composes into the first prompt" --> b["context modules of any kind except spirit and intent"]
    b -- "starts" --> c["a fresh flow"]
```

A fresh flow starts with every context module its permaflow is bound to, all loaded at its start: much of it in its system prompt, the rest in its first prompt, or in as many prompts as it takes, sent one right after another, so that its start is one model call.

A simplified flow is a kind of flow made for judgment alone: it starts with a system prompt of its own, it has no regular tool, and its response is its message.

A flow is specified whole, in Datom, by a domain-specific language in Ethos: its system prompt, its default context modules and its variations. The flow ethos holds the specification.

The system prompt is composed of modules of several types, and what a harness calls a skill overlaps with them.
Its anatomy is drawn up in ethos from a study of system prompts of every kind, each line placed by what it is and by the kind of guidance it belongs to.
Where the harness allows it, a part of a main flow's system prompt is the main flow's alone and is not passed down to its subagents.

Every flow has a topic; a flow with no special topic has the topic core, the heart of its aspect. A topic is a core:Name, a camelCaseExpression checked when created. A flow's title is one datom struct of its aspect, topic, model and flow id: `{ Psyche core Opus <id> }`.

Who speaks to whom is vision:aspects:0'. Version 0 refuses no request by its address; the routes are version 1's, in the complex definition.

```
[ Launch.LaunchRequest Rehearse.LaunchRequest ]
[ Launched.FlowId
  Rehearsed.Command.String
  Unstarted.HarnessError.String ]
```

Rehearsed is the shell command, whole.

Unstarted is a launch the harness refused; HarnessError is what the harness said, whole.

```datom
Unstarted.
  «model does not support effort max»
```

```
Rehearse.{
  { Psyche core Fable }
  «brief» }
Rehearsed.
  «herdr --session main agent start … -- --dangerously-skip-permissions --system-prompt-file /…/bundle --model … --effort …»
```

A harness is described in configuration: every feature it has, and what leaving that feature out does to the launch, a flag or a variable. The Nexus holds no feature and no effect of its own; it reads the effect from the declaration and composes the launch from the names a permaflow lists. A new harness, or a new version of one, is a new declaration. Where two features share one flag, the composition emits that flag once, with the names merged.

A permaflow is one definition: everything the Flow Nexus holds about one address is in it. Configuration changes one value at a time: one permaflow is added, replaced or removed alone, and one value of one permaflow, a module among them, is changed alone, by naming the address and the value. The change takes effect at the permaflow's next flow.

```mermaid
flowchart TB
    a["Configure.Amend: an address and one change"] -- "changes" --> b["one value of one permaflow"]
    c["Configure.Permaflow: one definition, whole"] -- "adds or replaces" --> d["one permaflow"]
    b -- "takes effect at" --> e["that permaflow's next flow"]
    d -- "takes effect at" --> e
```

```ethos
Library
[ flow:[ Address ] ]
[ HarnessName.[ Claude Codex OpenCode Pi ]
  FeatureName.String
  Effect.[
    Flag.String
    Environment.{ Name.String Value.String } ]
  Feature.{ FeatureName Effect }
  Harness.{
    HarnessName
    Features.Vector< Feature > }
  Root.String
  ModuleName.String
  Purpose.String
  Kind.[ Regular Simplified ]
  Continuity.[ Maintained OneShot ]
  Effort.[ Default Native.String ]
  ModelEffort.{ Model Effort }
  Permaflow.{
    Address
    Option< Root >
    HarnessName
    LeaveOuts.Vector< FeatureName >
    SystemModules.Vector< ModuleName >
    PromptModules.Vector< ModuleName >
    Purpose
    Kind
    Continuity
    Effort } ]
[]
[]
```

A HarnessName names a harness and a FeatureName a feature; an Effect is what leaving the feature out does to the launch, a Flag or an Environment variable set for the harness alone, and a Harness is the declaration of every feature it has. Root is the flow's working directory, a ModuleName is a context module by its name, type, topic and version, and a Purpose is what the permaflow is for, composed into its first prompt. A simplified Kind judges alone, with no regular tool, and Continuity is Maintained or OneShot. Once started, a Maintained permaflow keeps a running flow while it is maintained. A OneShot flow runs its work and goes down when it finishes. Neither kind starts from down except by Start. A Permaflow's SystemModules are composed into the system prompt and its PromptModules into the first prompt.

An Effort is Default or Native: the harness's own spelling of a level, kept as written and passed to the harness unchanged. The harness alone judges it: a level the model does not support ends the launch Unstarted. A model's Effort is configuration, one value for each model, and Default there is the harness's own. A Permaflow's Effort is its own, and Default there is its model's. The code holds no effort and no list of levels.

```ethos
Signal
[ flow:[
    Address
    Root
    HarnessName
    FeatureName
    ModuleName
    Purpose
    Kind
    Continuity
    Effort
    Permaflow
    Harness ] ]
[ Configure.Set ]
[ Configured.Set
  ConfigureRefused.[
    UnknownPermaflow.Address
    UnknownHarness.HarnessName
    UnknownFeature.FeatureName
    UnknownModule.ModuleName ] ]
[ Set.[
    Permaflow
    RemovePermaflow.Address
    Harness
    RemoveHarness.HarnessName
    ModelEffort
    Amend.{ Address Change } ]
  Change.[
    Workspace.Option< Root >
    HarnessName
    Purpose
    Kind
    Continuity
    Effort
    Add.Element
    Remove.Element ]
  Element.[
    SystemModule.ModuleName
    PromptModule.ModuleName
    LeaveOut.FeatureName ] ]
```

Configure takes one change at a time, and Configured answers the change made. A Set is one permaflow, whole, added or replaced, one harness, whole, added or replaced, or an Amend of one value of one permaflow; a Change is a single value replaced, or an element appended to its list or removed from it.

The first line below adds one module to one permaflow and the second is its answer; the third sets its purpose; the fourth removes one permaflow.

```datom
Configure.Amend.{
  { Psyche core Fable }
  Add.PromptModule.vision:energy-nexus:1 }
Configured.Amend.{
  { Psyche core Fable }
  Add.PromptModule.vision:energy-nexus:1 }
Configure.Amend.{
  { Psyche core Fable }
  Purpose.«Designs with the living.» }
Configure.Amend.{
  { Psyche core Fable }
  Effort.Native.max }
Configure.ModelEffort.{ Sol Native.xhigh }
Configure.RemovePermaflow.{ Psyche book Haiku }
```

```datom
Configure.Harness.{
  Claude
  [ { Artifact
      Flag.
        «--disallowedTools Artifact,ArtifactComments,ArtifactData» }
    { Bash Flag.«--disallowedTools Bash» }
    { ClaudeMd
      Environment.{
        CLAUDE_CODE_DISABLE_CLAUDE_MDS
        1 } }
    { GitInstructions
      Environment.{
        CLAUDE_CODE_DISABLE_GIT_INSTRUCTIONS
        1 } } ] }

Configure.Permaflow.{
  { Psyche book Haiku }
  Some.«/home/li/book»
  Claude
  [ ClaudeMd GitInstructions ]
  [ spirit:core:0 ]
  [ knowledge:book:0 ]
  «Publishes books.»
  Regular
  OneShot
  Default }

Configure.Permaflow.{
  { Psyche core Fable }
  None
  Claude
  [ Artifact ClaudeMd GitInstructions ]
  [ spirit:core:0 intent:fable:0 ]
  [ vision:psyche:0 ]
  «Designs with the living.»
  Regular
  Maintained
  Native.high }
```

## One block, with the startup skills in it

A flow starts from one startup prompt: a single block of text. Some skills are startup skills: they are given to particular flows at their start and never to their subflows. A startup skill enters through the startup prompt.

## Repository and context modules

The flow repository holds the machinery of the Flow Nexus and is a runtime repository.
Every context module lives outside it, the basic modules included, so that a module changes live.
The basic modules give our own take on how an agent behaves in a harness, replacing the prompt the harnesses build in.

Every harness event reaches the Flow Nexus through the harness's hooks calling the Flow CLI, so the Flow Nexus knows each flow's state as it changes; a marked block landing in a transcript becomes an action, a book among them. A hook may carry content, the last message among it, ephemeral: acted on or dropped, never stored. Which hooks are installed is configuration.

While a fresh flow is being started the permaflow is locked. When it cannot start, the old flow stays as it is and the investigator is told, so every permaflow keeps a flow.

A request is open from its delivery until the Result or Done that answers it, and it is the permaflow's, not the flow's: a successor's first prompt carries, after the crystallization, every request delivered to its predecessors and still open, each with the id it was delivered under, so the same Result or Done answers it. A Task's minutes keep running across the refresh.

The successor's first prompt, after the crystallization, holds the open requests, oldest first.

```datom
[ { Sender.{ Psyche core Opus }
    Soft.Task.{
      k7ph
      240
      «Move every active Rust repository onto build-base …» } }
  { Sender.{ Psyche core Opus }
    Soft.Order.{
      m2qa
      «Land the Git server line …» } } ]
```

```mermaid
flowchart TB
    r["a request delivered to the flow"] -- "is open until" --> a["its Result or Done"]
    f["the flow refreshes"] -- "the Nexus carries, with the crystallization" --> s["the successor's first prompt: every open request, same ids"]
    s -- "answers with" --> a
```

## A superseded flow is closed

An abandoned, duplicated or superseded flow is closed, archived and deregistered.

## Herdr holds the panes

Herdr is the third-party terminal workspace every flow runs in, one pane per flow. Herdr is used as it is: a low-level tool that receives finished commands from the translator and holds no logic of ours; every fact about a launch is the Nexus's, decided on the Nexus's types.

## A real-world test of the Flow Nexus

A build of the Flow Nexus is tested in a testing capsule of its own: its own Herdr pane and session, the testing store, built in Nix. In it, several cheap, low-effort Codex and Claude flows message one another and start flows. The test shows whether the prompts, the system prompts and the tools are right, and which features are missing. Its findings return to the reimplementation, which is tested again.

The stable Flow Nexus keeps running while variants are tested.

## The Flow Nexus's unit

A Flow Nexus unit Wants Curriculum, a soft dependency, and reconnects to Curriculum when it returns, so a Curriculum restart leaves every Flow Nexus running.

```ini
[Unit]
Wants=curriculum-nexus.service
After=curriculum-nexus.service
```

## A permission prompt is a launch failure

A permission prompt reaching the living is a launch failure.

## HarnessReset: a thread's harness reopened on the same session

```mermaid
flowchart TB
    h["HarnessReset"] -- "closes" --> p["the thread's harness process"]
    h -- "reopens it on" --> s["the same session, its conversation kept"]
    r["Refresh"] -- "starts" --> f["a fresh flow, from its crystallization"]
```

```datom
HarnessReset.{ Design FlowZero }
```

## Debugging

Everything that may need debugging, changing or reconfiguring is reached through an operation on the ordinary socket or the meta socket. The flow id and the delivery id are the Nexus's own; a debugging query exposes them when one must be explicit.

## What a refresh carries

A refresh carries the flow's important presentations and illustrations, and the basic skills. The basic skills are everything a flow needs.

## The Flow Nexus's parts

The library, shared by the three parts:

```ethos
Library
[]
[ FlowId.String
  Topic.String
  Aspect.[ Psyche Mind Field ]
  Model.[
    Fable
    Opus
    Sonnet
    Haiku
    Astra
    Sol
    Luna
    Terra ]
  Address.{ Aspect Topic Model }
  Event.[ Started Stopped ] ]
[]
[]
```

A FlowId is the hash of the native session id, six characters.

Signal, what the Flow Nexus says:

```ethos
Signal
[ flow:[ FlowId Address Event ] ]
[ Launch.LaunchRequest
  Report.{ FlowId Event } ]
[ Launched.FlowId
  Refused.[ NoCapsule AddressBusy.Address ]
  Reported ]
[ LaunchRequest.{ Address Brief.String } ]
```

Operation, what the Flow Nexus does:

```ethos
Operation
[ flow:[ FlowId Address Event ] ]
[ Start.{ Address Capsule }
  Record.{ FlowId Event } ]
[ Started.FlowId
  Recorded
  Failed.[ CapsuleRefused StoreRefused ] ]
[ Capsule.{
    Home.String
    Login.Vector< String > } ]
```

Matrix, what the Flow Nexus remembers:

```ethos
Matrix
[ flow:[ FlowId Address Event ] ]
[ Flow.{
    FlowId
    Address
    State.[ Running Ended ]
    Vector< Event > }
  Answer.[ Succeeded Failed ] ]
```

In the steps below, 1 is an Input, typed at the CLI and sent as signal; 2 is an Operation, from Signal's intend; 3 is the Change Operation handing Matrix its record; 4 is Matrix's answer to the Operation; 5 is the Outcome; and 6 is the Output, from Signal's answer, to the CLI.

```datom
Launch.{
  { Psyche core Fable }
  «Draft the Nexus book» }
Start.{
  { Psyche core Fable }
  { /home/li/primary [] } }
Flow.{
  15c0ce
  { Psyche core Fable }
  Running
  [ Started ] }
Succeeded
Started.15c0ce
Launched.15c0ce
```

A launch can be rehearsed: the same input, asked as a dry run, answers with the whole command the Flow Nexus would run and runs nothing. From that command an agent starts the flow by hand, changed however the Flow Nexus does not yet support. The answer is one string, the command line as the shell is to receive it, quoted for the shell inside.

## The Flow Nexus sends no notification unasked; a flow asks what it needs to know

```mermaid
flowchart TB
    d["something was done: work cancelled, closed, delivered, finished"] -- "the Flow Nexus, unasked, notifies" --> z["no flow"]
    f["a flow that needs to know where a thing stands"] -- "asks, when it needs it" --> n["the Flow Nexus"]
    n -- "answers, once" --> f
    m["an automated message"] -- "stays in the context of every flow it reaches" --> x["dear"]
```

The Flow Nexus sends no notification that was not asked for. The answer to a call is the whole of what its caller is told, and no message follows it. A flow that needs to know where a thing stands asks, when it needs to know; the Designer above all is sent no notification of what got done.

An automated message is dear: it stays in the context of every flow it reaches. So every notification the Flow Nexus can send is configuration, and its quiet setting is the default.

## The simple request sends no notification

```mermaid
flowchart TB
    s["a flow sends work, the simple form"] -- "is delivered; done or cancelled, its sender is sent" --> q["no notification"]
    v["a flow sends work, the verbose form, naming the outcomes it wants to be notified of"] -- "is delivered with an id" --> r["the receiver"]
    r -- "says it is done" --> n["the Flow Nexus"]
    c["another cancels it"] -- "Cancel" --> n
    n -- "the outcome is among those the sender named" --> t["the sender is notified, once"]
    n -- "the outcome is not among them" --> q
```

Every request has a simple form and may have a verbose one. The simple form is free of noise: its sender is sent no notification. Whatever adds noise is asked for, in the verbose form, which sets out as configuration each notification its sender receives.

```mermaid
flowchart TB
    w["Work: the quiet request"] -- "done or cancelled" --> q["no notification"]
    n["NotifiedWork: the simple notified request"] -- "done or cancelled" --> d["one notification, to the Nexus's default notification destination for that type"]
    v["NotifiedWorkWithDestinations: the verbose request"] -- "names each type it wants notified, and for each" --> c["one destination or several"]
    c -- "the work has an outcome of a named type" --> t["one notification to each destination named for it"]
    c -- "the outcome's type was not named" --> q
```

```ethos sketch
Types
[ Work.String
  NotifiedWork.String
  Notified.{
    NotificationType
    Vector< Address > }
  NotifiedWorkWithDestinations.{
    String
    Vector< Notified > }
  WorkNotification.{
    RequestId
    NotificationType
    For.Address } ]
```

Work is quiet. NotifiedWork is as simple, the work alone: every type of notification goes to the Nexus's default notification destination for it. NotifiedWorkWithDestinations is the verbose one: the work, then each type of notification it asks for, with the destinations it goes to. A WorkNotification names the work by its id, its type, and the flow whose work it was. A flow is never notified of what it did itself: a sender that cancels its own work has the answer to its call.

Work sent quietly; work notified to the default notification destinations; work whose finishing is notified to two flows the request names; and a notification, as it reaches a destination. The texts, the addresses and the id are examples.

```datom
Send.{
  { Mind core Sol }
  Soft.Work.«Review the drain fix.» }
Send.{
  { Mind core Sol }
  Soft.NotifiedWork.«Review the drain fix.» }
Send.{
  { Mind core Sol }
  Soft.NotifiedWorkWithDestinations.{
    «Review the drain fix.»
    [ { WorkDone
        [ { Psyche heartbeat Luna }
          { Psyche core Astra } ] } ] } }
[ { Notification
    Soft.WorkNotification.{
      k7ph
      WorkDone
      { Psyche core Fable } } } ]
```

## A notification goes to a destination

```mermaid
flowchart TB
    n["a notification of one type"] -- "the request named destinations for that type" --> a["each of those destinations"]
    n -- "the request named none" --> d["the Nexus's default notification destination for that type"]
    d -- "may be" --> h["the heartbeat, a cheap flow"]
```

A notification goes to a destination, which is a flow. The Flow Nexus holds one default notification destination for each type of notification, for all its flows, set as configuration and changed there while the Nexus runs.

```ethos sketch
Types
[ NotificationType.[ WorkDone WorkCancelled ]
  DefaultNotificationDestination.{
    NotificationType
    Address } ]
```

Notifications of finished work sent to the heartbeat. The address is an example.

```datom
Configure.DefaultNotificationDestination.{
  WorkDone
  { Psyche heartbeat Luna } }
```

## A flow is a thought flow

A flow is a thought flow of a thinking machine, run in one session of a harness. A permaflow is the series of flows under one address, and the thought continues through the series: each flow ends in a crystallization and the next starts from it. A flow with a goal unachieved is acting; a flow with none is resting.

A session is what a harness sets up to run a flow: dry until its first prompt is submitted, and flowing from then.

```mermaid
flowchart TB
    p["a permaflow: one address"] -- "is a series of" --> f["flows: each one session"]
    f -- "ends in" --> c["a crystallization"]
    c -- "starts the next" --> f
```

## The efficient window

Each model has an efficient window: the size of context within which a flow is worth continuing. Its upper end is set below the size at which the harness compacts on its own. A flow goes cold when its cache life has passed since its last turn. The window, the cache life and the margin are configuration, one record per model; the investigator is the address told of what went wrong.

```ethos
Library
[ flow:[ Model Address ModuleName ] ]
[ Tokens.Integer
  Minutes.Integer
  EfficientWindow.{
    Model
    UpperEnd.Tokens
    CacheLife.Minutes
    CoolingMargin.Minutes }
  CrystallizationGuide.{ Address ModuleName }
  Investigator.Address ]
[]
[]
```

A CrystallizationGuide names, for one permaflow, the module that says how its kind of flow crystallizes. The figures and the module name below are examples.

```datom
EfficientWindow.{ Sol 150000 30 5 }
CrystallizationGuide.{
  { Mind flowNexus Sol }
  knowledge:crystallization-implementer:0 }
Investigator.{ Psyche core Opus }
```

## A flow's state is a record of events

The Flow Nexus holds a flow's state as the last of its transitions, each recorded with the event that caused it, for every harness alike. The harness's Nexus tells it, by subscription, each event of a session and the state it leaves; the Flow Nexus's own clock and the requests it delivers are causes as well.

```mermaid
flowchart TB
    h["Harness Nexus: Changed, a session, its event, its state"] -- "state Flowing.Working, or Flowing.Waiting on work in flight" --> w["Reported.Working, with the context's size"]
    h -- "state Flowing.Rested" --> i["Reported.Idle, with the context's size"]
    h -- "event Compacted" --> c["Reported.Compacting"]
    h -- "state Ended" --> e["Reported.Ended"]
    h -- "state Dry" --> s["Reported.Started"]
    i -- "inside the window" --> k["the cooling clock is set"]
```

```ethos
Matrix
[ flow:[ FlowId Address RequestId ] ]
[ Tokens.Integer
  Moment.Integer
  NextAct.String
  Onward.[ Continuing.NextAct Resting ]
  Event.[
    Started
    Working.Tokens
    Idle.Tokens
    Compacting
    Ended ]
  Cause.[
    Reported.Event
    CoolingDue
    Arrived.RequestId
    Crystallized.Onward
    Overridden ]
  State.[
    Acting
    Resting
    Crystallizing
    Asleep
    Down ]
  Transition.{ State Cause Moment }
  Flow.{
    FlowId
    Address
    Vector< Transition > } ]
```

## A resting flow crystallizes before it goes cold

When a flow comes to rest inside its window, the Flow Nexus sets one clock, the cooling margin short of the cache life, and sends the flow nothing. A request that arrives is delivered and cancels the clock. When the clock fires, or at once when the flow rests past the upper end, the Flow Nexus asks the flow to crystallize, once, with its guide's text in the same prompt. The flow answers that it rests, and its crystallization is kept. When a OneShot flow has finished its work, its harness is closed and the permaflow is Asleep. A Maintained flow remains running at rest, with its pane on screen for the living to read.

```mermaid
flowchart TB
    a["Acting"] -- "the harness reports Idle, with the context's size" --> r["Resting"]
    r -- "inside the window: the Nexus sets the cooling clock" --> k["Resting, clock running"]
    k -- "a request arrives: clock cancelled, delivered" --> a
    k -- "the clock fires, before the cache lapses" --> c["Crystallizing"]
    r -- "past the upper end: at once" --> c
    c -- "OneShot has finished and answers Resting" --> s["Asleep: crystallization kept"]
    c -- "Maintained answers Resting" --> m["Resting: still running"]
```

The Flow Nexus asks, and the flow answers; the request names the guide and the file to write.

```ethos
Signal
[ flow:[ RequestId ModuleName Onward ] ]
[ Crystallized.{ RequestId Onward } ]
[ Slept Continued ]
[ FilePath.String
  Crystallize.{ RequestId ModuleName FilePath } ]
```

```datom
[ { Notification
    MiddleAbrupt.Crystallize.{
      c4d1
      knowledge:crystallization-implementer:0
      «flows/5441e0/crystallization.md» } } ]
Crystallized.{ c4d1 Resting }
Slept
```

## An acting flow continues in a fresh flow

When an acting flow's context reaches the upper end of its window, the Flow Nexus asks it to crystallize, once, at its next tool boundary. The flow finishes what it has in hand, crystallizes with its goal and its next act, and answers that it continues; the Flow Nexus starts a fresh flow of the same permaflow from that crystallization and the open requests, and closes the old flow when the new one reports Started. No flow is ended for its size alone.

When the harness announces a compaction, the Flow Nexus asks for the crystallization then, pressing, and tells the investigator; crystallization is the flow's own compaction, made by its kind's guide.

```mermaid
flowchart TB
    w["the harness reports Working, the context's size at the upper end"] -- "Nexus sends Crystallize, once, MiddleAbrupt" --> c["Crystallizing"]
    h["the harness reports Compacting"] -- "Nexus sends Crystallize, HardAbrupt, and tells the investigator" --> c
    c -- "the flow answers Continuing, its next act named" --> n["a fresh flow: crystallization, then the open requests"]
    n -- "reports Started" --> x["the old flow is closed"]
    n -- "acts in its first turn" --> a["Acting"]
```

```datom
Crystallized.{
  c4d1
  Continuing.
    «Run the codec tests, then mend the two that fail.» }
Continued
```

A flow started to continue acts in its first turn. One that reports Idle after Started with no Working between them is a useless refresh, and the investigator is told.

## A permaflow can be Down

A permaflow can be Down: its crystals are kept, no flow of it runs, and none is started until it is asked for.

Two requests move it there and back.

```ethos
TakeDown.Address
Start.Address
```

TakeDown ends the flow at that address, as it is, and keeps its crystals. Start begins a fresh flow from those crystals, and from nothing else.

```mermaid
flowchart TB
    k["Keep: the crystals"] --> d(("Down"))
    t["TakeDown.Address"] --> d
    s["Start.Address"] --> f["a fresh flow, crystals in its first prompt"]
    d --> f
```

## A down permaflow stays down

Start alone starts a flow at an address with no running flow. Send to that address answers Down and keeps nothing. An acting or resting flow receives the request itself.

```mermaid
flowchart TB
    m["a request for a permaflow"] -- "no running flow" --> q["Down, to the sender"]
    b["Start, given by hand"] -- "starts" --> f["a fresh flow"]
    m -- "Resting" --> d["delivered to the same flow"]
    m -- "Acting" --> d
    m -- "Crystallizing" --> q2["queued for the flow that follows"]
```

## The override panel

Whatever the Flow Nexus holds or does on its own can be set or done by hand on the meta socket, so that a fault is worked through the Nexus and never around it. Each override is recorded as a transition with its cause, Overridden. Hold is the shutdown switch: the Flow Nexus stops acting on its own, its clocks, its deliveries and its launches, and still answers; Resume lets it act again.

```ethos
Signal
[ flow:[ FlowId Address State ] ]
[ SetState.{ FlowId State }
  CrystallizeNow.FlowId
  Renew.Address
  Close.FlowId
  Deliver.Address
  Unlock.Address
  Forget.FlowId
  Hold
  Resume ]
[ StateSet.{ FlowId State }
  Asked.FlowId
  Renewed.FlowId
  Closed.FlowId
  Delivered.Address
  Unlocked.Address
  Forgotten.FlowId
  Held
  Resumed
  Refused.[
    UnknownFlow.FlowId
    UnknownAddress.Address ] ]
[]
```

```mermaid
flowchart TB
    s["SetState"] -- "corrects" --> a["the state the Nexus holds for a flow"]
    c["CrystallizeNow"] -- "asks a flow, whatever its state, for" --> b["its crystallization"]
    r["Renew"] -- "starts, from its crystallization" --> d["a fresh flow of a permaflow"]
    r -- "closes" --> e["the old flow"]
    x["Close"] -- "closes" --> h["a flow's harness"]
    f["Forget"] -- "does not touch" --> h
    f -- "removes" --> g["the record of a flow"]
    v["Deliver"] -- "hands a permaflow, now" --> q["its queue"]
    u["Unlock"] -- "releases" --> l["a permaflow's lock"]
```

```mermaid
flowchart TB
    o["the owner, at the meta client"] -- "SetState, CrystallizeNow, Renew, Close, Deliver, Unlock, Forget" --> n["the Flow Nexus"]
    n -- "records the transition, cause Overridden" --> m["Matrix"]
    o -- "Hold" --> h["the Nexus stops acting on its own, and still answers"]
    h -- "Resume" --> n
```

The flow that was held as working, corrected and renewed through the Nexus:

```datom
SetState.{ 5441e0 Resting }
StateSet.{ 5441e0 Resting }
Renew.{ Mind flowNexus Sol }
Renewed.918fa4
```
