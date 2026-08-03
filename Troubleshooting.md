Start here before opening an issue. Most reports come down to one of the first three sections.

---

## The card doesn't appear at all

**"Custom element doesn't exist: family-hub-card"**

1. Check the Lovelace resource exists: Settings → Dashboards → ⋮ → **Resources**.
2. Check its **type is "JavaScript Module"**, not "JavaScript file". This is the single most common install mistake — the wrong type produces `Unexpected token 'export'` in the console.
3. Check the URL resolves. Paste it into the address bar directly; you should get JavaScript, not a 404.
4. **Hard-refresh** (Ctrl/Cmd + Shift + R). A soft reload will happily serve the cached failure.

**The card was working, then vanished after an update**

Cache. Hard-refresh, or add a `?v=` suffix to the resource URL — see [Wall Tablet Setup](Wall-Tablet-Setup#caching).

---

## The card appears but shows an error

Config errors are thrown deliberately, with the offending key named. Match the message against [Configuration → Validation](Configuration#validation).

The usual ones:

| Message | Fix |
|---|---|
| `` `people` is required `` | You have no `people:` list, or it's empty |
| `` "Ana" needs `calendars` or `todo` `` | That person has neither. Give them one, or remove them |
| `duplicate person name` | Two people slug to the same id — e.g. `Ana` and `ana` |
| `` unknown `view` `` | Typo. Valid values: `agenda`, `columns`, `week` |

---

## No events show up

Work through in order:

1. **Does the calendar entity work at all?** Add a stock Calendar card pointing at the same entity. If that's empty too, it's the integration, not this card.
2. **Is anything actually on today?** The card shows *today only*. An empty day renders "Nothing scheduled" — that's the card working.
3. **Check the network tab.** Open DevTools → Network, reload, and look for `GET /api/calendars/…`. A 401 means the tablet's session has expired; a 404 means the entity id is wrong.
4. **Check the person's panel for a red notice.** `Can't read calendar.x` names the failing entity directly.

---

## Events show on the wrong day

Almost always an all-day-event timezone problem, or a calendar returning events outside the requested window.

1. Check **Settings → System → General → Time Zone** in Home Assistant. The card follows *this*, not the tablet's clock — that's deliberate, but it means a wrong HA timezone moves everything.
2. If it's specifically all-day events landing a day out, that's the case described in [Calendars → All-day events](Calendars#all-day-events). If you're seeing it, it's a bug — please report it with the raw event JSON.
3. If you see *tomorrow's* events mixed into today, your calendar integration is ignoring the requested window. The card filters for this, so report it with the integration name.

---

## Chores don't show up

1. **Check the to-do entity in Developer Tools → States.** Its state is the outstanding count.
2. **Check `chore_filter`.** With the default `today`, an item due tomorrow is correctly hidden. Set `chore_filter: all` to confirm the list is being read at all.
3. **Check the person actually has `todo:` configured.** A person with only `calendars:` has no chore panel by design.

---

## Tapping a chore does nothing

1. **Wait for the undo window.** By default nothing is sent for three seconds. The ring animation is running during that time. Set `confirm_window: 0` to test immediately.
2. **Check the box empties again after a moment.** That's a rollback: the `todo.update_item` call failed. The user account probably lacks permission, or the entity is unavailable.
3. **Check the console** for the service call error.
4. **Already-completed chores are not tappable.** That's intentional — the card never sends an un-tick. See [Undo Window](Undo-Window#why-a-delay-rather-than-a-real-undo).

---

## "Last updated HH:MM" won't go away

Something is failing on every refresh. The header marker is household-wide; the specific entity is named on the affected person's panel as `Can't read …`.

- If it's a calendar: check that integration's own health, and the network path. On a Wi-Fi mesh, an unstable backhaul is the usual culprit.
- The marker clears automatically on the first fully clean refresh — you don't need to reload.
- The timestamp is from the **first** failure, not the most recent, so it tells you how long you've been stale.

---

## TaskMate points or completions are missing

| Symptom | Cause |
|---|---|
| No points figure at all | `points:` not set for that person, or the sensor is `unavailable`/non-numeric |
| Points show, but no completed-today rows | `taskmate_chores:` not set |
| `taskmate_chores` is set and there are still no rows | The person has no `points:` — the card gets their `child_id` from the points sensor. **Both keys are needed** |
| Completions on the wrong person | Two people share a `points:` sensor, or the sensor's `child_id` attribute doesn't match |
| "waiting" tag never clears | That's TaskMate's approval state, not the card's. Approve it in TaskMate |

See [TaskMate Integration](TaskMate-Integration).

---

## Layout problems

| Symptom | Cause |
|---|---|
| Chores below the timeline instead of beside it | Card is under 640px wide. Use a Panel view, or a wider dashboard column |
| Card is squeezed into a narrow column | The dashboard view is in masonry mode. Switch to **Panel (1 card)** |
| Avatar initials unreadable | Very dark `color:` — initials are black. See [Theming](Theming#person-colours) |
| Everything too small from across the room | Raise `--fh-t1-size` via `card_mod`. See [Theming](Theming) |

---

## Console warning: `view "columns" is not implemented yet`

Expected. `columns` and `week` are accepted for forward compatibility but render the agenda. See [Configuration → Views](Configuration#views).

---

## Still stuck?

[Open an issue](https://github.com/tempus2016/family-hub-card/issues/new/choose) with:

- The card version and HA version.
- Your full card YAML.
- The relevant entity from Developer Tools → States.
- Any red console errors, and the Network tab if it's a data problem.

The bug template asks for exactly these.

---

**See also:** [Data Refresh](Data-Refresh) · [FAQ](FAQ)
