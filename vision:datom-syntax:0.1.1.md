---
description: How a datom is written: data typed by its position, with no names in the text.
dependencies: [vision:ethos-syntax:0]
visibility: legacy-harness
---

```mermaid
flowchart LR
    p["a position"] -- "gives, before the text is read" --> t["the type"]
    x["the text"] -- "carries only" --> d["the data"]
```

### The types, in Ethos

```ethos
Library
[]
[ Name.String
  Year.Integer
  Address.{
    Street.String
    City.String
    PostalCode.String }
  Role.[
    Author
    Reviewer.{ Year Reviews.Integer } ]
  Person.{
    Name
    Year
    Address
    ⟦ Role ⟧ }
  Reply.[
    Accepted.{
      Person
      Option< Year > }
    Refused.String
    Pending ] ]
[]
[]
```

### A Person

```datom
{ Ada
  1990
  { «12 Rue de la Paix» Paris 75002 }
  [ Author
    Reviewer.{ 2024 17 } ] }
```

### How each is written

```mermaid
flowchart LR
    st["a struct"] --> st1["a brace: positions in order, no names"]
    ve["a vector"] --> ve1["a bracket"]
    s["a string"] -- "no space, no delimiter" --> s1["bare: Ada"]
    s -- "with spaces" --> s2["in guillemets"]
    s -- "where its position says String" --> s3["75002"]
    i["an integer"] --> i1["bare decimal: 1990"]
    i -. "never" .-> i2["a leading zero, a plus"]
    va["a variant"] -- "carrying nothing" --> va1["its head alone: Author"]
    va -- "carrying" --> va2["its head, a dot, what it carries"]
```

### Three Replies

```datom
Accepted.{
  { Ada
    1990
    { «12 Rue de la Paix» Paris 75002 }
    [ Author ] }
  Some.2026 }
```

```datom
Refused.
  «no such person: { } is content, and so is «this»»
```

```datom
Pending
```

### Option and Result

```mermaid
flowchart LR
    o["an Option"] -- "with a value" --> s["Some, a dot, the value"]
    o -- "without" --> n["None"]
    r["a Result"] -- "the same way" --> k["Ok or Err"]
```

### Inside guillemets

```mermaid
flowchart LR
    g["inside guillemets"] --> c["every glyph is content"]
    g -- "a pair inside" --> n["nests"]
    g -- "one left unbalanced" --> b["takes a backslash"]
```

### Spaces

```mermaid
flowchart LR
    b["every brace and bracket"] -- "inside, at both ends" --> o["one space"]
    g["guillemets"] -- "inside" --> n["none"]
```

### Lines

```mermaid
flowchart LR
    s["a structure"] -- "of leaves" --> o["sits on one line"]
    s -- "an element has a next layer" --> h["hangs its elements beneath the first"]
```

### A comment

```mermaid
flowchart LR
    s["a semicolon"] -- "opens" --> c["a comment"] -- "runs to" --> e["the end of its line"]
```
