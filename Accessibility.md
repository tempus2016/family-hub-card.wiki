What the card does for keyboard, screen-reader and reduced-motion users, and where the known gaps are.

---

## Tap targets

Every interactive element — the chore checkboxes — has a minimum size of **48×48px** (`--fh-touch`), well above the 44px minimum most guidance recommends. The visible box is smaller than the hit area on purpose: children's taps are imprecise, and a generous target reduces mis-taps that the [undo window](Undo-Window) then has to catch.

---

## Screen readers

Chore checkboxes are real `<button>` elements with:

| Attribute | Value |
|---|---|
| `role` | `checkbox` |
| `aria-checked` | `true` when completed **or pending**, `false` otherwise |
| `aria-label` | `Complete <chore> for <person>` |
| `disabled` | Set on already-completed chores |

The label names the person as well as the chore, because a screen-reader user tabbing through a four-person card otherwise hears "Complete Feed the cat" four times with no way to tell whose it is.

`aria-checked` flips as soon as a tap is queued, not when the service call lands — it reflects what the user just did, matching the visual state.

---

## Keyboard

Chore checkboxes are focusable in DOM order and activate on Enter/Space like any button. Focus is visible: `:focus-visible` draws a 2px outline in the primary text colour, offset by 2px, so it's visible against both panel backgrounds.

Nothing else on the card is interactive — the timeline is read-only — so keyboard navigation is short by design.

---

## Reduced motion

The card has exactly one animation: the fading ring during the undo window. Under `prefers-reduced-motion: reduce`, all animations and transitions are disabled outright.

The undo window still works identically when the animation is off — the checkbox fills instantly on tap, so the state change is conveyed without motion. What's lost is the sense of how much time remains, which is why the window's *behaviour* never depends on seeing the ring.

---

## Colour is not the only signal

Person colour identifies rows in the timeline, but every event row also **names the person in text** underneath the summary. Nothing on the card requires distinguishing two colours to be understood.

Similarly, chore state is carried by the checkbox fill *and* strikethrough *and*, for TaskMate items awaiting approval, a literal "waiting" tag — not by colour alone.

---

## Contrast

Tier-2 text uses your theme's secondary text colour, which on the default dark theme is `#8e8e93` on `#2c2c2e` — around 4.6:1, which passes AA for normal text. If you're overriding `--fh-text-dim` or the surface colours in a custom theme, check the pairing; it's the easiest contrast to break.

Avatar initials are black on the person's colour. Very dark person colours fail here — see [Theming](Theming#person-colours).

---

## Known gaps

Being straight about the current limitations:

- **The timeline is not a semantic list.** It's a sequence of `div`s, so a screen reader gets no "list of 6 items" announcement or item-by-item navigation.
- **The now-line is purely decorative** — no announcement, no `aria-label`. A screen-reader user gets no indication of where "now" falls in the list.
- **No live regions.** Data refreshing in the background is not announced.
- **The stale-data marker is text only**, distinguished mainly by colour.

Improvements here are welcome — please [open an issue](https://github.com/tempus2016/family-hub-card/issues/new/choose).

---

**See also:** [Theming](Theming) · [Undo Window](Undo-Window)
