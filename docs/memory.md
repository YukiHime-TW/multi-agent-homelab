# Memory

## One database per agent

Each agent that wants long-term memory runs its **own** PostgreSQL container
with the pgvector extension, bound to localhost (or the tailnet for the Pi
agent). Agents have separate credentials and do not read each other's data.

Two tables, kept apart on purpose:

| Table | Contents |
|---|---|
| `mem` | Things the agent decided to remember: commitments, boundaries, decisions |
| `convo` | Searchable copies of the agent's own past conversation text (no tool output, no hidden reasoning; secret-looking strings are masked on ingest) |

Every row stores two timestamps: when the thing **happened** and when it was
**recorded**. Mixing them up was a real source of confusion early on.

## Shared embedding service

A single local embedding service on the desktop turns text into vectors for
every agent. One model in memory instead of ten, and no text leaves the machine.

| | |
|---|---|
| Model | `sentence-transformers/paraphrase-multilingual-mpnet-base-v2` (768 dimensions, Apache-2.0, about 1 GB) |
| Runtime | [fastembed](https://github.com/qdrant/fastembed) on ONNX Runtime, CPU only; no GPU needed |
| Model files | One shared copy in a common folder; agents never download their own |
| Service | A small HTTP endpoint (`/embed`, `/health`), bound to the tailnet |
| Startup | Launched by a scheduled task at sign-in; retries on its own if binding fails |

## Recall

```mermaid
flowchart LR
  Q["Prompt / wake-up"] --> H["Session hook"]
  H --> E["Embedding service"]
  E --> V["Vector search<br/>(pgvector)"]
  H --> K["Keyword search"]
  V --> M["Merge + rank"]
  K --> M
  M --> C["Short background note<br/>injected into the session"]
```

- On each wake-up, a hook routes the request to the agent's own recall script.
- Recall runs two searches: **vector similarity** (good for paraphrases and
  mixed languages) and **keyword match** (good for names, numbers, and IDs).
- The two ranked lists are merged with **reciprocal rank fusion (RRF)**: each
  result scores the sum of 1/(k + rank) over the lists it appears in.
- Keyword extraction for Chinese text uses overlapping two- and three-character
  fragments and skips fragments containing function words. Alphanumeric tokens
  (file names, IDs) take priority.
- If the embedding service does not answer, recall falls back to keywords only
  instead of failing.
- The result is injected as a clearly labelled background note. It is context,
  not an instruction, and never counts as the human's words.
- When asked "what did I say about X?", agents recall first and then answer,
  citing time and source line so the claim can be checked.

## Dreaming (nightly consolidation)

Once a night, a scheduled pass reviews the day: it promotes durable facts and
commitments into `mem`, notes open threads for the morning, and leaves the raw
history untouched. Rules:

- Consolidation **adds** summaries; it never rewrites, trims, or deletes source history.
- Private material stays in the owning agent's database.

### Duplicate and related memories

When tidying `mem`, pairs of entries are flagged by cosine similarity:

| Threshold | Proposal |
|---|---|
| ≥ 0.86 | Likely duplicate: suggest merging |
| ≥ 0.80 | Possibly related: suggest linking |

Lesson learned: this model scores entries on the **same topic** highly even
when they describe different events. Most "related" proposals turned out to be
same topic, different fact. Proposals are therefore checked against the full
text, never accepted on score alone.

## Failure handling

If the memory database is unreachable, agents first check that the container
runtime is up. They do not create replacement containers on an empty data disk,
because that would hide the real fault. The embedding service retries binding
on its own at login.
