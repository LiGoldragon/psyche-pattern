---
description: What an ethos file generates: the Rust of each declaration, trait and root.
---

## Ethos and the Rust it generates are shown apart

An example shows the Ethos file and the Rust it generates as two blocks, each named for what it is: the Ethos, then the Rust generated from it.

The Ethos:

```
Library
[ std:[ Clonable Sendable Serializable ] ]
[]
[ Processable< [ Clonable Sendable ]
    Serializable >.[] ]
[]
```

The Rust generated from it:

```rust
pub trait Processable<A: Clone + Send, B: Serialize> { /* … */ }
```

In the Rust, the trait's identity is its name and its constraints, two generic parameters with their bounds: what ethos writes as the bounds alone, Rust writes as a named parameter carrying them, and the parameter names are Rust's need, not the trait's.

The generated code writes each imported name fully qualified: `:protos:String` appears as `protos::String`, `:datom:Datom` as `datom::Datom`.

```ethos
Library
[ signal_flow:signal:[ Input Output ]
  signal_flow:[ Call Caller ] ]
```

```rust
pub mod signal { pub enum Input { … } pub enum Output { … } }
pub struct Call { … }
```

A file is its own namespace, named for the file: everything `signal.ethos` of flow declares or generates is in `:flow:signal:`. A file named for its crate is the crate's own namespace, as `protos.ethos` is `:protos:`.

So a repository holds as many contracts as it has files, and two of its files may declare one name.

```ethos
Library
[ :flow:signal:[ Input Output FlowName ]
  :flow:meta:[ Input Output ] ]
[]
[]
[]
```

```rust
pub mod signal {
    pub enum Input { /* … */ }
    pub enum Output { /* … */ }
    pub struct FlowName(pub String);
}
pub mod meta {
    pub enum Input { /* … */ }
    pub enum Output { /* … */ }
}
```

A declaration turns into the Rust type with named fields, bearing the
datom traits through the derive, which Ethos Zero emits with the type.
A field is named after its type in snake case; a constructed type
type-first, `string_vector`, `lock_option`; a repeated type as first
and second.

The Ethos:

```
Library
[]
[ LockId.Integer
  LockName.String
  Lock.{
    LockId
    LockName
    ⟦ String ⟧
    Option< Lock > }
  Generation.{ String String } ]
[]
[]
```

The Rust generated from it:

```rust
#[derive(Datomizable, Compositional)] pub struct LockId(pub Integer);
#[derive(Datomizable, Compositional)] pub struct LockName(pub String);
#[derive(Datomizable, Compositional)]
pub struct Lock { pub lock_id: LockId, pub lock_name: LockName, pub string_vector: Vec<String>, pub lock_option: Option<Box<Lock>> }
#[derive(Datomizable, Compositional)]
pub struct Generation { pub first_string: String, pub second_string: String }
```

The Option<Lock> position of Lock is boxed, since the position closes a by-value cycle.

The inline struct or enum is
a full type whose derived name carries an underscore, non-idiomatic
for a Rust type, so it never collides and reads at a glance as
inferred from the sugar.

The Ethos:

```
Signal
[]
[ Lock.LockRequest
  Give.{ LockId FlowId }
  Release.LockId
  ReleaseAll.FlowId
  Observe ]
[ Locked.Lock
  Given.Lock
  Released.Lock
  ReleasedAll.⟦Lock⟧
  Observed.⟦Lock⟧
  Overlapped.Lock
  Faulty.LockPath
  Unknown.LockId ]
[ LockId.Integer
  LockName.String
  FlowId.String
  LockPath.String
  LockReason.String
  LockRequest.{ LockName FlowId ⟦LockPath⟧ LockReason }
  Lock.{ LockId LockName FlowId ⟦LockPath⟧ LockReason } ]
```

The Rust generated from it:

```rust
#[rustfmt::skip]
#[derive(rkyv::Archive, rkyv::Serialize, rkyv::Deserialize, Clone, Debug, PartialEq, Eq, Hash)]
#[cfg_attr(
    feature = "datom",
    derive(datom_codec::Datomizable, datom_codec::Compositional)
)]
pub struct Give_Data {
    pub lock_id: LockId,
    pub flow_id: FlowId,
}
#[rustfmt::skip]
#[derive(rkyv::Archive, rkyv::Serialize, rkyv::Deserialize, Clone, Debug, PartialEq, Eq, Hash)]
#[cfg_attr(
    feature = "datom",
    derive(datom_codec::Datomizable, datom_codec::Compositional)
)]
pub enum Input {
    Lock(LockRequest),
    Give(Give_Data),
    Release(LockId),
    ReleaseAll(FlowId),
    Observe,
}
```

The Ethos:

```
Library
[]
[ FilePath.String
  SyntaxError.⟦ FilePath ⟧
  GenerationFailure.[ SyntaxError Unwritable ] ]
[]
[]
```

The Rust generated from it:

```rust
#[derive(Datomizable, Compositional)] pub struct FilePath(pub String);
#[derive(Datomizable, Compositional)] pub struct SyntaxError(pub Vec<FilePath>);
#[derive(Datomizable, Compositional)]
pub enum GenerationFailure { SyntaxError(SyntaxError), Unwritable }
```

The Ethos:

```
Library
[]
[ FilePath.String
  GenerationFailure.[
    SyntaxError.⟦ FilePath ⟧
    Unwritable.{ FilePath String } ] ]
[]
[]
```

The Rust generated from it:

```rust
#[derive(Datomizable, Compositional)] pub struct FilePath(pub String);
#[derive(Datomizable, Compositional)]
pub struct Unwritable_Data { pub file_path: FilePath, pub string: String }
#[derive(Datomizable, Compositional)]
pub enum GenerationFailure { SyntaxError(Vec<FilePath>), Unwritable(Unwritable_Data) }
```

## Every declared type bears both traits

Ethos Zero emits `Datomizable` and `Compositional` on every struct and
enum it generates, so every ethos-declared type always bears both traits.

```rust
#[cfg_attr(
    feature = "datom",
    derive(datom_codec::Datomizable, datom_codec::Compositional)
)]
pub struct LockId(pub i64);
```

## The datom traits are compiled in only where text is spoken

A generated signal library bears `Datomizable` and `Compositional`
conditionally, under a feature the CLI and client enable and the Nexus
does not. The Nexus compiles the same types without any
textualization capability and without datom-codec as a dependency.

```rust
#[cfg_attr(
    feature = "datom",
    derive(datom_codec::Datomizable, datom_codec::Compositional)
)]
pub enum Input {
    Lock(LockRequest),
    Give(Give_Data),
    Release(LockId),
    ReleaseAll(FlowId),
    Observe,
}
```
```toml
signal-flow = { workspace = true, features = ["datom"] }
signal-flow.workspace = true
```

Ethos Zero emits the Rust above into the signal crate; the first manifest line is the CLI's, with the datom feature, and the second is the Nexus's, without it.

The Ethos:

```
Signal
[]
[ Lock.LockRequest
  Give.{ LockId FlowId }
  Release.LockId
  ReleaseAll.FlowId
  Observe ]
[ Locked.Lock
  Given.Lock
  Released.Lock
  ReleasedAll.⟦Lock⟧
  Observed.⟦Lock⟧
  Overlapped.Lock
  Faulty.LockPath
  Unknown.LockId ]
[ LockId.Integer
  LockName.String
  FlowId.String
  LockPath.String
  LockReason.String
  LockRequest.{ LockName FlowId ⟦LockPath⟧ LockReason }
  Lock.{ LockId LockName FlowId ⟦LockPath⟧ LockReason } ]
```

The Rust generated from it:

```rust
#[rustfmt::skip]
#[derive(rkyv::Archive, rkyv::Serialize, rkyv::Deserialize, Clone, Debug, PartialEq, Eq, Hash)]
#[cfg_attr(
    feature = "datom",
    derive(datom_codec::Datomizable, datom_codec::Compositional)
)]
pub enum Input {
    Lock(LockRequest),
    Give(Give_Data),
    Release(LockId),
    ReleaseAll(FlowId),
    Observe,
}
#[rustfmt::skip]
#[derive(rkyv::Archive, rkyv::Serialize, rkyv::Deserialize, Clone, Debug, PartialEq, Eq, Hash)]
#[cfg_attr(
    feature = "datom",
    derive(datom_codec::Datomizable, datom_codec::Compositional)
)]
pub enum Output {
    Locked(Lock),
    Given(Lock),
    Released(Lock),
    ReleasedAll(alloc::vec::Vec<Lock>),
    Observed(alloc::vec::Vec<Lock>),
    Overlapped(Lock),
    Faulty(LockPath),
    Unknown(LockId),
}
```

The generated Rust carries a compile-time assertion that the
type bears the trait; the interaction body is hand-written Rust.

The Ethos:

```
Library
[]
[ Record.{ String Integer } ]
[ Summarizable.[
    summarize.[ String ] ] ]
[ Record.[ Summarizable ] ]
```

The Rust generated from it:

```rust
#[derive(Datomizable, Compositional)]
pub struct Record { pub string: String, pub integer: Integer }
pub trait Summarizable { fn summarize(&self) -> String; }
const _: () = {
    fn assert_record_summarizable<T: Summarizable>() {}
    let _ = assert_record_summarizable::<Record>;
};
```

The Ethos:

```
  Publishing.{ []
               [ State Change ]
               []
               [ create:{ [ State Capacity ] [ Result<Self CapacityRefusal> ] }
                 publish.{ [ Change ] [ Reached ] }
                 resize!{ [ Capacity ] [ Result<Reached CapacityRefusal> ] }
                 open.[ Stream<State Change> ] ] }
```

The Rust generated from it:

```rust
#[rustfmt::skip]
pub trait Publishing {
    type State;
    type Change;
    fn create(
        input_0: Self::State,
        input_1: Capacity,
    ) -> core::result::Result<Self, CapacityRefusal>
    where
        Self: Sized;
    fn publish(&self, input: Self::Change) -> Reached;
    fn resize(
        &mut self,
        input: Capacity,
    ) -> core::result::Result<Reached, CapacityRefusal>;
    fn open(&self) -> signal::Stream<Self::State, Self::Change>;
}
```

The Ethos:

```
  Relocating.{ [ Sized ]             ; a move is declared by naming both ends of it
               []
               []
               [ declared:{ [ String String ] [ Self ] } ] }  ; origin, then destination
```

The Rust generated from it:

```rust
#[rustfmt::skip]
pub trait Relocating: Sized {
    fn declared(input_0: alloc::string::String, input_1: alloc::string::String) -> Self
    where
        Self: Sized;
}
```

```mermaid
flowchart TB
    a["a type declared in an Ethos file"] -- "in Matrix" --> b["bears Memorizable"]
    a -- "in Signal" --> c["bears Answerable or Deliverable"]
    a -- "in Emission" --> f["bears Emittable"]
    b -- "generated with the type, never written" --> e["the Rust type and its trait impl"]
    c -- "generated with the type, never written" --> e
    f -- "generated with the type, never written" --> e
```

The Ethos:

```ethos
Emission
[]
[ RefreshContexts.RefreshProgram ]
[ ContextsRefreshed.RefreshOutcome ]
[ RefreshProgram.String
  RefreshOutcome.[ Refreshed Failed Unstarted.String ] ]
```

The Rust generated from it:

```rust
#[rustfmt::skip]
#[derive(rkyv::Archive, rkyv::Serialize, rkyv::Deserialize, Clone, Debug, PartialEq, Eq, PartialOrd, Ord, Hash)]
#[cfg_attr(
    feature = "datom",
    derive(datom_codec::Datomizable, datom_codec::Compositional)
)]
pub struct RefreshProgram(pub alloc::string::String);
#[rustfmt::skip]
pub trait Emitted {
    type Outcome;
}
#[rustfmt::skip]
pub trait Emittable<Translator>: Emitted {
    fn emit(&self, translator: &Translator) -> Self::Outcome;
}
#[rustfmt::skip]
impl Emitted for RefreshProgram {
    type Outcome = RefreshOutcome;
}
    impl translator_contract::Emittable for Emission {
        type Outcome = Outcome;

        fn emit(&self) -> Outcome {
            match self {
                Emission::RefreshContexts(program) => Outcome::ContextsRefreshed(program.run()),
            }
        }
    }
```

The Rust generated from it:

```rust
impl Memorizable for Flow { /* generated */ }
```

The Ethos:

```
Library
[]
[ Sink.{ String Integer } ]
[ Summarizable.[
    summarize.[ String ] ]
  Fillable.[
    create:[ Self ] ] ]
[ Sink.[ Summarizable Fillable ] ]
```

The Rust generated from it:

```rust
const _: () = {
    fn assert_sink_summarizable<T: Summarizable>() {}
    let _ = assert_sink_summarizable::<Sink>;
    fn assert_sink_fillable<T: Fillable>() {}
    let _ = assert_sink_fillable::<Sink>;
};
```
