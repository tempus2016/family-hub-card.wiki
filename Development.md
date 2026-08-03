Working on the card itself. The canonical version of this lives in [CONTRIBUTING.md](https://github.com/tempus2016/family-hub-card/blob/main/.github/CONTRIBUTING.md); this page is the readable overview.

---

## Getting set up

```bash
git clone https://github.com/tempus2016/family-hub-card.git
cd family-hub-card
npm install

npm test          # vitest, single run
npm run lint      # eslint over src/ and test/
npm run build     # rollup → dist/family-hub-card.js
```

No test framework config to learn beyond vitest defaults, and no TypeScript.

---

## Project layout

```
src/
├── family-hub-card.js       # card entry: header, timers, hass plumbing
├── data/
│   ├── config.js            # YAML → normalised config, with validation
│   ├── hub-data.js          # the data layer: fetch, cache, refresh, complete
│   ├── calendar-source.js   # calendar REST fetch + event normalisation
│   ├── todo-source.js       # todo websocket list + completion service call
│   ├── taskmate-source.js   # TaskMate sensor reads (points, completions)
│   └── time.js              # timezone-correct day windows and rollover
├── views/agenda-view.js     # the agenda layout, now-line, undo window
├── editor/                  # visual editor (entity discovery only)
└── styles/shared.js         # the two type tiers and shared tokens

test/                        # one file per src module
dist/family-hub-card.js      # built bundle — committed, served by HACS
```

The split matters: **everything in `src/data/` is testable without a browser or a live Home Assistant.** `HubData` takes its clock (`getNow`) and its timer (`schedule`) as injected functions precisely so tests can drive time forward without waiting.

---

## The constraints behind the code

Changes that fight these will get pushed back on in review:

- **Two type tiers, not three.** Legibility at 2–3 metres is the card's whole purpose.
- **Time comes from Home Assistant.** Use the helpers in `data/time.js`; never `Date#getHours()` and friends. A tablet on UTC in a `Europe/London` household must roll over at London midnight, through DST.
- **Failures are isolated per person.** One broken calendar must not blank the wall for everyone.
- **TaskMate is read through public sensors only.** Its WebSocket API is admin-gated and the tablet is usually a non-admin user.
- **The undo window fires on expiry; it never reverses a completion.** See [Undo Window](Undo-Window#why-a-delay-rather-than-a-real-undo).
- **Comments say *why*, not *what*.** If a line looks odd, explain what breaks without it.

---

## Testing

85 tests across 9 files, all pure Node — no browser, no jsdom, no live HA.

- **Data layer:** pure functions and injected dependencies. Test the timezone edges — midnight rollover, DST, all-day events — because that's where the bugs actually are.
- **Views:** components are instantiated directly and their methods driven, with `requestUpdate` and `dispatchEvent` stubbed. See `test/agenda-view.test.js` for the pattern.
- **Editor:** constructed through the custom element registry, since the module registers rather than exports.

New behaviour needs a test. Unit tests are the floor, though — anything that changes what the card renders should also be looked at on a real HA instance at both tablet and phone width.

---

## CI

Every PR into `main` runs:

| Check | What it does |
|---|---|
| **ESLint** | Static analysis over `src/` and `test/` |
| **Run tests** | `vitest run` |
| **Bundle is in sync** | Rebuilds and fails if `dist/` differs from a fresh build of `src/` |
| **HACS** | HACS plugin validation |

That third one exists because `dist/family-hub-card.js` is committed — HACS serves it straight from the repo — so a PR that edits `src/` without rebuilding would ship stale code to every user. **If you change `src/`, run `npm run build` and commit the result in the same PR.**

PRs are also labelled automatically by path, and issues labelled `planned` get a branch created for them.

---

## Releases

Maintainer only:

1. Bump `version` in `package.json`.
2. `npm run build`, commit `dist/`.
3. Tag and publish a GitHub release.

The release workflow re-runs lint, tests and the build against the tagged commit, verifies the tagged `dist/` wasn't stale, and attaches `family-hub-card.js` to the release. A release-announcement discussion is posted automatically for stable releases (pre-releases are skipped).

---

## Contributing

- Open an issue first for features — worth agreeing the approach before writing code.
- One logical change per PR.
- Fill in the PR template, including how you tested it.
- Config changes go in the README table **and** this wiki.
- Please don't add AI co-author trailers to commits.

MIT licensed. By contributing you agree your work is licensed the same way.

---

**See also:** [Repository](https://github.com/tempus2016/family-hub-card) · [Issues](https://github.com/tempus2016/family-hub-card/issues)
