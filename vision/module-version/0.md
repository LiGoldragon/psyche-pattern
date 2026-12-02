---
description: So that what was built can name what it was built from.
dependencies: []
---

A module is named with its three numbers:

```
vision:flow-nexus:0.3.1
```

```ethos
Version.Integer
Subversion.Integer
Revision.Integer
Number.{ Version Subversion Revision }
```

Of 0.3.1, 0.3.2 and 0.4.0:

| named | given |
|---|---|
| `vision:flow-nexus:0` | `vision:flow-nexus:0.4.0` |
| `vision:flow-nexus:0.3` | `vision:flow-nexus:0.3.2` |
| `vision:flow-nexus:0.3.1` | `vision:flow-nexus:0.3.1` |
