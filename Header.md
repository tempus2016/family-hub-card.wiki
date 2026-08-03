The header is the strip along the top of the card: today's date, an optional subtitle, a stale-data marker when relevant, and — on the right — temperature and a clock.

---

## Configuration

```yaml
header:
  clock: true
  weather: weather.home
  subtitle: sensor.bin_collection
```

| Option | Default | Notes |
|---|---|---|
| `clock` | `true` | Set `false` to hide it |
| `weather` | — | A `weather.*` entity |
| `subtitle` | — | An entity id *or* a literal string |

Omitting `header` entirely gives you the date and the clock.

---

## The date

Always shown, in the largest type on the card: weekday, day, month — "Monday, 3 August".

It's formatted with `Intl.DateTimeFormat` using the browser's locale, so it follows the device's regional settings without any configuration.

---

## The clock

24-hour, tabular figures so the digits don't jitter as they change, and updated on the **minute boundary** rather than every second — see [Data Refresh](Data-Refresh#the-clock-and-now-line).

---

## Weather

Point `weather:` at a weather entity and the header shows its `temperature` attribute followed by a degree symbol. That's the entire integration: one number.

This is intentional. A wall display doesn't need a forecast card's worth of detail in the corner, and anything more would compete with the date for attention. If you want a full forecast, put a weather card next to this one on the dashboard.

---

## The subtitle

One line of tier-2 text under the date. It accepts either:

- **An entity id** — `sensor.bin_collection` renders that sensor's state.
- **A literal string** — `Term starts Tuesday` renders as-is.

Useful for bin collection days, a "next school event" template sensor, a school-meals menu, or a message you set from an automation.

### Typos render as text, on purpose

If the value *looks* like an entity id but no such entity exists, the card renders the string itself rather than blanking the line.

So a typo shows up as literally `sensor.bin_colection` on the wall. That's deliberate: a silently empty subtitle looks like a working card, and you'd never notice the entity was renamed. Seeing the raw id on the display is annoying, which is the point.

---

## The stale marker

When any calendar or to-do fetch has failed, an amber line appears under the subtitle:

> Last updated 14:32

The time is from the **first** failure in the current stale period, not the most recent one — so it tells you how long the card has been out of date, which is the thing you actually want to know. It clears automatically on the first fully successful refresh.

Per-entity detail (`Can't read calendar.x`) appears on the affected person's chore panel rather than in the header.

---

**See also:** [Configuration](Configuration#header) · [Data Refresh](Data-Refresh#failure-handling) · [Theming](Theming)
