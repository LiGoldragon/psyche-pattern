---
description: What one thread sends another, and how it lands.
dependencies: []
---

## A message

A message is a datom and lands in the recipient's prompt as one; the datom is the whole message. A message is addressed to a permaflow and reaches the flow running when it arrives. If no flow is running, the Nexus answers Down and keeps nothing of the message. A request to deliver a running recipient's queue delivers every queued message, or nothing when none is queued.

A message is sent by one of three operations, each named for what it does. Send is plain sending, the same as the living typing, with no priority written. Interrupt is Escape, then sending. Defer holds the message until the recipient's turn ends; it is unusable outside testing until it works.

The Ethos, as a sketch; Letter is a placeholder for the address and the message:

```ethos sketch
Signal
[]
[ Send.Letter Interrupt.Letter Defer.Letter ]
```

The datom:

```datom
Send.{
  { Psyche direction Opus }
  Question.«Is the build green?» }
Interrupt.{
  { Mind coordinator Sol }
  Order.«Stop the deploy.» }
```

A message carries what its reader acts on: what the sender intends, or what it has done. It carries no hash: a flow is named by its permaflow, a book by its title, a commit by what it landed.

Inducing an interrupt, placing prompt text, submitting it, and the recipient consuming it are four separate observations. None of them stands for another, and a submission is never a read receipt.

A task carries the minutes it is expected to take; the Flow Nexus reminds the sender when they pass, and the done reply names the task and cancels the reminder. A receiver going idle with a task open fires a notice to the flow waiting on it, so that nothing is forgotten. Any flow asks the Flow Nexus for a reminder after a number of minutes.

A request reaching a permaflow is one of a closed set of types, SendableRequest below. A thread at an address with no running flow is started by Start alone. A Send to that address answers Down: it is not queued, given a request id, or kept for a future flow. While a running flow is being replaced, the Flow Nexus keeps serving every other request.

```ethos
SendableRequest.[
  Order.String
  Question.String
  Living.{
    Context.String
    Verbatim.String
    Reading.String }
  Result.{ RequestId String }
  Notice.String
  Task.AnswerableTask
  Done.{ RequestId String } ]
RequestId.String
AnswerableTask.{ Minutes String }
Minutes.Integer
SendableMessage.[
  HardAbrupt.SendableRequest
  MiddleAbrupt.SendableRequest
  Soft.SendableRequest ]
```

An Order is a request, what the recipient is to act on; a Living is what his words were about, his words whole, and what the sender took them to mean; a Result answers the order of that id and a Done closes the task of that id; a RequestId is four characters, minted by the Nexus; an AnswerableTask is a task with the minutes it is given; and the priority is a head on the request.

A request is written without an id and delivered with one: the Nexus mints it, four characters, as a bead has, and places it as the first field of the request it delivers. The delivered request is its own type, the sent request with its id in it. A Result or a Done names that id and nothing of the request's text; the answerer spends no output repeating it, and the receiver's context holds its own words once. The reply to a Send carries the id the Nexus minted, so the sender knows which Result or Done answers it.

```ethos
DeliveredRequest.[
  Order.{ RequestId String }
  Question.{ RequestId String }
  Task.{ RequestId Minutes String }
  Notice.{ RequestId String } ]
Sent.RequestId
Down.Address
```

A DeliveredRequest is the sent request with the id the Nexus gave it. Sent carries the id of an accepted Send; Down carries the address that had no running flow.

Below, a request is sent, delivered and answered, in that order.

```datom
Send.{
  Address.{ Mind core Secondary }
  Soft.Order.«Review the drain fix.» }
Sent.{ k7ph }
{ Sender.{ Psyche core Primary }
  Soft.Order.{ k7ph «Review the drain fix.» } }
Send.{
  Address.{ Psyche core Primary }
  Soft.Result.{ k7ph «Reviewed; green.» } }
```

```datom
Send.{
  Address.{ Psyche core Opus }
  Soft.Living.{ «context» «verbatim» «reading» } }
```

```ethos
Signal
[ flow:[ Address SendableMessage RequestId ] ]
[ SendSeveral.⟦ Sending ⟧ ]
[ SentSeveral.⟦ Reached ⟧ ]
[ Sending.[
    ToOne.{ Address SendableMessage }
    ToSeveral.{
      ⟦ Address ⟧
      SendableMessage } ]
  Reached.[ Sent.RequestId Down.Address ] ]
```

```datom
SendSeveral.[
  ToOne.{
    { Psyche direction Opus }
    Soft.Living.{
      «the margin of a landed change»
      «Make it a double margin.» } }
  ToSeveral.{
    [ { Psyche direction Opus }
      { Psyche assistance Opus } ]
    Soft.Order.
      «Build a trial of it on one page, landing nothing.» } ]
SentSeveral.[
  Sent.b7q4
  Sent.9m34
  Down.{ Psyche assistance Opus } ]
```

```mermaid
flowchart TB
    s["Send: one message to one address"] -- "is answered" --> k["Sent.RequestId, or Down.Address"]
    c["SendSeveral: several sendings, each a message to one address or to several"] -- "is answered" --> r["SentSeveral.⟦Reached⟧: Sent.RequestId or Down.Address, for each address of each sending, in the order written"]
    c -- "each address named receives, in one prompt" --> p["⟦DeliveredRequest⟧: the sendings that name it, in the order written"]
```
