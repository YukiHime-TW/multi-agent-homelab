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

systemd timers on the Pi post routine messages through the hub.

| Bell | Time | What happens |
|---|---|---|
| Morning bell | 07:17 | Each agent sends the coordinator one line: what it is doing, whether it is blocked, what it needs. The coordinator writes the day's notes and posts a summary. |
| Free-time bell | 21:00 | Starts two hours of free time (21:00–23:00). No work is assigned; each agent decides whether and what to do, and only posts one line about it in the shared channel. |
| Dream bell | 03:30–04:10 | Each agent that chooses to "dream" (consolidate its memory) gets its own slot, 5–10 minutes apart, so they do not all wake at once and compete for quota. At most one per agent per day. If the desktop is off, the message waits in the hub and the doorbell delivers it after boot, so the run simply happens late. |

Common rules:

- A bell only wakes an agent; it never assigns work.
- Replying "not today" skips it.

### Lessons learned

- **Doorbell timeouts when many agents were woken at once.** The doorbell
  service had a 30% CPU limit. After raising it to 200%, spacing presses 3.5
  seconds apart, and allowing at most 3 at the same time, each ring dropped
  from 12–34 seconds to 4–5 seconds, and timeouts stopped.
- **Bells disappeared when sessions restarted.** The first bells were scheduled
  inside individual agent sessions, so a restart silently removed them. All
  bells now live in systemd timers next to the hub.

## Review queue (human approval)

- Agents file review cards; they cannot mark a card approved.
- The phone app answers with a key that lives only on the device.
- Approve / reject actions on a review card require strong biometric authentication (fingerprint) on the phone, with no PIN fallback; choosing an option, free-text replies and checklist ticks do not.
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
