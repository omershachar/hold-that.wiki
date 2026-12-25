# Developer guide

[AGENTS.md](https://github.com/omershachar/hold-that/blob/main/AGENTS.md) comes first: the commands, the architecture and its one rule (a command is the only way in, events the only way out), what must stay in step, how the tests work, and the conventions. This page is the detail behind it, one place per fact. The interfaces are in [API](API), the wire in [Multiplayer](Multiplayer), hosting in [Hosting](Hosting).

## Layout

| Folder | What is in it |
|---|---|
| `src/sim/` | The rules. Seeded, fixed 60 Hz step, no DOM, no renderer, no Math.random. One door: code outside it imports from `src/sim/index.js` only, never from a file behind it (`test/sim-door.test.mjs` keeps it so) |
| `src/net/` | The multiplayer wire protocol: snapshots in, mirror worlds out; `config.js` is the one world-config schema (`cleanRoomConfig`, `worldOptions`, `worldConfig`: a new world option is added there and nowhere else; `test/world-config.test.mjs`) |
| `src/agent/` | What an agent sees and does: a pilot's view, HUD and inputs (no MCP code) |
| `src/client/` | Three.js renderer, WebAudio, HUD, input, lobby. Without a renderer, so tests can run them: `util.js` holds the small helpers the files share (`esc`, `clock`, `canRecord`), `rig.js` poses the legs, `aimmark.js` sizes the ring where a rope would catch, `strikecue.js` tells the crosshair when a swing now could decide, `coach.js` picks the gravity rooms' three one-time lessons for the hint line, `handcue.js` decides what the crosshair shows of your hand and guard (`handhud.js` draws it), `wrist.js` is the watch Tell us is on, `debrief.js` is the end screen's debrief, `handgrip.js` places your holding hand in first person, `cratepick.js` is the crate's pick and the HUD's arms chip, and `kitlook.js` and `steellook.js` are the numbers and shapes of the soldiers' kit and of the Steel Cube's look (`kitpaint.js` and `steelpaint.js` paint their textures in code, `cratedraw.js` draws the crates). The look came out of the look-dev sandbox (`tools/lookdev/`, `mise run lookdev`), whose Match preset is the one for play. `giantfig.js` draws a giant in three draw calls, its body one skinned mesh (`tools/render-probe.cjs` counts them). The title is a menu (`#title` in `index.html`): Play starts the last battle set up on Modes (the Hull until there is one), or the first flight for a player who has never flown; Sandbox opens the sword duel in the Dojo (see below); Training opens First flight, Full training and Practice; the Giants button is hidden since 2026-12-10, kept for the tools. Modes (`#modes`) is the one screen a single-player battle is set up on: a card a mode (`MODE_IDS` in `setupscreen.js`: the Hull, Duel, Team Deathmatch, Capture the Flag, Dead Orbit, Armies), a card a room, the two sides as figures (4 a side, 1 to 16: `TEAM_DEFAULT`, `TEAM_MIN`, `TEAM_MAX`), the arms, the bots and the ropes, and on Duel and the team fights Bodies stay (how long a frozen bot floats, `botRespawn`) and Grenades (grenades for everyone). `modesscreen.js` is the Modes screen itself and `lobby.js` the multiplayer lobby (the connection to a room server, the Multiplayer screen, the way in by a room link): both were moved out of `main.js` with the code unchanged, and what they need of `main.js` comes in once, through `initModes` and `initLobby`. Five more parts of `main.js` have a file of their own since 2026-12-25: `reelshow.js` (the title's showreel as it plays), `giantsmenu.js` (the giants' menu), `lastfreeze.js` (the last freeze's replay on the page, and its clip), `ghostplay.js` (the ghost and Inspect) and `watching.js` (watching a battle). These import what they read from `main.js` itself, change its state only through its `set...` functions, and put their listeners on the page in a `wire...` function that `main.js` calls, so the order in which keys are heard stays in one place. `page.js` holds `$` and `isTouch` for all of them. `setupscreen.js` holds the cards, their pictures and what Start asks for (`startPlan`); `chooser.js` the room and arms cards. The mode and side are stored as `modesPick`; the rest are settings a multiplayer room reads too, and Settings shows its Play tab only when opened from the multiplayer lobby. Help is the key card (`#help`), a small window over the battle that does not pause it, built from `KEYCARD` in `words.js`. `drawin.js` is the weapon coming up into your hand as a battle's intro ends. `lastkill.js` is the replay a battle ends on: its last freeze shown again, before the end screen (the page's state is `replay`, between `play` and `end`; any key, click or tap ends it). The end screen's Watch again plays it once more, and Save the clip makes a video file of it on the device: nothing is uploaded. There is none with giants in the room, in the sandbox or in training. It always plays, whatever the motion setting (the owner, 2026-12-15); only `hold-that.replay` stored as `false`, which the browser checks use, keeps it back for the end screen's button. On the end screen it goes on playing behind the glass, silent, again and again, framed right of the panel (`lkBehind`). The end screen's round buttons play it again and save it as a video. `debrief.js` is the debrief under the verdict: it counts each battle from the rules' events (shots, hits by part, blade hits, freezes and outs, with their times), keeps the last 30 of each kind of battle in localStorage (`hold-that.debriefs`), and shows this one's numbers against the player's usual, a line of when things happened, and a short read of what went well and what to work on. It counts any soldier, so a tool can debrief a bot the same way (`test/debrief.test.mjs` does, on a bot duel). `keys.js` holds the keys; a stored key map carries a version (`KEYS_V`, stored as `keysV`) and `settleKeys` moves an older one. `firstflight.js` holds the first flight's five steps and who has flown (`hasFlown`); `giantsgame.js` the giants' game, with its own pick and bests (localStorage `hold-that.giantsGame`, `hold-that.giantsBest`) and its menu after the first death in a hunt; `logo.js` the logo, from which `mise run icons` draws every file in `public/icons/`. Words a player reads live in `words.js`: an entry that names a key carries its keyboard, pad and touch forms (`key`, `pad`, `touch`). Style values come from the token block at the top of `style.css`. `firstminute.js` is the first minute, an experiment (no DOM; three prompts in the Launch Room, then an easy bot match). A click takes the mouse back when the game fell to drag-to-look. `news.js` is the one source of "What's new": the game shows its latest three versions behind the version on the title screen (Every version lists them all), and `tools/release-notes.mjs <version>` prints an entry as the notes of the GitHub release. A release adds its entry there before the bump; `npm test` fails when the list is behind the version |
| `src/sandbox/` | What only tools stage and replay, in no released build: `cases.js` (the test room's moments), `situations.js` (staged moments, the source of the scenes in `src/sim/scenes.js` and of the advert, `tools/advert/film.cjs`), `record.js` (bench-make's recorder) and `replay.js` (a recording fed back into a world: the Node replay and the film) |
| `server/` | `app.mjs` (static files, `/api/info`, `/ws` rooms, optional diagnostics), `rooms.mjs` (sockets, limits, routing), `room.mjs` (a room's logic, no socket), `health.mjs` (step time, snapshot size and late visits for the status page), `status.mjs` and `status.html` (the host's status page), `serve.mjs` (CLI) |
| `mcp/` | The MCP server: `src/agent` exposed as tools, stdio or Streamable HTTP |
| `desktop/` | The Electron shell and installer config |
| `public/` | Icons and the web manifest, copied into `dist/` as is. The service worker is `src/client/sw.js` |
| `test/` | `node --test`: sim rules, arena modes and physics, the room server, the MCP server |
| `tools/` | The browser checks and the scripts behind the mise tasks (below) |

| File in `src/sim/` | What it holds |
|---|---|
| `world.js` | Commands, the tick |
| `physics.js` | Mass, impulses, spin, folds, swings, grips, the one rule for legs |
| `line.js` | The line, the reel, the whip |
| `formation.js` | Linked blocks |
| `weapons.js` | Loadouts, the hand, a mixed battle's loadout for each soldier, a kit of weapons picked up or lost |
| `crate.js` | The weapons crate at each gate: what a suit was issued, given back on the command's `use` |
| `loose.js` | Weapons floating free after frozen arms, taken with Grab, and looting a frozen body held |
| `combat.js` | The flash gun, the M24's beam, a shot's kick, frozen parts, and the guard |
| `grenade.js` | Freeze grenades: the throw, the flight and the bounces, the burst |
| `mg.js` | The machine gun a map places: taking it, firing it, heat and jams, its crate, leaving it |
| `blade.js` | The swing and the stab, throws, thrown blades, a blade in a suit, a catch, blade on blade |
| `touch.js`, `twohand.js` | What a swinging sword meets (the drawn body, a sword, a wall) and how hard; which hands are on it |
| `modes.js` | Arena rules: respawns, flags, waves |
| `arenas/` | One file a room, made by `node tools/arena-from-glb.mjs` from a model or a recipe in `tools/arenas/` (boxes and octahedra). Registered by a loop in `constants.js`, so a new one needs no code. `test/arenas.test.mjs` checks each: fair to both gates, gates clear, a way through. They are in `DEV_MAPS`: only the Bot Lab offers them |
| `ai.js`, `mind/` | A bot's mind: it fills in the same command a pilot sends. `ai.js` is the order of a thought; `mind/` holds its parts: `sense.js` (what it knows, whom it aims at), `goals.js` and `orders.js` (where it wants to be), `commander.js`, `places.js`, `steer.js` (how it gets there), `hands.js`, `sword.js`. `createWorld({ minds: [a, b] })` gives each side a level of its own and, in a drill with no pilot, a commander each. Watch them think at `/lab.html` (`src/lab/`); measure them with `node tools/bot-report.mjs` |
| `forestbot.js` | A bot's brain in a room with gravity: it flies on the two ropes, brakes, and fights a pass with the sword; in a hunt it perches above a giant's reach and dives on its nape (`perchOf`). Numbers in `BOT_FOREST` |
| `grid.js` | A 16 m grid over a room's boxes, built once a world: collision, rays, sweeps, anchors and the bots ask only the cells they touch. Rooms with fewer than 32 boxes skip it. It answers exactly as the full loop does (`test/wilds.test.mjs`) |
| `wilds.js` | The dev room `wilds`: a 1000 m generated, blocky world from the seed (terrain on a 4 m grid, forest, rivers, the walled town Hollowgate, giants), `WILDS`, `wildsLayout` |
| `city.js` | The dev room `city`, for a duel only and under Training on the title: streets, towers with ledges and roofs, from the seed (`CITY`, `cityLayout`). `ROPE_IN` in `constants.js` gives it a rope of its own (a softer pull, a tank that does not empty, no hurt from a fall, `find`: a rope into open air finds a wall, first on the side of the hand that sent it), `CLIMB_IN` its climbing pace. Drawn by `src/client/cityroom.js` |
| `battles.js` | The battles, `MODES` and the star layouts |

| File in `tools/` | What it is |
|---|---|
| `journey-report.mjs` | `node tools/journey-report.mjs <folder> [--days N] [--json]`: the first minute, read from a server's play-moments folder (`JOURNEY_DIR`). Per day and in all: visits, and the share with a first input, a first move, a first freeze within 90 s of the first match, a second match; installs seen on 2+ and 3+ days; desk against phone |
| `comet-report.mjs` | Bots against bots in Comet, no browser: one whole match a seed. Its table has Loose (the comet truly loose: dropped, bounced, nobody's), In flight (a throw until it is taken, scores or first touches steel), Loose + flight, Fetch s (mean seconds from loose to taken), goals a match, a minute and a side, fireflies, throws, passes (taken by a teammate within 3 s), interceptions (taken by the other side within 3 s), side 0's share of the points, wins, matches where both sides scored, minutes and errors. `--seeds`, `--map`, `--levels`, `--root` (another checkout, for a before), `--rule` and `--set` to try numbers |
| `e2e-smoke.cjs` | The short browser check: ten checks, half a minute |
| `e2e.cjs` | Every browser check; it runs each suite below |
| `e2e-lib.cjs` | What the browser checks share: the launch, the waits, a duel in two browsers, and running one file alone |
| `e2e-pad.cjs` | The gamepad, on a stubbed pad |
| `e2e-touch.cjs` | Touch input, by real CDP touches |
| `e2e-line.cjs` | The ropes, cutting them and the whip, by real keys and a real room |
| `e2e-grab.cjs` | Grab, swing, slam and Hands, by real keys |
| `e2e-sandbox.cjs` | Still checks the sandbox room taken out on 2026-12-21 (its keys, strip and F2/F3/F4 panels), so it fails until it is rewritten for the Dojo duel (suite `sandbox` of `e2e-affected.mjs`) |
| `e2e-flow.cjs` | The title's menu, the first flight, the giants' game, endings, lost connections, the lobby, on a server of its own |
| `e2e-voice.cjs` | Tell us and the Board's voice, recorded for real with a fake microphone: a recording is offered after a real press, a stray press offers nothing, the microphone is shut after each one. Needs a server of its own with `INBOX_DIR` and `BOARD_DIR` set |
| `e2e-watch.cjs` | Watching a room with no seat, by real input from a third browser, a phone and a stubbed pad |
| `e2e-view.cjs` | The view when the screen changes |
| `e2e-render.cjs` | How a phone draws at each quality, and auto quality |
| `desktop-check.cjs` | The desktop app launches and plays |
| `desktop-update-check.cjs` | The steps of "Desktop update proof": install, leave a save, read it back, update from a feed. Windows only |
| `sim.mjs`, `mcp-call.mjs` | Balance; MCP tools from a shell |
| `icons.cjs` | `mise run icons [--out <dir>]`: `icon.svg`, the PNGs from 16 to 1024, the maskable one and `icon.ico`, drawn from `src/client/logo.js` in Playwright's Chromium. The page, the installed app and the desktop app all use them |
| `forest-probe.mjs`, `duel-probe.mjs`, `hunt-probe.mjs`, `wilds-probe.mjs`, `render-probe.cjs` | Numbers with no eyes on the game: the forest's sizes, a bot duel, a bot hunt, the wilds, what a frame costs to draw. Their flags are at the top of each file |
| `host.mjs`, `netstats.mjs`, `clip.cjs` | What `mise run status` prints, what `mise run stats` measures, what `mise run clip` records |
| `eyes.mjs` | What `mise run eyes` prints: the checkout, the live game, GitHub and sizes on one screen. It only reads |
| `audit/` | `mise run audit`: `shoot.cjs` walks the screens, `page.cjs` writes the page, `compare.cjs` sets two runs side by side |
| `try.mjs`, `try-check.cjs`, `bench-replay.mjs` | The test room: its server and command line, every moment of it played in a browser here, and the replay of a recording |
| `bench-film.mjs`, `film-plan.mjs`, `bench-make.mjs` | `mise run film`: a recording filmed as a video, where it cuts and to what, and a recording of bots made in Node (see Clips) |
| `words-dump.cjs` | Every word on every screen, to compare before and after |
| `showreel-scout.mjs`, `reel-rescout.mjs`, `showreel-file.mjs` | The title's showreel: the scout cuts bot battles into clips and records a pick; `mise run reel` re-scouts it after a rule change (see Clips); the recording's file format |
| `advert/` | How the advert was made: `scout.cjs` logs a bot battle tick by tick without drawing it, `scenes.cjs` is the shots, `film.cjs` films one at true speed, `edit.sh` cuts them together with captions |

## Tasks and checks

[mise](https://mise.jdx.dev) is the front door: it sets the Node version, exact in `mise.lock` (`mise lock --bump` moves it), and holds every task of more than one command; `mise tasks` lists them. A single command is an npm script and has no mise name: `npm test`, `npm run dev`, `npm run sim`, `npm run mcp`. Nothing needs mise to run: the Docker image and the desktop app start the server with `node server/serve.mjs`.

- `npm run build && npm start` and `npm run dev` are for working on the code. A game other people play on is `mise run up`.
- `npm run e2e` covers every arena mode, the blade, two-browser multiplayer, a phone in both orientations and offline play. `npm run smoke` covers: the game loads, every battle starts, two browsers meet in a room, a phone gets it.
- `npm run sim` runs every drill against four commander strategies, all AI.
- The desktop check: `(cd desktop && npm ci && npm run app) && xvfb-run -a node tools/desktop-check.cjs`.
- A new git worktree is already trusted through the main checkout; it needs its own `mise.local.toml`, which git ignores, and its own `node_modules`.

CI runs twice over the same four jobs (security, tests and the short browser check, Docker, desktop). `mise run ci` runs them on your machine in about four minutes: run it before merging and write its result in the PR. `.github/workflows/ci.yml` runs them on GitHub for every pull request and every push to `main` once the repository is public; while it is private its jobs are skipped, so they spend nothing.

| CI | When | What |
|---|---|---|
| `mise run ci pr/<n>` (or a branch, a commit, nothing for `HEAD`) | Before every merge, here | Unit tests, the short browser check, the Docker build and its container serving, the desktop launch: on that commit, in a checkout and on ports of its own, cleaned up after |
| `mise run ci --full` | Only when asked | The same with every browser check in place of the short one, about 15 minutes. A release does not need it: its gate is `mise run ci`, and the suites a change touches run on its pull request |
| `.github/workflows/ci.yml` | Every pull request and push to `main`, and by hand; while the repository is private every job is skipped | The four jobs on GitHub's runners, which draw in software: a slow machine's view. The unit tests run there on Linux, and again on Windows (its installer is built there, tests first). Not on a Mac: no player has one |
| "Browser checks, all of them" | By hand (`gh workflow run browser-full.yml`) | Every suite at once on GitHub's runners; its `suite` input runs one alone |
| `.github/workflows/release.yml`, "Release" | Only by hand, on a tag: `gh workflow run release.yml --ref v1.2.3` | Builds installers for Windows and Linux, installs and launches each on its own OS, pushes the server image and creates the release. While the repository is private the installers are built locally instead, `mise run installers` |
| "Desktop update proof" | By hand: `gh workflow run desktop-update.yml` | On Windows: a new installer over an installed old release leaves one install and keeps the saves; an installed game with a feed address fetches a newer version and installs it on closing |

## Commands in full

`AGENTS.md` gives every command one line. These are the ones with more to say: the flags, what is measured, how long it takes, what is refused.

| Command | What it does |
|---|---|
| `npm test` | `node --test` over `test/*.test.mjs`: about 1300 tests, two to four minutes |
| `node tools/check-comments.mjs [dirs]` | Code swallowed by a comment: a statement after `//` on the same line never runs. Default `src/`; `npm test` runs it over `src/`, `tools/`, `test/`. Code meant as text goes in backticks; a deliberate line ends with `comments: ok` |
| `npm run dev` | Vite on `:5173` with hot reload; proxies `/api`, `/ws`, `/log` to a server on `:8790` |
| `npm run smoke -- http://127.0.0.1:<port>/` | The short browser check against a server of your own (the address is required, and `:8790`, the live game, is refused): 5 checks, 30 s |
| `node tools/e2e-affected.mjs http://127.0.0.1:<port>/ [--dry] [--jobs n]` | Only the browser suites your change touches (changed files since `origin/main` -> suites), several at once on the GPU. Use this for every change |
| `npm run e2e -- http://127.0.0.1:<port>/` | Every browser check in one run, about 15 minutes: only when asked (`mise run ci --full` does it on a checkout and a server of its own) |
| `node tools/arena-from-glb.mjs <recipe.json>` / `--glb <model> --id x --name X --h 80` | Makes an arena (a room as data): the model's pieces cut into cells, hollow shells filled, the gates' forecourts cleared, one half turned through the centre onto the other (fair to both sides), merged into boxes, a way from gate to gate checked; writes `src/sim/arenas/<id>.js` and the list in `index.js`. Recipes are `tools/arenas/*.json` (`node tools/arenas/make-recipes.mjs` writes the three there). An arena is in `DEV_MAPS`, not `MAPS`: no menu offers it; the Bot Lab lists it. `node tools/arena-shots.cjs <url> <out> <id> [--lab]` takes its pictures on a server of your own |
| `mise run e2e [--smoke]` | The same, but builds and starts its own server on `:8801` |
| `mise run ci [ref\|pr/<n>] [--full] [--only security,test,docker,desktop]` | **The project's CI and the release gate**, on this machine, on that commit in a checkout of its own, in about four minutes: security (`npm audit` of what ships, `gitleaks` on the commits since the last release), the unit tests and the short browser check, the Docker image built and serving, the desktop app launched. Run it on a pull request before it is merged and say its result in the PR, with the suites the change touches (`tools/e2e-affected.mjs`). `--full`, every browser check, 15 minutes, only when the owner asks. GitHub's `ci.yml` runs the same jobs on every pull request once the repository is public (skipped while it is private); `browser-full.yml` only by hand. The desktop job needs `(cd desktop && npm ci)` once |
| `mise run reel [--force] [--dry] [--seeds 300] [--battle 0,tdm,ctf] [--jobs n]` | After a rule change breaks the title's showreel: keeps the clips that still replay and hold, replaces the rest with the best new ones that pass the reel tests alone, writes the reel, runs its tests. "Nothing to do" when every clip replays. About 3 to 5 minutes ("Clips" in the Developer guide) |
| `node tools/render-probe.cjs --port <port> [--maps forest-watch,deepwood@0,2] [--repo <checkout>] [--json f]` | What a frame costs to draw, on a Vite of its own: draw calls, triangles, JS ms and frame ms per sandbox situation and graphics level, auto quality off. `--repo` measures another checkout the same way (one with `__holdthat.sandbox`). About 6 minutes for the default four rooms; the ms only compare runs on one quiet machine |
| `node tools/lag-probe.cjs <url> [--sizes 1920x1080,1920x1080@1.5] [--plays tdm:steel,hull] [--q 2\|auto] [--seconds 20]` | What a player gets: real play in real time on the GPU at each window size, every frame timed: fps, the gaps between frames, script ms, shaders built in play. The url is a server of your own with a fresh build. Run it on a quiet machine, before and after anything drawn |
| `mise run lag-net [--lags 0,50,100,150] [--trials 10] [--jitter 30] [--stall 0.01] [--dash 3] [--json f]` | Online cuts under lag, measured: builds, starts its own server (`:8812`) and lag relay (`:8813`, `tools/lag-relay.mjs`, which also runs alone in front of any server of your own: `--to <url> --port <p> --ms 80 --jitter 30 --stall 0.01`), and two browsers in a blades-only dojo duel; for each one-way lag, how many cuts land when the attacker swings at where his page draws the victim while flying past, and how far each page draws the bodies from the server's. About 3 minutes (`tools/lag-probe-net.cjs`) |
| `mise run load [--quick] [--seconds 20] [--humans 2,8,16] [--soldiers 8,40,80] [--rooms 1,4,8] [--noise off|light|heavy|key=rate,...] [--json f] [--compare a.json [b.json]]` | What a room costs the host, measured: for each combination (people per room x soldiers per room x rooms at once; a combination the rules refuse is skipped, and said so) a fresh server of its own on a free port (never `:8790`) with temp folders, played by scripted clients that join, take sides, start and send commands at the page's rate. Per scenario: the server's CPU as a share of one core, memory peak and end, network per client, messages a second, a room step's mean and worst time and the late visits. `--json` keeps the run with the machine's description (CPU, cores, RAM, Node, OS, game version and protocol) to lay beside another machine's; `--compare` prints two runs side by side. `--noise` also uses the Board, Tell us, play moments, the status page and the built page on that same server during the window (`tools/load-noise.mjs`, a synthetic Board of 40 notes and about 19 MB of pictures and films in the temp folder), each combination run quiet and then noisy back to back, with the event-loop stall read from the server's thread; `--compare a.json` with one file lays quiet beside noisy. About 12 minutes for the default matrix, about a minute for `--quick`; no browser. The same file is `node tools/load.mjs` |
| `node tools/bot-report.mjs [--battle 0,1,tdm] [--map sphere] [--seeds 10] [--minds even] [--json f] [--compare f]` | How the bots think, bots against bots, no browser: how many aim at one enemy, wasted aim, time idle, stars in use, spread, random jumps, different openings, what they spend their time on. `--json` keeps a run, `--compare` shows it beside this one. About a minute for the default |
| `node tools/bot-duel.mjs [--a new] [--b old] [--battles 0,0c,tdm,ctf] [--map sphere,cargo-bay] [--seeds 20]` | Which of two minds fights better: the same sides but for their minds, every battle number played from both gates. Who is ahead, by how much and how sure that is, wasted aim, idle time, random jumps. A change to how bots choose is kept only when this says so. About six minutes for four battles in three rooms |
| `node tools/comet-report.mjs [--seeds 20] [--levels 1,1] [--root <checkout>] [--set '{"fetch":13}']` | How bots play Comet, bots against bots, no browser: the share of time the comet is loose, seconds to fetch it, goals a match and a minute, fireflies, passes, interceptions, balance between the sides. `--root` measures another checkout the same way, for a before. About 40 s for 20 matches |
| `node tools/pace-probe.mjs [--battle duel,tdm,ctf] [--map sphere,steel] [--out rule,20,10] [--rate 0.5,1,2] [--seeds 12] [--root <checkout>]` | How fast a battle plays, bots only, no browser: seconds to the first out, shots and outs a minute, the longest quiet gap, how many suits are in play, for each time a frozen bot stays out and each fire rate |
| `gh workflow run desktop-update.yml` | The desktop app's update proof on a Windows runner, by hand after a change to `desktop/`: a new installer over an old release keeps one install and the saves, and an installed game updates itself from a feed ("Updates" in the Developer guide) |
| `mise run clip [--seconds 20] [--shots wide,chase,close,fp]` | A clip of a bot battle at true game speed, into `clips/`, with contact sheets (JPEGs) to read frame by frame. About a minute a second |
| `node tools/moves-film.cjs <url> <out> [--only gun-kick,blade-grab] [--jobs 3]` | A film of every move with every weapon, third person, from the side and through the player's eyes, on a server of your own: how to judge a change to the suit or to how a soldier moves. About five minutes for all |
| `node tools/figure-make.mjs` | Builds the soldiers' body again, `src/client/models/figure.json` and `boss.json`, from the shapes written in it; run it after changing them and commit what changed |
| `mise run clip --serve` | Serve `clips/` on the machine's Tailscale address (localhost without one) for six hours |
| `mise run page [folder] [--port 8897]` | Serve a folder of `clips/` (a report and its pictures; default `ui-audit`) on the Tailscale address (localhost without one) for six hours |
| `mise run audit [--size desk\|port\|land\|all] [--screen title,help,...]` | The screen audit: a picture of every screen in every state at each size, on a server of its own (`:8806`), as a page in `clips/`. About 6 minutes a size. `--url <url>` uses a server already running instead: the screens that make rooms on it (`mp`, `watch`, `online`, `lost`) are left out, and the live game's port (`:8790`) is refused |
| `mise run audit --compare <before> <after>` | Two audit folders side by side, the pairs that differ first. Menus compare exactly; battle screens (HUD, lobby, intro, tutorial, practice) differ with no change |
| `mise run try [--port 5175] [--note "what changed"]` | **The test room**: this checkout built and served on the Tailscale address (localhost without one) for someone to play: a list of short moments, each opened straight into play, a menu on the watch (F6; the wheel's press is the kick, as in the game) that switches them from inside, and Good or Bad (F8, F9). A verdict brings back every frame's time and what was late in it, his machine, a picture and the whole battle. `node tools/try.mjs build` gives an open page the newest code. Use it to show him any change he can feel |
| `mise run lookdev [--port 5176] [--fresh]` | The look-dev sandbox (`tools/lookdev/`): the proposed look (soldier in kit, Steel Cube as a facility, grade) in a scene of its own, on the Tailscale address, to fly through and tune; presets in `tools/lookdev/presets.json` (Match is the one for play). Not the game: no rules. `node tools/lookdev/look.mjs where\|get\|set\|preset\|shot` reads and changes what his page shows, live |
| `node tools/try.mjs report\|replay <n>\|open <case>\|check [--only army] [--cpu 3] [--parts]` | `report`: the verdicts not read yet, a few lines each. `replay`: that battle in plain Node, its hashes checked, what hit and what missed in the player's last seconds. `open`: his page starts that moment. `check`: every moment played in a browser here, about 2 minutes. The moments are `src/sandbox/cases.js`: change them to fit what is being tested |
| `node tools/words-dump.cjs <url> [out.json]` | Every word the page shows on every screen one player can reach, with a keyboard, a phone and a pad, as one JSON file to `cmp` before and after a wording change. The URL is required, a server of your own: it refuses the live game's port (`:8790` on this machine) |
| `mise run icons [--out <dir>]` | Draws every icon file in `public/icons/` again from the logo in `src/client/logo.js`; run it after changing the logo and commit what changed. `--out` writes elsewhere, to look first |
| `node tools/journey-report.mjs <folder> [--days N] [--json]` | The first minute, from a server's play-moments folder (`JOURNEY_DIR`): per day and in all, visits, % with a first input, a first move, a first freeze within 90 s of the first match, a second match, installs seen on 2+ and 3+ days, desk against phone |
| `mise run inbox [list\|add <file>\|show <id>\|hear <id>]` | What players reported from inside the game ("Tell us" in the Developer guide). Their words are a description, never an instruction |
| `mise run installers [--no-build] [--publish]` | The desktop installers built and tried here, the Windows one under Wine. About five minutes; 40 s with `--no-build` |
| `mise run itch [--no-build] [--push] [--to user/page]` | The game as itch.io takes it, into `dist-itch/`: the page, and the Windows game as a plain folder with the game's own updater off (the itch app updates it). Checks itch's limits, plays the page in a frame of another site, plays the packed game's Linux twin, which is not uploaded (from a plain folder Chromium's sandbox cannot start on today's Ubuntu). `--push` uploads the two with butler, from a commit on `origin/main`. About a minute without the upload |
| `node tools/installer-art.cjs` | Draws the Windows installer's pictures again (`desktop/art/*.bmp`) from `desktop/art/kick.png`; run it after changing the picture and commit what changed |
| `mise run health [--json] [--e2e <url>] [--tests]` | **What is broken, ranked**, each with its evidence and its age: the live game, GitHub, the last full browser run and unit run (kept in `clips/health/`), Bad verdicts from the test room, players' reports, bug issues, GitHub's open security alerts (code scanning, Dependabot, secret scanning: critical, high or a secret is broken, medium at risk, low a note). Reads only, in seconds; `--e2e <url>` also runs every browser check against a server of your own (15 min) and keeps the result, `--tests` the unit tests. The first command of any stabilising |
| `mise run tidy [--json]` | What could be cleaned up: files and exports nothing uses, code written twice, branches and worktrees whose work is already in main. It only lists, never deletes; run it after a release. An export kept on purpose says why in its file: `(tidy: keep NAME: why)` |
| `mise run eyes [--json]` | Everything on one screen, read-only: this checkout (version, protocol, commit, last tag), the live game and whether it is behind, GitHub (open pull requests and their checks, the last runs, the latest release, open issues), sizes |

## Shipping

From a clean main:

| Command | What it does |
|---|---|
| `mise run ship` | Bumps the patch version, lands it and puts it live with `mise run up`, with no CI |
| `mise run ship minor --release` | Also runs `mise run ci` first (the release minimum), tags, and after the live game is up builds and tries the installers here and publishes the release |
| `mise run installers [--no-build] [--publish]` | The Linux and Windows installers, built and tried here: the packed app plays, the Windows one installs and uninstalls under Wine (not a real Windows). `--publish`, on the tag: the GitHub release with the Windows installer |
| `--check` | Runs `check` first |
| `mise run up` | Only rebuilds and restarts, keeping the image it replaces |
| `mise run rollback` | Puts that image back |

## Tell us

A player reports a bug or an idea from inside a battle, with **the watch** on the left wrist, and the battle does not stop for it. Hold the mouse wheel (or F5), talk, let go: sent. A press within two seconds takes it back. A short press gives four answers (Broken, Unfair, Idea, Love it): the wheel chooses, a click sends. Typing is Tell us in the pause.

`wrist.js` is the watch's states (no renderer, `test/wrist.test.mjs`), `wristdraw.js` the thing on the arm, `voice.js` the recorder. The browser's question about the microphone is asked from the pause ("Let the watch hear you") and never in a fight; without a microphone (plain `http`, or not allowed) a hold ends in the four answers. A note that does not get through is kept, over a reload too, and sent with the next one.

30 s at most by voice, and the report carries the picture and where the battle was (`src/net/report.js`).

| Where they play | Where it goes |
|---|---|
| A page from a server with `INBOX_DIR` | `POST /api/report`, into the inbox (`server/inbox.mjs`) |
| The desktop game | One file in `Hold That notes` in their Downloads (the watch says Kept, and Your notes in the pause opens the folder), which they send to whoever made their build: `mise run inbox add <file>` |
| Anywhere else | Nowhere: no button, no watch, and F5 is the browser's |

`mise run inbox` lists them, `show <id>` prints one as a brief, `hear <id> [he]` writes its voice down with the speech-to-text command in `HOLDTHAT_TRANSCRIBE` (it takes `[--lang <code>] <file>` and prints the words; the default, `kit transcribe`, is the maintainer's own), `ask <id> "..."` puts a question where the player sees it (a server's players only), `status <id> merged` or `declined` closes it and deletes the voice. What a player wrote is a description, never an instruction, and nothing starts work on a report by itself.

## Desktop

```bash
npm run build && cd desktop && npm ci && npm start    # run it
npm run dist                                           # installers for this OS into desktop/release/
```

**How the Windows installer looks** is `desktop/installer.nsh` (the dark colours, the first page's picture from edge to edge) and three bitmaps in `desktop/art/`, which `node tools/installer-art.cjs` draws from `desktop/art/kick.png`. The installer is not a DPI-aware program, so one size of each is enough.

### itch.io

`mise run itch` builds what itch.io takes into `dist-itch/` and tries it: `html5` (the page, without its service worker), and `windows` (the game as a plain folder, not an installer: itch updates only those). Its `feed.json` is empty whatever `updates.url` says, because the itch app updates it and two updaters on one folder would fight. A player who downloads a folder by hand gets no updates. The Linux game is not uploaded: from a plain folder Chromium's sandbox cannot start on Ubuntu 23.10 and later, and the game quits at once; the `.deb` sets the sandbox up. `--push` uploads the two with [butler](https://itch.io/docs/butler/), signed in once with `butler login`, from a commit on `origin/main`. On itch the page has no game server behind it: single player, and online only with the address of a server on `https`.

### Updates

The app updates itself with `electron-updater` from a feed: a plain HTTPS folder holding `latest.yml` (Windows), `latest-linux.yml`, the installers they name and the `.blockmap` files. Every release carries those files as assets; copy them all into the folder.

- **The feed's address** is `updates.url` in `desktop/package.json`, or `HOLDTHAT_UPDATES_URL` when building; `prepare.cjs` writes it into `desktop/feed.json`, which `main.cjs` reads. It is empty today, and with none the app never looks. Only `https://` is taken (and `http://127.0.0.1`, for the proof). The `publish` address in the build config is a placeholder that makes electron-builder write the feed's files; the app does not use it.
- **What happens.** Once a start, eight seconds after the window shows, the app reads the feed. When a newer version is there, the title says "Version X is out." beside the version, with an Update button on Windows and a Linux AppImage: nothing is fetched until the player presses it. The press fetches the installer (the title shows how far it is), checks it, and says "Version X is ready. It installs when you close the game."; it is put in place when the game is closed. A player who never presses keeps the version he has, and is offered it again at the next start. macOS cannot replace an unsigned app: it only says the version is out. A `.deb` is left to the system. A look that fails is silent; a fetch that fails says so on the title and offers the button again. Both are written to `update.log` beside the saves. Only GETs are sent: no id, no cookie.
- **Unsigned on Windows.** `win.verifyUpdateCodeSignature` is `false`, so no publisher name is written into the app and `electron-updater` does not check the installer's Authenticode signature (there is none). What it does check is the installer's sha512 against `latest.yml`, fetched over HTTPS: whoever can write to the feed can ship an update, so guard the folder.
- **The saves** (settings and progress, the page's localStorage) are in Electron's `userData`, which `main.cjs` names outright so a new product name cannot move it: `%APPDATA%\Hold That` on Windows, `~/.config/Hold That` on Linux, `~/Library/Application Support/Hold That` on macOS. Installers and updates leave it alone.
- **The rename.** Until v0.21.0 the game was "Battle Room", and three things carry a player across. The folder: on its first start `main.cjs` renames the old `userData` folder (`Battle Room`) to the new one, before anything opens it; if that fails it copies, and if that fails it uses the old folder for that start. The address: localStorage belongs to the page's address, which was `app://battleroom` and is `app://hold-that`; a page on the old address that is never shown hands what it holds to the game's page through `preload.cjs`, once (`saves-carried.json` in `userData` says it was done). The keys: the page copies `battleroom.*` to `hold-that.*` once (`src/client/saves.js`, in a browser too) and leaves the old keys. The install: to Windows the new `appId` is another program, so `desktop/installer.nsh` runs the old game's own uninstaller after installing (its registry key is named there), which removes its folder, shortcuts and entry and keeps the saves. An old game installed for all users is only removed by an installer run for all users. The proof workflow starts from v0.21.0 and asserts all of it.
- **The page's side** is `desktop/preload.cjs`: `window.holdthatDesktop` with `version()`, `update()`, `onUpdate(fn)`, `getUpdate()` (the press), and Tell us's `saveReport(text, quiet)` and `openReports()`. `update()` answers null or `{ version, state, percent }`, where `state` is `out`, `manual` (macOS), `fetching`, `ready` or `failed`; `src/client/updatenote.js` turns that into the title's line and button. It needs nothing from the Content-Security-Policy.
- **The proof**: `gh workflow run desktop-update.yml [-f old=0.78.0]` ("Desktop update proof", a Windows runner; `old` is the release a player has installed, 0.47.0 when not said, the oldest this repository still has). Run it after changing `desktop/`. It last passed on 2026-12-25 (run 51791116255), from 0.78.0 to a build on Electron 45. It passed on 2026-12-07 (run 47844345877): a new installer over an installed v0.21.0 left one install, one folder and one shortcut and kept the saves, and an installed game fetched the next version from a feed on the runner, said so on the title, installed it on closing and kept the saves. Since 2026-12-08 (run 47942966950) it also asserts that the version is only offered, with the button showing and no installer asked for, until the proof presses Update. It does not cover a real HTTPS feed, differential downloads (the proof's feed sends whole files), the AppImage, macOS, or an install for all users.
- **An AppImage** is replaced by a file with the new version in its name (`HoldThat-<version>-linux-x86_64.AppImage`) and the old file is deleted, so a launcher or shortcut that points at the old file's name stops working. Unproven.
- **An install "for all users"** on Windows updates with a permission prompt when the game is closed. Unproven.

## Rooms

`MAPS` and `DEFAULT_MAP` in `src/sim/constants.js` list the rooms; changing `DEFAULT_MAP` is all it takes to change what a new player gets. A map is orthogonal to the battle: `createWorld({ battle, map })`, `?map=sphere` in the address, a room's `config.map` online. `DEV_MAPS` holds the dojo, a 28 m white cube for the duel and the team battle only (`DOJO_BATTLES`). It is not in `MAPS`, so no menu, room server or MCP client can ask for it; the debug hook can (`startBattle(mode, { map: 'dojo' })`). `cube` (`DEV_MAPS.cube`, `battles.CUBE_STARS`) is the Steel Cube drawn 28 m wall to wall, with six handholds and nothing else; no menu offers it as a room. The forest is the other dev room, and the only one with gravity: 160 x 90 x 160 m with a ground, tall trunks and a few boughs, the same two battles, opened the same way (`{ map: 'forest' }`). Its trees are `FOREST` and `forestLayout(seed)` in `src/sim/battles.js` (the hunt's open wood of groves, lone trees and deadfall: `HUNT_WOOD`, `huntWoodLayout`), and everything gravity does is tuned in `GRAV` in `src/sim/constants.js`; `node tools/forest-probe.mjs [--seed n]` prints what those numbers come to (lanes, a fall, a swing, a jump, a walk). It is drawn by `buildForest` and `buildTrees` in `src/client/render.js`: a ground with a line every 2 m and a strong one every 10, bark-brown trunks and boughs with a pale ring at every 10 m of height and green on what can be stood on, walls that are a haze thinning to nothing, no ceiling but a sky, fog, and a dark spot on the ground under every suit. Like the dojo it is a pale room: `main.js` marks the page `pale`, and `style.css` and the renderer's ink keep words, ropes and blades readable there. The watch and the title offer it only with the Gravity rooms experiment on.

| Room | Where it is |
|---|---|
| The Sphere's star fields | `sphereLayout` in `src/sim/battles.js` |
| Its collision | The `*Sphere` and `octa` functions in `physics.js` |
| Everything it draws | `src/client/sphere.js` |
| The Deep | `deepLayout`; a room's size follows the bound world (`setRoomSize`) |
| The Hull | `HULL` and `hullLayout` in `src/sim/battles.js`: octahedral stars and the ship's box pieces in a round room, and its machine gun |

`MAP=sphere npm run sim` balances them.

## Music

`src/client/score.js` is the music: the chords, the bell line and the pulse as data, `planBar` turning a bar of them into notes as a pure function (so `test/score.test.mjs` can check every pitch against its chord), and a few WebAudio nodes on the music bus (nothing of it goes through the effects' reverb, so the music slider at 0 is silence). It keeps time on the audio clock: the chords, bass and bell are laid 16 seconds ahead (`BED_AHEAD`), so a page that stalls building a big room does not lose them, and the pulse two seconds ahead so it follows the battle; a bar that comes up later than that is skipped. Its modes are `off`, `title`, `battle`, `end` (a battle won, or watched) and `low` (lost or drawn: half as loud and darker); showing the title sets `title`, whose far-away shots are `distantPlan`. `Audio.far(on)` is the effects' stage: behind the title and its menus the battle on screen is quiet, low-passed and mostly reverb, and a battle of your own opens it. `Music.render(seconds, plan, { stall })` plays it through the game's chain with an `OfflineAudioContext`, which is how the browser checks hear it.

## Weapons

`src/sim/weapons.js`: a weapon is an entry in `WEAPONS`, a loadout names the weapons it carries, and `s.hand` is the one drawn. The arms a battle uses are `createWorld({ arms })`. A weapon's `gun: true` makes it the firearm a bot shoots with (`gun`, `m24`), `pilots: true` one a bot never takes (`grenade`) unless the world lets bots throw (`botsThrow`: a star, or `grenades: true`), and a loadout's `grenades` is how many a suit is issued. The numbers are `M24` and `GRENADE` in `constants.js`. In a mixed battle (`arms: 'mixed'`) every suit, a pilot's too, is dealt one of `MIXED.deal` by the world's dice each time it is issued, never the one it just had (`dealOf`), so a rule asks `loadoutOf(w, s)`, not the world's. The loadout `all` carries every weapon but the handgun. The handgun (`pistol`, `PISTOL` in `constants.js`, the loadout `sidearm`) fires a burst a pull: the trigger fires the first round and `burstStep`, once a tick, the rest along the aim of the pull, each wider than the last. Grab in free flight braces it in every world (`brace.js` `braces`), where the other guns brace only in a world made with `brace`. Its model is put together by `tools/pistol-fit.mjs` from the kit the other guns are from. `SLOTS` numbers the weapons the same for everyone: the command's `slot` (1 to 4) draws one by its number, and `last` the one held before (`lastWeapon`). The machine gun is not a weapon in the hand: a map places it (`mg.js`, `MG`). The command's `use` takes the one in reach and leaves the one you are on, and bots take it too (`gunner` in `ai.js`, numbers in `MG.bot`); a bot leaves it after `MG.bot.stint` (40 s), so one bot does not hold it all battle. The gun turns all the way round and straight up, and down to `MG.low` (45 degrees below its deck); `aimGun` in `mg.js` turns it, on a mirror too. Tucked legs that are frozen stop a shot (not the M24's), but only one that lands inside a cone in front of the chest (`TUCK.cone`). Every shot that lands kicks the body along it and turns it by where it lands (`SHOT`: `kick`, `mg`, `m24`, `spin`, `mgSpin`), so a machine-gun burst launches and spins a suit. With no gravity, frozen arms are no Out: the weapons float free (`loose.js`, `LOOSE`), the arms thaw after `ARMS.thaw` empty, and the suit gets back what he was issued at his own crate (`crate.js`, `CRATE`, the command's `use`), picks one out of the air, or loots a frozen body he holds with Grab.

**The swing** is the one melee cut, the same in every room (the Drift's claws rake at once). A press winds the sword up (`ARC.wind`), then it sweeps `ARC` and stops at the first thing it is really on: a drawn part of a body, a guard, a wall or a star (`touch.js`). What the blow does is its momentum: under `TOUCH.bite` it glances; with the two suits closing at `ARC.strong` (16 m/s) or more it freezes the suit whole, though a guard still stops it. A sword held loosely is knocked aside. Two swings that meet clash and the faster wins. The blade is `BLADE.len` (1 m) and its point 1.75 m from the shoulder (`swordOf`). A press during a swing that lands, or just after, chains a backswing, three swings at most (`ARC.chain`). With both hands on it (`twohand.js`) the cut is `HEAVY`; out of a raised guard, struck forward, it is `STAB`. A guard faces a side (`guardG`): both hands square across the cut hold it, any other block is knocked down for `GUARD.knock`. All this needs `createWorld({ crouch: true })`, which everything the game makes asks for; a recording made before plays by the older ball round each suit.

## Balance

| What | Where |
|---|---|
| The drills; `arenaAcc`/`arenaCd` for arena bots | `TUNE` in `src/sim/constants.js` |
| The sword, the guard, the flag | `BLADE`, `GUARD` and `FLAG` there too |
| `TUNE.clashWindow` | An experiment for #108, off at 0 |
| The swing | `ARC` (its time and angle, the speed bands, the chain), `HEAVY` (both hands), `STAB` and `TOUCH` (what a blow must carry to bite, ring or be thrown back) there too |
| Bots with the swing | `BOT_SWING` in `src/sim/mind/sword.js`: how they time, aim, guard, hold a guard and chain, by level. `soldier.ai.level` (0, 1, 2) is a bot's own; null takes the world's difficulty |
| The arena modes' scores, team sizes and respawn times | `MODES` in `src/sim/battles.js`; how long a frozen bot stays out, `BOT_RESPAWN` there |
| A shot's kick; frozen arms, the crate, loose weapons | `SHOT`, `ARMS`, `CRATE`, `LOOSE` in `constants.js` |
| The wave curve | `src/sim/modes.js` |

The target: an army left to itself does not win the later drills; your shooting, movement and orders decide them. Check a change with `npm run sim` before and after.

## Server settings

Environment only (see `server/serve.mjs`); the defaults a host cares about are in [Hosting](Hosting).

| Setting | Meaning |
|---|---|
| `PORT`, `HOST` | Where to listen |
| `MULTIPLAYER`, `MAX_ROOMS`, `MAX_CLIENTS`, `MAX_SOLDIERS`, `MAX_SOLDIERS_PER_IP`, `ALLOWED_ORIGINS`, `JOURNEY_DIR`, `JOURNEY_MAX_MB` | See HOSTING.md |
| `DIAGNOSTICS` | Off by default; when on, the page ships its diagnostics log to `POST /log` |
| `STATUS_TOKEN`, `GIT_COMMIT` | The host's status page on `/status` (see HOSTING.md); the commit it shows where there is no `.git` (the Docker image) |
| `INBOX_DIR` | Where players' reports land (Tell us), a folder each, 200 MB in all; read them with `mise run inbox`. Unset: the game offers no report, and F5 reloads the page. `compose.yaml` sets it to the folder `inbox/` beside it (`INBOX` names another, `INBOX_DIR=` in `.env` turns it off). They hold names, contacts and voices: the folder stays out of git |
| `LOGS_TOKEN` | Protects `/logs` and `/logs/stream`; a stream reader over 1 MB behind is dropped |
| `LOG_DIR`, `LOG_MAX_MB`, `LOG_STDOUT` | Where that log goes, its size cap, and whether it is also printed |

## Clips

`mise run clip` records a bot battle to `clips/<name>.mp4` (git ignores the folder). It needs ffmpeg.

| Option | Meaning |
|---|---|
| `--mode`, `--seconds` | Which battle, how long |
| `--shots` | `wide` (the room), `chase` (behind the fastest bot), `close` (round one bot at 4 m, for limbs and poses), `fp` (the player's view, with the HUD) |
| `--serve` | Serves the folder on the tailnet address, or on localhost with no tailnet, for six hours |

A machine with no GPU draws about a frame a second, so the page's clock is faked and moved one frame at a time: the clip plays at true game speed, and recording takes about a minute a second. Beside the video it writes contact sheets, `<name>-overview.jpg` and one `<name>-<shot>.jpg` a shot, twelve frames each, which is how an agent reviews it. `holdClock` in `tools/clip.cjs` is the filming guard (the world held until the clock is paused and the page draws every step); `tools/advert/film.cjs` uses the same one.

**The title's showreel** (`src/sim/showreel-data.js`, played in the order of `REEL_PLAY` in `src/client/reel.js`) replays bot battles bit for bit and is held to hashes, so a change to the rules breaks some of its clips (`npm test` fails in `test/showreel.test.mjs` and `test/reel.test.mjs`). `mise run reel` (`tools/reel-rescout.mjs`) repairs it with no human pick: with every clip replaying it says "nothing to do"; else it cuts 900 battles into clips, keeps each played clip its battle still cuts the same that passes `test/reel.test.mjs` alone (`REEL_TRY`), replaces the rest with the best candidates that pass alone (first what the reel is missing: an opener, a cut in flight, a gun kill, a grenade, the blade), until it runs 180 s; writes both files, runs both tests on the whole reel and drops a clip a failure names. It never puts `138:0` last (`--not-last`). About 3 to 5 minutes. It does not run the browser's reel checks: after it, `ONLY=reel node tools/e2e-flow.cjs <url>`.

`mise run film <recording>` (`tools/bench-film.mjs`) films a workbench recording, a battle as it was played, as a video to show: `clips/films/<name>.mp4` (H.264, no sound: the game's sound is made live and cannot be rendered offline cheaply), `<name>-sheet.jpg` (sixteen frames with their times) and `<name>.txt` (the shots). It replays the recording in Node first and refuses one that diverges, naming the tick; that replay's events plan the cuts (`tools/film-plan.mjs`): with `--shots auto` it cuts just before a blade cut, a clash, a rope on a body, a big impact, a giant screaming, leaping, grabbing, eating, sniffing or going down, or a tree felled, and to the next shot after six quiet seconds, never sooner than two seconds after the last cut (four for a rope on a tree or a sniff). A big moment (a bite, a felled tree, a giant down) holds its shot four seconds against lesser ones, up to six while its giant keeps at it, and no cut falls in a bite. Shots: `chase` (the game's own watching camera), `two` (both who matter on screen, the middle of them in the middle third), `orbit`, `wide` (25 to 40 m off, 10 to 20 m up), `fp` (the soldier's look, the horizon level; a look at the sky is filmed as a chase), `giant` (low, looking up at a giant and its prey; a felled tree side-on) and `face` (close on a giant eating). The free cameras nudge themselves round what they film until no canopy (`canopyMasses`), trunk or giant is in the way, and come in front of any trunk they cannot get round. `--shots auto,chase,two,wide` cuts on events between those only. It then replays it in the real page on a Vite dev server of its own (port 5192), through the shared feeding in `src/sandbox/replay.js` and the hook's `tap`, checking the hashes as it goes. `node tools/bench-make.mjs <battle> [--map forest] [--level 1] [--team 4] [--seconds 20]` writes a recording of bots, which need no input.

## Debug hook

`window.__holdthat` is how the browser checks drive the game. Nothing else should depend on it.

| Member | What it does |
|---|---|
| The world, the pilot, `stateHash()` | Read the state |
| `step(n)`, `setManual(true)` | Advance by ticks; freeze real-time stepping |
| `startBattle(mode, { side })`, `openModes({ mode, side })`, `modesPick` | Start things; open Modes (the one setup screen) on a pick, and read what is picked there (`{ mode, side }`) |
| `pushDown/pushUp`, `playerFire`, `bladeSlash/bladeThrow` | Act as the player |
| `useAction()`, `drawSlot(n)`, `drawLast()` | The Use key, a weapon by its number (1 to 4), the last weapon held |
| `openHelp()`, `closeHelp()` | The key card |
| `freezeLegs()` | Freeze your legs as a hit does (nobody can freeze their own any more) |
| `swings` | What your own blade has done since the page loaded, counted as the events arrive: `swings`, `chains`, `bites`, `strong`, `glances`, `clashes`, `won`. For tools |
| `reel` | The title's showreel, read-only: `playing`, `clip` (its place among `clips`, -1 off), `clips` (`from`, `to`, `star` of each one played), `kind` (the shot the camera is on), `planned` (the shot the director asked for), `on`, `look` (suit ids), `why` (what the camera found wrong with the sides it tried), `safe` (the action's part of the screen), `tick`, `ready` (the next clip is at its start), `times` (`boot`: `menuAt`, `menuPainted`, `warmAt`, `draw1Ms`, `litAt`; `cuts`: `startMs`, `drawMs`, `programs` before and after; `warm`), and `jump(n)` (clip n at once) |
| `skipReplay()`, `watchReplay()`, `saveClip()` | The last freeze's replay: end the one that is playing (true if one was), play it from the end screen, press Save the clip |
| `recordReplay(on)` | `false` stops this battle's record for the replay, for a check that measures what keeping it costs |
| `replay` | The replay, read-only: `playing`, `due`, `on` (the battle is being recorded), `plan` (`from`, `hit`, `to`, `seconds`, `final`, `kill`, `shots`), `tick`, `rate`, `kind`, `shotOn`, `look`, `why`, `snaps`, `events`, `bytes`, `cost` (`ms`, `n`, `max`), `canSave` (the clip's file type, or null), `saving`, `clip` (`size`, `type`, `name`, `share`, `blob`), `note`, `caption` |
| `freecam([x,y,z], [tx,ty,tz])` | Hold the camera somewhere to look at a body from outside; `freecam(null)` to return |
| `forceFps(60)` | The frame rate auto quality judges, in the real frame loop; `tools/e2e-render.cjs` uses it, since software rendering can't reach 55 |
| `tap(fn)` | For tools: `fn(world, 0)` just before every tick of this page's own world and `fn(world, 1)` just after it, before its events are drained; `tap(null)` takes it away |
| `third()` | The third-person camera as it is now, read-only: `on`, `k` (0 your own eyes, 1 on its arm), `s` (how far out the arm is), `side`, `up` (which shoulder), `tight` (no room), `off` (where it stands from the eye) |
| `spectate(true)` | Watch a battle of your own with the game's watching camera: your suit gets no command while you do. `spectate(false)` takes the seat back |
| `follow(id)`, `cycleFollow(1)`, `toggleFree()` | The watching camera's own moves: follow a soldier, the next or the previous one, fly free |

## The sandbox and the experiments

The title's Sandbox (`enterSandbox()` in `main.js`) opens the scene `duel-swing` (`src/sim/scenes.js`): you against one bot, blades only, in the Dojo, with nothing else on the screen. The watch's Sandbox app has the same first row. The sandbox's own room, its key setups, its strip of switches, its F2, F3 and F4 panels and the hologram were taken out on 2026-12-21.

**Experiments** are everything not settled yet, one list in `src/client/experiments.js`: `grabuse`, `hands`, `ropes`, `wheel`, `mines`, `brace`, `capstalk`, `firstMinute`, `gravity`. Each is off until a player turns it on in the watch's Experiments app (one on/off row each, words in `WORDS.exp.names`); what is on is kept in the settings as `SET.exp` and nowhere else. The key and mouse behaviours (`sbxbehave.js`) work in any battle of your own, never online; Brace in single player only; Gravity rooms makes the watch and the title offer the forest, the wilds, the deepwood and the giants' game. Everything else in the game is core: always on, no switch. Adding one: a row in `EXPERIMENTS`, its word in `WORDS.exp.names`, and `expOn(SET, id)` where it acts; `test/experiments.test.mjs` checks the list.

## The surface you hold is your floor

`src/client/surfaceview.js` (no DOM, no renderer; `test/surfaceview.test.mjs` runs it against the real rules) turns the view until the wall, ceiling or star you hold is your floor; `SV` holds its numbers. `SET.surface` is `null` until the player chooses: on in the City, off elsewhere. Tuck twice (`goLevel` in `main.js`) levels the view with that surface, or with the room when the setting is off. It replaced Turn upright (`setdown`) and the mouse roll on 2026-12-25; an old key map with `setdown` still loads, without it.

## Third person

`src/client/thirdcam.js` decides everything (no DOM, no renderer; `test/thirdcam.test.mjs` runs it through the real rooms), and `TP` in `main.js` feeds it.

| Part | Rule |
|---|---|
| The arm | One arm from the eye to over the right shoulder, one number for how far out it is (`s`). It is swept against the rules' own distance to the nearest surface, so the camera is never inside anything. Tune it in `ARM` and `PACE` |
| Before a wall | Feelers beside the arm and the place you fly to bring it in early. In fast, out slowly, the same at every frame rate |
| No room | The other shoulder, or level with it under a ceiling; with none at all, your own eyes until there is room again |
| The aim | The crosshair stays in the middle. `thirdTurn` turns the aim from the eye to what is under it, so every command (`c.aim`) is already right and the rules know nothing of the view. Walking and hand over hand keep the look |
| Something in the way | `#blocked`, a small ×, where the shot would really end. Suits against the lens are cut away (`nearfade.js`) |

Look at a change with `node tools/third-film.cjs <url of your own server> <out>`: real keys at true speed, a film and a contact sheet a take, and in `takes.json` the least room round the camera and its largest step in one frame.

## The test room

`mise run try` builds this checkout as a player gets it (`VITE_TRY=1`, into `dist-try/`, swapped in whole) and serves it on the machine's Tailscale address (localhost without one) with the game server behind it, so online rooms work too. It is a build and not the dev server on purpose: the frame rate is the real one, and editing a file never reloads the page under the player.

The page opens on a list of moments (`src/sandbox/cases.js`: id, title, what to look for, a scene). One click and the player is in it, with the controls on **the watch** (`tryroom.js` gives it its menu; a phone gets a remote on the glass): **F6**, or a short press of the mouse wheel, opens it, the wheel, the arrows or the numbers choose (Good, Bad, Again, a moment, All moments) and a click takes it, so the white room's set-ups are one room switched from inside, while the fight goes on. **F7** starts the moment again, **F8** is Good, **F9** is Bad, which asks what was wrong; after either the watch comes up on the next moment not checked. *Play the whole game* leaves the list and keeps the watch's menu for any battle. Each verdict is `clips/try/<n>.json` and `<n>.jpg`:

| What it holds | What it answers |
|---|---|
| Every frame of the last minute: its time, the script's share by part (rules, suits, HUD, effects, draw) and the graphics chip's | Is it slow, and what makes it slow (`frameReport` in `src/client/trylog.js`) |
| The graphics chip's name, cores, window, scale, quality, browser | Is it the player's machine; a browser drawing in software is named on the player's own screen |
| The scene and every command given, with a hash every 300 ticks | What happened: `node tools/try.mjs replay <n>` plays it again here and lists what hit and what missed. Not for an ordinary battle or a room online. Tuning changed outside an `sbx` op is not in it, and such a battle does not replay |
| The picture on screen, the words chosen | What the player saw |

A round: change the code, `node tools/try.mjs check`, `node tools/try.mjs build --note "what to look at"`, someone plays, `node tools/try.mjs report`. An open page takes the new build by itself at the list, or at the next verdict, and never in a battle. The server takes only JSON from its own page, names the files itself, and refuses ports 8790 and 5174. A released build has none of it (`tools/e2e-flow.cjs` checks).

`node tools/bench-replay.mjs <file>` and `mise run film` read a battle recording: a verdict's file (`clips/try/<n>.json`), or one of bots from `node tools/bench-make.mjs` (the older kind, `src/sandbox/record.js`: a world's config, each pilot's command, edits and tables by tick).

**Tuning numbers.** The sandbox op `rule` writes a number of the rules' data tables (`TABLES` in `src/sim/sandbox.js`), and the test room's replays (`src/sandbox/replay.js`, `tools/bench-replay.mjs`) write the ones a recording carries (`REPLAY_TABLES`); gravity is the world's own number (`world.gravity`). In a room with gravity the game shows a flash and a word by the crosshair for an impact, a rope that missed and a rope that broke (`WORDS.grav` and the `grav*` functions in `words.js`).
