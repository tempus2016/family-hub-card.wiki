[TaskMate](https://github.com/tempus2016/taskmate) is a Home Assistant integration for family chore and points tracking. Family Hub works with it as an enhanced backend — but it is not required, and there is no hard dependency in either direction.

---

## What you get

| Without TaskMate | With TaskMate |
|---|---|
| Chores from any `todo` list | Same — TaskMate's per-child lists *are* `todo` entities |
| — | A points balance beside each person's name |
| — | Points earned today, and points pending approval |
| — | Chores completed today, including bonus subtasks |
| — | A "waiting" marker on completions awaiting a parent's approval |

---

## Configuration

```yaml
type: custom:family-hub-card
taskmate_chores: sensor.taskmate_chores
people:
  - name: Ben
    todo: todo.taskmate_ben
    points: sensor.taskmate_ben_points
```

Three separate pieces:

| Key | Provides |
|---|---|
| `todo:` | The chore list itself. Nothing TaskMate-specific — it's an ordinary to-do entity |
| `points:` | That person's balance, today's earnings, **and their TaskMate child id** |
| `taskmate_chores:` | The household-wide completions feed |

> **Both `points:` and `taskmate_chores:` are required for the completed-today rows.** The completions feed identifies each record by `child_id`, and the card learns which child id belongs to which person from the `child_id` attribute on that person's **points sensor**. Configure the feed without the points sensor and the balance is missing *and* no completions can be matched.

The [visual editor](Configuration#the-visual-editor) will detect the chores sensor for you — it scans for a sensor exposing a `todays_completions` attribute and offers to fill it in.

---

## Points display

Read from the entity named in `points:`:

| Shown | Source |
|---|---|
| Balance (large, in the person's colour) | The sensor's state |
| Unit label | `unit_of_measurement`, defaulting to "points" |
| "*N* today" | `points_earned_today` |
| "· *N* pending" | `points_pending_today` |

If the sensor is `unavailable`, `unknown`, or non-numeric, the whole points block is omitted rather than rendering a broken figure.

**Today's figures are never derived from the completion records.** A completion's `points` field is the raw catalogue price, which ignores difficulty tiers, weekend bonuses and speed multipliers — using it would show a number that doesn't match what TaskMate actually awarded. The sensor attributes are the only trustworthy source.

---

## Completed-today rows

`taskmate_chores` names the sensor whose `todays_completions` attribute lists the household's completions for the day. For each person, the card shows the ones matching their child id:

| Row style | Meaning |
|---|---|
| Struck through, filled box | Completed **and approved** |
| Struck through, italic, "waiting" tag | Completed, **awaiting a parent's approval** |

Bonus subtasks arrive pre-formatted by TaskMate as `Chore › Subtask` and are shown as-is.

Completions attributed to `__parent__` are filtered out — those are parent-side actions, not the child's work.

These rows appear **in addition to** the chores read from the `todo` list, and they update without a poll: a new completion changes the sensor's attributes, and the card notices attribute-only changes. See [Data Refresh](Data-Refresh#entity-driven-updates).

---

## Why sensors and not TaskMate's API

TaskMate exposes a WebSocket API, and the card doesn't use it. TaskMate's WebSocket commands are **admin-gated**, and a wall tablet is typically signed in as a non-admin user — often a dedicated "kiosk" account.

So the card reads TaskMate exclusively through public sensor entities, which any authenticated user can see. That's the difference between a card that works on the tablet it was built for and one that only works when you're logged in as the administrator.

---

## Where to report problems

| Symptom | Report to |
|---|---|
| Chore missing, priced wrong, wrong recurrence, stuck in approval | [TaskMate](https://github.com/tempus2016/taskmate/issues) |
| Balance shown as wrong number, completions on the wrong person, "waiting" tag not clearing | [Family Hub Card](https://github.com/tempus2016/family-hub-card/issues) |

If in doubt, check Developer Tools → States first. If the sensor already shows the wrong value, it's a TaskMate issue.

---

**See also:** [Chores](Chores) · [Configuration](Configuration) · [Troubleshooting](Troubleshooting)

## Chores that need a note, photo or count

TaskMate refuses a plain tick on open-ended chores (they need a note), photo
chores and quantity chores (they need a number). On the card those chores open
a sheet instead: a text box, the tablet's camera, or a stepper capped at the
chore's maximum, and both fields when a chore needs two. The sheet submits
through `taskmate.complete_chore`, so the chore's approval rules apply.

This works for any child who is not linked to their own Home Assistant
account, which is the same rule TaskMate's kiosk card follows. If a child is
linked, or TaskMate's "require a linked account per child" is on, the sheet
explains that the tablet can't complete chores for them.

## Timed chores

A timed chore opens TaskMate's stopwatch rather than ticking: Start, Pause,
Resume and Finish, the rate ("10 points every 5 min"), any daily cap, and the
points earned so far. The card drives TaskMate's `start_timed_task`,
`pause_timed_task` and `stop_timed_task`, so the timer runs on the server. It
keeps going if the tablet sleeps or the sheet is closed, shows on the tile as
"running · 4:12" or "paused · 6:00", and can be finished from a phone. Finish
creates the completion and pays whole rate blocks, exactly as TaskMate's own
cards do.
