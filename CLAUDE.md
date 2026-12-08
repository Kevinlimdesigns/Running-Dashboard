# CLAUDE.md

Guidance for Claude (and any other contributor) working on this repo.

## What this is

SG Routes is a running-route planner for Singapore. You draw routes on a map (or trace them over a screenshot), sort them into folders, and it saves distance, elevation, terrain, notes and a done/not-done flag. Built by Kevin for himself, his running crew, and friends.

**One site, one file: `index.html`.** Everything lives there:
- **Solo** is the default: My Routes only.
- **Crew features** are optional, turned on in ⚙ Settings (or by picking "With friends" on the welcome screen). They add the My Routes / Crew Routes toggle, your own list of friends (any names), and tagging friends on crew routes. Turning crew off hides crew routes and never deletes them.

`solo/index.html` is only a redirect to `../?from=solo`, kept so old links and Home Screen installs keep working. On that first visit, `migrateSolo()` copies the browser's old solo routes and folders into My Routes, once. It never deletes the old keys.

Live on GitHub Pages from `main`: https://kevinlimdesigns.github.io/Running-Dashboard/

Design tokens, colours and component specs live in [DESIGN.md](DESIGN.md). Read it before any UI change.

## Storage keys

localStorage is the only persistence. Everything is on `kevinlimdesigns.github.io`, so any other page on that origin shares this storage.

| Key | Holds |
|---|---|
| `sg_routes_mine_v1` | My Routes (array of routes) |
| `sg_routes_crew_v1` | Crew Routes (array of routes) |
| `sg_routes_folders_v1` | `{ mine: [{id,name}], crew: [...] }` |
| `sg_routes_friends_v1` | `[{ id, name, color }]` |
| `sg_routes_profile_v1` | `{ name, welcomed, crew, seen, follow, soloMoved, sbW, sbH }`. `sbW` and `sbH` are the panel width (desktop) and height (phone) the user dragged to. |
| `sg_solo_routes_v1`, `sg_solo_folders_v1` | **Legacy, read-only.** Old solo site data, read once by `migrateSolo()`. |

## Hard rules

1. **Never rename a storage key.** Renaming a key wipes every user's routes on their next visit. If the schema really must change, add a new key and write a one-time migration that reads the old one (like `migrateSolo`).
2. **No build step.** Vanilla HTML/CSS/JS in one file. No npm, no bundler, no framework. Leaflet 1.9.4 is the only library (JS from unpkg, CSS inlined in `<head>`).
3. **No paid or keyed services.** Every external service must work with no API key and no account:
   - Tiles: OpenStreetMap (dark mode is OSM + a CSS filter on Leaflet's `tilePane`), and Esri World Imagery for satellite.
   - Search: Nominatim, limited to `countrycodes=sg`.
   - Follow paths (optional, off by default): FOSSGIS OSRM foot routing at `routing.openstreetmap.de/routed-foot/`. It's fair-use, so only call it when the user adds a point with the toggle on. Always fall back to a straight line.
   - CARTO and Stadia were dropped because both now need keys or sign-up. Don't bring them back.
4. **Don't break export/import or share-link formats.**
   - Export: `{ app: 'sg-routes', version: 1, exportedAt, mine: [], crew: [], folders: { mine: [], crew: [] }, friends: [] }`. `folders` and `friends` are optional.
   - Import also accepts old solo backups (`{ app: 'sg-solo-routes', routes, folders }`) into My Routes. If the file has crew routes, import turns crew on.
   - Import merges and skips duplicate route, folder and friend `id`s. It never overwrites.
   - Share link: `<site>#add=<z|j><base64url>`. `z` means deflate-raw compressed JSON and `j` means plain JSON. The JSON is `{ v:1, r:[{ i:id, n:name, p:encodedPolyline, l?:loop, e?:elev, t?:terr, o?:notes, c?:[friendIds], w?:1 (crew route) }], f?:folderName, by?:senderName, fr?:[{ i, n, c }] }`. Polylines use Google's encoding at 1e-5 precision. "A friend" links leave out `o`, `c`, `w` and `fr`. Old links must keep opening: add fields, don't change existing ones.
5. **Bump `APP_VERSION` and add a `CHANGES` entry** for every user-visible release. Returning users see What's new once per version. Items with a 4th value of `1` are crew-only and hidden when crew is off.

## Data model

```js
{
  id: 1717000000000,      // Date.now() at creation, also the dedupe key for import/share
  name: 'Bedok Reservoir loop',
  dist: 8.4,              // km, already doubled if loop
  baseDist: 4.2,          // km, one-way
  loop: true,             // there-and-back, so the drawn path is mirrored
  elev: 40,               // m
  terr: 'flat',           // free text, defaults to 'mixed'
  notes: '',
  crew: ['p1abc','andrea'],  // friend ids, crew routes only
  done: false,
  view: 'mine',           // 'mine' | 'crew'
  folder: 'fm3k2x9ab',    // folder id, or null/missing = Unsorted
  wpts: [[lat,lng], ...]  // every point of the line, including follow-paths points
}
```

- **Folders** are `{ id, name }`, kept separately for mine and crew. A route whose `folder` id doesn't exist counts as Unsorted. Deleting a folder sets its routes' `folder` to `null` and never deletes routes. "All" and "Unsorted" are views, not stored folders.
- **Friends** are `{ id, name, color }`. New friends get ids like `p…`. If no friends are stored yet and existing routes are tagged with Kevin's original ids (`kevin`/`andrea`/`cheryl`/`shaokee`), `LEGACY_CREW` restores those four. Never change those ids. Removing a friend only removes their id from routes.
- **Profile** (`sg_routes_profile_v1`): users with routes but no profile, i.e. from before profiles existed, are treated as returning. They skip the welcome screen, keep crew on if they had crew routes, and see What's new.
- **Drawing:** `wpts` is the full line and `tMarkers` are the points the user placed. `segStarts[k]` is where placed point k's segment starts in `wpts`. Undo or delete removes a placed point together with the follow-paths points routed from it.

## Code conventions

- Compact style to match the existing file: short names (`wpts`, `rc`, `sv`), terse one-line CSS rules, minimal whitespace. Match what's around you rather than reformatting.
- Use the CSS custom properties in `:root` (see DESIGN.md). Don't add new raw hex values when a token exists.
- Global listeners get registered **once** (in `init()` or at top level). Never inside functions that can run more than once (that caused the old overlay-drag leak).
- Inline `onclick` handlers are the existing pattern. Fine to keep using them.
- Anything from a share link or import file is untrusted. Validate ids against `/^[\w-]{1,40}$/` before putting them in HTML attributes, and `esc()` every name.
- All dialogs go through `openFold({ title, sub, body, ok, cancel, wide, init, onOk, onCancel })`.
- Mobile first. Check both layouts: stacked under 560px, side-by-side at 560px and up. Phones (`pointer: coarse`) draw with the crosshair dock instead of tapping.

## Testing a change

No test suite is checked in. Serve the folder with `python3 -m http.server`, because share links and the `/solo/` redirect need http, not `file://`. Then check:

1. Map tiles load in all three modes (🌙 dark / 🗺 street / 🛰 satellite).
2. Draw a route, finish it, save it, reload. It should still be there.
3. Edit, mark done, delete. Esc / ✕ Cancel discards a route in progress (3+ points asks first).
4. Trace from screenshot: upload, drag, scale, rotate, lock, trace.
5. Export, then import the same file. You should see "No new routes".
6. ⚙ Settings: crew off hides the crew tab (routes kept), crew on shows it, and the name changes the header.
7. Crew: My Routes / Crew Routes shows only that view's routes (lines *and* dots). 👥 add, rename, recolour and remove friends.
8. Folders: create, move a route, open the tab (map shows only its routes), rename, share, delete (routes go to Unsorted).
9. Share links: share a route or folder, open the link in a fresh browser profile, add. Opening it again adds nothing.
10. Phone (390px, touch): + Add gives a full-screen map, crosshair and dock. Add point / Undo / Finish work, and Follow paths works with a straight-line fallback. No tap targets under ~36px, and inputs are 16px.
11. Fresh browser: the welcome screen shows once. An old profile (or `seen` < `APP_VERSION`): What's new shows once.
12. `/solo/` with old `sg_solo_*` data: forwards to `/` and brings the routes across once.
13. Panel resize: drag the left edge (desktop) or the top grab bar (phone). The map resizes with it and the size survives a reload. Double-click or double-tap resets it.

Claude's artifact preview blocks remote images, so map tiles never show there. Use it for layout only.

## Deploying

GitHub Pages serves `main` from the repo root. Any push to `main` triggers GitHub's built-in `pages-build-deployment`, which takes about 1–2 minutes. Check the run under Actions to confirm. If pushes ever stop triggering it, re-save **Settings → Pages → Deploy from a branch → `main` / root**. That's what fixed it last time.
