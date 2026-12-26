Every option the card accepts, with defaults, and what happens when you get it wrong.

---

## Top level

| Option | Type | Default | Notes |
|---|---|---|---|
| `type` | string | — | `custom:family-hub-card` |
| `family_name` | string | — | Header title. Today's date is shown when empty |
| `home` | string | `calendar` | Screen the card opens on and returns to after idling: `today`, `calendar`, `tasks`, `meals`, `lists`, `house`, `rewards`. Falls back to Calendar (or the first rail screen) when hidden by `screens` |
| `calendar_view` | string | `schedule` | `schedule`, `three`, `week`, `month`, `day` or `agenda`. See [below](#views). Legacy `view:` still works (agenda→day, columns→schedule) |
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
| `theme` | string | `auto` | `auto` follows Home Assistant's dark mode. `ha` uses your Home Assistant theme's colours. Or pin one: `light`, `dark`, `paper`, `fjord`, `forest`, `candy`, `chalkboard`, `sunset`, `midnight`, `high_contrast` |
| `night_theme` | string | — | A theme used at night, e.g. `midnight` |
| `night_start` / `night_end` | string | — | `HH:MM` window for the night theme. Without them, night is sunset to sunrise from `sun.sun` |
| `font` | string | `classic` | `classic` (serif titles), `friendly` (all rounded sans), `bookish` (all serif), `system` |
| `corners` | string | `round` | `square`, `soft`, `round`, `bubbly` |
| `text_size` | string | `normal` | `small`, `normal`, `large`, `huge`. Scales the whole card for reading across a room |
| `tint` | string | `normal` | How strongly each person's colour fills their tiles: `soft`, `normal`, `bold` |
| `palette` | string | `default` | Colours for people without a `color`: `default`, `earth`, `bright`, `pastel`, `colourblind` |
| `taskmate_activity` | entity | `sensor.taskmate_activity` | TaskMate's activity sensor, for the week dots. Found automatically when `taskmate_chores` is set |
| `sound` | boolean | `false` | A short sound on each tick and when a column is all done. Also a per-device setting |
| `variables` | object | — | Theme tokens over any theme, e.g. `{ fab: "#2f7d5b" }`. See [Theming](Theming#custom-properties) |
| `style` | string | — | Your own CSS inside the card; see [Theming](Theming#custom-properties) for the part names |
| `screens` | list | all that apply | Which screens the rail shows, in order: `today`, `calendar`, `tasks`, `meals`, `lists`, `house`, `rewards`. Settings is always last |
| `layout` | string | `full` | `strip` for one compact row per person, no rail |
| `my_view` | boolean | `true` | Put the signed-in person first when a person's `user:` matches the Home Assistant login |
| `vote` | entity or object | — | A to-do list for the family vote on Lists. A `todo.*` entity or `{ entity, name }` |
| `wallpaper` | string | — | A picture URL, gradient, `image.*`/`camera.*` entity or `media-source://` picture behind the board. See the README's Wallpaper and photo frame section |
| `ambient` | object | — | Photo frame after a quiet spell: `after`, `photos`, `interval`, `shuffle`, `fit`, `dim_start`, `dim_end`, `dim`. See [Wall-Tablet Setup](Wall-Tablet-Setup#photo-frame-when-idle) |
| `taskmate_bounties` | entity | `sensor.taskmate_bounties` | TaskMate's bounty sensor, for Up for grabs on Tasks. Found automatically when `taskmate_chores` is set |
| `rotations` | list | — | Jobs that pass round the family: `name`, `people`, `every` (day or week), `start`, `icon`. See the README's Tasks section |
| `taskmate_approvals` | entity | `sensor.taskmate_pending_approvals` | TaskMate's pending approvals sensor, for the waiting pile on Tasks. Found automatically when `taskmate_chores` is set |
| `meal_slots` | list | all three | Which of `breakfast`, `lunch`, `dinner` the Meals screen shows |
| `meal_favourites` | list | — | Meals offered as one-tap picks when planning |
| `notes` | entity | — | A `todo.*` list shown as a notes board on the Lists screen |
| `family_jobs` | entity or object | — | A `todo.*` list of shared jobs that record who did them. `{ entity, reset_daily: true }` reopens them each day |
| `lists` | list | — | More `todo.*` lists for the Lists screen: an entity, or `{ entity, name, icon }` |
| `buttons` | list | — | Entities for the House screen: an entity, or `{ entity, name, icon, color }` |
| `timers` | list or object | — | `timer.*` helpers for kitchen timers: a list, or `{ entities, presets }` with presets as minutes or `{ name, minutes }` |
| `star_value` | number | — | Money per star, shown beside balances. Display only |
| `currency` | string | HA's | Three-letter currency code for `star_value` |
| `week_review` | boolean | `true` | The "This week" summary on Rewards, and on Today on Sunday evenings |
| `shopping_list` | entity | — | A `todo.*` list that "Add ingredients to shopping" writes to |
| `day_badges` | list | — | Entities shown as chips under a day's heading. A calendar shows each event on the days it covers; any other entity shows on the date its state names |
| `countdowns` | list | — | Days to go: `name` + `date` (`2026-12-25`, or `12-25` for every year), an entity whose state is a date, or a calendar (its next two events). Up to four show |
| `leave_by` | number or object | — | Travel minutes for events with a place: a number, or `default` plus `places` (each place maps to minutes or a travel-time `sensor.*`, matched when the event's location contains it) |
| `event_icons` | boolean or object | `true` | Icons from words in event titles. `false` turns them off; a map of `word: icon` adds your own |

## `header`

| Option | Type | Default | Notes |
|---|---|---|---|
| `clock` | boolean | `true` | Clock updated on the minute. 12- or 24-hour follows the Home Assistant profile |
| `weather` | entity | — | A `weather.*` entity; its condition icon and `temperature` attribute are shown |
| `subtitle` | string | — | An entity id (rendered as its state) or a literal string |
| `chips` | list | — | Status chips shown while their condition holds: `{ entity, state, not_state, above, below, label, icon, color }` |
| `banner` | object | — | One dismissible notice, same keys as a chip. Without `label` an `input_text` or sensor shows its state |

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
| `user` | string | — | The Home Assistant user (name or id) who is this person, for my view |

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

`calendar_view` picks the view the card opens on; the view switcher in the header, the Settings screen and the editor change it too. The arrows page by the view's length, and a horizontal swipe pages any view.

| Value | Behaviour |
|---|---|
| `schedule` | Seven columns of stacked event cards from the start of the week, today's number in a red circle. Skylight's default |
| `week` | A timed grid with an hour gutter; cards sized by duration, side by side when they overlap |
| `month` | Six weeks of chips, three per day then "+n more". Tap a day to open it |
| `three` | Today and the next two days, with wider columns |
| `day` | One day's cards with a now-line |
| `agenda` | Two weeks as a list that skips empty days |

Multi-day events, such as a school holiday or an overnight shift, show on every day they cover. On the later days of a timed event the card shows only its end time (for example "– 07:00"); in the `week` view those later days sit in the all-day strip.

The old `view:` key still works: `agenda` becomes `day` and `columns` becomes `schedule`.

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
Today, Calendar, Tasks, and, when configured, Meals, Lists, House and Rewards,
then Settings. `screens:` picks which show and in what order (Settings always
last). The avatars in the header filter people in and out. After `return_to_today`
seconds idle the card goes back to `home`, today, `calendar_view`, with every
filter cleared.

`layout: strip` drops the rail and screens for one compact row per person, for
a phone dashboard. A person's `user:` puts them first, and greets them on
Today, when that Home Assistant user is signed in.

## Device settings

The Settings screen stores theme, night theme, font, corners, text size, colour
strength, home screen, calendar view, hide-completed and sounds, plus each
child's pinned savings goal, in the browser's local storage, per device,
overriding the YAML above. "Use dashboard defaults" clears them.

Settings also sets a per-device parent PIN (4 to 8 digits). With one set,
Settings, adding or editing events, approving chores and starting or ending a
family vote ask for it, then stay unlocked for two minutes. It keeps children
out; it is not a password.

## Language and time format

Labels follow the Home Assistant profile language. English, Portuguese, German, French,
Spanish, Dutch and Italian ship today (one-line event entry and event icons
understand English, Portuguese and German); English is the fallback for anything else. Times follow the profile's
time format setting (12-hour, 24-hour, or by language).
