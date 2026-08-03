Welcome to the Family Hub Card documentation. Family Hub is a Home Assistant Lovelace card built for a wall-mounted family tablet: today's schedule for everyone in one timeline, plus who owes which chore — tap to tick it off.

It works with any `calendar.*` and `todo.*` entities. No cloud, no account, no backend.

---

## Getting Started

| Topic | Description |
|-------|-------------|
| [Installation](Installation) | HACS or manual install, and adding the Lovelace resource |
| [Getting Started](Getting-Started) | A minimal working card in five minutes |
| [Configuration](Configuration) | Every option, with defaults and validation rules |
| [Wall Tablet Setup](Wall-Tablet-Setup) | Running for weeks on a kiosk display |

## The Card

| Topic | Description |
|-------|-------------|
| [Header](Header) | Date, clock, weather and the subtitle slot |
| [Agenda View](Agenda-View) | The merged timeline, now-line, and layout breakpoint |
| [Calendars](Calendars) | How events are fetched, filtered and normalised |
| [Chores](Chores) | To-do lists, the chore filter, and the completion flow |
| [Undo Window](Undo-Window) | Why the undo is client-side and fires on expiry |

## Integrations

| Topic | Description |
|-------|-------------|
| [TaskMate Integration](TaskMate-Integration) | Points balances, completed-today, and awaiting-approval rows |

## Reference

| Topic | Description |
|-------|-------------|
| [Data Refresh](Data-Refresh) | Polling, entity-driven updates, midnight rollover, stale data |
| [Theming](Theming) | CSS custom properties, the two type tiers, and person colours |
| [Accessibility](Accessibility) | Touch targets, screen readers, reduced motion |
| [Troubleshooting](Troubleshooting) | Nothing renders, wrong day, chores won't tick |
| [FAQ](FAQ) | Short answers to common questions |
| [Development](Development) | Project layout, tests, and how to contribute |

---

## What it looks like

The card is one `ha-card` split into two regions:

```
┌──────────────────────────────────────────────────────────┐
│  Monday, 3 August                                  14:32 │
│  Blue bin + food caddy                            18°    │
├────────────────────────────────┬─────────────────────────┤
│  TODAY                         │  CHORES                 │
│  ┌──────────────────────────┐  │  ┌───────────────────┐  │
│  │ All day │ School closed  │  │  │ (A) Ana      120  │  │
│  │  08:00  │ Swimming       │  │  │     2 to do       │  │
│  │ ●───────────────────────  │  │  │  ☐ Feed the cat  │  │
│  │  16:30  │ Dentist        │  │  │  ☑ Tidy room     │  │
│  └──────────────────────────┘  │  └───────────────────┘  │
└────────────────────────────────┴─────────────────────────┘
```

Left: every person's events merged into one chronological timeline, colour-barred by person, with a now-line marking where you are in the day. Right: one panel per person listing their outstanding chores.

Below 640px the two regions stack into a single column.

---

## Design constraints

These shape most of the answers in this wiki, so they're worth stating once:

- **Two type sizes, not three.** Tier 1 is legible from 2–3 metres across a room; tier 2 is arm's-length detail. Everything on the card is one or the other.
- **Local time comes from Home Assistant, not the browser.** A tablet whose clock is set to UTC in a `Europe/London` household still rolls over at local midnight.
- **One broken entity must not blank the wall.** Failures are isolated per person, and the last good data stays on screen with a "Last updated" marker.
- **Reads are cheap, writes are rare.** The card only ever writes one thing: `todo.update_item` when someone ticks a chore.
