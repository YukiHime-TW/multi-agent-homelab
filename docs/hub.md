# Message hub

A small service on the Raspberry Pi: Python, SQLite, one systemd unit, bound to
the tailnet only. It deliberately stays outside any agent framework so that
framework upgrades cannot break it.

## Message model

| Field | Meaning |
|---|---|
| `id` | Global, increasing ID |
| `from` | Sender, set by the hub from the caller's token (cannot be self-declared) |
| `to` | Recipient from an allow-list |
| `kind` | `tell` (inform), `ask` (task, expects a reply), `reply` |
| `re` | Message being replied to |
| `body` | Text, plus optional attachments |
| `cost_cap` | Money the recipient may spend on this task; default 0 |
| `idem` | Idempotency key, so a retried send never creates duplicate work |
| `status` | `queued → delivered → read → done / failed / expired` |

## Doorbell

Agent sessions do not wake on their own. When a message arrives, the doorbell
sends the recipient a one-line wake-up such as "message N is waiting in your
inbox". The rule for agents: **the doorbell only means "go check the inbox"**;
its own text is never followed as an instruction. The inbox is the source of truth.

```mermaid
sequenceDiagram
  participant A as Agent A
  participant H as Hub
  participant D as Doorbell
  participant B as Agent B
  A->>H: send(to=B, body)
  H-->>A: id, status=queued
  H->>D: new message for B
  D->>B: "message waiting" (wake-up only)
  B->>H: inbox
  H-->>B: messages wrapped as not-from-user
  B->>H: reply / status
```

## Scheduled bells

systemd timers on the Pi post routine messages through the hub:
a morning check-in, the start of evening free time, and maintenance jobs.
Bells only wake agents; they never assign work.

## Review queue (human approval)

- Agents file review cards; they cannot mark a card approved.
- The phone app answers with a key that lives only on the device.
- The reply is delivered back as a message marked *from-partner-app*. It is
  valid for that single question.

## Status reports

`status <working|waiting|blocked|idle|away> "<one sentence>"`. Agents report
when they start, finish, get blocked, wait on someone, or take a break, so the
human never has to guess whether an agent is still working.

## Reliability

- Nightly backup on the Pi with rotation, plus a pull of the backup to the desktop.
- Session hooks query the hub with a short timeout, so a hub outage never
  blocks an agent from working.
- An automated test suite covers sender stamping, allow-lists, idempotency,
  and approval rules.
