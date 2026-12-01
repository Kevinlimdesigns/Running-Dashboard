# CLAUDE.md

Guidance for Claude (and any other contributor) working on this repo.

## What this is

SG Routes — a running-route planner for Singapore. You draw routes on a map (or trace them over a screenshot), and it saves distance, elevation, terrain, notes and a done/not-done flag. It's for personal use and a small running crew.

Three variants, each a single self-contained HTML file:

| File | Title | Who it's for | Storage key(s) |
|---|---|---|---|
| `index.html` | SG Routes | Kevin + his crew (starts with Kevin, Andrea, Cheryl, Shaokee) | `sg_routes_mine_v1`, `sg_routes_crew_v1`, `sg_routes_folders_v1`, `sg_routes_friends_v1` |
| `crew/index.html` | "Name's Crew" | Anyone: welcome screen, starts with no friends | `sg_crew_mine_v1`, `sg_crew_crew_v1`, `sg_crew_folders_v1`, `sg_crew_friends_v1`, `sg_crew_profile_v1` |
| `solo/index.html` | My Routes | Anyone, solo use, no crew UI | `sg_solo_routes_v1`, `sg_solo_folders_v1` |

All three are served from the same origin (`kevinlimdesigns.github.io`), so they share one localStorage. **Every variant must use its own key names**, or one variant would read or overwrite another's routes.

**`crew/index.html` is a copy of `index.html`.** The only differences are the `variant config` block at the top of the `<script>` and four head/title lines (title, apple-touch-icon path, apple title, `#app-title` text). Make every change in `index.html`, then re-copy it and re-apply those swaps. To check: `diff <(sed '/variant config/,/end variant config/d' index.html) <(sed '/variant config/,/end variant config/d' crew/index.html)` should show only those four lines.

Live on GitHub Pages from `main` at the repo root:
- Kevin's crew: https://kevinlimdesigns.github.io/Running-Dashboard/
- Crew for anyone: https://kevinlimdesigns.github.io/Running-Dashboard/crew/
- Solo: https://kevinlimdesigns.github.io/Running-Dashboard/solo/

Each variant has a `manifest.webmanifest` (Add to Home Screen). The icons (`icon-192.png`, `icon-512.png`, `apple-touch-icon.png`) live at the root and are shared. On iOS, a Home Screen app gets its own storage, separate from Safari's, so users move routes over with export/import. The empty state shows that hint when `navigator.standalone` is true.

Design tokens, colours and component specs live in [DESIGN.md](DESIGN.md). Read it before any UI change.

## Hard rules

1. **Never rename a storage key.** localStorage is the only persistence. Renaming a key wipes every user's routes on next load. If the schema really must change, add a new key and write a one-time migration that reads the old key.
2. **No build step.** Vanilla HTML/CSS/JS, one file per variant. No npm, no bundler, no framework. Leaflet 1.9.4 is the only dependency (JS from unpkg; CSS inlined in `<head>` for the crew variants, linked from unpkg in solo).
3. **No paid or keyed services.** Every external service must work with no API key and no account:
   - Tiles: OpenStreetMap (dark mode is OSM + a CSS filter on Leaflet's `tilePane`), Esri World Imagery for satellite.
   - Search: Nominatim, limited to `countrycodes=sg`.
   - CARTO and Stadia were dropped because both now need keys or sign-up. Don't bring them back.
4. **Keep the variants in sync.** A bug fix or shared UI change almost always belongs in all three. `crew/` must stay a copy of `index.html` (see above). Diff them when you're done.
5. **Don't break export/import formats.**
   - Crew (both crew variants): `{ app: 'sg-routes', version: 1, exportedAt, mine: [], crew: [], folders: { mine: [], crew: [] }, friends: [] }`
   - `friends` is optional. Import adds friends whose `id` isn't already there and never overwrites existing ones.
   - Solo: `{ app: 'sg-solo-routes', version: 1, exportedAt, routes: [], folders: [] }`
   - `folders` is optional. Files exported before folders existed still import, and their routes land in Unsorted.
   - Solo import also accepts a crew export (takes `mine` + `folders.mine`, strips `crew`/`view`).
   - Import merges and skips duplicate route and folder `id`s. It never overwrites.

## Data model

```js
{
  id: 1717000000000,      // Date.now() at creation, also used as dedupe key
  name: 'Bedok Reservoir loop',
  dist: 8.4,              // km, already doubled if loop
  baseDist: 4.2,          // km, one-way
  loop: true,             // there-and-back, so drawn path is mirrored
  elev: 40,               // m
  terr: 'flat',           // free text, defaults to 'mixed'
  notes: '',
  crew: ['kevin','andrea'],  // crew variant only
  done: false,
  view: 'mine',           // crew variant only: 'mine' | 'crew'
  folder: 'fm3k2x9ab',    // folder id, or null/missing = Unsorted
  wpts: [[lat,lng], ...]
}
```

Folders are `{ id, name }`, stored separately from routes: crew keeps `{ mine: [], crew: [] }` in `sg_routes_folders_v1`, and solo keeps a plain array in `sg_solo_folders_v1`. A route whose `folder` id doesn't exist counts as Unsorted. Deleting a folder sets its routes' `folder` to `null` and never deletes routes. "All" and "Unsorted" are views, not stored folders.

Friends (crew members) are `{ id, name, color }`, stored in the variant's friends key and loaded into `CREW`. If nothing is stored yet, `CREW` starts as `DEFAULT_CREW` from the variant config (Kevin's four in `index.html`, empty in `crew/`). Kevin's routes tag friends by the ids `kevin`/`andrea`/`cheryl`/`shaokee`, so those ids must never change. New friends get ids like `p…`. Removing a friend removes their id from every route's `crew` array. It never deletes routes. `crew/` also keeps `{ name, welcomed }` in its profile key: `name` drives the "Name's Crew" title, and `welcomed` makes the welcome screen show only once.

## Code conventions

- Compact style to match the existing file: short names (`wpts`, `rc`, `sv`), terse one-line CSS rules, minimal whitespace. Match what's around you rather than reformatting.
- Use the CSS custom properties in `:root` (see DESIGN.md). Don't add new raw hex values when a token exists.
- Global window listeners get registered **once** in `init()`. Don't add `window.addEventListener` inside functions that can run more than once (this caused the overlay-drag leak, now fixed with `_ovMove` / `_ovUp`).
- Inline `onclick` handlers are the existing pattern. Fine to keep using them.
- Mobile first. Check both layouts: stacked under 560px, side-by-side at 560px and up.

## Testing a change

No test suite. Open the file in a browser and check:

1. Map tiles load in all three modes (🌙 dark / 🗺 street / 🛰 satellite).
2. Draw a route, finish it, save it, reload the page. It should still be there.
3. Edit, mark done, delete.
4. Trace from screenshot: upload, drag, scale, rotate, lock, trace.
5. Export, then import the same file. You should see "No new routes".
6. Crew variant: switch My Routes / Crew Routes, and only that view's routes (lines *and* start/end dots) should show.
7. Folders: create, move a route, open the folder tab (map shows only its routes), rename, delete (routes go to Unsorted). Then check All.
8. Cancel: + Add, place points, ✕ Cancel. The points should disappear (3+ points asks first). Esc does the same.
9. Friends (crew variants): 👥 add, rename, recolour and remove. Tags on routes update, and removing someone keeps the routes. In `crew/`, a fresh browser shows the welcome screen once.
10. Phone (390px wide): no tap targets under ~36px, search doesn't cover the map buttons, and inputs are 16px (otherwise iOS zooms in on tap).

Claude's artifact preview blocks remote images, so map tiles never show there. Use it for layout only. Test real map behaviour on the Pages URL or a local server (`python3 -m http.server`).

## Deploying

GitHub Pages serves `main` from the repo root. Both variants deploy together (`/` and `/solo/`). Branches are not variants.

Any push to `main` triggers GitHub's built-in `pages-build-deployment`, which takes about 1–2 minutes. Check the run under Actions to confirm. If pushes ever stop triggering it, re-save **Settings → Pages → Deploy from a branch → `main` / root**. That's what fixed it last time.
