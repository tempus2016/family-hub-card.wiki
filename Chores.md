Chores come from one `todo.*` list per person. Any to-do list works — Home Assistant's built-in Local To-do, Google Tasks, Todoist, or [TaskMate's](TaskMate-Integration) per-child lists.

---

## Configuration

```yaml
chore_filter: today
confirm_window: 3
people:
  - name: Ana
    todo: todo.ana_chores
```

One list per person. A person with no `todo` has no chore panel.

---

## Where the data comes from

A `todo` entity's **state** is its outstanding item count, so any tick changes the state and the card knows to re-list. Items themselves come from the WebSocket command:

```
todo/item/list  →  { items: [{ uid, summary, status, due }, …] }
```

One call per to-do list per refresh, in parallel.

This single path serves both stock lists and TaskMate, because TaskMate's per-child lists are ordinary `todo` entities. There's no TaskMate-specific code in the chore path at all.

---

## The chore filter

`chore_filter: today` (the default) keeps an item if **any** of these hold:

| Condition | Rationale |
|---|---|
| It's already completed | Evidence of work done — see below |
| It has no due date | A list where nothing is dated would otherwise render empty |
| Its due date is in the past | Overdue work shouldn't vanish |
| Its due date is today, in HA's local timezone | The obvious case |

`chore_filter: all` skips the filter entirely and shows the whole list.

Date-only due dates (`2026-08-03`) are anchored to midday UTC internally, which keeps them on the correct calendar day under any timezone shift. Due dates with a time are used as-is.

---

## Completed chores stay visible

Completed chores are listed **after** the outstanding ones, struck through and faded. They're not removed.

This is deliberate: at bedtime, a panel that hides everything ticked off looks identical to a panel where nothing was done. Leaving them visible turns the card into a record of the day rather than just a nag list.

The "**N to do**" count under each person's name counts only outstanding chores.

---

## Ticking a chore off

Tapping an unticked chore:

1. Starts the [undo window](Undo-Window) — by default three seconds, during which nothing has been sent.
2. On expiry, the card fills the checkbox immediately (optimistic update) and calls:

```yaml
service: todo.update_item
data:
  entity_id: todo.ana_chores
  item: <uid>
  status: completed
```

3. If that call fails, the tick is **rolled back** to its previous state and the entity is added to the failure list, which surfaces as a `Can't read …` notice on that person's panel.

Completed chores are not tappable — their button is disabled — so the card never sends an un-tick.

---

## What the card does not do

- **No creating, editing or deleting chores.** The card is a display with one write. Manage the list in the To-do panel, or in TaskMate.
- **No un-ticking.** See [Undo Window](Undo-Window) for why the undo is a delay rather than a reversal.
- **No reordering.** Order is: outstanding (as the list returns them), then completed.
- **No per-chore points, difficulty or approval logic.** That's TaskMate's job; the card only reads the result.

---

## Failure isolation

If a to-do list can't be read, that person keeps their **previous** chore list rather than showing an empty panel, and a notice names the entity. Everyone else is unaffected. See [Data Refresh](Data-Refresh#failure-handling).

---

**See also:** [Undo Window](Undo-Window) · [TaskMate Integration](TaskMate-Integration) · [Configuration](Configuration#chore_filter)
