# hermes-kanban-ticket-system

A Hermes Agent skill that turns Hermes Kanban into an automatic ticket system:

- **Every piece of work is recorded** — a card when it starts, a Done card with outcome, steps and
  verification when it finishes.
- **Comments become action** — a 5-minute monitor-script cron notices a human comment on a blocked
  card, unblocks it, and a worker wakes to answer on the ticket. A comment on a Done card reopens
  it when it asks for something. Idle ticks cost zero model calls.
- **A nightly sweep** backfills work that happened without a card, archives cards a later decision
  superseded, and reports a short digest.

It also encodes the hard-won CLI traps: `ready` is live (the dispatcher claims it within a minute),
`triage` is not a parking lot, `promote` is not "close", archiving a parent's last child promotes
the parent into the dispatcher, the parent edge points at prerequisites, and a done card has no
reopen verb (the included helper does it).

## Install

With Hermes' skill hub (tap = any GitHub repo with a `skills/` folder):

```bash
hermes skills tap add AtariCondition/hermes-kanban-ticket-system
hermes skills install AtariCondition/hermes-kanban-ticket-system/skills/kanban-ticket-system
```

Or copy `skills/kanban-ticket-system/` into your Hermes skills directory
(`~/.hermes/skills/productivity/` or the profile's `skills/`), and the two scripts into the Hermes
`scripts/` directory (sibling of `cron/`, e.g. `~/.hermes/scripts/`).

Then read the skill and follow `references/cron-prompts.md` to create the watcher and sweep jobs.
Creating those crons is a system change — decide with the person whose board it is.

## What's inside

```
skills/kanban-ticket-system/
  SKILL.md                          the rules and setup
  references/cli-operations.md      flags, board scoping, safe archive/cancel, parent edges, costs
  references/cron-prompts.md        watcher + nightly sweep prompts, ready to adapt
  scripts/kanban_activity_monitor.py   deterministic snapshot for the monitor-script cron
  scripts/kanban_reopen.py             reopen a done card (no CLI verb exists)
```

## Requirements

Hermes Agent with the Kanban plugin and cron enabled. CLI details were verified against Hermes
v1.0.8 (December 2026); flags may drift between releases — `hermes kanban --help` is authoritative
for your version.

## License

MIT — see [LICENSE](LICENSE).
