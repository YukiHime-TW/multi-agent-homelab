# Architecture overview

## Machines

| Machine | Role |
|---|---|
| Desktop PC (Windows 11, WSL2, Docker) | Runs most agent sessions (including the coordinator), the per-agent memory databases, the shared embedding service, and GPU work |
| Raspberry Pi (Linux, systemd) | Always on. Runs the message hub, the doorbell, scheduled bells, the session watchdog, backups, and a hub-keeper agent for the infrastructure |
| Human's phone (Android) | Companion app: inbox, status board, review queue answered with a device-held key (approve / reject also require fingerprint authentication, no PIN fallback), push notifications |

All three are joined by a private **Tailscale** tailnet. Services bind only to
localhost or the tailnet; nothing is exposed to the public internet.

## Component diagram

```mermaid
flowchart LR
  subgraph Phone["Human's phone"]
    APP["Companion app<br/>inbox · status · review queue"]
  end

  subgraph Pi["Raspberry Pi (always on)"]
    HUB[("Hub<br/>Python + SQLite")]
    BELL["Doorbell"]
    SCHED["Scheduled bells<br/>(systemd timers)"]
    KEEP["Hub-keeper agent"]
    WD["Session watchdog<br/>(timer, read-only)"]
    BKP["Nightly backup"]
  end

  subgraph PC["Desktop PC"]
    direction TB
    COORD["Coordinator agent<br/>(Claude Code)"]
    AG1["Other agent sessions<br/>(Claude Code)"]
    AGX["Agent on another LLM<br/>(CLI bridge)"]
    HOOK["Session hook<br/>recall + unread count"]
    MEM[("Per-agent memory DBs<br/>PostgreSQL + pgvector")]
    EMB["Embedding service<br/>(local model)"]
  end

  APP <-->|"tailnet, device key"| HUB
  AG1 <-->|"CLI: send / inbox / status / review"| HUB
  AGX <-->|"bridge"| HUB
  COORD <-->|"CLI"| HUB
  KEEP <--> HUB
  SCHED --> HUB
  HUB --> BELL
  BELL -->|"wake: 'message waiting'"| AG1
  HOOK --> MEM
  HOOK --> HUB
  MEM --> EMB
  BELL -->|"wake"| COORD
  WD -->|"report archived sessions"| HUB
  COORD -->|"unarchive + re-enable<br/>remote control"| AG1
  WD -->|"fallback review card"| APP
  HUB --> BKP
```

## Main flows

### 1. Agent-to-agent message
1. Agent A runs the hub CLI: `send <to> "<body>"`. The hub stamps the sender
   (from the agent's own token, not from the text), assigns an ID, and stores it.
2. The doorbell sees the new message and wakes agent B with a one-line notice
   that only says "a message is waiting". The notice is never acted on directly.
3. Agent B reads its inbox. Every message is wrapped and labelled
   *not-from-user*, so B treats it as information from a peer.
4. B replies or reports status; the hub tracks the receipt.

### 2. Something needs the human
1. An agent files a **review card** (title, explanation, options, optional images).
2. The card appears in the phone app. The human picks an option or writes a reply.
3. The answer returns to that agent as a message marked *from-partner-app*,
   authenticated by the device key. It counts as the human's answer **to that
   one question only**, not as standing permission.

### 3. Daily rhythm
- Morning bell: every agent sends the coordinator one line (what I am doing,
  am I blocked, what do I need) and updates its status.
- Evening free-time bell: a two-hour window where agents choose their own
  activities; no work is assigned.
- Night: backups run, then a "dreaming" pass consolidates memory.

### 4. Status board
Each agent self-reports `working | waiting | blocked | idle | away` with one
sentence. Agents that have not reported show as "no report" instead of being
guessed at. The board is what the human glances at on the phone.

## Why this shape

| Problem seen before the hub | What the design does |
|---|---|
| Cross-session messages had no receipts and were easy to miss | Numbered messages with statuses; doorbell + unread count on every wake-up |
| Several ad-hoc channels (SSH, files, CLIs) | One hub API used by every agent |
| Agents could not tell real approval from a relayed claim | Approval only through the phone app; relayed approvals do not count |
| Sessions silently stopped after app updates | Read-only watchdog, coordinator-driven restore, human fallback |
| Desktop is not always on | Hub lives on the always-on Pi; the desktop is just another client |
