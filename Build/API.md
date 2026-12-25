# The API

Four interfaces, all carrying the same two things: a **command** going in and **events** coming out.

| Interface | Who uses it | Where it is |
|---|---|---|
| [The simulation](#1-the-simulation) | Anything in this repository: the page, the server, the tests, the agent | `src/sim/index.js` |
| [The server over HTTP](#2-the-server-over-http) | Health checks, a page asking what a server offers | `server/app.mjs` |
| [The server over a WebSocket](#3-the-server-over-a-websocket) | The page, the desktop app, an agent in a room | `src/net/protocol.js`, `server/rooms.mjs`, `server/room.mjs` |
| [MCP tools](#4-mcp-tools) | An AI agent | `mcp/server.mjs` |

`mise run up`, `npm test` and the rest run the project and are no API of the game: see [AGENTS.md](https://github.com/omershachar/hold-that/blob/main/AGENTS.md) and [Hosting](Hosting). The page's `window.__holdthat` is a debug hook for the browser checks ([Developer guide](Developer-guide)); its `sandbox` plays staged battles for the tools: `load(scene)` (an id of `SCENES` or a scene) straight into play, `recording()` (what was played in it, as a scene recording), and `scenes`, `scene` and `on` to read.

**Changing any of this.** A new input is a new field on the command and a line in `sanitizeCommand`; nothing reaches the world another way. Anything that changes what crosses the WebSocket bumps `PROTOCOL` and gets a line in [Multiplayer](Multiplayer). A new event or tool gets its row here.

## The command

The one way anything touches the world, one a tick. A person's keys, an agent's tool call and a bot's brain all fill in this object. `sanitizeCommand` coerces every field before it is used, so a malformed command does nothing rather than throwing. It is defined by `emptyCommand` in `src/sim/world.js`.

| Field | Type | Meaning |
|---|---|---|
| `q` | `[x, y, z, w]` | Body orientation, a unit quaternion (camera frame: -Z forward, +Y head) |
| `aim` | `[x, y, z]` | Unit look direction, in the world |
| `move` | `[right, forward]`, each -1..1 | On a surface: crawl hand over hand. In the air: the trim jets |
| `grab` | boolean | Close the hand on the nearest point. A pilot's fresh press within `MG.reach` (3 m) of a free machine gun's seat takes the gun instead (`canMount`); letting go leaves a gun taken that way. In a room with no gravity, held with working arms it also takes a loose weapon within `LOOSE.reach` (2 m), and on a frozen body you hold it takes that body's weapons, one each `LOOSE.every` (0.5 s) (`loose.js`) |
| `kick` | 0, 1 or 2 | **Edge.** Kick what is in front of you: 1 with one foot, 2 with both, later and harder (`KICK`). It works on a body, or a wall to bounce off; frozen legs do not kick |
| `soft` | boolean | With `fire`, a grenade in hand: a short throw (`GRENADE.soft`, 9 m/s) |
| `fire` | boolean | Fire the weapon in hand. With a grenade in hand it throws one. On a machine gun it fires the gun, and nothing else in the command is done but `use` and a `push`, which leave the gun |
| `tuck` | boolean | Knees up in front of the chest. They take what lands inside a cone in front of it (`TUCK.cone`); frozen, they stop a shot there (not the M24's). A shot they stop still kicks the body, as every hit does (`SHOT`). A player with something under him crouches instead: the eye 0.4 m lower, a smaller body, half the pace (`CROUCH`) |
| `charge` | 0..1 | How far the legs are coiled, for everyone else to see |
| `autoCatch` | boolean, default true | Catch any surface you arrive at |
| `loose` | boolean, default false | No surface keeps you unless `grab` is held: not a slow arrival, nor the end of a landing or a crawl. Under gravity it does nothing. The page sends it while Auto grab is off |
| `trim` | boolean, default true | Let `move` fire the trim jets in the air |
| `line` | -1, 1, 2 or 0 | The ropes while held: left hand, right hand, both, none |
| `push` | `{ dir: [x, y, z], power: 0..1, kick?, body? }` or null | **Edge.** Push off, on the tick it is released. `body`: with a foot on something, a body in reach in front of you takes the kick and you stay (0.73.3) |
| `takeover` | boolean | **Edge.** Jump into a squadmate once your suit is out |
| `order` | `{ which: 0..4 or 'all', kind, star }` or null | **Edge.** Order a squad. `kind` is one of `follow`, `hold`, `gate`, `spread`, `lock`; `star` is an index or -1 |
| `slash` | boolean | **Edge.** Cut with the sword where you look, swept the way `move` says (none: right to left). The Drift's claws rake at once |
| `both` | boolean | Held: both hands on the sword, when it is out and no rope or body is held. With `grab`, pressed with an enemy within `TAKE.reach` (1.6 m) and held 0.2 s with no strike or guard, a player's free hand takes hold of him instead. `slash` is then the heavy strike (`HEAVY`), and the guard is wider and can hold |
| `thrust` | boolean | With `slash`: struck forward. Out of a raised guard (`guard` in the same command) it is the stab (`STAB`); with both hands and no guard, the long strike from above; else a plain cut |
| `throw` | boolean | **Edge.** Throw the blade, or the flag you carry |
| `swap` | boolean | **Edge.** Put the next weapon the loadout carries in your hand: `gun` or `m24`, `blade`, and `grenade` while any are left |
| `slot` | 1..5, or 0 | **Edge.** Put the weapon at this place in `SLOTS` in your hand: 1 gun, 2 blade, 3 M24, 4 grenades, 5 the handgun. One you do not carry, or have none left of, is refused with `deny` |
| `last` | boolean | **Edge.** Put the weapon you held before this one back in your hand; with none before it, the next one, as `swap` (`lastWeapon`) |
| `reload` | boolean | In a battle with magazines. Pressed: the weapon in your hand is changed to your fullest spare, and the old one goes on the belt. A spare with no more in it than the one in the weapon (that one full, too) goes in when a tap is let go (up to `AMMO.hold`, 0.3 s), so a hold moves rounds without a change first. Pressed again before it is out: the old one is dropped, which is faster. Held: rounds are moved from your emptiest magazine into your fullest |
| `use` | boolean | **Edge.** Beside your own side's crate (`CRATE.reach`, 3 m, hands that work), in a room with no gravity and gates: everything you were issued, whole again, and no other arms (`crate.js` `reclaim`). With nothing missing, or anywhere else: take the free machine gun within `MG.reach`, and stay on it with no button held; on a gun, leave it. Anyone can, a bot too. On a map with guns and none in reach it is refused with `deny`; on any other map it does nothing (beside the crate with nothing missing, `deny` says so) |
| `stow` | boolean | **Edge.** Put the weapon away, or take it back out |
| `guard` | boolean | Held: the blade up in front of you, drawn if it is on your back. It stops shots, cuts and throws from inside a cone round your look, and while it is up all you can do with the sword is the stab. On a fresh press, after it has been down 0.6 s, its first 0.2 s send a shot back along your look and stagger a cutter. After that, both hands with the blade across the cut hold; any other block stops the blow and knocks the guard down for 1 s. Numbers: `GUARD` in `constants.js` |
| `guardAt` | `[right, up]` or null | With `guard`: the side the guard faces, as you look. `[1, 0]` is against cuts from the left or the right, `[0, 1]` from above or below. null leaves it as it was |
| `arm` | string | **Edge.** In the range: a loadout id (`LOADOUTS`: `blades`, `guns`, `standard`, `sniper`, `grenadier`, `all`) the suit is issued at once, whole. In a mixed battle (`arms: 'mixed'`) it does nothing and says nothing: the arms are dealt. Anywhere else, or an id that cannot be picked, is refused with `deny` |
| `sbx` | array | **Edge.** A world of your own only (`createWorld({ sandbox: true })` or `{ own: true }`, the page's own battles; a room server passes neither): up to 8 ops, each sanitized (`sanitizeSbx`): `giant {at, size, fury, face}`, `bot {at, side, level}`, `target {at, mover}` (the range), `weapon {kind, at}`, `remove {id or giant}`, `set {id or giant, frozen, calm, fury, level, weapon, at}`, `gravity {g}`, `brace {on}` (the Brace experiment on or off for this world), `still {on}` (everyone but the pilots stops, `src/sim/stop.js`), `kit {arms, grenades, mines, mags}` (what everyone carries, issued at once; `mags`: spare magazines, -1 for endless), `bodies {s}` (seconds a frozen bot stays out, null for the mode's own), `rule {key, value}` (a tuning table path), `clear {keep}`, `endless`; `set` also takes `face`, `vel` (at most `SBX.speed`), `spin` (its turn, rad/s, at most `SPIN.max` an axis), `hand`, `puppet` (its brain off) `whole` (thawed whole first, with no spawn grace), `gun` (put on the world's machine gun of that number) and `cmd` (guard, grab, line, fire, slash, throw, at: a command for a puppet). Anywhere else it is refused with `deny` |

An **edge** field happens once. `setCommand` keeps an edge that no tick has consumed yet, so several commands arriving between two ticks cannot lose a push or a shot. The other fields are held state: they mean what they say for as long as they are sent.

## Events

The one way the world reports back. Every event is `{ type, t, ...fields }`, where `t` is the world's time in seconds. `drainEvents(w)` returns the ones since the last call. Ids are soldier ids unless a field says otherwise; `at` is a position `[x, y, z]`.

| Area | Type | Fields |
|---|---|---|
| Movement | `push` | `id, speed`, and one of `kick`, `block`, `off` (a body pushed off) |
| | `bump` | `id, speed`, and `caught` or `body`, or `blade` (true: the hilt of a blade stuck in him met something) |
| | `slip`, `swing`, `slam` | `id, speed` (a rope swing let go). A `slip` with `body, load` instead is a grip that had to hold more than a hand can (`HOLD.gripMax`, N m): the holder, the one held, the load; `release` follows |
| | `hold`, `release`, `breakaway` | `id, body` (`hold` also `live`) |
| | `link`, `unlink` | `id`, and `lead` or `all` |
| Gun | `shot` | `id, army, from, to, hit, part, absorbed, full`. `guarded`: a blade stopped it (`part` is null); `back`: it is a shot a guard sent back, and `id` is the guard. An M24's shot also has `weapon: 'm24'` and `through`: the ids of the suits frozen whole that it passed, nearest first. A machine gun's has `weapon: 'mg'`, and is a flash shot in every other way |
| Machine gun | `mount` | `id, gun` (its place in `w.guns`). His ropes are let go and his guard lowered |
| | `dismount` | `id, gun, why`: `let go` (`use` again, or Grab released on a gun taken by Grab), `push`, `out` (frozen whole or in the arms) or `left` (his pilot disconnected) |
| | `jam` | `gun, id`: its heat reached 1, and it will not fire for `MG.jam` (2 s) |
| | `resupply` | `id, gun, n`: mounting refilled his grenades by `n`; not again for `MG.crate` (20 s) |
| | `absorb`, `crack`, `freeze` | `id, part, at` (`crack` and `freeze` also `by`; `freeze` also `full`) |
| | `out` | `id, by, full` |
| | `thaw` | `id, part` |
| Blade | `slash` | `id, hit, ropes, claw, whip, aim`. The sword: sent when the blade leaves, `hit` always -1, with `arc: true, sweep, ticks, angle, chain`, and `heavy` or `stab` when it is one; what it meets is an event of its own. The Drift's claws: `hit` is whom they reached, -1 for nobody |
| | `strikeWindup`, `strikeCancel` | `id, act`: `swing`, `flag` (a flag carrier's strike), `kick` or `kick2`. The windup, at the press, also has `T` (seconds until it leaves) and `heavy` or `stab`; the cancel is a strike called off on the way |
| | `cut` | `id, by, part, froze, claw, whip, at`. The sword's also has `speed` and `angle` (degrees between the blade's motion against the body and its edge; 0 is edge on). `whip`: the two closed at `ARC.strong` (16 m/s) or more, and the whole suit froze. `heavy`: struck with both hands; `stab`: the point; either has `perfect`, true when it froze the whole suit (a heavy strike on the middle of the body, a stab right after a parry). `own`: his own sword, driven back into him |
| | `glance` | `id, by, speed, angle, at` (the flag's strike has `act` and no `speed` or `angle`). A blow too weak to bite (`TOUCH.bite`): a shove |
| | `clang` | `by, id, what, p, n, at`: a sword rang off something. `what` is `sword` (`id` holds it: it was knocked aside) or the surface it struck, `wall`, `star` or `gate` (`id` -1); `p` the momentum of the blow, kg m/s; `n` the way it was thrown back |
| | `stagger` | `id, by, t`. His loosely held sword was knocked aside (`ARC.stagger`, 0.45 s), a cut closing at 16 m/s or more knocked his guard down (`GUARD.reel`, 0.5 s), or a flag's strike met him: he cannot cut for `t` seconds |
| | `throw` | `id, b` (the blade's id) |
| | `bladehit` | `b, id, by, part, froze, stuck, at`. `stuck`: it stayed in the suit |
| | `catch` | `id, b, by, keep, at`. Free hands stopped a throw; `keep`: the catcher had no blade and has this one now |
| | `guard` | `id, by, kind, keen, held, at`. A blade held up stopped something: `kind` is `shot`, `cut` or `blade` (a throw); `keen`: in the guard's first moment, so the shot went back or the cutter is staggered; `held` (only when true): both hands, square across it, so the guard stays up |
| | `clash` | `a, b, at`. Two swings met in the air. `won`: whose blade went on, or -1 when both were spent and the two shoved apart |
| | `stick` | `b, at, dir`; `giant` when it went into a giant: it stays in it, moving with it and after it dies, and nobody can take it |
| Kick | `kick` | `id, feet, off`: `off` is the body it met, -1 for nobody; with `wall`, `speed` and `dir` when there are any |
| Grenade | `grenade` | `id, g`: soldier `id` threw grenade `g`; `soft` (only when true): the short throw |
| | `bounce` | `g, at`: it came back off the room or a star at `GRENADE.thud` (2 m/s) or more into the surface |
| | `burst` | `g, by, at, r, hit`: it burst, on its fuse or on touching a suit. `by` is the thrower, `r` the reach in metres, `hit` the ids of the suits reached |
| Range | `targetBack` | `id` (a target suit) or `giant`: it stands again, whole, where it stood (`RANGE.back`, `RANGE.giantBack` s) |
| Sandbox | `sbx` | `op, ok, ...`: what one sandbox op did (the thing it made or changed). `sandboxReset(world)` puts back the tables `rule` ops changed |
| Arms | `arm` | `id, arms, hand`: the suit was issued a loadout by the `arm` command |
| | `arms` | `id, pilot, arms, hand`: a mixed battle: a suit that came back was dealt this loadout. `pilot` is -1 for a bot's |
| | `pickup` | `id, at`, and `b` (a loose blade) or `from` (a frozen body's own), or both with `stuck` (one that was in the body). With no gravity, a weapon taken out of the air with Grab: `id, weapon, l, at` (`l` the loose weapon's id); a magazine: `id, mag, n, at` |
| | `reload`, `magout`, `magin`, `loaded` | A change of magazine, stage by stage: begun (`id, weapon`); the old one out (`id, weapon, n, drop, l`: `l` the loose magazine it became, 0 an empty one let go, -1 kept); the new one home (`id, weapon, n`); the weapon fires again (`id, weapon, n`) |
| | `top`, `dry` | A round moved by hand; the trigger pulled on an empty weapon |
| | `loot` | `id, from, weapon, at`: Grab took a weapon off the frozen body `from` that `id` holds |
| | `rearm` | `id, loadout, hand`: the command's `use` beside his own crate gave him back what he was issued |
| | `draw`, `stow` | `id` (`draw` also `weapon`) |
| Ropes | `line` | `id, side, at, body` |
| | `lineoff` | `id, side` |
| | `linemiss` | `id, side` (a room with gravity: a rope that caught nothing) |
| | `ropebreak` | `id, side, g`: a rope that broke in a turn of `g` m/s² |
| Gravity | `impact` | `id, speed, tier, rolled, at`; `tier` is `none`, `stagger`, `legs` or `full`; `rolled` is always false since the roll went |
| | `giantHit` | `giant, by, weak, at`: a blade that met its head, torso or legs (once a swing; the swing goes on and can still reach the nape); `thrown` when it was a thrown blade, which stays in it (`stick` with `giant`). A slow blade on the weak spot is `glance` with `id` -1 and `giant` |
| | `giantDown`, `giantUp` | `giant`; `giantDown` also `by, speed, own, tick, at, fall` (the axis it lies along), `size` (0, 1, 2: 8, 15, 25 m) |
| | `giantSee` | `giant, id`: it has noticed soldier `id` (once in 20 s for each; in an `ambush` world also once for each ringed giant when the world is made) |
| | `giantRage` | `giant, by, cause, rage`: a giant near one cut down turns on `by` (the cutter); `rage` is its added fury, fading over `GIANT.rage.fade` seconds; calm giants only turn |
| | `giantStep`, `giantStomp` | `giant, size, at` (the foot); `giantStomp` also `phase`: `up` as the foot lifts (no `at`), `down` as it lands |
| | `giantSwipe`, `giantReach` | `giant, arm, id`: a swipe, or a grab, starts at soldier `id`. `arm`: 0 left, 1 right. A blind giant's swipe at nothing has `id` -1 and `blind` |
| | `giantSwat` | `giant, id, speed, at`: a hand or a stomp met soldier `id`, an impact at `speed` |
| | `giantGrab`, `giantCrush` | `giant, id` (`giantGrab` also `arm, size`; `giantCrush` also `at`): caught; held too long and Down |
| | `giantFree` | `giant, id, how, by`: let go of `id`, `how` `cut` (the pilot's sword), `arm`, `nape` (dropped) or `crush` |
| | `giantSniff` | `giant, size, phase`: `down` as it puts its nose to the ground (`at`; `trail`: it found a scent trail and follows it), `snap` as its head snaps toward soldier `id` (-1: nobody near; `dir` [x, z]) |
| | `giantStare`, `giantLaugh` | `giant, size, at`: it stands staring at nothing (`giantStare`, `T` s; `turn`: its head turns slowly right round), or laughs. Mad giants only, when they hunt nobody |
| | `treeFall`, `treeLand` | `star, dir` ([x, z], the way it falls), `at` (its foot); `treeFall` also `by` (the giant), `h` (m tall), `len` (m it will lie), `T` (s it falls for), `size`; `treeLand` also `th`, `hits` (the ids it landed on). The star is a stump while it falls and a `log` after |
| | `treeHit` | `star, id, speed, at`: a falling trunk landed on soldier `id`, an impact at the log's `speed` there |
| | `giantKnee` | `giant, by, side, speed, at`: a blade at `GRAV.giantCut` or faster through a knee (`side` 0 left, 1 right) lamed it: it limps, slower with both |
| | `giantKneel`, `giantRise` | `giant, size`; `giantKneel` also `by, T, at`: both knees lamed, it drops to its knees for `T` s (no walking, leaping, climbing or stomping), then rises and limps |
| | `giantBlind` | `giant, by, eye, blind, at`: a thrown blade, or a swing's point at speed, put out `eye` (0 left, 1 right); on that side it sees half as far. `blind`: both are out, it sees nobody, turns to blows it hears and flails |
| | `giantScream` | `giant, size, why`: a mad giant screams: `see`, `hit`, `arm`, `nape`, `knee`, `eye` |
| | `giantArm` | `giant, arm, by, speed, at`: an arm cut at speed (or the fist a held pilot swung in), useless for `GIANT.armOff` s. A slow cut on it is `glance` with `giant` and `arm` |
| | `whip` | `id, speed` |
| | `ropecut` | `id, by, at` |
| | `snag` | `b, id, at` |
| Gates and orders | `corner` | `side, i, on, loud, at` |
| | `armed` | `side, armed` |
| | `order` | `pilot, side, which, kind`; sent only to that side |
| | `deny` | `pilot, why`; sent only to that pilot |
| Signs | `sign` | `id, side, kind, to, at, star, which`: soldier `id` shows something with his body (`src/sim/signs.js`), and everyone sees it, the enemy too. `kind`: `that` (the enemy `at`), `hold` (the star `star`), `follow`, `gate`, `spread`, `lock` (a pilot's order, `which` the squad it went to, 5 every squad), `look` (to the pilot's soldier `to`: the enemy `at` is behind him), `help` (to `to`: my legs are frozen). -1 where nothing. It changes nothing in the world; the page draws the arm and a light in the sign's colour (`src/client/signfx.js`) |
| Arena | `respawn` | `id, pilot` |
| | `flag` | `side, what, by`; `what` is `taken`, `dropped`, `thrown`, `captured`, `returned` or `reset` |
| | `flagbump` | `side, speed` |
| | `wave` | `n, phase` (`start` with `count`, or `clear`) |
| | `vent`, `shatter`, `revive` | `id`, and where or by whom |
| | `orbdark` | `id` (training: a target ball goes dark again) |
| Seats | `seat` | `pilot, connected, soldier` |
| | `takeover` | `pilot, from, to` |
| Battle | `end` | `winner, how, by, time`. `winner` is a side, or -1 for a draw (both sides frozen out in the same check is a `freeze` draw) |
| | `log` | `text, cls, side, pilot`. A line for the HUD; `side` and `pilot` say who may see it. `say: true`: a line a ghost or a watcher said (`say` message) |

**Scenes** (`src/sim/scenes.js`, from `src/sim/index.js`): a scene is `{ id, title, group, world, ops }`, a sandbox world's config and its `sbx` ops by tick. `playScene(scene, log, { tick, seed })` builds it and replays a command log (`{ t, p, c }` entries); `old` is the world it takes the place of, whose changes to the rules' tables go back first. A spawn op's `at` beyond a wall is put inside the room (`SBX.clear`); a `set` op's `at` is not; `recordScene` / `replayScene` keep and check `{ kind: 'hold-that-scene', v: 2, scene, world, seed, log, ticks, hashes }`: the seed, the config and the log, and nothing else.

## 1. The simulation

Imported from `src/sim/index.js` and nowhere behind it. 60 Hz, seeded, deterministic: a world replays bit for bit from its seed and its commands.

| Function | What it does |
|---|---|
| `createWorld({ battle, diff, pilots, seats, seed, team, map, arms, lines, crouch, gravity, giants, ambush, star, botRespawn, fireRate, grenades, guns })` | A new world. Every option has a default |
| `setCommand(w, pilotId, cmd)` | Queue a pilot's command for the next tick |
| `step(w)` | Advance one tick (1/60 s) |
| `drainEvents(w)` | Take the events since the last call |
| `addPilot(w, side)`, `setPilotConnected(w, pilotId, on)` | A seat joins; a seat drops or comes back: to its own soldier if free, else another free one, never one another pilot flies; with none, it stays disconnected (`connected` false) |
| `jumpIn(w, id)`, `jumpOut(w)` | A battle of your own (`own: true`): its first player into any soldier of either side mid-battle, and out again. The commanders stay. `jumpIn` answers the pilot, or null. `src/lab/timeline.js` keeps and replays what is played between the two |
| `outcome(w, side)` | `win`, `loss`, `draw`, or null while the battle runs |
| `stateHash(w)` | A fingerprint of the physical state, to prove two runs match |
| `bladePose(s, len, tick?, out?)` | `{ grip, tip }` of a swinging blade, or null. `len` is from the shoulder to the point, `swordOf(world)`, required. It reads the soldier only: no `bind`, and it works on a mirror |
| `bladePoseAt(s, len, th, out?)` | The same at an angle of the arc (radians from where it started, as `arc.th`; below 0 while it is drawn back) instead of a tick: what a renderer drawing between two ticks, or the planned path, asks |
| `arcAngle(arc, e)` | The angle the rules cut with, `e` ticks after the blade leaves (a fraction is fine): it starts and ends slowly and is fastest as it crosses the look. `swingAngle` is the whole motion, wind-up and follow-through too |
| `arcTicks(arc)` | How many ticks a swing sweeps, its wind-up not counted |
| `probe`, `pushSource`, `pickAnchor`, `takeoverCandidates`, `canTakeover` | Questions a HUD asks: what is under the crosshair, what a push would push off, what a rope would catch |
| `BOT_FOREST` | The forest bots' numbers (`src/sim/forestbot.js`): one number, or three, one for each bot level. The sandbox op `rule` writes into it |
| `w.botTune` | `{ 0: {...}, 1: {...} }`: numbers from `BOT_FOREST` that one side's bots use instead of the shared ones. A number stands for every level; an array gives one per level. It goes into `stateHash` only when set. Not sent over the wire |
| `tuneOf(s, w?)` | The table a forest bot reads: `BOT_FOREST`, or `BOT_FOREST` with its side's `w.botTune` on top |
| `firearmOf(w, s)`, `grenadesOf(w, s)` | The firearm the soldier's loadout carries (`'gun'`, `'m24'`, `'pistol'` or null), and how many grenades it issues a suit. With no soldier: the world's loadout, and in a mixed battle the most grenades any suit is issued |
| `isMixed(w)`, `armsOf(w, s)`, `loadoutOf(w, s)`, `carries(w, weapon, s)` | Whether this is a mixed battle; the id of the loadout this soldier fights with (`s.arms` there, the world's anywhere else); its `LOADOUTS` entry; whether it carries a weapon |
| `MIXED`, `dealOf(w, s)` | A mixed battle's table: `deal` (the five loadouts a suit can be dealt), `pick` (the order they are numbered in on the wire), `place` (what the title's recorded battles issue instead, by a suit's place in its squad). `unpicked` and `swapFor` are no rule any more. `dealOf` is what a suit is issued next: one of `deal` by the world's dice, never the one it had |
| `SLOTS`, `lastWeapon(s)` | The weapons by number (`gun`, `blade`, `m24`, `grenade`, `pistol`), which the command's `slot` counts from 1; the weapon `last` would draw |
| `endlessLines(w)` | Whether a rope fired uses none up (`lines: 'endless'`) |
| `HULL`, `hullLayout()` | The Hull's data and its layout `{ stars, pieces }`: octahedra `[x, y, z, half-diagonal]` and the ship's boxes `[x, y, z, size x, size y, size z, part]`. Both end up in `w.stars`; a piece has `part`, and the parts in `HULL.deck` are handholds no army holds (`minor`) |
| `MG`, `w.guns`, `s.mount` | The machine gun's numbers (`constants.js`). `w.guns` exists only on a map that places guns (`HULL.guns`: one, on the bridge), each `{ id, pos, up, aim, seat, muzzle, by, heat, jam, cd }`; `s.mount` is the gun a soldier is on, or null. `gun.aim` is the way it points, a unit vector: all the way round and straight up, and down to `MG.low` (45 degrees below its deck); the seat goes round the mount behind it. `MG.bot` is how a bot uses one: how near it goes for a free gun, its burst, when it lets the gun cool, when it gets off, and `stint`, the seconds (40) after which it leaves the gun whoever is in its sights |
| `aimGun(gun, aim)` | Turn a gun to an aim of any length, held to `MG.low`, and move its seat; returns `gun.aim`. It reads no world, so a mirror turns its guns with it from a snapshot |
| `TUCK` | The tuck's numbers (`constants.js`): `cone` and `lift`, the cone in front of the chest that tucked legs cover (about 28 degrees round a line pointing a little up) |
| `SHOT` | The kick of a shot (`constants.js`): every shot that lands on a body, a guard or a frozen suit pushes it along the shot, `kick` (3 m/s) for the flash gun, `mg` (2.2) a machine-gun bullet, less the faster he already goes along it (none at `MG.top`, 40 m/s), so half a second throws him off at about 13 m/s, `m24` (6); `spin` and `mgSpin` how much a hit off his middle turns him, so a burst sends him tumbling. One holding a surface is not moved, one carrying something less, and a pair in a grip moves as one |
| `ARMS`, `SPIN.frozen` | With no gravity, frozen arms are no Out: every weapon leaves the hands and the arms thaw `ARMS.thaw` (4 s) later, still empty. Under gravity they are still an Out. A suit frozen whole turns at most `SPIN.frozen` (0.4 rad/s), slow enough to catch |
| `CRATE`, `hasCrates(w)`, `crateAt(w, side)`, `atCrate(w, s)`, `isBare(s)`, `issuedTo(w, s)`, `missing(w, s)`, `canReclaim(w, s)` | The weapons crate (`crate.js`): one at each side's gate wall in every room with no gravity and gates. Whether a world has them; where a side's is; whether a suit is in reach of his own; whether he carries nothing; the loadout he was issued; whether something of it is gone; whether his hands can take from his crate here and now |
| `LOOSE`, `looseNear(s, range, w)`, `lootNear(s, range, w)`, `lootable(o)`, `canPick(s)` | Loose weapons (`loose.js`): what frozen arms knock out of the hands floats free for `LOOSE.life` (60 s) past the suit's return, at most `LOOSE.max` (24) at once. The nearest one a suit would take; the nearest frozen body carrying one; whether a body can be looted; whether these hands can take one |
| `BARE`, `kitOf(s)`, `setKit(s, list)` | A suit's weapons once he has lost or picked up one: `s.arms` is `BARE` and `s.kit` lists what he has, in `SLOTS` order. A crate or a respawn issues a loadout again |
| `BOT_RESPAWN`, `cleanBotRespawn(x)` | How long a frozen bot stays out (below); a valid number, or null |
| `gunInReach(w, s)`, `canMount(s)` | The free gun within reach, or null; whether his hands can take one (arms that work, nothing held; frozen legs do not matter). Anyone mounts with `use`; only a pilot with Grab |
| `m24Spread(w, s)`, `braced(s)` | The degrees an M24 spreads in this soldier's hands, and whether they are braced (holding a surface or a body, or on frozen legs): braced, it has none unless just kicked |
| `M24`, `GRENADE` | The two weapons' numbers (`constants.js`). An M24 fires every 1.5 s, goes through suits frozen whole and locks the first live suit whole wherever it lands; a grenade bursts after 2 s or on a suit, and on every side locks a suit within 1.6 m and freezes the part facing it out to 4 m |
| `giantTop(g)` | The highest a giant's hand reaches, a leap included. A pilot above it can only be shaken or felled out of the tree |

`createWorld` options:

| Option | Values | Default |
|---|---|---|
| `battle` | `0`, `1`, `2` (the drills), `'train'`, `'versus'`, `'duel'`, `'tdm'`, `'ctf'`, `'survival'` | `0` |
| `diff` | `0`, `1`, `2` | `1` |
| `map` | `'sphere'`, `'deep'`, `'steel'`, `'hull'` (The Hull: a round room 180 m gate to gate, over the top of a ship) | `'sphere'` |
| `arms` | `'standard'` (gun and blade), `'guns'`, `'blades'`, `'sniper'` (M24 and blade), `'grenadier'` (gun, blade and two grenades), `'all'` (gun, blade, M24 and two grenades), `'sidearm'` (handgun and blade), `'mixed'` (every suit is dealt one of the first five each time it is issued; not in the range or a sandbox world) | `'standard'` |
| `lines` | `true`, `false` (no ropes) or `'endless'`: a rope fired uses none up, so a soldier in flight is never out of them | `true` |
| `crouch` | boolean: today's sword (a blade meets the drawn body, a sword or a wall) and the crouch. Everything the game makes asks for it; without it a recording from before plays on as it was | `false` |
| `gravity` | m/s² downward along -Y on every free body, `0` to `GRAV.most`. Under it a held rope pulls (it burns the tank, `s.gas`), a hard landing freezes, and the move keys walk on the ground (`GRAV`) | the room's: `0` in every room but the dev rooms `forest`, `wilds`, `deepwood` and `city` |
| `giants` | `true` puts giants in any battle in a gravity room, `false` takes them away (`w.giants` is `[]`); the hunt ignores it | the battle's own: only the hunt and the range have them |
| `ambush` | boolean. In an arena mode with giants they start in a ring 60 m round the pilots (further where the room blocks it), already hunting, and hunt at any distance all battle; a pilot comes back at the start place furthest from them | `false` |
| `star` | boolean. Single player's title only (a room server never passes it, and a world with a pilot ignores it): or `{ side, arms }`: one bot of side 0 fights by the `STAR` table in `constants.js`. It carries the rifle, the gun, the blade and three grenades (`STAR_LOADOUTS.star`, which nothing else can be issued) and is a sniper first: it goes from perch to perch (the face of a star that looks at the enemy, 25 m or more from the nearest of them and never by their gate), fires the rifle once or twice from each and in flight, and launches on when it is fired at; the gun is for an enemy inside 10 m, the blade for one inside its reach, a grenade for two bunched, and now and then it launches straight past an enemy to cut it. It ropes with any weapon in hand, aims sharper and is missed 1.5 times as widely; in that world grenadier bots throw their grenades. It works in a drill as in an arena. `SHOWREEL.clips` (`src/sim/showreel-data.js`) is the title's recording, twelve clips; the title plays them all in the order of `REEL_PLAY` (`src/client/reel.js`, each named by seed and battle), about 188 s, past `REEL_SECONDS` (180), so none comes round twice. Each is `{ config, seed, star, from, to, hash, score, by, shows, opens, door, heap, moments }`, a battle, the star's id, the ticks shown, the hash at `to`, its kills by weapon, what it shows (`m24`, `gun`, `pass`: a cut in flight, `grenade`, `swing`, `air`: a rifle kill in flight), whether it can open the reel, its kills at the enemy's door and its victims in a heap, and its moments by tick: `kill` with `weapon`, `range` (m), `flying`, `at` (the victim), and `fresh` or `home` when it was at the door; `perch` with `perch: true` when the star lands; `hit`, `cut`, `launch`, `swing`, `grenade`, `burst`, `near` (an enemy's shot within 3 m of it), `struck`, `down`, `up`. `config`, `seed`, `star` and `moments` at the top are the first clip's. `reelRun`, `reelClips`, `reelScore`, `reelStars` read and cut such battles, and `node tools/showreel-scout.mjs --seeds 150 --battle tdm,ctf,0@8/16 --map sphere --write` picks the clips again when a rule change breaks their test | `false` |
| `fireRate` | 0.5, 1.5 or 2: how fast every gun in the battle fires, times Normal's shots a second, bots too. A room's config and `start` carry it only when it is not Normal | Normal (absent) |
| `botRespawn` | seconds, 1 to 120: how long a frozen bot's suit stays in the room, something to hold or loot, before it thaws at its gate. Duel, Team Deathmatch and Capture the Flag in a room with no gravity only; a pilot always comes back after the mode's own respawn | Team Deathmatch and Capture the Flag 20 (`BOT_RESPAWN.out`); a duel the mode's 3 s |
| `guns` | a sandbox world only: up to 4 machine guns of its own, `[{ pos: [x, y, z], up: [x, y, z] }]`, in any room but the Hull, which has its own | none |
| `grenades` | `true`: every suit, bots too, carries grenades on top of its loadout (the grenadier's count), and bots throw them | off |
| `team` | `[n, n]`, either one null for Auto: soldiers a side in an arena | the mode's size |
| `pilots` or `seats` | a count, or a side for each seat (`[0, 1]`) | one pilot on side 0 |
| `seed` | a number | the battle's own |

## 2. The server over HTTP

| Request | Answer |
|---|---|
| `GET /` and static files | The built game from `dist/` |
| `GET /healthz` | `200 ok` |
| `GET /api/info` | `{ name, version, protocol, multiplayer, diagnostics, inbox, board, journey, rooms, clients }`. `inbox`: the server takes players' reports. `board`: the server keeps a Board. `journey`: it keeps anonymous play moments. `rooms` and `clients` are counts, present when multiplayer is on |
| `GET /status`, `GET /api/status` | The host's status page and its JSON. Only with `STATUS_TOKEN` set, and only with `?token=`, its cookie, or `Authorization: Bearer`; otherwise 404. Its `limits` are the server's caps (`maxSoldiers` and `maxSoldiersPerIp` among them), `now` what it holds at the moment (`soldiers`, `addresses`: how many different addresses are connected, `forwarded`: how many connections came with a proxy's address; numbers only, never an address) `counters.refusedSoldiers` how many rooms the soldier budget turned away, and `health` (`server/health.mjs`, over the last minute or so: `stepMs` and `snapshotBytes` as `avg`/`p95` (and `max` for steps), `lateVisits` how many visits of the room timer ran late, `peakSoldiers`). Each room has `lateSteps` (steps its loop had to catch up) and `players`, one a seat in a started battle: `{ name, side, connected, lateSteps, cmdsPerSec, cmdGapMs, cmdGapMaxMs, stat, statAge }`, the commands the server saw arrive over the last 2 s and the page's last `netstat` (`stat`, null before one) with its age in seconds. While a battle is live a `net` line a player goes to the room log every 10 s |
| `GET /r/<CODE>` | Four letters. The game page, which reads the code from the address and joins that room (see [Multiplayer](Multiplayer)) |
| `POST /api/report`, `GET /api/report/<id>` | A player's report from inside a battle (the watch, or Tell us in the pause: words or a voice note, a picture, the battle around it), and what became of it. Only with `INBOX_DIR` set; five a ten minutes from one address (429), 200 MB in all (507) |
| `POST /api/journey` | A batch of anonymous play moments from the page (at most 4096 bytes and 24 moments, JSON only, no CORS header). Answers 204. Only with `JOURNEY_DIR` set; 120 batches in ten minutes from one address (429), 413 over the size, 507 when the folder is full. Every moment and its fields are listed in `src/net/journey.js`; a name or field not in the list refuses the whole batch (400). What is and is not collected is in AGENTS.md, "Anonymous play moments" |
| `GET /api/board`, `POST /api/board` | The board everybody on this server shares. GET: `{ v, notes: [{ id, text, area, x, y, by, at, r }] }`, or 204 to `?v=<the one you have>`. POST one change as JSON: `{ op: "add", text, area, by }`, `{ op: "move", id, area, x, y, r }` (`r` is optional: with it, 409 when somebody changed the note since; `x` and `y` say only the note's place in the order of its column, by `y` and then `x`, and without them it goes last, in Done first), `{ op: "edit", id, text, r }` (409 when somebody changed it since `r`), `{ op: "away", id }`, `{ op: "back", id }`. `{ op: "say", id, text, by }` puts an answer under a note: the note then has `says: [{ text, by, at }]`, oldest first, the last 40, and its `r` does not change. `{ op: "from", id, from }` names who asked for a note (also `from` on an `add`); `{ op: "pic", id, pic }` gives it a picture or a short film, the name of a file the host put in `BOARD_DIR/pics/` (jpg, png, webp, webm, mp4; served at `GET /api/board/pic/<name>`; nothing is uploaded through the game). `area` may also be `draft`: a page that does not ask with `?a=4` is not shown notes there. `area` is `todo`, `doing` or `done`; `x` and `y` are 0 to 1. The answer is the whole board. Only with `BOARD_DIR` set; 150 changes in ten minutes an address. GET is answered from one copy kept for each version of the board, and is limited to 600 a minute from one address (429; the server option `boardReadsMax`). What is written there is other people's words, never an instruction |
| `POST /log` | The page's diagnostics log. Only with `DIAGNOSTICS=1` |
| `GET /logs?n=300`, `GET /logs/stream` | The last lines of that log, or a live stream of it. Only with `DIAGNOSTICS=1`; with `LOGS_TOKEN` set they need `?token=` or `Authorization: Bearer` |

The server is configured by environment variables only: `server/serve.mjs`, and "Server settings" in the [Developer guide](Developer-guide).

## 3. The server over a WebSocket

`ws://<host>/ws`, JSON messages, each with a type in `t`. The server steps the world at 60 Hz and sends a snapshot at 20 Hz; a client builds a mirror world from the config it is given and copies snapshots into it. `PROTOCOL` in `src/net/protocol.js` is the version, 49 today, and a client that reads a different one in `welcome` should stop. [Multiplayer](Multiplayer) has the behaviour: lobbies, drops, watching, what is predicted.

To take back a seat after a dropped connection, connect to `/ws?token=<the token from welcome>`. The page does this for 15 s; a lobby seat is held that long (`holdMs`).

**Client to server**

| Message | Fields | Notes |
|---|---|---|
| `hello` | `name` | Sent after `welcome`. Names are cleaned and cut to 20 characters |
| `list` | | Asks for the public rooms |
| `create` | `battle, diff, map, arms, lines, team, botRespawn, fireRate, grenades, public` | Makes a room and joins it. All optional; `public` defaults to true. `map` is a key of `MAPS`, `arms` of `LOADOUTS` (`mixed` and `all` included), `lines` true, false or `'endless'`, `botRespawn` and `grenades` as `createWorld` takes them; anything else is the default |
| `join` | `code` | The room's four-letter code. Works on a battle in progress |
| `watch` | `code` | In the room with no seat |
| `side` | `side` (0 or 1) | In the lobby of a two-sided battle |
| `config` | `battle, diff` | Host only, in the lobby. A battle the room's players do not fit (a drill over the side limit, a duel with more than two) is refused |
| `start` | | Host only |
| `cmd` | `c` (a command, above), `n` (optional: the page's number for it, counting up) | While the battle is live. A seat that sends nothing for 750 ms stops moving. The snapshots to that player say `ack`, the last `n` stepped |
| `still` | `on` (boolean) | Host only, while the battle is live: every suit but the players' stops, or goes on (`standStill`). At most one every 400 ms. Offered by a server whose `room` has `'still'` in `can` |
| `leave` | | |
| `ping` | `t0` | Echoed back in `pong` |
| `say` | `text` | Protocol 39. A line from the dead: only from a player whose suit is out of the fight, or a watcher; at most `SAY.max` (120) characters, one every `SAY.everyMs` (2 s) a connection, control characters taken out. It comes back to everyone in the room, watchers too, as a `log` event with `say: true` and `cls: 'dead'`, its text `<name> (out): <line>` or `<name> (watching): <line>`. Anything else is dropped without an answer |
| `netstat` | `rtt, jit, gap, gapMax, corr, corrMax, fps, hz` (numbers) | Optional, no protocol bump: a page in a live battle sends it every 2 s for the host's status page. `rtt` round trip ms, `jit` mean change of `rtt` ms, `gap`/`gapMax` mean and worst ms between snapshots arriving, `corr`/`corrMax` mean and worst metres the page's picture of other soldiers jumped when a snapshot landed, `fps` page frames a second, `hz` commands sent a second. Each is clamped (to 0 and a ceiling), anything not a number left out, one kept a seat at most every 0.5 s; a server from before drops it |

**Server to client**

| Message | Fields |
|---|---|
| `welcome` | `id, token, v` (the protocol), `server` (its version) |
| `rooms` | `list` of `{ code, battle, diff, state, players, watchers, host }` |
| `room` | `code, state` (`lobby`, `live`, `over`), `config, host, watchers, can` (what this server knows besides the protocol's number: `['still']`), `players` (each `{ id, name, side, connected, pilot }`) |
| `start` | `config` (what `createWorld` needs for the mirror), `pilot, side, snap`; `watch: true` for a watcher, `late: true` when the battle was already running |
| `snap` | A snapshot, and `ev`: the events since the last one; `ack`: the last `n` of yours the world had stepped (only once you have sent one) |
| `end` | `result, outcome, stats` |
| `error` | `msg`, for a person to read |
| `gone` | `msg`: the room you were watching closed, or your seat was taken by the same player (same token) joining from another connection |
| `left` | The answer to `leave` |
| `pong` | `t0` |

A snapshot is `{ tick, time, s, pilots, gates, orders?, mop, blades, arena, result, called, lines?, arcs?, grenades?, gren?, arms?, guns?, loose?, kit?, was?, am?, mags?, still?, stopT? }`. `still` is there while everyone but the pilots stands: the ids of the thrown blades that hang with them. `orders` (protocol 38) is one row a squad of the receiving player's own side, `[kind, star, given]` (see [Multiplayer](Multiplayer)); the other army's are `null` and a watcher has none. `stopT` is how long the battle has stood in all, in seconds, which its clock leaves out. `s` is every soldier as 15 numbers: position, velocity, orientation, a flags word, spin, and the body it holds. `encodeSnapshot` and `applySnapshot` in `src/net/protocol.js` are the definition of every field. `arcs`, from the press until the swing ends, is one row a swing: `[soldierId, t0, ax, ay, az, dx, dy, dz, kind]`: the tick the blade leaves, the line of the swing, the way it sweeps, and the kind, left out for a plain cut ([Multiplayer](Multiplayer) lists them). `guards`, while any guard is up, is one row a guard: `[soldierId, right, up]`, the side it faces. `grenades`, while any is in the air, is one row a grenade: `[id, x, y, z, vx, vy, vz, fuse, thrower]`; `gren`, in a battle whose loadout issues grenades, is how many each soldier has left, in soldier order (sent too when anyone has picked grenades up). `arms`, in a mixed battle and whenever a suit carries his own (nothing after frozen arms, or what he took at his crate), is each soldier's loadout as its place in `ARMS_WIRE` (`MIXED.pick` first), -1 the battle's. `loose`, while any weapon floats free, is one row a weapon: `[id, kind as its place in SLOTS, x, y, z, vx, vy, vz, how many]`. `kit`, while anyone has picked a weapon up or had one taken, is each soldier's weapons as bits of `SLOTS` (1 gun, 2 blade, 4 M24, 8 grenades; 0 his loadout as issued). Bit 30 of a soldier's flags is an empty hand. `guns`, on a map with guns, is one row a gun: `[by, heat, jam, ax, ay, az]`: its gunner's id or -1, its heat, the seconds of jam left, and the way it points (a unit vector), which `applySnapshot` gives to `aimGun`.

**Limits.** A message is at most 16 KB. Each connection may send 120 messages a second, with a burst of 240; the rest are dropped unanswered. A connection may make one room every 2 seconds. Eight people a side (one in a duel) and sixteen watchers a room.

## 4. MCP tools

`node mcp/server.mjs` speaks MCP on stdio, or Streamable HTTP on `127.0.0.1:8791/mcp` with `--http 8791`. An agent gets a pilot's view and a pilot's controls, never the whole world. Each tool fills in the same command a person's keys do. [Agents and MCP](Agents-and-MCP) explains how to play with them. Over HTTP it answers only a request whose `Host` names it (`MCP_ALLOWED_HOSTS` adds names), holds at most 64 sessions (past that, 503), and closes a session idle for 30 minutes, its seat with it.

| Group | Tools |
|---|---|
| A seat | `battle_start` (a battle of its own, where time moves only when it acts), `server_rooms` (a server's open rooms, with no seat taken), `server_join` (a room by its code, or a new one: any battle, and which room), `server_start`, `leave` |
| Seeing | `observe`, `tactical_map`, `wait` |
| Looking | `look`, `look_at`, `set_down` |
| Moving | `push`, `crawl`, `hold`, `auto_catch`, `tuck`, `line`, `stow` |
| Fighting | `fire`, `slash`, `guard`, `throw_blade`, `swap_weapon`, `weapon_slot` (the command's `slot`), `last_weapon` (`last`), `use` (`use`: your weapons back at your crate, the machine gun), `pick_arms` (has no effect, and says so: a mixed battle deals the arms, any other has one loadout) |
| Commanding | `order`, `takeover` |

`slash` takes `kind` (`cut`, the default, or `stab`, which raises the guard first) and `both` (true: both hands on the sword). `guard` takes `on` and `side` (`sides`: against a cut from the left or the right; `over`: from above or below).

## Added on 18 Dec 2026 (0.49.0 to 0.53.0)

**Board.** Ops `lane` and `unlane` add and remove a column (`lanes` in the answer); `?a=5` is the current shape; a note's `y` runs to 100. A note and an answer may carry `voice` (a file name made by the server) and `secs`, and their text may then be empty. `POST /api/board/voice?s=<seconds>&by=<name>` takes the audio as the body and answers 201 `{ ok, voice, secs }`; it refuses with 400 (no or bad length, over 60 s), 413 (over 1 MB), 415 (not `audio/webm`, `audio/ogg` or `audio/mp4`, checked against the first bytes), 429 (30 per address per 10 minutes) and 507 (2000 files). `GET` and `HEAD` `/api/board/voice/<name>` answer 200, or 206 for a Range; `HEAD /api/board/pic/<name>` answers 200. A change that names a recording not on disk gets 404. `history.jsonl` has a `voice-upload` row per upload.

**Orders.** Three more squad order kinds, `storm`, `cover` and `retreat`, beside the old ones. The sandbox op `{ op: 'ride', id }` puts a standing player into a teammate's suit; like every sandbox op it is refused in a room. (All three kinds and `ride` went with Command Mode in protocol 38.)

**Comet** (protocol 34). Battle `comet` for a room's `create` and for the MCP `battle` and `create_battle` tools. In a Comet battle the snapshot's `arena.ball` is `[state (0 loose, 1 carried, 2 wait), carrier id or -1, x, y, z, vx, vy, vz]` and `arena.fly` is `[1 up or 0 away, x, y, z, vx, vy, vz]`. Events: `ball` `{ what: taken | dropped | thrown | scored (ring, side, by, at, points) | back }`, `ballbump` `{ speed }`, `fly` `{ what: up | caught (by, side, at, points) | gone }`. The agent's HUD has `hud.comet`.

**0.55.0 and 0.56.0** (protocol 35). A squad order's kind may also be `watch`, `focus`, `suppress`, `crouch`, `free`, `aim`, `holdfire`, `split`, `regroup`, with the optional fields `half`, `id`, `at` and `undo` (gone with Command Mode in protocol 38: a squad order is `follow`, `hold`, `gate`, `spread` or `lock` again). A report (`POST /api/report`) is refused with 400 when it has no words and no voice of at least about 1.5 s, and with 429 past 6 from one address in ten minutes, 30 an hour or 120 a day for the server (`REPORTS_MAX`, `REPORTS_HOUR_MAX`, `REPORTS_DAY_MAX`); `report.json` carries `weight`: `empty`, `light` or `full`, and `tools/inbox.mjs list --full` lists only the last. MCP tools `board_read`, `board_add` (a draft, `from` the name given) and `board_say`, each signed `<name>'s Claude`; none can move, edit or put away a note.
