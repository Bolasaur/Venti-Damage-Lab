# Venti Damage Lab

A Genshin Impact team damage calculator built around Venti. Pick up to three
teammates, set their builds, write Venti's rotation, and it works out the
whole team's rotation damage and DPS hit by hit, with each buff's real
timing and uptime.

It's a static web app with no server. The damage engine (`engine/`) runs in
the browser, in Web Workers, so the page stays responsive during long
calculations and the optimizer can use every CPU core.

## What's in it

**Characters:** Venti (always slot 1), plus any three of Nicole, Durin, Prune,
Bennett, Faruzan, Fischl, Mona and Albedo.

The home page shows the team's DPS, rotation damage, rotation length and team
cost, plus each character's share of the damage. From there:

- **Edit Characters**: level, constellations, weapon and refinement, artifact
  set (including 2pc/2pc), main stats and substats. Each character can keep
  up to 8 saved artifact loadouts and switch between them.
- **Edit Rotation**: Venti's rotation notation, each character's field time
  (which sets the rotation length), and the enemy.
- **Damage Stats**: every damage source, its hit log, and the buffs behind
  each number.
- **Cost Scamming**: an optimizer that searches weapons, refinements,
  constellations, artifact sets and slot order for the highest-DPS team under
  a total cost cap.

### Rotation notation

| Token | Meaning |
|---|---|
| `e` | Elemental Skill. The first `e` is the activation cast. |
| `q` | Burst (at least one per rotation). |
| `n1`-`n6` | A normal-attack string up to that hit (`n6` = N1 through N6). |
| `d` | Dash (no damage, just for readability). |

Whitespace is ignored, so `eq n5d n2e` and `eqn5dn2e` are the same.

### Team cost

Cost is a separate score from damage, used by Cost Scamming:

- Venti, Nicole, Durin and Albedo each cost 1 for being on the team.
- Each of their constellations costs 1 (Albedo's C1 is free).
- Each refinement of a cost-bearing weapon (the list in `TEAM_COST_WEAPONS`,
  `engine/team.js`) costs 1, so R3 costs 3.

Everyone else (Prune, Bennett, Faruzan, Fischl, Mona) and every other weapon
costs nothing.

## Running it

Host this folder on any static file host (GitHub Pages, Netlify, Cloudflare
Pages, ...), or serve it locally from this folder:

    python -m http.server 8000

then open <http://localhost:8000/>. Opening `index.html` straight from disk
(`file://`) won't work: browsers refuse to load JavaScript modules and
workers from `file://` pages.

Your last build is saved in the browser (localStorage) and restored on the next
visit. Open the page with `?reset` (e.g. `http://localhost:8000/?reset`) to
start again from the defaults.

## Adding a weapon

1. In `engine/characters/<character>.js`, add an entry to `static WEAPONS`
   with the same keys the other weapons there use. Use
   `refinementScale(r1, r5)` for anything that changes with refinement
   (R2-R4 are spread evenly between the two values).
2. Add its default refinement to `WEAPON_DEFAULT_REFINEMENT` in the same file.
3. If it costs team cost, add it to `TEAM_COST_WEAPONS` in `engine/team.js`.
   If it's a free-to-play option, add it to `F2P_WEAPONS` in
   `engine/optimizer.js` instead.

The weapon then shows up in that character's dropdown and in the optimizer
automatically. A passive that only applies to some hits, or only at certain
times, also needs handling in that character's `damage()` method.

## Layout

- `index.html`, `styles.css`, `app.js`: the interface. It never computes
  damage itself; it sends requests to the engine and renders what comes back.
- `engine/client.js`: the page's side of the engine. It answers the app's
  `/api/...` requests locally and hands the work to the workers.
- `engine/worker.js`: the Web Worker that runs the engine.
- `engine/state.js`: UI state <-> engine objects, the stat panel, debug data.
- `engine/optimizer.js`: the Cost Scamming search.
- `engine/team.js`, `rotation.js`, `timeline.js`, `artifacts.js`,
  `substats.js`, `combat.js`, `formulas.js`: the damage engine.
- `engine/characters/*.js`: one file per character, with their kit,
  constellations and weapons.
- `engine/py.js`: exact copies of the Python built-ins the engine relies on
  (`sum`, `round`, `%`, `//`, ...). The engine was ported from a Python
  calculator (since retired) and these keep its arithmetic identical.

There's no automated test suite. Check changes by running the app and
comparing numbers before and after.
