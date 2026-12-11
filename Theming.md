The card inherits your Home Assistant theme and exposes its own custom properties on top. It's designed dark-first — a wall tablet at night is the primary case — but works on light themes through the theme variables it falls back to.

---

## Custom properties

Set on the card's host element and used throughout:

| Property | Default | Purpose |
|---|---|---|
| `--fh-t1-size` | `1.75rem` | Tier-1 type: event titles, names, the readable-from-across-the-room layer |
| `--fh-t1-weight` | `600` | |
| `--fh-t2-size` | `0.9375rem` | Tier-2 type: person names, locations, counts, chore labels |
| `--fh-t2-weight` | `400` | |
| `--fh-mono` | `'IBM Plex Mono', ui-monospace, monospace` | Times and points figures |
| `--fh-gap` | `12px` | Spacing between chore panels |
| `--fh-radius` | `14px` | Panel and timeline corner radius |
| `--fh-touch` | `48px` | Minimum tap-target size |
| `--fh-surface` | `var(--card-background-color, #1c1c1e)` | Card background |
| `--fh-surface-2` | `var(--secondary-background-color, #2c2c2e)` | Timeline and panel backgrounds |
| `--fh-text` | `var(--primary-text-color, #fff)` | Tier-1 text |
| `--fh-text-dim` | `var(--secondary-text-color, #8e8e93)` | Tier-2 text |

Everything visual routes through one of these or through a person's `color`. Set them with `card_mod` or a theme:

```yaml
type: custom:family-hub-card
card_mod:
  style: |
    :host {
      --fh-t1-size: 2rem;
      --fh-radius: 6px;
      --fh-mono: 'JetBrains Mono', monospace;
    }
```

Set any of these from the card config with `variables:` (with or without the `--fh-` prefix), e.g. `variables: { fab: "#2f7d5b" }`; they apply over whichever theme is showing. `style:` adds CSS inside the card. Part names: `rail`, `header`, `chips`, `banner`, `screen`, `fab`, `person-card`, `side-box`, `column`, `tile`, `event`, `all-day` (so `family-hub-card::part(tile)` also works from outside). Ten named themes (`paper`, `fjord`, `forest`, `candy`, `chalkboard`, `sunset`, `midnight`, `high_contrast` and the two Skylight looks), `ha` for the Home Assistant theme, a `night_theme`, and `wallpaper` behind the board are covered in the README's Themes and Wallpaper sections.

---

## Two type tiers, and why there isn't a third

Tier 1 is sized to be legible at 2–3 metres — the distance you read a kitchen wall display from while doing something else. Tier 2 is arm's-length detail you only read when you've walked over.

A third intermediate tier is the natural next request, and it's the one thing that reliably makes this layout worse: with three sizes nothing is obviously primary, and the card stops working at a glance. If something feels like it needs its own size, it probably belongs in tier 1 or should be dropped.

The same logic explains the mono font on times and points: they're scanned as columns, and proportional digits make a ragged left edge that's harder to read quickly.

---

## Person colours

Each person's `color` drives four things: their timeline bar, avatar background, their name under an event, and their points figure.

Two constraints worth knowing:

- **Avatar initials are black.** A very dark custom colour gives black-on-dark text. Pick something with reasonable luminance, or accept an unreadable avatar.
- **Colour is the only thing distinguishing whose event is whose in the timeline.** Two people in similar hues makes the wall unreadable from a distance. The [built-in palette](Configuration#colours) is spread across the wheel for exactly this reason — if you're overriding, keep them distinct.

Colour is never the *only* carrier of information, though: every event row also names its person in text. See [Accessibility](Accessibility).

---

## Status colours

These come from your theme, with fallbacks:

| Element | Variable | Fallback |
|---|---|---|
| Stale-data marker, "waiting" tag | `--warning-color` | `#ffb84a` |
| "Can't read …" notices | `--error-color` | `#ff4a4a` |
| Now-line dot and rule | `--fh-t1-accent` | `#4A9EFF` |

Setting `--fh-t1-accent` is the simplest way to recolour the now-line without touching anything else.

---

## Padding

The card uses `20px 24px` internally. If you're wall-mounting behind a bezel and want to reclaim the space:

```yaml
card_mod:
  style: |
    ha-card { padding: 8px 12px; }
```

---

**See also:** [Agenda View](Agenda-View) · [Accessibility](Accessibility) · [Wall Tablet Setup](Wall-Tablet-Setup)
