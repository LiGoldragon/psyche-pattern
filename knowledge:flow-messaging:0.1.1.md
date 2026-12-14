---
description: Send a message to a thread.
visibility: skill
---

A request goes to the `flow` command or the Flow MCP tool; the Datom is the same either way.

```datom
Metaflows
Listed.[
  { Direction System }
  { Code FlowNexus } ]
```

```datom
MetaflowsWithIds
ListedWithIds.[
  { { Direction System }
    Awake.7f727a } ]
```

```datom
Current.{ Psyche direction Opus }
Current.Awake.7f727a
```

```datom
Send.{
  { Direction System }
  Notice.«It's landed.» }
SendAccepted.{ x5kx 1821 Queued }
```

```datom
Send.{
  { Direction System }
  Question.«Is the build green?» }
SendAccepted.{ k7ph 1822 Queued }
```

```datom
Send.{
  { Code FlowNexus }
  Task.{ 30 «Review the fix.» } }
SendAccepted.{ m2x9 1823 Queued }
```

```datom
Question.{
  { Assistance Sol }
  k7ph
  «Is the build green?» }
Send.{
  { Assistance Sol }
  Result.{ k7ph «Yes, green.» } }
```

```datom
Task.{
  { Assistance Sol }
  m2x9
  30
  «Review the fix.» }
Send.{
  { Assistance Sol }
  Done.{ m2x9 «Reviewed.» } }
```

```datom
Interrupt.{
  { Code FlowNexus }
  Order.«Stop the deploy.» }
```

```datom
Send.{
  { Direction System }
  Living.{
    «what his words were about»
    «his words» } }
```

```datom
Send.{
  { Field gathering Luna }
  Notice.«The fix is landed.» }
Down.{ Field gathering Luna }
```

SendSeveral sends several requests in one call, each to one address, ToOne, or to several, ToSeveral. It is answered with one result per address, in the order written: Sent names the request's id and means admitted, not delivered or read; Down or Refused stands for that address alone.

```datom
SendSeveral.[
  ToOne.{
    { Direction System }
    Notice.«It's landed.» }
  ToSeveral.{
    [ { Code FlowNexus }
      { Field gathering Luna } ]
    Question.«Is the build green?» } ]
SentSeveral.[
  Sent.x5kx
  Sent.k7ph
  Down.{ Field gathering Luna } ]
```
