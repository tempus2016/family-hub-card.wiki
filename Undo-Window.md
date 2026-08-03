Tapping a chore doesn't complete it straight away. It queues the completion for a few seconds, during which a second tap cancels it. This page explains the behaviour and why it works that way.

---

## Configuration

```yaml
confirm_window: 3   # seconds; 0 completes immediately
```

Default is 3 seconds.

---

## Behaviour

| Action | Result |
|---|---|
| Tap an unticked chore | Checkbox fills, a fading ring animation runs for the length of the window. **Nothing has been sent yet** |
| Tap it again inside the window | The queued completion is cancelled and the checkbox empties. No service call is ever made |
| Let the window expire | The completion fires: `todo.update_item` with `status: completed` |
| `confirm_window: 0` | The completion fires on the first tap, no ring, no delay |

Several chores can be queued at once — the pending queue is keyed per person and chore, so Ana and Ben can each tap something inside the same window.

---

## Why a delay rather than a real undo

The obvious design is: complete immediately, then offer an "undo" that reverses it. The card doesn't do that, and the reason is specific.

**TaskMate's un-tick is deliberately inert.** Once a chore is completed there, marking the to-do item back to `needs_action` doesn't revoke the completion — that's a parent-approval decision, not a child-tablet one. So a reversing undo would work correctly on stock to-do lists and *silently fail* on TaskMate: the child taps undo, the checkbox empties, and the completion is already banked.

A card that behaves differently depending on which backend it's pointed at is worse than one that's slightly slower. Delaying the write is the one design that behaves identically on every backend.

---

## Queued completions are never silently dropped

A wall tablet blanks its screen. A browser tab gets backgrounded. If a completion were sitting in the queue at that moment, discarding it would mean a child taps a chore, the screen sleeps, and the work quietly doesn't count.

So the queue is **flushed** — every pending completion fires immediately — when:

- the page's `visibilitychange` fires with the page hidden;
- `pagehide` fires (this gets its own handler, because `pagehide` can fire while `visibilityState` is still `"visible"`);
- the card is disconnected from the DOM, e.g. on navigating away from the dashboard.

The rule is "commit, don't discard". If you tapped it, it counts.

---

## Choosing a value

| Value | Suits |
|---|---|
| `0` | Adults only, or a display where mis-taps are unlikely. Fastest feedback |
| `2`–`3` | Default. Long enough to catch a fat-fingered tap, short enough not to feel laggy |
| `5`–`8` | Younger children on a busy panel, where accidental taps are common |

Don't go much beyond that: a long window means more completions sitting unfired when the screen sleeps, and although those get flushed, the child watching the screen has no idea whether it landed.

---

## Accessibility note

The ring animation is the only motion on the card, and it's disabled entirely under `prefers-reduced-motion: reduce`. The checkbox still fills instantly, so the state change is conveyed without relying on the animation. The tap target is a `role="checkbox"` button with an `aria-label` of "Complete *chore* for *person*" and an `aria-checked` that reflects the pending state.

---

**See also:** [Chores](Chores) · [Accessibility](Accessibility) · [TaskMate Integration](TaskMate-Integration)
