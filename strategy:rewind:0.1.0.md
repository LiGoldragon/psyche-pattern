---
module: strategy:rewind:0
description: How an anchor is made, how an attempt is run from it, and how what was read from cache is known.
---

## An anchor

```mermaid
flowchart TB
    a["an anchor is made"] -- "a Claude process is started, its input left open" --> s["the session: named by the id in its first event"]
    a -- "each piece of the start, in order" --> m["a regular turn: the next is sent only when the machine has answered this one"]
    m -- "the last reply" --> k["the message the anchor is kept up to"]
    s -- "with it" --> k
```

```sh
claude -p --verbose --input-format stream-json --output-format stream-json --replay-user-messages
```

## An attempt

```mermaid
flowchart TB
    t["a try is run"] -- "another process: the same project, the same setting" --> f["a fork of the session, cut after the kept reply: a session of its own"]
    f -- "the handover, when there is one" --> c["a message that asks no answer"]
    f -- "the question" --> q["a regular message, under an id of its own"]
```

```sh
claude -p --verbose --input-format stream-json --output-format stream-json --replay-user-messages \
  --resume "$SESSION" --resume-session-at "$KEPT" --fork-session
```

```json
{"type":"user","uuid":"<message id>","parent_tool_use_id":null,"shouldQuery":false,"message":{"role":"user","content":[{"type":"text","text":"<handover>"}]}}
```

```mermaid
flowchart TB
    q["the result that names the id of the question"] -- "success, and no error" --> r["its result text is the response"]
    q -- "an error" --> x["the try failed: with what the result says"]
    q -- "it has not come when the time allowed is over" --> y["the try failed: the process is ended"]
```

## The next anchor

```mermaid
flowchart TB
    e["a good block is stacked"] -- "a fork of the session, cut after the kept reply" --> f["a session of its own"]
    e -- "each good block, in order" --> m["a regular turn, answered, in the fork"]
    f -- "with the last reply" --> k["the next anchor"]
    m -- "the last reply" --> k
```

## What was read from cache

```mermaid
flowchart TB
    c["an anchor, attempted with something new after it each time"] -- "it ends in a reply of the machine" --> y["read from cache at every attempt: only what follows it is written"]
    c -- "it ends in messages that ask no answer" --> n["written to cache whole at every attempt"]
    c -- "its shared part is in the system prompt, above the boundary line" --> u["not measured"]
```

Measured with Haiku, on the subscription, a new question at every attempt:

```
the anchor ends in             read from cache   written to cache
a reply of the machine         20,497            73
  and an extra message after   20,497            1,220
messages that ask no answer    2,438             17,955
  and an extra message after   2,438             19,103
```

Eight attempts of one anchor that ends in messages that ask no answer, the same question each time:

```mermaid
xychart-beta
    title "Tokens read from cache, by attempt"
    x-axis [1, 2, 3, 4, 5, 6, 7, 8]
    y-axis "tokens" 0 --> 21000
    bar [2357, 2438, 20421, 20421, 20421, 20421, 20421, 20421]
```

```
usage.cache_read_input_tokens       read from cache
usage.cache_creation_input_tokens   written to cache: not a hit
```

## What it decides by

By intent:configuration:0:

```mermaid
flowchart TB
    v["what the system decides by"] -- "the model, the effort, the system prompt" --> s["the setting of the anchor: the same for all its tries"]
    v -- "the time an attempt is allowed, the project the processes run in" --> d["data of the system, changed while it runs"]
```
