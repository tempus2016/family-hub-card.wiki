The agenda is the card's only implemented view. It answers one question from across a room: *what is happening today, and who still owes something?*

---

## Layout

Two regions side by side:

- **Today** — every person's events merged into one chronological timeline.
- **Chores** — one panel per person, in config order.

The chore column is a fixed 380px; the timeline takes the rest. Below **640px of card width** the two stack into a single column, timeline first.

That breakpoint is measured on the card itself with a `ResizeObserver`, not on the viewport. A card in a narrow dashboard column goes narrow even on a wide screen, which is what you want in a sidebar layout.

---

## The timeline

Rows are three columns: time, a colour bar for the owning person, then the event.

Sorting rules:

1. **All-day events first**, in the order the calendars returned them.
2. **Timed events after**, in start-time order.

Each row shows the event summary in tier-1 type, then the person's name — in their colour — and the location if the event has one, in tier-2.

Events whose start time has passed are dimmed to 45% opacity. Nothing is removed from the timeline during the day: a glance at the wall at 6pm should still show what happened at 8am, because that's how you notice you missed something.

An empty timeline renders **"Nothing scheduled"** rather than collapsing to nothing.

---

## The now-line

A coloured dot and rule marking where you are in the day. Its position follows three rules:

| Situation | Result |
|---|---|
| The day's first timed event hasn't started yet | **Hidden.** A now-line pinned above everything is noise |
| Some events have started, some haven't | Sits immediately **before the next event still to come** |
| Every timed event has started | Sits at the **bottom** of the list |

All-day rows are ignored when positioning it — they have no time, so they can't be before or after "now".

The line moves as time passes without any data being refetched: the card runs a timer aligned to the **minute boundary** (not a one-second interval), so the clock and the now-line update on the minute and the tablet stays idle in between.

---

## Chore panels

One panel per person, left-bordered in their colour, containing:

- **Avatar and name.** The avatar is a coloured circle with the person's initials.
- **A count** — "2 to do" — of outstanding chores.
- **A points balance** on the right, if `points:` is configured.
- **Error notices**, if any of that person's entities couldn't be read.
- **Outstanding chores first, then completed ones.** Completed chores stay visible with a struck-through label; they're evidence of work done, and hiding them makes the panel look untouched at bedtime.
- **TaskMate completions**, if configured — see [TaskMate Integration](TaskMate-Integration).

Tapping an unticked chore starts the [undo window](Undo-Window). Completed chores are not tappable — their button is disabled.

---

## What the view does *not* do

- **No scrolling regions.** The card grows to fit its content; the dashboard scrolls. A scrollable pane inside a wall display is a trap — nobody notices there's more below.
- **No hover states.** The primary input is a finger.
- **No animation beyond the undo ring**, and that one is disabled under `prefers-reduced-motion`.
- **No week or multi-day lookahead.** The card is deliberately about *today*. `getCardSize()` reports 12, so Lovelace's masonry layout gives it room.

---

**See also:** [Calendars](Calendars) · [Chores](Chores) · [Theming](Theming)
