# Guarding the Night Stand: Wok-ing Dead

The rain-soaked Chinatown is already in chaos; your truck arrives only once all three orders are in. Kill enemies, gather "goulash energy" (goulash energy), add dishes along the way; bullets are collected on your own, red packets snatched by yourself; light three stoves, stir, return to the stove when time is up, pack, and the signature dish finally reaches the table — knock it down, then clear the quarantine level at the east end.

The interface supports Simplified Chinese, Traditional Chinese, English, and Japanese: on first open, choose a language based on the browser language; the top-right corner of the title page and the "Settings" panel can switch it anytime, and `?lang=zh-CN|zh-TW|en|ja` can specify it directly.

This project is based on the browser FPS "Saltline" extracted from https://claude.ai/artifact/BGY1SztrAYcJQHSsnHHGmp (download date 2026-11-11), preserving the original rendering, weapons, input, and task framework, replacing the scene from the container port with Chinatown, replacing the enemies from robots with zombies, and redoing the names, interface, and copy. Only the Golden Dragon Street map is available for now; old `?lvl=harbor` links also enter Chinatown. The readable reference code of the port scenario and the original release package `upstream/artifact.html` are preserved.

## Development Setup

Commits on `main` deploy to the online version automatically: small changes can be pushed directly to `main`, large changes go through a Pull Request; see [CONTRIBUTING.md](CONTRIBUTING.md). The working notes for AI programming assistants are in [AGENTS.md](AGENTS.md).

You need Node.js 22 (see `.nvmrc`).

```sh
npm ci
npm run dev
```

Open http://127.0.0.1:5173/ . Click "Open the Wok" to start: WASD to move, mouse to aim, left click to shoot, right click for the alternate attack (some weapons support a variant; existing weapons do not use a scope), R to reload, number keys 1–9 to select a weapon in the order picked up, the scroll wheel cycles through them, Q to go back to the previous weapon, hold Q to open the weapon wheel, when a ticket is issued tap the ticket or press 1 2 3 to select, hold E to cut off the alarm, Shift to sprint, C to crouch, Esc to pause. On mobile, tap the weapon bar at the bottom of the screen to switch weapons, and hold "Switch" to open the weapon wheel. The browser needs WebGL 2; pointer lock and audio require one real click.

```sh
npm run check    # JavaScript syntax, format, and numeric guard checks
npm run balance  # regenerate docs/balance-report.md after changing numbers
npm run build    # generate dist/, including local debug source maps
npm run preview  # preview the build output
npm test         # non-browser tests (zombie navigation, play logs)
npm run verify   # check + build + npm test
npm run test:e2e # browser-based real-click smoke tests (paused; run build first, and npx playwright install chromium before first run)
npm run format   # format development files
npm run build:single  # generate the single-file dist-single/wok-ing-dead.html (about 35 MB, can be opened directly or sent as a file)
```

The single-file version embeds scripts, styles, textures, models, audio, and fonts in the page via base64; a small code block at the beginning of the page converts `assets/...` requests to these embedded data.
All fonts are local files in the repository; building requires no network, and the page runtime does not access any external font service.

## Gameplay

- **The banquet**: a ~10-minute zombie level (survivor-type). Rules are in `src/chinatown/run.js`; all numbers are in the `RUN` object in `src/chinatown/runtune.js`.
  - **Three stoves**: the dead keep coming in without waves: appetizer, hot stir-fry, main course, and blazing hot, each more and faster than the previous; the "swollen corpses" that join during the hot stir-fry explode on their own.
    Every time you serve one stove you advance to the next course. One stove cooks one dish: stir three times (the wok handle stays in your hand, you can't shoot, but you can move; each stir sprays fire forward from the wok), after each stir the wok returns to the stove top, and the dish cooks itself; during this time you can walk away, but you must return by the deadline to stir again, or it will overcook; after three stirs it gets packed up. Three orders delivered, the signature dish hits the table, and knocking it down is the only way to open it; escaping means clearing the level.
  - **Unlimited weapons**: at the start, "Order the Main Dish" is a three-way choice; afterwards new weapons appear in upgrade tickets, and there are five weapon crates on the street per level. The pistol LK-4 has infinite ammo but is the weakest; it's the guaranteed pick.
    There are fourteen weapons in total: LK-9, LK-4, plus twelve in `arsenal/`. At the start only six are selectable; the rest are unlocked by cumulative performance (kill counts, seeing the finale, clearing a level, turning off all alarms, clearing at chili level or higher), stored in `wokingdead.profile.v1`. Only "low" chili is currently open: medium and "extreme" chili are locked in the menu, and will be added as new levels later, so the "Dragon-Sublimation" weapon unlocked by clearing at chili level or higher is temporarily unavailable.
  - **Four kinds of ammo, all must be collected**: bullets, heavy rounds, fire cargo, and hardware; each has a cap, and weapons of the same kind share them; ritual scrolls and two melee weapons don't consume ammo. Sources: ammo packs dropped by the dead (random among four kinds, the kind missing from your current weapon is the easiest to get), lit supply crates (eight of the twelve positions have stock each level, two of each kind; the lamp color indicates the kind; after taking one, restock once a minute, the first time you must find it yourself; the on-screen markers appear when they come near, and you find distant ones by the lamp), and disciplined corpses. When empty, it automatically switches to a weapon with ammo. **After changing ammo once, all weapons on your person have their magazines filled** (each with its own ammo), so when empty, switch weapons first, find an empty moment, then reload.
  - **The starting street is quiet**: a few dozen walkers wandering the street, they don't come to you on their own; they only approach when you get close, kill them, or shoot near them.
    New walkers appearing during the appetizer stage also wander; they start chasing the player from the hot stir-fry onward.
  - **Stove details**: the three big stalls' oil pot stoves (where the alarm used to be), all cold at the start, order is up to you, and only one dish can be cooked at a time.
    The corpse wave ramps up with each of the three stirs: few people at the first serving, most at the third; two fast groups of walkers arrive at the start of the second stage, one elite at the third; each time you serve one dish, the next gets one more dangerous tier. If you don't return to the stove by the deadline, it overcooks once (each overcook drops the reward tier by one), then burns (30 more seconds; it still counts as one order but gives nothing). Every dish heals, gives red packets, and has three random signature dishes (e.g., soup adds a health cap, ingredients are maxed and add an ammo cap, fortune gives more red packets), reshuffled each level; revealed at packing. Numbers are in `RUN.stove`.
  - **No automatic healing**: health comes from collecting and choosing. Killing a delivery box (white box, heal 25; when health is low it's more likely to drop, elites always drop three boxes), the old-fire soup has a limit and heals only this segment, and full health upon the finale's entrance. Numbers are in `RUN.heal`.
  - **Goulash energy and spices**: killing goulash energy levels up; when full, pick one of three tickets (twelve spices, three layers each: damage, fire rate, ammo cap, reload, health, movement speed, kill explosion, drops, plus four enchantments: ignite, electric shock, bone-soul, and talisman). During selection the street almost stops, the screen darkens; release the mouse, the player stands still to order, no time limit.
  - **Elites and the finale**: elites ("hard dishes") appear about once a minute starting at 110 seconds, each tougher than the last, alternating between two kinds: the big peeled one has high health, the "hunters" in gang disguise have half health but keep up with the player and are heavier; upon the finale's entrance the player is at full health.
  - **Distinct looks**: the finale, the two elites, the exploding swollen corpses, and the fast groups of walkers each have their own model (in `RUN.bodies`), no longer distinguished only by glow color.
    Fast groups: three walkers come out together from the same place, thin health, faster than normal walkers, appearing from the hot stir-fry onward. These models are downloaded only after the start; before that they look as before; character textures are split by quality (`BODY_TEX` in `zombietune.js`: `low` all 1024, `medium` new models 1024, higher uses the original 2048 images).
    Mobile defaults to `low`; after raising it in settings and re-entering the page, it takes effect like on desktop.
  - **Red packets upgrade weapons**: elites ("hard dishes"), finished stoves, and the finale drop red packets; when picked up, **the weapon in your hand** levels up (max five levels); at level three you choose one of the two forms (alpha/beta).
    About ten red packets per level: either two weapons max out, or all five reach level three — specialization or all, your choice.
  - **States and reactions**: four states — burn, electric shock, bone-soul, and suppression; pairs of states that meet trigger explosion, conductive mist, soul-sealing, and lightning.
  - **Alarms**: three alarms are optional "burst" events: turning one off draws a half-minute corpse wave, during which goulash energy doubles, ammo is topped up, and one red packet drops. At the end, clearing the level counts 2 points, each off alarm adds 1 point.
- **Eat to satisfaction**: endless waves, supplies and healing between waves, record the highest score (following the original rules).
- Zombies: normal walkers (some run, some crawl after their legs are broken), heavier "heavy" zombies; the banquet also has exploding swollen corpses (they explode when close or killed, and can also blow up nearby dead), elites and the finale with red glow. Headshot damage is 2.2x.

A tactical light is always lit below the gun barrel; red barrels and gas can be detonated.

## Files
| Path | Content |
| --- | --- |
| `index.html`, `src/main.js`, `src/style.css` | page, entry, interface styles (title page, HUD, menus, settings panel) |
| `src/i18n/` | multilingual: `index.js` handles language selection, copy lookup, DOM binding, and loading interface fonts per language; `locales/` is the four language packs |
| `src/game.js` | original release package: embedded Three.js r180, rendering, weapons, input, HUD, task state machine; the world parameters of Chinatown are in its `CT` object |
| `src/chinatown/level.js` | street layout, sidewalks, spawn points, task objectives, returns the level interface required by the game |
| `src/chinatown/buildings.js` | shop building generator: punched windows, storefronts, signs, balconies, fire escapes, eaves |
| `src/chinatown/shopfit.js` | shop interior (real room behind the window display and half-open shutter, lit at load time) and canvas sun shades |
| `src/chinatown/landmarks.js` | archways, Kun deity temple, quarantine level, street entrance barricades, alarm devices, lanterns |
| `src/chinatown/market.js` | street market hall: ticket booths, glass ceiling, lights and clutter in the aisles |
| `src/chinatown/vehicles.js` | procedural vehicles: taxis, sedans, vans, minibuses, trucks, military vehicles, buses (offline shape preview via `node scripts/vehicles/preview.mjs <vehicle type> <output.png>`) |
| `src/chinatown/dressing.js` | street lamps, lantern strings, wires, parked vehicles, traffic lights and street name signs, stall clutter, alleys and courtyards |
| `src/chinatown/backdrop.js` | extended street area beyond the street entrance, distant high-rises, military vehicles and helicopters |
| `src/chinatown/signs.js` | neon signs, plaques, windows, posters, and bloodstain image sets drawn with Canvas |
| `src/chinatown/lights.js` | local light source scheduling (a fixed number of point lights rotate among all lit objects) and gun lights |
| `src/chinatown/kit.js` | material, geometry batch merging, GLB props, collision helpers |
| `src/chinatown/zombies.js` | zombies: skeletal animation, pathfinding, perception, melee, per-part hit detection; elites, finale, and swollen corpses are variants with multipliers and self-glow; control of freeze, slow, fear, and stagger |
| `src/chinatown/run.js` | all rules of the banquet (meatball level): timeline monster spawning, goulash energy and spices, ammo drops and supply crates, weapon crates, red packets and branches, elites, finale, unlocks |
| `src/chinatown/runtune.js` | all numbers of the banquet `RUN` (pure data, also read by the weapon arsenal) |
| `src/chinatown/runflow.js` | pure rules of the banquet: timeline, what gets spawned, how much goulash energy kills give, what ammo drops. Shared by the game and the numeric simulator (`scripts/balance/`) |
| `src/chinatown/zombietune.js` | zombie numbers table (pure data, also read by the arsenal's test bench) |
| `src/chinatown/range.js` | firing range (`/?range=1`): the banquet's timeline is turned off, plus a debug panel. See "Debug" below |
| `src/chinatown/doors.js` | addresses between the title page, firing range, and gallery (`/gallery/`). The two entries in the title bar — "Arsenal display" and "Test range" — use it |
| `src/chinatown/loadout.js` | weapons and four ammo pools carried in a level: switching weapons (number keys in pickup order), levels and forms, auto-reload on empty |
| `src/chinatown/wheel.js` | weapon wheel: while holding the switch key, the carried weapons are arranged in a circle; mouse or right stick aims, touch taps select |
| `src/chinatown/armory.js` | wires the twelve weapons from `arsenal/` into the game: models and hands are drawn on the weapon layer, effect brightness is corrected per scene, and each weapon is pre-drawn once to avoid hitches on first use |
| `src/chinatown/armtargets.js` | makes the battle logic from `arsenal/` operate on the game's zombies. Rules (damage, states, reactions, spice layers) are not here; they are in the shared `arsenal/src/combat/status.js` on both sides |
| `src/chinatown/runhud.js` | level interface: countdown and dish names, goulash energy bar, spices, finale health bar, hints, tickets, weapon bar, ammo pools |
| `src/chinatown/pickups.js` | models of ammo packs, red packets, weapon crates, and supply crate indicators |
| `src/chinatown/supplies.js` | supply crate locations: twelve in Golden Dragon Street (baked into the street scene) |
| `src/chinatown/audio.js` | zombie voices, city ambience, alarm devices, hit confirmation, and pickup/ticket sounds in the banquet; merges the arsenal's weapon sounds into the game's sound table |
| `src/engine/three.js` | exports the embedded Three.js under the name `three`, for official loaders |
| `src/settings.js` | settings storage |
| `src/bootguard.js` | uses the saved quality on boot; on mobile, when the browser kills the page due to too-high quality, it automatically falls back to auto next time |
| `tests/e2e/` | browser smoke tests (paused): real clicks through title → wok → pause → death → retry |
| `.github/` | CI (checks and build, no browser tests), PR and issue templates |
| `public/assets/` | textures, props, zombies, fonts (`fonts/ui` interface fonts, `fonts/world` scene texture fonts), audio |
| `scripts/assets/` | asset download and conversion scripts, asset list; `build-ui-fonts.py` generates interface font subsets per language pack |
| `arsenal/` | the meatball weapon arsenal (models, effects, battle logic, firing range), runnable on its own; the game imports its weapons, effects, and battle modules directly, so it must be published together with the game. The arsenal only serves to view models and handling; **the firing range is in the game** (`/?range=1`), and the arsenal's "firing range" button opens it directly with the current weapon. See [arsenal/README.md](arsenal/README.md) and [Weapon Design](docs/weapons-roguelike.md) |
| `upstream/` | original files and source records from extraction; should not be edited directly |
For implementation reading, see [Architecture and Code Navigation](docs/architecture.md), asset sources and licenses at [Assets Sources and Licenses](docs/assets.md).
Dash's decided directions at [Decisions and Preferences](docs/decisions.md), per-feature progress and unverified items at [Status](docs/status.md), pitfalls at [Pitfalls](docs/pitfalls.md).

## Debug

- `window.__G`: game context (player / weapon / level / enemies / game, etc.).
- `window.__ready`, `window.__fatal`, `window.__errors`: initialization and runtime errors.
- `window.__stats()`: rendering stats and current game state.
- `/?autostart=1&noaudio=1`: skip straight to the mission past the title page, handy for smoke verification.
- `/?cam=x,y,z,lx,ly,lz`: fixed camera, `&noweapon=1` hides the weapon, handy for checking scenes in screenshots.
- `/?q=low|medium|high|ultra`: specify quality tier; `/?unlock=all`: unlock all weapons.
- `/?bench=1`: cruise along a camera path and measure frame times.
- `/?look=0`: revert to the look before adjusting main light, post-processing, and streetlamp effects, for comparison; `/?sun=azimuth,elevation,intensity` (degrees, azimuth 0 facing straight east of the street) temporarily shifts the sun; `/?fx=glow:0,halo:0,rainLit:0,probe:0,lightning:0` disables or tweaks individual streetlamp effects one at a time. Values in `src/chinatown/look.js`. `__G.events.emit("thunder", { intensity: 1 })` fires one lightning bolt immediately.
- `window.__G.run`: banquet level. `state` is the current round's state, `tune` is all numbers, `loadout` is weapons and ammo; `debug.addXp(n)`, `debug.setTime(seconds)`, `debug.envelope()`, `debug.pack("heavy")`, `debug.give("flamer")`, `debug.set("shotgun", 5, "b")` are used to directly spawn upgrades, finale, red packets, ammo packs, new weapons, and weapons of specified level and form. `/?pool=1` uses the mobile 30-zombie pool even on desktop.
- `/gallery/`: **Gallery**, the `arsenal/` display case: view models of the twelve weapons, both hands, and upgrade cards. Automatically generated when building the site (`dist/gallery/`), with an entry in the title bar; on the dev server this address redirects to the arsenal (run `npm run arsenal` first).
- `/?range=1`: **Firing Range** (also an entry in the title bar). It's the banquet itself, just with the timeline turned off and replaced by a left-side panel you set up manually (`src/chinatown/range.js`): streets, zombies, weapons, spices, ammo, visuals are all real, so what you test here is what you play. The panel can set any weapon (including LK-9, LK-4) to any level and form, add layers to any spice, pick "infinite" or "banquet" for ammo, set zombies to "stand / approach / horde (ratios of appetizer, hot stir-fry, main course, blazing hot)", spawn normal walkers, runners, heavies, swollen corpses, elites, finale individually, and view per-second damage, kills, damage taken, and ammo consumption; the "Models" row swaps in one of the seven new zombie models still under trial (see docs/assets.md) — pick one and it performs everything, "New mix" spawns all seven together, "Lineup" lines them up in two rows, models download only when selected; the bottom "Numbers" can edit the shared numeric table directly while the game runs (states and reactions, level multipliers, zombies, ammo, spices, elite / finale / swollen corpse, effect brightness), and "Copy changes" lists what changed and which file to write back to. Release Tab / pull back mouse (no pause).
  The panel's state is stored in the address bar (`&w=&b=&lv=&spice=&ammo=meal&z=stand|advance|horde|lineup|none&course=&body=mix|<model name>&god=0&tickets=1`) and refreshes back to original — the dev server refreshes on every save, so after changing code or numeric tables you're right back at the same scene. The range doesn't record performance or unlock anything.
- `/?w=flamer&b=a&lv=5&spice=chili:2,fire:3`: same set of address parameters as the weapon arsenal. Starts with this weapon's form (`b` is `a` / `b`, `lv` 1–5) and these spices (`name:layers`, names from `RUN.spices` in `runtune.js`), skipping the opening three-way choice. A configuration tuned in the arsenal can be tried in the real level with a different address.
- `/?lang=ja`: specify interface language (not written to storage).

Frame rates of background tabs are limited by browsers; don't treat the background frame rate during automatic checks as real performance.
Settings and records are stored in the current site's localStorage; to avoid losing old saves, settings and records keep using the `saltline.*` key names, language choice is stored in `wokingdead.lang`, and banquet unlock progress is stored in `wokingdead.profile.v1`.

## Notes

- What you got is the publicly released compressed package; there's no original project; `src/game.js` only has its layout restored, and the compressed variable names are preserved.
- First load of the production build downloads about 28 MB (zombie models 12 MB, textures and props 13 MB, scripts about 1.8 MB, interface fonts about 0.4 MB per language). The old embedded version (v8, about 1.9 MB) has no entry point that can open and is no longer loaded; the original is preserved in `upstream/`.
- Zombie characters and animations come from Mixamo, with a license different from the rest of the CC0 assets; please read [Assets Sources and Licenses](docs/assets.md) before public release.
- The original author's credit and link to the original version are in "Settings → About"; no separate open-source license has been given for the original game.
- When adding or changing interface copy: edit only the language packs in `src/i18n/locales/` (English is the baseline; missing keys fall back to English), then regenerate the interface font subsets; see [Assets Sources and Licenses](docs/assets.md#interface-fonts).

## Play Statistics

The online version uses an anonymous ID to record each round's outcome, weapons and progression, ammo and process snapshots, used for adjusting numbers; it also records coarse device information (system, browser, model, GPU) and frame rate, used for performance optimization. The log interface, deployment, and query methods are at [Play Logs and Numeric Statistics](docs/telemetry.md).
