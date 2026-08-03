A working card in five minutes, then the pieces worth adding once it's on the wall.

Assumes the card is [installed](Installation).

---

## 1. The smallest card that works

Every person needs a `name` and at least one of `calendars` or `todo`. That's the whole requirement.

```yaml
type: custom:family-hub-card
people:
  - name: Ana
    todo: todo.ana_chores
```

Add it via **Add card → Manual** and paste the YAML. The visual editor exists but is deliberately minimal — see [Configuration](Configuration#the-visual-editor).

---

## 2. Add the rest of the household

```yaml
type: custom:family-hub-card
people:
  - name: Ana
    calendars: [calendar.ana_work, calendar.family]
    todo: todo.ana_chores
  - name: Ben
    calendars: calendar.ben_school
    todo: todo.ben_chores
  - name: John
    calendars: [calendar.family, calendar.john_shifts]
```

Notes:

- `calendars` takes a single entity or a list — both are accepted.
- The same calendar can appear under several people. `calendar.family` above shows on both Ana's and John's rows, which is usually what you want for shared events.
- Colours are assigned automatically from an eight-colour palette, in config order. Override any of them with `color:`.
- A person with no `todo` simply has no chore panel; a person with no `calendars` contributes nothing to the timeline.

---

## 3. Add the header

```yaml
header:
  clock: true
  weather: weather.home
  subtitle: sensor.bin_collection
```

`subtitle` accepts either an entity id (rendered as its state) or a literal string. See [Header](Header).

---

## 4. Tune the chore behaviour

```yaml
chore_filter: today
confirm_window: 3
```

- `chore_filter: today` shows overdue, due-today and undated chores. `all` shows everything on the list.
- `confirm_window: 3` gives three seconds to tap again and cancel before the completion is actually sent. Set `0` to complete immediately.

See [Chores](Chores) and [Undo Window](Undo-Window).

---

## 5. Optional: wire up TaskMate

If you run [TaskMate](https://github.com/tempus2016/taskmate), point `todo:` at the child's TaskMate list, add their points sensor, and name the chores sensor:

```yaml
taskmate_chores: sensor.taskmate_chores
people:
  - name: Ben
    todo: todo.taskmate_ben
    points: sensor.taskmate_ben_points
```

This adds a points balance beside Ben's name and shows what he has already completed today, including anything still waiting on a parent's approval.

> Both `points:` and `taskmate_chores:` are needed for the completed-today rows — the card matches completions to a person using the `child_id` attribute on the points sensor. See [TaskMate Integration](TaskMate-Integration).

---

## A complete example

```yaml
type: custom:family-hub-card
view: agenda
refresh_interval: 300
chore_filter: today
confirm_window: 3
taskmate_chores: sensor.taskmate_chores
header:
  clock: true
  weather: weather.home
  subtitle: sensor.bin_collection
people:
  - name: Ana
    color: "#4A9EFF"
    calendars: [calendar.ana_work, calendar.family]
    todo: todo.ana_chores
  - name: Ben
    color: "#FF4A87"
    initials: B
    calendars: calendar.ben_school
    todo: todo.taskmate_ben
    points: sensor.taskmate_ben_points
  - name: John
    calendars: [calendar.family, calendar.john_shifts]
```

---

**Next:** [Configuration](Configuration) for the full option reference, or [Wall Tablet Setup](Wall-Tablet-Setup) if you're mounting it.
