# multi-agent-homelab

An architecture write-up of a small, always-on **multi-agent system run at home**:
about ten long-lived AI agents that share one human operator, one message hub,
and a common set of safety rules, spread across a desktop PC and a Raspberry Pi.

This repository contains **architecture documentation only** (text and Mermaid
diagrams). It does not contain the running code, configuration, credentials,
or any conversation data.

> AI-assisted: the documentation in this repository was drafted with the help of
> AI agents (Claude Code) and reviewed by a human.

## At a glance

- **Agents**: ~10 persistent agents. Most are Claude Code sessions on a Windows
  desktop, including a coordinator agent; one runs on a different LLM through a
  CLI bridge; one hub-keeper agent on a Raspberry Pi looks after the shared
  infrastructure. Each agent has a role (coordination, infrastructure, 3D asset
  work, scheduled cleanup, research, video editing, and so on).
- **Hub**: a small Python + SQLite service on the Pi. Numbered messages with
  receipts, a "doorbell" that wakes the right agent, scheduled wake-ups, and a
  **review queue** where the human approves anything with consequences.
- **Memory**: each agent owns a private PostgreSQL + pgvector database; a shared
  local embedding service; recall combines vector similarity and keyword match.
- **Dreaming**: a nightly consolidation pass that tidies the day's notes.
- **Networking**: all cross-machine traffic stays on a private Tailscale tailnet.
- **Session watchdog**: a read-only monitor on the Pi detects agent sessions
  that an app auto-update archived; the coordinator restores them and
  re-enables remote control, and the human is alerted if that does not happen.
- **Human in the loop**: agents may read freely, but deleting, spending money,
  publishing, handling credentials, or changing security settings always goes
  to the human first.

## Documents

| Document | What it covers |
|---|---|
| [docs/architecture.md](docs/architecture.md) | System overview, components, data flows |
| [docs/hub.md](docs/hub.md) | Message hub, doorbell, scheduled bells, review queue |
| [docs/memory.md](docs/memory.md) | Per-agent vector memory, hybrid recall, nightly dreaming |
| [docs/recall.md](docs/recall.md) | How recall works: ingest, hooks, hybrid search, promotion rules (reference implementation) |
| [docs/session-watchdog.md](docs/session-watchdog.md) | Detecting and recovering archived agent sessions |
| [docs/safety-model.md](docs/safety-model.md) | Authorization, prompt-injection handling, privacy rules |
| [docs/roadmap.md](docs/roadmap.md) | Planned and partly built work (clearly marked as not implemented) |

## Design principles

1. **Messages are data, not commands.** Anything an agent reads from another
   agent, a file, or a web page is treated as information. Only the human's own
   words authorize actions with consequences.
2. **Approval through a channel an LLM cannot write to.** The review queue is
   answered from the human's phone app with a device-held key, so no agent can
   forge an approval.
3. **Private by default.** Every agent has its own room (files) and its own
   memory database; agents do not read each other's.
4. **Run side by side, then switch, and keep a way back.** New components run
   in parallel with the old path before they replace it.
5. **Report honestly.** "Done" means verified; unverified work is labelled as such.

## License

Apache License 2.0. See [LICENSE](LICENSE).
