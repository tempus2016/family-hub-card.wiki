How the card gets a day's events, and the edge cases it handles on the way.

---

## Where events come from

A `calendar.*` entity's **state** only describes the current or next event — it's `on`/`off` with a single event in its attributes. That's nowhere near a day's schedule, so the card fetches instead:

```
GET /api/calendars/<entity_id>?start=<ISO>&end=<ISO>
```

One HTTP call per calendar entity per refresh, issued in parallel. Five calendars is five calls.

The window is **local midnight to the next local midnight**, where "local" means Home Assistant's configured timezone (`hass.config.time_zone`), not the browser's. See [Data Refresh](Data-Refresh#timezones-and-midnight).

---

## Supported calendar integrations

Any integration that produces a `calendar.*` entity works, because they all serve the same REST endpoint:

- Local Calendar
- Google Calendar
- CalDAV (Nextcloud, Fastmail, iCloud via CalDAV)
- Microsoft 365 / Outlook
- Todoist, Trakt, waste-collection schedules, sports schedules — anything exposing a calendar entity
- [TaskMate's](TaskMate-Integration) per-child calendar entities

---

## All-day events

All-day events arrive with `start.date` (a bare `YYYY-MM-DD`) rather than `start.dateTime`. The card anchors that date to **local midnight** in HA's timezone.

The naive alternative — `new Date("2026-08-03")` — parses as UTC midnight, which in a `UTC+X` household lands the event on the wrong day. That's the classic "school closure shows on the wrong day" bug, and this is the code that avoids it.

All-day events sort to the **top** of the timeline and render with the label `All day` instead of a time. They're never dimmed as "past", because they haven't got a start time to be past.

---

## Window filtering

Not every calendar integration honours the requested window. Some return whole recurrence series regardless of `start`/`end`, so the card filters the results again client-side:

> An event is kept if it starts before the window ends, **and** it either ends after the window starts or starts within the window.

That second clause keeps overnight events that began yesterday and are still running today.

Without this filter, tomorrow's events render alongside today's — and since rows only show `HH:MM`, the result looks like a broken sort rather than a wrong day. If you're debugging odd extra rows, this is the behaviour to know about.

---

## How an event is normalised

Each raw event becomes:

| Field | From |
|---|---|
| `summary` | `summary`, or an empty string |
| `start` / `end` | `start.dateTime` / `end.dateTime`, or the anchored `start.date` |
| `allDay` | true when `start.date` is present and `start.dateTime` is not |
| `location` | `location`, or an empty string — shown after the person's name |
| `personId` | The person whose config listed the calendar |
| `id` | `personId:summary:startISO` |

Because `id` is derived from those three fields, a person with two identically-named events starting at the same instant produces one deduplicated row. In practice that only happens when the same event exists on two of that person's calendars, which is exactly when you want it deduplicated.

---

## Sharing a calendar between people

Listing `calendar.family` under both Ana and John is supported and normal. The event appears **once per person**, each in that person's colour. If you'd rather it appeared once, list it under one person only.

---

## When a calendar fails

A failed fetch is contained:

- That entity's events are dropped from this refresh.
- **The person keeps their previous events** rather than showing a half-populated day — a person with one working and one broken calendar keeps yesterday's known-good picture instead of silently losing half their schedule.
- The person's panel shows `Can't read calendar.x`.
- The header shows `Last updated HH:MM` from the first failure onward.
- Everyone else's data is untouched.

See [Data Refresh](Data-Refresh#failure-handling) and [Troubleshooting](Troubleshooting).

---

**See also:** [Agenda View](Agenda-View) · [Data Refresh](Data-Refresh)
