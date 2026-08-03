Every option the card accepts, with defaults, and what happens when you get it wrong.

---

## Top level

| Option | Type | Default | Notes |
|---|---|---|---|
| `type` | string | — | `custom:family-hub-card` |
| `view` | string | `agenda` | `agenda`, `columns` or `week`. See [below](#views) |
| `refresh_interval` | number | `300` | Seconds between polls. **Clamped to a minimum of 60** |
| `chore_filter` | string | `today` | `today` or `all`. Anything else is treated as `today` |
| `confirm_window` | number | `3` | Seconds to undo a tick before it is sent. `0` sends immediately |
| `taskmate_chores` | entity | — | TaskMate's chores sensor, for completed-today rows |
| `header` | object | — | See [Header](Header) |
| `people` | list | — | **Required.** At least one entry |

## `header`

| Option | Type | Default | Notes |
|---|---|---|---|
| `clock` | boolean | `true` | 24-hour clock, updated on the minute |
| `weather` | entity | — | A `weather.*` entity; its `temperature` attribute is shown |
| `subtitle` | string | — | An entity id (rendered as its state) or a literal string |

## `people[]`

| Option | Type | Default | Notes |
|---|---|---|---|
| `name` | string | — | **Required.** Also the person's identity — must be unique |
| `calendars` | entity or list | `[]` | One or many `calendar.*` entities |
| `todo` | entity | — | One `todo.*` entity |
| `color` | CSS colour | palette | Colour bar, avatar and points figure |
| `initials` | string | first letter | Shown in the avatar circle |
| `points` | entity | — | A points sensor; shown as a balance beside the name |

Each person needs `calendars`, `todo`, or both.

---

## Validation

The card validates config at `setConfig` time and throws with a message naming the problem, so mistakes surface immediately in the editor rather than as an empty card:

| Message | Cause |
|---|---|
| `` `people` is required and must list at least one person `` | `people` missing, empty, or not a list |
| ``unknown `view` "…" — expected one of agenda, columns, week`` | Typo in `view` |
| `` every person needs a `name` `` | A `people` entry with no `name` |
| ``"Ana" needs `calendars` or `todo` `` | A person with neither data source |
| `duplicate person name "Ana"` | Two people whose names slug to the same id |

Names are slugged (lowercased, non-alphanumerics to dashes) to form the internal person id, so `Ana` and `ana!` collide. Give them distinguishable names.

---

## Views

`view` is validated against three values but only one is implemented:

| Value | Behaviour |
|---|---|
| `agenda` | The merged timeline. See [Agenda View](Agenda-View) |
| `columns` | Accepted, renders agenda, logs a console warning |
| `week` | Accepted, renders agenda, logs a console warning |

They're accepted rather than rejected so that a config written today keeps working when those views land. If you see `view "columns" is not implemented yet — rendering agenda` in the console, that's why.

---

## `refresh_interval`

Each refresh makes **one HTTP call per calendar entity** plus one WebSocket call per to-do list. A household with three people and five calendars between them is five HTTP calls per cycle.

The floor of 60 seconds exists to stop a typo (`refresh_interval: 5`) hammering a Raspberry Pi. Because the card also refreshes on entity changes, the poll is a safety net rather than the primary update path — 300 seconds is a sensible default and going lower rarely helps. See [Data Refresh](Data-Refresh).

---

## `chore_filter`

| Value | Shows |
|---|---|
| `today` | Overdue chores, chores due today, chores with **no** due date, and anything already completed |
| `all` | Every item on the list, regardless of due date |

Undated items are included in `today` deliberately: a to-do list where nothing has a due date would otherwise render empty, which reads as a broken card. See [Chores](Chores).

---

## The visual editor

The card ships a visual editor, but it is intentionally thin: the `people` list is nested and repeating, which the stock `ha-form` selectors handle poorly, so the editor tells you to use YAML.

What it does do is **entity discovery**: it scans your states for a sensor exposing a `todays_completions` attribute and offers to set `taskmate_chores` to it with one click. That's the one entity id most people can't guess.

---

## Colours

If you don't set `color`, people are assigned from this palette in config order, wrapping after eight:

| # | Colour | | # | Colour |
|---|---|---|---|---|
| 1 | `#4A9EFF` | | 5 | `#A78BFA` |
| 2 | `#FF4A87` | | 6 | `#22D3EE` |
| 3 | `#FFB84A` | | 7 | `#F97316` |
| 4 | `#4ADE80` | | 8 | `#E879F9` |

A person's colour is used for their timeline bar, avatar background, name text and points figure. Avatar text is black, so very dark custom colours will read poorly — see [Theming](Theming).

---

**See also:** [Getting Started](Getting-Started) · [Chores](Chores) · [TaskMate Integration](TaskMate-Integration)
