# Session watchdog and auto-recovery

## The problem

Most agents are long-running sessions inside a desktop app. When the app
updates itself, sessions can come back **archived**, with remote control
turned off. Because the doorbell reaches a session through remote control, an
archived agent simply goes silent: messages queue up, the doorbell rings, and
nobody answers.

The root cause was found by lining up the operating system's app-package
deployment events with the archive timestamps: they were about four seconds apart.

## Who does what

| Part | Where | Does | Does not |
|---|---|---|---|
| Watchdog | Raspberry Pi, systemd timer every 10 minutes | Reads the session list; reports archived sessions to the hub; raises a fallback review card | Unarchive anything, change any setting |
| Coordinator agent | Desktop | Unarchives the session, re-enables remote control, wakes it, confirms the doorbell works | Act without a watchdog report or a human request |
| Human | Phone app | Handles the fallback case | — |

## Flow

```mermaid
sequenceDiagram
  participant W as Watchdog (Pi, every 10 min)
  participant H as Hub
  participant C as Coordinator (desktop)
  participant S as Archived agent session
  participant P as Human (phone app)

  W->>W: read session list (read-only)
  W->>H: report: session X archived
  H->>C: doorbell
  C->>S: unarchive
  C->>S: re-enable remote control
  C->>S: wake-up message
  C->>H: test message to X
  H->>S: doorbell (confirms delivery works)
  alt coordinator itself archived, or report unhandled for 15 min
    W->>P: review card: manual recovery needed
  end
```

1. **Monitor (read-only)**: every 10 minutes the watchdog on the Pi reads the
   session list. It never unarchives sessions or changes settings itself.
2. **Report**: when a session is archived, it sends a hub message to the
   coordinator agent on the desktop.
3. **Restore**: the coordinator unarchives the session and turns remote control
   back on. Without remote control the doorbell cannot wake the session.
4. **Verify**: the coordinator wakes the session, then sends a hub message to
   it to confirm the doorbell gets through.
5. **Fallback**: if the coordinator itself is among the archived sessions, or
   the watchdog's report is not handled within 15 minutes, the human gets a
   review card. When the coordinator comes back, the watchdog messages it so
   it can re-enable its own remote control.

Measured once so far: about **4 minutes** from archive to restored session with
a working doorbell.

## Design notes

- Splitting "detect" (read-only, on the always-on Pi) from "fix" (an agent on
  the desktop) keeps the monitor simple and keeps changes to sessions in the
  hands of an agent that can report what it did.
- A packaged desktop app can redirect writes under per-user application-data
  folders to a private copy. Maintenance scripts that must change another
  program's real settings therefore run outside the app's sandbox. This was the
  root cause of an earlier storage mis-mount and is documented as a known trap.
