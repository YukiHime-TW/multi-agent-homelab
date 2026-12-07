# Roadmap

This page lists work that is **designed or partly built but not finished**.
Nothing here should be read as a running feature unless its status says so.

| # | Item | Status |
|---|---|---|
| 1 | Self-hosted agent runtime | **Partly designed — not implemented** |
| 2 | MCP client inside the runtime | **Planned — not implemented** |
| 3 | Agent-proposed MCP servers, with review | **Planned — not implemented** |
| 4 | Phone-node capabilities as an MCP server | **Planned — not implemented** |
| 5 | Wake-on-LAN path for the desktop | **Partly built — not tested end to end** |
| 6 | Cloud sessions as a fallback only | **Planned — policy, not implemented** |

---

## 1. Self-hosted agent runtime
**Status: Partly designed — not implemented.**

Today most agents are sessions inside a desktop app, and they are woken
through remote-control addresses that can expire or be archived by app updates
(see [session-watchdog.md](session-watchdog.md)). The plan is to remove that
dependency instead of patching around it.

- **Always-on host**: agents move to an always-on machine. Each agent gets one
  resident process that waits for messages, with a per-agent memory limit and
  automatic restart if it is killed.
- **Wake by session ID**: the doorbell resumes a session directly by its ID
  rather than through a remote-control address. If a session's ID changes, the
  agent re-registers itself.
- **Open question to test first**: whether one session can be safely opened by
  both the desktop app and the command line; the design assumes it must not be
  opened by both at once.
- **Capacity**: a rough estimate for an 8 GB host, after the OS, the hub and the
  memory databases, is about 9–10 resident agents. This will be measured before
  anything moves.
- **GPU work stays on the desktop**: agents that need the GPU keep running there;
  only their memory moves to the always-on host.
- **Desktop-off fallback**: when the desktop is off, recall needs a substitute
  for the shared embedding service, either a small local model on the always-on
  host or keyword-only recall.
- **Onboarding a new agent**: assign a host, set a memory limit, register with
  the doorbell.
- **Timing**: after a planned hardware change frees up a machine.

## 2. MCP client inside the runtime
**Status: Planned — not implemented.**

- The runtime includes a Model Context Protocol client (stdio and HTTP), so
  tools are configured, not hard-coded.
- Each registered MCP server has a permission level:

  | Level | Meaning |
  |---|---|
  | A | Runs quietly |
  | B | Runs, then the human is told |
  | C | Human approves each call |
  | D | Human approves each call with a fingerprint on the phone |

- Everything a tool returns is treated as **data, not instructions**.
- Large results are summarised or truncated rather than growing the history
  without limit.

## 3. Agent-proposed MCP servers, with review
**Status: Planned — not implemented.**

When an agent is missing a tool, it can propose one rather than improvising:

```mermaid
flowchart TD
  P["Proposal / manifest:<br/>purpose, reads/writes, network?,<br/>cost?, permission level"] --> T["Copy from template:<br/>stdlib, stdio, input checks,<br/>never print secrets"]
  T --> S["Sandbox test with fake inputs:<br/>no network (or manifest URLs only),<br/>no credentials"]
  S --> A["Automatic check:<br/>observed behaviour matches manifest"]
  A --> R["Code review by<br/>another agent"]
  R --> H{"Network, file writes,<br/>or spending?"}
  H -- yes --> F["Human approves<br/>with fingerprint"]
  H -- no --> REG
  F --> REG["Registry entry:<br/>version, hash, approver"]
  REG --> L["Runtime loads only versions<br/>whose hash matches"]
```

## 4. Phone-node capabilities as an MCP server
**Status: Planned — not implemented.**

Capabilities the phone already offers to the household (notifications and
similar) would be wrapped as an MCP server, so agents use them through the same
permission levels as any other tool.

## 5. Wake-on-LAN path for the desktop
**Status: Partly built — not tested end to end.**

| Step | State |
|---|---|
| Always-on host sends Wake-on-LAN to the powered-off desktop | Works |
| Desktop signs in automatically | Configured |
| Desktop app starts automatically | Works |
| Agents come back online and the doorbell reaches them | **Not yet verified end to end** |

## 6. Cloud sessions as a fallback only
**Status: Planned — policy, not implemented.**

Cloud-hosted sessions are kept for backup or short, text-only jobs, not as an
agent's main home: files are not shared between sessions, and the virtual
machines can be reclaimed.
