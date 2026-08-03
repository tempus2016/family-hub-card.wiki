What makes the card fetch, what makes it re-render, and what happens when something can't be read. Most "why is my card stale?" questions are answered here.

---

## Four things trigger a refresh

| Trigger | What it does |
|---|---|
| **The poll** — every `refresh_interval` seconds (default 300, minimum 60) | Full refetch of every calendar and to-do list |
| **A watched entity changes** | Refetch or re-render, depending on the entity — see below |
| **Local midnight** | Full refetch, then the timers are rescheduled for the new day |
| **The browser comes back online** | Full refetch, on the `window` `online` event |

Overlapping refreshes are **coalesced**: a burst of state changes results in one fetch, not one per change. A refresh already in flight is reused rather than duplicated.

---

## Entity-driven updates

The card watches every entity you configure: all `calendars`, each `todo`, each `points` sensor, and `taskmate_chores`. On each Home Assistant state update it compares the state *objects* by identity against the previous update, then:

| Changed entity | Action |
|---|---|
| `calendar.*` or `todo.*` | **Refetch.** The state alone doesn't carry the data — it needs a network round trip |
| Anything else (points, chores sensor) | **Re-render.** Everything needed is already in the state object |

The identity comparison matters. The obvious implementation compares `.state` strings, but the signal is sometimes attribute-only: `sensor.taskmate_chores` keeps the same numeric state while its `todays_completions` attribute grows. Comparing state objects catches that; comparing `.state` would miss every completion after the first.

The practical result: a ticked chore, a new event, or a TaskMate completion shows up **immediately**, not on the next poll. Without this, a wall display would sit stale for up to `refresh_interval`.

---

## Timezones and midnight

All day-boundary logic uses **Home Assistant's configured timezone** (`hass.config.time_zone`), never the browser's, and never the host's. A tablet whose clock is set to UTC in a `Europe/London` household still rolls over at London midnight.

Timezone offsets are computed via `Intl` at the relevant instant, so DST transitions are handled correctly rather than assumed to be a fixed offset.

Midnight is an **explicit trigger**, not something the poll happens to catch. Three things all change at local midnight — the day window, the chore filter, and today's completions — and waiting for the next poll would leave yesterday on the wall for up to five minutes. After firing, the timers are rescheduled so the next midnight is also exact.

---

## The clock and now-line

Separately from data refreshes, the card runs a timer aligned to the **next minute boundary** to update the clock and reposition the [now-line](Agenda-View#the-now-line).

It's a minute-aligned `setTimeout`, re-armed each time — not a one-second interval. This card runs for weeks on a wall tablet, and a per-second wake-up is battery and CPU spent to render the same pixels sixty times.

---

## Failure handling

Failures are isolated **per person**, not per batch:

1. The failing entity's data is dropped from this refresh.
2. That person keeps their **previous** events or chores. All-or-nothing retention would mean one broken calendar blanks everyone's day; per-person retention means a wrong-but-recent display for one person and correct data for everybody else.
3. The person's panel shows a red notice: `Can't read calendar.x`.
4. The header shows `Last updated HH:MM`, timestamped from the **first** failure — so you can see how long the data has been stale, not just that it is.
5. Once a refresh succeeds with no failures, the stale marker clears.

A failed **completion** is handled differently: the optimistic tick is rolled back to its previous state, and the to-do entity is added to the failure list. The child sees the box empty again rather than believing the chore was banked.

---

## Cost

Per refresh cycle:

- One HTTP `GET /api/calendars/<entity>` per calendar entity.
- One `todo/item/list` WebSocket call per to-do list.
- Zero calls for points and completions — those ride along on normal state updates.

A three-person household with five calendars and three lists is 5 HTTP + 3 WS calls every five minutes, plus whatever the entity-driven updates trigger. That's negligible for a Raspberry Pi, which is why the default is comfortable and lowering `refresh_interval` rarely helps — entity updates already cover the responsive cases.

---

**See also:** [Calendars](Calendars) · [Wall Tablet Setup](Wall-Tablet-Setup) · [Troubleshooting](Troubleshooting)
