Family Hub is a single JavaScript file. Installing it means getting `family-hub-card.js` onto your Home Assistant instance and registering it as a Lovelace resource.

---

## Requirements

- Home Assistant **2024.1.0** or newer.
- At least one `calendar.*` or `todo.*` entity. Any integration works — Local Calendar, Google, CalDAV, Local To-do, Google Tasks, [TaskMate](TaskMate-Integration).
- A modern browser. The card uses `ResizeObserver` and standard custom elements; anything from the last several years is fine.

---

## Install via HACS (recommended)

Family Hub Card is in the default HACS store, so there's no custom repository to add.

[![Open your Home Assistant instance and open this repository inside HACS.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=tempus2016&repository=family-hub-card&category=plugin)

1. Click the button above, or open **HACS** and search for **Family Hub Card**.
2. Click **Download**.
3. HACS usually adds the Lovelace resource for you. If it doesn't, add it manually — see below.
4. **Hard-refresh** the browser (Ctrl/Cmd + Shift + R).

Updates arrive the same way: HACS shows an update, you download it, then hard-refresh.

---

## Manual install

1. Download `family-hub-card.js` from the [latest release](https://github.com/tempus2016/family-hub-card/releases).
2. Copy it into your Home Assistant config directory under `www/`, e.g. `config/www/family-hub-card.js`.
3. Add the resource (below).
4. **Hard-refresh** the browser.

---

## Adding the Lovelace resource

**Storage mode (the default):**

Settings → Dashboards → ⋮ menu → **Resources** → **Add resource**:

| Field | Value |
|---|---|
| URL | `/local/family-hub-card.js` (manual install) or `/hacsfiles/family-hub-card/family-hub-card.js` (HACS) |
| Type | **JavaScript Module** |

**YAML mode:**

```yaml
lovelace:
  resources:
    - url: /local/family-hub-card.js
      type: module
```

Restart Home Assistant after editing `configuration.yaml`.

> **Type matters.** The card is an ES module. Registering it as "JavaScript file" instead of "JavaScript Module" produces a card that never loads and an `Unexpected token 'export'` error in the console.

---

## Verifying the install

1. Edit any dashboard → **Add card**.
2. Search for **Family Hub**. It should appear with a preview.

If it doesn't appear, open DevTools (F12) → Console and hard-refresh. A 404 on the resource URL means the path is wrong; nothing at all usually means the browser served a cached page. See [Troubleshooting](Troubleshooting).

---

## Adding a `?v=` cache buster

Browsers cache module resources aggressively, and a wall tablet in kiosk mode is the worst offender. If a hard refresh isn't practical on the device, append a version query to the resource URL and bump it on each update:

```
/hacsfiles/family-hub-card/family-hub-card.js?v=0.1.0
```

---

## Uninstalling

1. Remove the card from your dashboards.
2. Remove the Lovelace resource.
3. Delete via HACS, or delete `www/family-hub-card.js`.

The card stores nothing outside your dashboard configuration, so there is no leftover state to clean up.

---

**Next:** [Getting Started](Getting-Started)
