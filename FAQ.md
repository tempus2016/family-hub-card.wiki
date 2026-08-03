Short answers. Longer ones are linked.

---

### Do I need TaskMate?

No. The card works with any `calendar.*` and `todo.*` entities. TaskMate adds points balances and completed-today rows if you happen to run it. See [TaskMate Integration](TaskMate-Integration).

### Does it need internet or an account?

No. It talks to your Home Assistant instance and nothing else. No cloud, no telemetry, no account.

### Can it show tomorrow, or the week?

Not yet. `view: week` and `view: columns` are accepted in config for forward compatibility but currently render the agenda and log a console warning. The card is deliberately about today.

### Can I add or edit chores from the card?

No. The card's only write is ticking a chore complete. Manage lists in the To-do panel or in TaskMate. See [Chores](Chores#what-the-card-does-not-do).

### Can I un-tick a chore?

Not from the card. Within the [undo window](Undo-Window) you can cancel before it's sent; after that, un-tick it in the To-do panel. The card never sends an un-tick because TaskMate's un-tick is deliberately inert, and a control that works on one backend and silently fails on another is worse than no control.

### Why is there a delay when I tap a chore?

That's the undo window — three seconds by default, so a mis-tap can be cancelled. Set `confirm_window: 0` to disable it.

### If the screen sleeps right after a tap, is the chore lost?

No. Queued completions are flushed on `visibilitychange` and `pagehide`. If you tapped it, it counts.

### Can two people share a calendar?

Yes. List `calendar.family` under both — the event appears once per person, in each of their colours. List it under one person only if you'd rather see it once.

### How many people can I add?

There's no limit in the code. Practically, four to five before the chore column gets tall enough to push the timeline around on a 10" screen.

### Why 24-hour time?

Fixed, currently. The date follows your browser locale, but times are formatted 24-hour with tabular figures because they're scanned as a column on a wall display. If you need 12-hour, [open an issue](https://github.com/tempus2016/family-hub-card/issues/new/choose).

### Why does the card follow Home Assistant's timezone and not my tablet's?

Because a wall tablet's clock is frequently wrong or set to UTC, and the household's day is defined by where the house is. See [Data Refresh](Data-Refresh#timezones-and-midnight).

### How often does it poll, and is that heavy?

Every 300 seconds by default (minimum 60): one HTTP call per calendar, one WebSocket call per to-do list. Negligible for a Pi. Most updates arrive faster than that anyway, driven by entity changes. See [Data Refresh](Data-Refresh).

### Do I need to lower `refresh_interval` for a responsive card?

No, and it usually doesn't help. Ticks, new events and TaskMate completions already appear immediately via entity updates; the poll is a safety net.

### Why does a typo'd subtitle entity show the raw entity id?

So you notice. A silently blank line looks like a working card. See [Header](Header#typos-render-as-text-on-purpose).

### Can I change the fonts, colours and sizes?

Yes — the card exposes CSS custom properties for everything. See [Theming](Theming).

### Why is there no third text size?

Two tiers is what makes the card readable at a glance from across a room. A third makes nothing obviously primary. See [Theming](Theming#two-type-tiers-and-why-there-isnt-a-third).

### Does it work on a phone?

Yes — below 640px of card width the layout stacks into a single column. It's designed for a tablet, but it isn't broken on a phone.

### Does it work in the Home Assistant companion app?

Yes, it's an ordinary Lovelace card.

### Is there a visual editor?

A minimal one. The `people` list is nested and repeating, which the stock form selectors handle badly, so configuration is YAML. The editor's actual value is detecting your TaskMate chores sensor for you. See [Configuration](Configuration#the-visual-editor).

### Why do completed chores stay on screen?

Because a panel that hides everything ticked off looks identical to one where nothing was done. See [Chores](Chores#completed-chores-stay-visible).

### Card not updating after I install a new version?

Browser cache. Hard-refresh, or use a versioned resource URL. See [Wall Tablet Setup](Wall-Tablet-Setup#caching).

### Where do I report a bug in a chore's points or recurrence?

To [TaskMate](https://github.com/tempus2016/taskmate/issues) — the card only displays what the sensors say. If the sensor value is already wrong in Developer Tools → States, it isn't a card bug.

### Can I contribute?

Yes, please. See [Development](Development).

---

**See also:** [Troubleshooting](Troubleshooting) · [Configuration](Configuration)
