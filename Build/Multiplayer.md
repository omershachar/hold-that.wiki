# Multiplayer

Server-authoritative rooms over one WebSocket (`/ws`), JSON messages. The protocol is `src/net/protocol.js`, the server side `server/rooms.mjs` (sockets, limits, routing) and `server/room.mjs` (what a room does, with no socket in it; `test/room.test.mjs`). The world config a room keeps and a mirror is built from is spelled once, in `src/net/config.js` (`cleanRoomConfig`, `worldOptions`, `worldConfig`; `test/world-config.test.mjs`). Every message, its fields and the limits are in [API](API).

```
 client ──cmd{q, aim, move, buttons, edges}──► room: step(world) at 60 Hz, sanitizeCommand() on every command
        ◄──snap{tick, soldiers[15 numbers each], seats, gates, orders, blades, arena, lines?, arcs?, grenades?, gren?, arms?, guns?, loose?, kit?, was?, events}── 20 Hz, permessage-deflate
 client: a mirror world (same config and seed, so the same stars and soldier ids), each soldier
         dead-reckoned from its last snapshot; corrections ease in. A push and your own ropes are predicted locally.
```

## What exists

| Mode | What it is |
|---|---|
| Versus | Two human-commanded armies, a mirrored star field, the gate rule for both sides |
| Co-op | Up to eight players leading squads of one army against a drill's AI |
| Duel | One seat a side |
| Team Deathmatch, Capture the Flag | Arena teams grow to fit the room; bots fill the rest |
| Dead Orbit | Survivors against the Drift; newcomers join the survivors, Switch side joins the Drift |

- **What is replicated.** Every soldier as 15 numbers (position, velocity, orientation, flags, spin, the body it carries), the thrown blades, the grenades in the air, and the arena's state (score, flags, wave, respawn and thaw timers). The Drift is a fixed pool of 48 soldiers that waves wake and shattering puts back to sleep, so a mirror built from the config has the same soldier ids as the server. Clients turn tumbling frozen suits between snapshots at the spin they were sent with.
- **Lobby.** Create a room (public, listed), join by its four-letter code, or watch (below). **Copy link** beside the room code in the lobby, and in the watch's room menu, copies `/r/CODE`: the server answers it with the game page, and the page joins that room with no menu in between, with a made-up name if none is saved. If the room has no seat for the visitor it watches instead; a wrong or closed code lands on the title with one sentence. The host starts the battle. Players can join a battle in progress and take a free squad.
- **Drops.** The page retries a dropped socket for 15 s with its seat token and says so while it tries. A dropped player's soldier goes back to the AI. A battle taken back after a dropped connection starts with no intro card. In a lobby the seat is held 15 s (`holdMs`) for the same token, counts once in the soldier budget, and a return does not reset the lobby's idle clock; a battle's seat is kept as long as the room lives. The same browser tab (its seat token is per tab) gets the seat back on reconnect: its own soldier if nobody took it, else another free one; never one another player flies. With none free it is told so and stays out.
- **Safety.** Every command is sanitized before it touches the world; messages are size-limited and rate-limited per connection; the server caps rooms, clients and soldiers (`MAX_SOLDIERS` 640 for the whole server, `MAX_SOLDIERS_PER_IP` 240 for the rooms one address opened; a room that would not fit is refused with a sentence saying so); `ALLOWED_ORIGINS` can restrict which pages may connect; log lines meant for one side or one player only go to them, and so do `order` events (to their own side) and `deny` (to the refused pilot).
- **Dead connections.** The server pings every connection every 30 s and cuts one that has not answered the last ping, so a dropped player's seat and an abandoned lobby are freed without waiting on the operating system. A lobby is closed after 20 minutes in which nobody joined or started it; picking a side or changing a setting does not count. A rejoin by token while the old connection is still open moves the seat, and the host with it, to the new one, and the old one gets `gone`. A late joiner refused a seat (nobody left on that side) is not left in the room.

## Watching

`watch {code}` puts a connection in a room with no seat and no pilot, in its lobby or in its battle; `?watch=CODE` in the address does it from the page, and the lobby has a Watch button by each room and by the code field. A public room can be watched by anyone who sees it in the list, a private one by anyone with its code. The host has no say.

- **What a watcher gets.** The same room updates and snapshots as a player. Of the events: everything but `deny`, `order` and any log line meant for one side or one pilot. `start` comes with `watch: true`, `pilot: null`, `side: null`; `end` with `outcome: null`, `stats: null`. The snapshot itself is a player's, but with no `orders` at all (from protocol 36 a player is sent only his own side's).
- **What a watcher can do.** `hello`, `list`, `ping`, `leave`, `create`, `join`, `watch`. Everything else is dropped before a handler sees it, including from a connection that had a seat in this room before it turned watcher. `join` from there is a plain join, and takes back a seat that connection's token holds. The per-connection rate limit applies as to anyone, and the server's client cap counts them.
- **What a watcher counts for.** Nothing: not as a player, not for host handover, not for a room being lived in. Sixteen to a room (`ROOM_WATCH_LIMIT`); the next one gets an error and stays where they were. A battle with only watchers left stops its clock and sends nothing, as an empty one does, and a minute on it dies; the `room` update tells them nobody is connected at once, and a player coming back in that minute starts it again. A lobby with no players goes at once. Either way `gone {msg}` goes to the watchers, and the page lands on the Multiplayer screen with the message.
- **On the page.** `me()` is nothing and `myPilot` is -1. Keys, clicks, a pad and touches only move the camera: next soldier (←/→ or A/D, a click, a tap, the shoulders), people first; a drag orbits; V or the button frees it; Tab is the players and score. It follows a soldier's heading, not its tumble, holds its own up so the picture does not roll, and moves on when theirs goes dormant or has been out for 4 s. The menu is just Leave.

## Ropes and the whip (protocol 8: two ropes a soldier, a blade on a rope; 7: a room can have no ropes)

- **On the wire.** `snap.lines` has one row a rope, `[soldierId, x, y, z, bodyId, side]`: the anchor, the body it is on or -1, and the hand (-1 left, 1 right), so a soldier with two has two rows. It is left out when nobody has one, so a quiet snapshot costs nothing. A blade in state `rope` is one more state in `snap.blades`, moving as the rope moves it; `ropecut` and `snag` are events. Bit 23 of a soldier's flags is the whip (21 and 22 are the coil), and the mirror counts its window down from the snapshot that raised it. A pilot's row carries the lines left. `c.line` is -1, 1, 2 for both, or 0. A change of it goes at once, and a menu opened with a rope out sends a let-go, since no other commands go behind a menu.
- **Your own press** draws that hand's rope from `pickAnchor` on the mirror (`pressLine`), and a let-go takes that hand's down (`letGoLine`). Each stands for `LINE_ANSWER` (0.5 s) against snapshots from before the server heard it, hand by hand, so the other hand's rope comes and goes as the server says; a refused press comes down then. The motion is the server's and arrives with the snapshot.
- **A swing** on one rope between snapshots is dead-reckoned round the anchor, the radius closing and the angle turned as angular momentum has it. On two ropes there is no one point to go round, and it flies straight until the next snapshot. At 27 m/s on an 11 m radius that is 0.004 m off against 0.014 m flying straight, and 0.007 m against 0.187 m when snapshots come 150 ms apart (`test/net.test.mjs`).
- **A wall in the way.** In a weightless room a body's flight between snapshots ends at the first wall or star it meets and goes on along it (`flown` in `src/net/protocol.js`), so nobody is drawn inside one. Whether he caught it or bounced is the server's word, a round trip later. With gravity on, and for a body somebody holds, it is the straight line as before.
- **A kick out of a fold.** The fold crosses as one bit, and `pushExit` wants how hard you landed and how far through you are. The mirror works those out when the bit rises: the arrival from its own last velocity and the contact normal, the moment from how far the last interval's flight took it. A pilot's row has the normal, so this is for pilots only; other soldiers' folds stay a plain `true`. Against the sim, over landings from 6 to 23 m/s, the preview and the predicted kick are 0.19 m/s off on average and 1.45 m/s at worst, in the last ticks of a fold, where the slide falls fastest. With no note of the landing it was 1.96 m/s on average.

## A blade in a suit (protocol 9)

A thrown blade that bites stays in the body, as state `in` in `snap.blades`. Its row then carries the place and the direction in that body's own frame, and two more numbers: the soldier's id and the part (0 head, 1 torso, 2 arms, 3 legs). The mirror seats it on its own copy of the body every frame (`seatBlade`), so it rides a dead-reckoned or tumbling body with no lag of its own. Legs with a blade in them do not thaw; that is the server's rule, and the page reads it off the blade list for the HUD. `catch` is the event for free hands stopping a throw.

## The guard (protocol 10)

A blade held up is one bit in the soldier's flags word (bit 25), so every mirror can pose it. The side it faces crosses since 47 (below). Whether a block was a parry, and whose shot came back, arrive as events. `guard` is a blade stopping a shot, a cut or a throw (`keen`: it was in the guard's first moment); `clash` is two cuts meeting; a `shot` stopped by a blade carries `guarded`, and the one sent back carries `back`. The page predicts nothing here: your own guard goes up when the server says so.

## The swing (protocol 11)

Styles and `swing` went with protocols 42 and 45 (below).

The start config carries `swing`, the command `style`. Bits 26-27 of a soldier's flags are its style (0 medium, 1 fast, 2 strong). `snap.arcs` is there only while a blade is in the air, one row a swing, `[soldierId, t0, ax, ay, az, dx, dy, dz, style]`: the tick of the press, the look, the sweep, and the style the swing started with. The mirror rebuilds `soldier.arc` from it (its ticks and angle from `STYLES`), so `bladePose(s, tick)` draws it without stepping.

## Hands and swings

Bit 24 of a soldier's flags is a weapon on its clip: the mirror sets `stowed` and an empty hand. A swing's pivot does not cross the wire: on a mirror `swing` stays a plain `true`, and the hand is drawn to the nearest surface. The exit line comes from the velocity, which does cross.

## Freezing your own legs is gone (protocol 12)

The command's `freezeLegs` field was removed, and the stats a room sends when a battle ends no longer carry `selfFreeze`. Both cross the wire, so the protocol is 12: a page from before the change is told to reload instead of showing a medal for a count that is no longer sent. Nothing in a snapshot ever carried either. Legs frozen by a hit are as they were.

## The long swing under gravity (protocol 13)

In a room with gravity a swing takes longer and sweeps evenly (`GRAV_STYLES`: fast 18 ticks, medium 30, strong 45). A mirror times a blade in the air by `stylesOf(world)`, so a page from before the change would draw it at the old speed: the protocol is 13.

## The snappy swing under gravity (protocol 14)

In a room with gravity a swing is shaped (`GRAV_STYLES`): on the press the blade draws back (fast 3 ticks and 12 degrees, medium 5 and 18, strong 8 and 28; it cuts nothing), then sweeps (12, 18, 27 ticks): it gathers speed out of the draw-back, crosses the look at its fastest and eases to rest. Forward is an overhead chop lifted above the aim, back a rising cut, a strafe level; a chained swing has no draw-back. A row of `snap.arcs` under gravity carries three more numbers, `[..., style, wind, lift, peakAt]`: the wind-up ticks (0 when chained; the magnet's choice, so it may be fractional), the lift (radians) and the share of the sweep before its fastest point (0.5 unless the magnet moved it). The mirror rebuilds the arc and turns it with the sim's own `arcAngle`, so the renderer's `bladePoseAt` draws it as the server swings it. A page from before would draw the blade at the wrong angle: the protocol is 14.

## The M24 and grenades (protocol 15)

Two loadouts a room can be made with, `sniper` and `grenadier`, which a page from before them would build as the standard one.

- **The hand.** Two more bits of a soldier's flags: bit 28 is an `m24` in hand, bit 29 a `grenade`.
- **Grenades.** `snap.grenades` has one row a grenade in the air, `[id, x, y, z, vx, vy, vz, fuse, thrower]`, and `snap.gren` how many each soldier has left. A battle without grenades sends neither.
- **The mirror.** Between snapshots (`advanceMirror`) a grenade flies on at the velocity it was sent with, falling in a room with gravity, and its fuse runs down. The throw, each bounce and the burst arrive as the events `grenade`, `bounce` and `burst`.
- **The M24** adds nothing to a snapshot: its `shot` event carries `weapon: 'm24'` and `through`, the frozen suits the beam passed.

## Mixed arms (protocol 16)

- **On the wire.** In a room made with `arms: 'mixed'`, `snap.arms` is each soldier's loadout in soldier order, as its place in `MIXED.pick`.
- **The mirror** sets each soldier's `arms` from it, and reads the hand out of the flags by the soldier's own loadout.
- Protocol 16 also let a pilot pick a loadout (`snap.pick`, the event `armsNext`); protocol 19 took that away.

## Endless ropes and The Hull (protocol 17)

- **Endless ropes.** A room's `lines` is true, false or the string `endless`, in `create` and in the config a mirror is built from. Nothing is added to a snapshot.
- **The Hull.** One more map a room can be made with, `hull`. The mirror builds its stars and pieces from the same data (`hullLayout`), so nothing of the room crosses the wire.

## The machine gun (protocol 18)

- **On the wire.** On a map with guns `snap.guns` has one row a gun: `[gunner's id or -1, heat, seconds of jam left]` (protocol 20 adds its aim, below).
- **The mirror** copies each row into its own `w.guns` and sets every soldier's `mount` from it.
- **Events.** `mount`, `dismount`, `jam` and `resupply`, and each shot as a `shot` with `weapon: 'mg'`.

## Use, weapons by number, and mixed arms dealt (protocol 19)

A page from before would send none of the new fields and wait for a pick that no longer comes, so the protocol is 19.

| What | On the wire |
|---|---|
| The command | Three more fields: `use` (take the machine gun in reach, leave the one you are on), `slot` (1 to 4: a weapon by its place in `SLOTS`) and `last` (the weapon held before) |
| The machine gun | A bot can be on one now, so a row of `snap.guns` may name a soldier with no pilot. `mount`, `dismount` and `jam` are as they were |
| Mixed arms | Every suit, a pilot's too, is dealt its loadout each time it is issued. The command's `arm` does nothing there, a snapshot has no `pick`, `armsNext` is gone, and `arms` (`id, pilot, arms, hand`) is sent for every suit dealt again, with `pilot` -1 for a bot's |
| A loadout | `all`: gun, blade, M24 and grenades, which a room can be made with |
| Team sizes | Team Deathmatch and Capture the Flag are 4 a side unless the room's `team` says otherwise |

## The machine gun turns all the way round (protocol 20)

- **On the wire.** A row of `snap.guns` is `[by, heat, jam, ax, ay, az]`: three more numbers, the way the gun points, a unit vector (`gun.aim`).
- **The mirror** gives them to `aimGun`, which turns the gun and puts its seat behind it. A row with no aim leaves the gun as it was.
- **The rule.** The gun aims all the way round and straight up, and down to `MG.low` (45 degrees below its deck). A bot gunner leaves after `MG.bot.stint` (40 s); nothing of that crosses the wire but `dismount`.

## A grip joins the two suits (protocol 21)

- **On the wire.** The event `slip` can carry `id, body, load`: a grip that had to hold more than the hand can (`HOLD.gripMax`) lets go, before its `release`. The rope swing's `slip` (`id, speed`) is unchanged.
- **The mirror.** A held suit's turn is the pair's: it spins with the one who holds it. Nothing new is predicted.
- **The rule.** The two suits are joined at the hand, 0.8 m apart; the pair moves and turns as one body, the held pilot twists with the move keys, and a hand closes on a body only if it could hold it.

## Bodies stay (protocol 22)

- **On the wire.** A battle's `botRespawn` (seconds a frozen bot stays out) goes in `create` and in the config of `start` when the room's world took it, and a mirror is built with it.
- **The rule.** Only Duel, Team Deathmatch and Capture the Flag in a room with no gravity take it. A pilot always comes back after the mode's own respawn. Protocol 25 moved the range to 1-120 s and the team fights' default to 60 s.

## Frozen arms disarm (protocol 23)

- **On the wire.** Bit 30 of a soldier's flags is an empty hand. `snap.arms` is sent whenever a suit carries his own arms (nothing, or what he took at his crate), as its place in `ARMS_WIRE`, -1 the battle's. The command's `take` and the event `rearm` (`id, loadout, hand`).
- **The rule.** With no gravity, frozen arms are no Out: the weapons go, and the arms thaw 4 s later, empty. A crate at each gate gives a loadout back (`take`, with Grab held beside it). Both ends build the crates from the map: nothing about them crosses.

## Grenades for everyone (protocol 24)

- **On the wire.** A battle's `grenades` (true, or absent) in `create` and in the config of `start`. A mirror built with it gets the snapshot's `gren` whatever the loadout.

## Weapons are things (protocol 25)

- **On the wire.** `snap.loose`, while any weapon floats free: `[id, kind as its place in SLOTS, x, y, z, vx, vy, vz, how many]`. `snap.kit`, while anyone has picked a weapon up or lost one: each suit's weapons as bits of `SLOTS`, 0 none. `gren` is also sent when a kit has grenades. The events `pickup` (`id, weapon, l, at`: one taken out of the air with Grab) and `loot` (`id, from, weapon, at`: off a frozen body held).
- **The mirror** keeps each loose weapon as the same object while it lives and drifts it between snapshots in `advanceMirror`, as a grenade.
- **The rule.** A frozen bot in a team fight stays out 20 s when the battle does not say (60 s until after v0.25.1; each side builds its world from its own rules, and only the server's decides), long enough to fly to it, take hold and use it as a shield or loot it.

## The crate gives back, and a blade goes in deep (protocol 26)

- **On the wire.** The command's `take` is gone. `use` beside his own crate gives a suit back what he was issued, and the event `rearm` says so as before. A blade in a suit (`in`) is kept in the frame the suit is drawn in, its tumble with it, so both ends seat it with `seatBlade`. `snap.was`, sent while any suit is disarmed or lives off what he picked up, is what each of those was issued, as its place in `ARMS_WIRE`, so the page knows what his crate owes him. The event `bump` has `blade: true` when a hilt standing out of a body met something.
- **The rule.** The crate gives no choice of arms: only what is missing of the loadout he was issued (`missing`), and weapons he picked up besides stay his. A suit whose arms have thawed takes any loose weapon, a thrown blade too.

## Magazines (protocols 27 and 28)

- **On the wire, 27.** A battle's `ammo` (the spares a suit is issued; absent: endless), the command's `reload`, and `snap.am`, a row a suit: the gun's magazines `[in it, each spare]` or 0, the M24's, the seconds of a change left, 1 while rounds are moved by hand; 0 for a suit with none.
- **On the wire, 28.** A change has stages. `snap.am` has a fifth number, bits: 1 the old magazine is dropped, not kept; 2 the gun has no magazine in it; 4 the M24 has none. `snap.mags`, while any floats free: `[id, 0 the gun's or 1 the M24's, x, y, z, vx, vy, vz, rounds]`. The events `magout` (`id, weapon, n, drop, l`: it has left the weapon; `l` the magazine it became in the room, 0 an empty one let go, -1 kept) and `magin` (`id, weapon, n`); `loaded` now comes when the weapon fires again; `pickup` with `mag` and `n` is a magazine taken out of the air.
- **The mirror** runs a change on between snapshots and drifts each loose magazine, both in `advanceMirror`.
- **The rule.** `AMMO` in `constants.js` has the seconds: out, in and ready, for a magazine kept and for one dropped. A change broken off after the old one is out leaves the weapon with none, and the next change starts from there.

## Known limits (tracked as issues)

- No full client-side prediction and reconciliation for your own body yet: only the push and the drawing of your own ropes are predicted. Fine on a LAN or a VPN, noticeable at 150 ms+.
- No lag compensation for the flash gun or the blade: you hit where the target is on the server, not where you saw it. A thrown blade is dead-reckoned between snapshots like a body.
- JSON snapshots: about 6 KB each before compression. A binary, quantized codec would cut that by about 5x.
- One process; rooms are not shared across servers.

## Everyone stopped in a room (no new protocol number)

The host's `still` stops every suit that is not a player's, between two ticks (`standStill`, `src/sim/stop.js`). A snapshot then has `still`, and from then on `stopT`. The mirror moves nothing of a stopped suit on between snapshots, and puts `stopT` on its time limit. The server tells the room with the events `sbx` (`op: 'still'`) and `log`. When the host leaves, everyone goes on.

The number stays 32, because a game from before plays on: it sees the bots stand, and only its clock runs ahead by the time they stood. A server that knows the message says so in `room` (`can`), so a newer game does not offer it on an older server.

## 33: the arenas are rooms like any other

A room's `map` may name an arena (`src/sim/arenas/`). A game from before 33 has no boxes for it and would draw another room, so it is told to update instead.

## 36: Command Mode tells the truth online

A snapshot's `orders` is one row a squad of the army the snapshot goes to, and `null` for every other army: `[kind, star, given, fire, bits, focus, lane, halves?]`. `star` is the place in the room's stars (-1 none), `given` 1 for an order somebody gave and 0 for a squad's opening place, `fire` 0 free, 1 on aim, 2 hold fire, `bits` 1 suppressing and 2 crouched, `focus` null, an enemy's id or a spot, `lane` null or the two ends of a watched lane, and `halves` the two halves' rows while the squad is split. A mirror sets each squad's order from them, so a second player on a side, the line from a squad to its star and Ctrl+Z (which puts back the last order, not the opening one) all read what the room holds. A watcher is sent no `orders`; the start snapshot follows the same rule. A game from before 36 would read a row as a kind, so it is told to update.

## The dojo online (protocol 37)

A room may be the dojo: the lobby's Dojo makes a duel there, blades only, one a side, and `create` may name `map: 'dojo'` for a duel or a team fight (`DOJO_BATTLES`); for any other battle the server keeps the default room. A page from before would build its mirror in another room, so the protocol is 37.

## 38: Command Mode is gone

Command Mode and the Hagai page were taken out of the game. The command's `order` takes only `follow`, `hold`, `gate`, `spread` and `lock` again, with `which`, `kind` and `star` and nothing else (no `half`, `id`, `at` or `undo`), and a snapshot's `orders` row a squad is `[kind, star, given]`. A game from before 38 would send orders this server refuses and read a row short, so it is told to update.

## 39: the dead talk

A page may send `say` with a line of text. The server takes it only from a player whose suit is out of the fight (not `isActive`) or a watcher, cuts it to 120 characters, takes one every 2 s a connection, and sends it to everyone in the room and its watchers as a `log` event with `say: true` (`server/room.mjs` `say`). The page opens a line for it with Enter while its ghost is out or while watching, and shows what comes back in the messages in its own style. A server from before drops the message.

## 40: signs

A snapshot's `ev` may carry `sign` events (`id, side, kind, to, at, star, which`, on the [API](API) page): a soldier showing something with his body, sent to everyone in the room, the enemy and watchers too, since anyone looking could see it. A mirror draws the arm and the light from the event alone; nothing in a snapshot's world changes. A game from before would drop the events and draw no signs.

## 41: one sword for everyone

Every room swings the same sword. A row of `snap.arcs` ends at `style`: `[id, t0, ax, ay, az, dx, dy, dz, style]`, with no wind-up, lift or neck-aim fields. A `slash` event carries no `hand`; the `sword` event and the command field `sword` are gone. The gravity rooms' shaped swing of protocols 13 and 14 (below and above) went with it.

## 42 to 50: the sword as it is now, the kick, and the handgun

`fireRate` (how fast the guns fire) was added to a room's config under 49 with no new number: it is left out at Normal, the server fires every shot, and a page that does not know it plays on. The command's `loose` (Auto grab off) the same way: a server that does not know it holds you to a surface as before.

A game from before would draw the sword wrong or send what the server no longer reads, so each has its number. The fields are on the [API](API) page.

| Protocol | What changed on the wire |
|---|---|
| 42 | One swing, no styles: a row of `snap.arcs` is `[id, t0, ax, ay, az, dx, dy, dz]`, flag bits 26 and 27 are unused, and neither the `slash` event nor the command has a `style` |
| 43 | The swing winds up: a row of `arcs` is sent from the press, and its `t0` is the tick the blade leaves. The event `strikeWindup` comes at the press, `slash` when the blade leaves, `strikeCancel` when a stagger calls it off |
| 44 | A shorter blade and a new curve for the swing, which a mirror draws by. A swing in the air turns the swinger the other way (his spin, sent as before) |
| 45 | One melee weapon: a room's config has no `swing`, every cut is the swing. A command's `push` may carry `body` |
| 46 | Both hands on the sword: the command's `both`, flag bit 26, a ninth number in a row of `arcs`, `heavy` on `strikeWindup` and `slash`, `heavy` and `perfect` on `cut` |
| 47 | The side a guard faces: `snap.guards`, a row `[id, right, up]` for each raised guard, and the command's `guardAt`; `held` on the event `guard`. The command's `thrust`. The ninth number of a row of `arcs` is the kind of swing, left out for a plain cut. The roll is gone |
| 48 | `crouch` in a room's config, which every room now has: Tuck with something under a player lowers him, and a blade meets the drawn body, a sword or a wall. The stab (`guard`, `thrust` and `slash` together), three more kinds in `arcs`, `stab` on `cut`; the event `clang`; `own` on `cut` |
| 49 | The kick: the command's `kick` (1 one foot, 2 both), `kick` and `kick2` on `strikeWindup`, the event `kick`. `soft` with `fire`: a short throw of a grenade. Grab held on an enemy at arm's length takes him with the sword out too. The page sends every press that is told once (`EDGES`) at once: before, one between two sends was lost |
| 50 | The handgun: the loadout `sidearm`, last in `ARMS_WIRE` (the others keep their numbers); the weapon `pistol`, the fifth of `SLOTS` (`slot` 5, a kit's bit 16, a loose one's kind 4). In a hand it is the M24's and the grenade's two flag bits together (`1 << 28` and `1 << 29`). Its rounds are a sixth entry of a suit's `am`, with 8 in that entry's bits for no magazine in it; a loose magazine of it is kind 2. Its shots carry `weapon: 'pistol'`, three to a pull. The brace it takes on Grab in free flight is the server's alone: a mirror is not told of it |

The kinds in `arcs`: 1 a strike with both hands, 2 a stab, 3 the long strike from above, 4 a stab right after a parry, 5 a stab with both hands, 6 that one after a parry (`arcShape` in `src/sim/blade.js`).

## Drawn where the server will be (no new protocol number)

A cut or a shot is judged on the server where the bodies are when the command arrives. A snapshot is half a round trip old when it lands and the command takes the other half, so the page draws every soldier, its own suit too, `lead` seconds further along his velocity (`advanceMirror(w, now, smooth, lead, self)`, the client passes `min(rtt, 150 ms)` and no `self`). In free flight that is nearly exact; it is wrong only round a contact or a push. Measured with `mise run lag-net` (blades in the dojo through `tools/lag-relay.mjs`): at 150 ms one way, 0 of 6 cuts landed with nobody led, 0 of 6 with only the others led, 6 of 6 with everyone led.


## Your own press stands until the server has it (no new protocol number)

A `cmd` message may carry `n`, a number the page counts up, and each snapshot to a player carries `ack`, the last of his numbers the world had stepped before it was sent. When you push, fire a rope or let go, your page moves your own suit on from where it draws you (`ownMove` in `src/net/protocol.js`), and the snapshots with an `ack` below that command, the ones sent before the server heard it, do not put you back on the old path. Corrections then close the gap over about 0.12 s, at no more than 3 m/s plus half your speed (`CORRECT`), instead of a third of the gap each frame, which at 150 ms of lag turned a rope pull into bursts of 20 to 60 m/s. Both fields are optional: a server that sends no `ack` is believed as before.
## Seeing the network

A page in a live battle sends `netstat` every 2 s (ping, jitter, snapshot gaps, how far its picture of the others jumped, fps, commands a second; `src/client/netstat.js`) and shows the same with Shift+N. The host's status page (`STATUS_TOKEN`) has a Players table with these beside what the server measured itself (commands arriving, their worst gap, late room steps), and `mise run logs` a `net` line per player every 10 s.
