---
description: Which repositories are active: the ones worked on and run now, where effort on build, tests and upkeep is spent; every other repository is left as it is.
visibility: legacy-harness
---

The active repositories, under github.com/LiGoldragon:

- protos, datom-codec, signal: the parsing and wire layers
- signal-transport: the transport split from signal, which lojix runs on
- ethos-zero: the ethos generator
- nexus: the library that defines the core of a Nexus, its shared traits among it
- flow, with signal-flow and meta-signal-flow: the Flow Nexus, its clients and its contracts
- capsule-nexus, belief-nexus, each with its signal- and meta-signal- contract repositories: the Nexuses of the complex, version 1
- Curriculum, with signal-curriculum-nexus and meta-signal-curriculum-nexus: Curriculum, version 1
- orchestrate, with signal-orchestrate and meta-signal-orchestrate: Orchestrate, which locks the work across repositories
- lojix, with signal-lojix and meta-signal-lojix: Lojix, which builds and deploys the hosts
- horizon-rs: horizon-lib, the cluster definition Lojix reads
- matrix-engine: Matrix, the database engine of a Nexus
- energy-nexus, with signal-energy-nexus and meta-signal-energy-nexus: the Energy Nexus
- listener, with listener-library, signal-listener, meta-signal-listener and listener-tests: the Listener, version 1, listener-library holding the types its contracts and its implementation share, and listener-tests its independent contract and Matrix scenarios
- book-nexus, with signal-book-nexus and meta-signal-book-nexus: the book tools
- codex-harness-nexus, with signal-codex-harness-nexus and meta-signal-codex-harness-nexus, and harness-nexus-library, the types the Harness Nexuses and the Flow Nexus share: the Codex Harness Nexus
- claude-harness-nexus: the Claude Harness Nexus
- message-nexus, with signal-message-nexus, its contract holding the message and loom crates, and message-nexus-tests; message-nexus and message-nexus-tests are on the branch notion-message: the Message Nexus
- communication-nexus, with signal-communication-nexus and meta-signal-communication-nexus: the Communication Nexus, by which the machine reaches the living over Matrix
- the test repository of each Nexus above, named <nexus>-tests: its tests
- translator: the translator capsule-nexus and belief-nexus run
- sema: version 0
- criomos: the hosts
- criomos-home: the Home, the user environment CriomOS pins
- criomos-horizon-config: the Horizon catalogue and cluster document CriomOS pins for its generic live installs
- psyche-belief, mind-belief, field-belief: the context modules

A repository not on this list is not maintained; a change wanted in it begins by putting it on the list.
