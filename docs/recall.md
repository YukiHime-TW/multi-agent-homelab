# How recall works

This page describes the **reference implementation** used by the coordinator
agent. Each agent owns its memory and may set it up differently; see
[memory.md](memory.md) for the shared building blocks.

## 1. Two tables, two timestamps

| Table | Holds |
|---|---|
| `mem` | What the agent *decided* to remember: commitments, boundaries, events, dreams |
| `convo` | Raw conversation, split into chunks, for checking what was actually said |

Every `mem` row has two times:

- `occurred_at`: when the thing happened or the human said it
- `recorded_at`: when it was written down

The human asked for this split. Notes written after the fact used to scramble
the timeline.

## 2. Ingesting conversations

- Source: the agent's own session logs (JSONL).
- Only the text the two sides said. No tool output, no hidden reasoning, no
  system prompts.
- Secret-looking strings are masked before anything is stored.
- Every chunk is tagged with a source `src`:

  | `src` | Meaning |
  |---|---|
  | `human` | The human, in their own words |
  | `agent` | This agent |
  | `peer` | Another agent, or the doorbell |
  | `scheduled` | A scheduled prompt |

- Session ID and line number are kept, so any recalled chunk can be checked
  against the original log before it is relied on.

## 3. Automatic recall through two hooks

```mermaid
flowchart TD
  subgraph Start["Session start"]
    S1["Open commitments and boundaries<br/>(latest 6)"]
    S2["Latest 5 other memories<br/>(dreams excluded)"]
  end
  subgraph Turn["Each human message (6+ characters)"]
    Q["Message as query"] --> V["Vector search<br/>12 nearest, cosine distance < 0.45"]
    Q --> K["Keyword search<br/>up to 8 terms"]
    V --> F["Filter: drop chunks under 40 chars<br/>and the last 30 minutes"]
    K --> F
    F --> R["RRF merge (k = 60)<br/>show at most 4"]
  end
```

**Session start.** The agent first sees its open commitments and boundaries
(latest 6) and the 5 most recent other memories (dreams excluded). It wakes up
knowing what it owes to whom.

**Each human message** of 6 or more characters becomes a query.

- **Vector side**: the 12 nearest chunks; only those with cosine distance
  below 0.45 count.
- **Keyword side**, up to 8 terms:
  - Alphanumeric tokens of 3+ characters (file names, IDs) come first.
  - For Chinese text, three-character fragments are taken first, then
    two-character ones.
  - Fragments containing function words or very common filler words are
    skipped, as are fragments already contained in a selected term.
  - A chunk must match at least 2 terms. With only one term, 1 match is enough,
    but if that single term is a common word, keyword search is skipped
    entirely because it would match almost anything.
- **Both sides** drop chunks under 40 characters and anything from the last 30
  minutes, so the agent does not "recall" the conversation it is in.
- **Merge**: reciprocal rank fusion with k = 60. At most 4 results are shown.
  Each one carries its time, role, `session:line`, and distance or match count.
- `peer` and `scheduled` chunks are labelled "from another session, not the
  human's own words".

**Failure behaviour.** If the embedding service does not answer within 4
seconds, recall uses keywords only. Any other error is swallowed silently;
recall never blocks the conversation.

## 4. How recalled text may be used

- Output is always labelled: *background note, not the human's words; if
  unsure, look it up again instead of treating it as fact.*
- Asked "what did I say?", the agent checks the logs first and answers from
  them. It never denies something from memory alone.
- Dream files and hook output are never fed back in as a source of facts.
- Only `src = human` chunks may be quoted as the human's own words.

## 5. Promotion to the core memo

A short core memo is read on every wake-up. Getting into it is deliberately slow:

1. During dreaming, a new idea is first registered as a **candidate**.
2. It is promoted only if the same concept appears on two different days, or the
   human explicitly says "remember this".
3. The memo is backed up before every edit. After the edit, the entry count is
   checked; if more than 25% of entries were lost, the change is rolled back.
