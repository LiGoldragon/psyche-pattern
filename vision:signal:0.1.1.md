---
description: Signal — the binary messaging layer, its inputs and outputs, meta signal or protocol.
---

## Name

The serialized form is called signal.

## What signal is

Signal is the messaging layer: fully binary, portable rkyv fixed
across endianness, fully typed with both sides knowing the full schema.
It is one step from the
composition, beside the text chain.

## Input and output

A Signal declares inputs and outputs.

```
Signal
[ :translator:[ Caller PeerBinding UserId PeerId ]   ; imports: shared authenticated identity
  :nexus:[ Unobserved ] ]                            ;   and an emission no outcome was observed for
[ Register.ModuleSource                              ; inputs: register a source, or furnish a workspace
  Resolve.⟦ ModuleName ⟧
  Furnish.FurnishRequest
  Subscribe ]
[ Registered.ModuleSource                            ; outputs: every other input receives one answer
  Resolved.Resolution
  Furnished.FurnishedWorkspace
  Subscribed.Stream<Workspaces Furnishing>           ; the owner's furnished workspaces, then each furnishing
  MatrixAfterPublication
  Refused.Refusal
  Unobserved ]                                       ; the input's own emission, its outcome not observed
```

## Text and signal

The textual form is datom; a CLI actualizes it and sends signal; a
Nexus speaks only Signal.

## Meta signal

The meta signal is always present: the daemon is configured only over
its meta surface.
