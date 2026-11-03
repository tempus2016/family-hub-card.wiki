Every option the card accepts, with defaults, and what happens when you get it wrong.

---

## Top level

| Option | Type | Default | Notes |
|---|---|---|---|
| `type` | string | — | `custom:family-hub-card` |
| `family_name` | string | — | Header title. Today's date is shown when empty |
| `home` | string | `calendar` | Screen the card opens on and returns to after idling: `calendar`, `tasks`, `rewards` |
| `calendar_view` | string | `schedule` | `schedule`, `week`, `month` or `day`. See [below](#views). Legacy `view:` still works (agenda→day, columns→schedule) |
| `taskmate_rewards` | entity | — | TaskMate's rewards sensor. Adds the Rewards screen |
| `meals_calendar` | entity | — | A calendar whose events show as a meal pill at the top of each day |
| `chore_calendars` | entity or list | — | Calendars whose events are chores. TaskMate's `calendar.taskmate_*` are recognised automatically. Shown as one "n chores" pill per person per day, not a card each |
| `refresh_interval` | number | `300` | Seconds between polls. **Clamped to a minimum of 60** |
| `chore_filter` | string | `today` | `today` or `all`. Anything else is treated as `today` |
| `confirm_window` | number | `3` | Seconds to undo a tick before it is sent. `0` sends immediately |
| `inline_chores` | boolean | `true` | Put a tick box on a calendar event that matches a chore |
| `hide_completed` | boolean | `false` | Hide done tiles on the Tasks screen by default |
| `week_start` | string | `monday` | `monday`, `sunday`, or `today` for a rolling seven days |
| `max_completed` | number | `3` | Completed items from a stock to-do list kept visible, struck through. `0` hides them. TaskMate lists are unaffected |
| `shared_calendars` | entity or list | — | Calendars for the whole family, shown once as a neutral row rather than under each person |
| `shared_name` | string | `Family` | Label for the shared row |
| `shared_color` | CSS colour | grey | Colour for the shared row |
| `return_to_today` | number | `120` | Seconds after paging before the card snaps back to today. `0` disables |
| `taskmate_chores` | entity | — | TaskMate's chores sensor, for completed-today rows |
| `header` | object | — | See [Header](Header) |
| `people` | list | — | **Required.** At least one entry |

## `header`

| Option | Type | Default | Notes |
|---|---|---|---|
| `clock` | boolean | `true` | Clock updated on the minute. 12- or 24-hour follows the Home Assistant profile |
| `weather` | entity | — | A `weather.*` entity; its condition icon and `temperature` attribute are shown |
| `subtitle` | string | — | An entity id (rendered as its state) or a literal string |

## `people[]`

| Option | Type | Default | Notes |
|---|---|---|---|
| `name` | string | — | **Required.** Also the person's identity — must be unique |
| `calendars` | entity or list | `[]` | One or many `calendar.*` entities |
| `todo` | entity | — | One `todo.*` entity |
| `color` | CSS colour | palette | Colour bar, avatar and points figure |
| `initials` | string | first letter | Shown in the avatar circle |
| `points` | entity | — | A points sensor; shown as a balance beside the name. TaskMate's `current_streak`, `avatar` and `avatar_image` attributes are read from it too |
| `person` | entity | — | A `person.*` entity; its photo becomes the avatar |
| `picture` | URL | — | An image for the avatar. Wins over `person` and TaskMate's image |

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
| `duplicate person name "Ana"` | Two people whose names slug to the same id, or a person named "Family" while `shared_calendars` is set |
| ``unknown `week_start` "…"`` | Anything other than `monday`, `sunday` or `today` |
| `"sensor.ana" is not a person entity for "Ana"` | `person:` set to something outside the `person.` domain |

Names are slugged (lowercased, non-alphanumerics to dashes) to form the internal person id, so `Ana` and `ana!` collide. Give them distinguishable names.

---

## Views

`view` is validated against three values but only one is implemented:

| Value | Behaviour |
|---|---|
| `schedule` | Seven columns of stacked event cards from the start of the week, today's number in a red circle. Skylight's default |
| `week` | A timed grid with an hour gutter; cards sized by duration, side by side when they overlap |
| `month` | Six weeks of chips, three per day then "+n more". Tap a day to open it |
| `day` | One day's cards with a now-line |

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

## Screens and the rail

The rail on the left (a bar along the bottom on a phone) switches between
Calendar, Tasks, Rewards (when `taskmate_rewards` is set) and Settings. The
avatars in the header filter people in and out. After `return_to_today`
seconds idle the card goes back to `home`, today, `calendar_view`, with every
filter cleared.

## Device settings

The Settings screen stores theme, home screen, calendar view and hide-completed
in the browser's local storage, per device, overriding the YAML above. "Use
dashboard defaults" clears them.

## Language and time format

Labels follow the Home Assistant profile language. English, Portuguese and German ship
today; English is the fallback for anything else. Times follow the profile's
time format setting (12-hour, 24-hour, or by language).
