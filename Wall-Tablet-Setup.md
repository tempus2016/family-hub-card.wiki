The card is built for one job: a tablet on a kitchen wall, running for weeks. This page covers what that setup needs beyond the card itself.

---

## The dashboard

Give the card its own dashboard view, not a slot on a general one:

- **Panel (1 card) view mode.** Settings → Dashboards → your view → Edit → **Panel (1 card)**. The card then fills the screen instead of sitting in a masonry column.
- **No other cards on the view.** Anything else competes for the glance.
- **Hide the sidebar and header** in the view settings if your HA version offers it, or via kiosk-mode.

The card reports `getCardSize()` of 12, so on a masonry dashboard it will take a tall column — but panel mode is what it's designed for.

---

## Screen size and orientation

Landscape, 10" or larger, is the target. The layout splits into timeline + chores side by side above **640px of card width** and stacks below it — see [Agenda View](Agenda-View#layout).

On a 7–8" tablet in portrait you'll get the stacked layout, which works but pushes chores below the fold. If that's your device, either mount it landscape or accept scrolling.

---

## The kiosk account

Create a **dedicated non-admin Home Assistant user** for the tablet.

This isn't just tidiness — it's why the card reads [TaskMate through public sensors](TaskMate-Integration#why-sensors-and-not-taskmates-api) rather than its admin-gated WebSocket API. A tablet logged in as your admin account is one mis-tap away from a settings page, and anyone who picks it up has full control of your house.

Give that user a long-lived session and, if you use Fully Kiosk or similar, let the app hold the login.

---

## Caching

Browsers cache module resources aggressively, and a kiosk browser you can't easily reach the DevTools of is the worst case. After every card update:

- Hard-refresh (Ctrl/Cmd + Shift + R) if you have a keyboard.
- Otherwise, use a **versioned resource URL** and bump it on update:

  ```
  /hacsfiles/family-hub-card/family-hub-card.js?v=0.1.0
  ```

  Changing the query string is enough to defeat the cache, and it works without touching the device.
- Fully Kiosk users: enable **Clear cache on reload**, or trigger `Reload` via its REST API from an automation after an update.

---

## Sleep, wake and the undo window

Screen-off is the case that breaks naive implementations. If a child taps a chore and the screen sleeps two seconds later, that completion must not vanish.

The card **flushes** any queued completions on `visibilitychange` and `pagehide` — see [Undo Window](Undo-Window#queued-completions-are-never-silently-dropped). You don't need to configure anything; it's worth knowing so you can trust it.

When the tablet comes back online after a network blip, the card refetches on the `online` event rather than waiting for the next poll.

---

## Long-running behaviour

Things that matter over weeks rather than hours, all handled without configuration:

- **The clock ticks on the minute boundary**, not every second. A per-second timer is 86,400 needless wake-ups a day.
- **Midnight is an explicit trigger.** The day rolls over exactly at local midnight rather than up to `refresh_interval` late.
- **Timezone comes from Home Assistant**, so a tablet whose own clock is set to UTC still rolls over correctly, and DST transitions are handled.
- **Failures degrade rather than blank.** A Wi-Fi drop leaves the last good day on screen with a `Last updated` marker, not an empty card.

See [Data Refresh](Data-Refresh).

---

## Refresh interval

Leave `refresh_interval` at the default 300 unless you have a reason. Entity-driven updates already make ticks, new events and TaskMate completions appear immediately; the poll is the safety net for things HA doesn't push, like a calendar event created elsewhere.

Lowering it to 60 means five times the HTTP calls for no perceptible gain on the wall.

---

## Photo frame when idle

`ambient:` turns the tablet into a photo frame after `after` seconds without a touch (300 by default): a cross-fading slideshow from a Media folder (`media-source://media_source/local/<folder>`), URLs or `image.*` entities, with the clock, weather, now and next, dinner and chores left. Swipe left or right for the next or previous photo; a tap returns to the home screen. Photos that fail to load are skipped. `dim_start` / `dim_end` / `dim` lower the brightness overnight.

`shuffle: true` plays the photos in a fresh random order each time the frame opens, with no repeats until every photo has shown (handy for big folders). `fit` sets how each photo fills the screen: `cover` (the default) fills it and may crop, `contain` shows the whole photo on a dark background, and `filled` shows the whole photo over a blurred, darkened copy of itself, so portrait photos on a landscape tablet are never cropped and never get plain bars.

---

## Screen burn-in

OLED tablets showing a static layout for weeks will burn in. The card's layout is largely static by design. Mitigations that don't hurt usability:

- Use a screensaver/dim schedule via Fully Kiosk or the device's own settings — the card handles being hidden and re-shown correctly.
- Keep the display brightness low overnight.

---

## Physical mounting notes

Not card behaviour, but the questions that always follow:

- Run **Ethernet** to the tablet if you can. Wi-Fi mesh backhaul is the usual cause of the intermittent "Last updated" marker.
- Power over USB with a permanently connected charger; most tablets tolerate this fine at a charge limit if the device supports one.
- Mount at adult eye level, not child eye level — children will happily reach up, and adults are the ones reading it at a distance.

---

**See also:** [Data Refresh](Data-Refresh) · [Undo Window](Undo-Window) · [Troubleshooting](Troubleshooting)
