# Hosting a game

Running Hold That on a machine of yours so other people can play on it. It needs [mise](https://mise.jdx.dev) and [Docker](https://docs.docker.com/engine/install/), from a clone of this repository. `npm ci` once, then the commands below.

## The commands

Every one runs without a prompt and can be run again safely.

| Command | What it does |
|---|---|
| `mise run up` | Builds the game, runs every unit test, starts the server in the background and prints where it is, or replaces the running one with what is checked out. It stays up when you log out and comes back after a reboot. It exits 0 only once the new version answers |
| `mise run status` | Is it up, which version, how many are connected, the addresses to give people, and the link to your status page (the link is its key: it is printed whole only in a terminal, never with `--json`) |
| `mise run eyes` | Everything on one screen: this checkout, the live game and whether it is behind it, GitHub (pull requests, workflow runs, the latest release, open issues), sizes. It only reads; `--json` for a script |
| `mise run logs` | What the server has printed: one line when someone joins, a battle starts or ends, someone drops. `-f` keeps following, `-n 500` shows more. Times are UTC |
| `mise run console` | The host's view in tmux: status across the top, the log and the containers' load under it. Run it again to come back; `Ctrl-b d` leaves it running. Run with no terminal, it starts the tmux session and says how to attach |
| `mise run share on` / `off` | Open or close a public link for someone outside your network (below). `share on` prints the link on its first line |
| `mise run stats` | Measure what a game costs to host (below) |
| `mise run down` | Stop it, and close the public link. Everyone in a battle is dropped |
| `mise run rollback` | Put the previous version back, when an update went wrong |

To update: `git pull && mise run up`. People in a battle are dropped for the few seconds the swap takes, and the page reconnects on its own.

## Who can reach it

`mise run status` lists the addresses that exist on your machine.

| The other person is | Give them | What it takes |
|---|---|---|
| On the same machine | `http://localhost:8790/` | Nothing |
| On your [Tailscale](https://tailscale.com) network | `http://<machine>.<tailnet>.ts.net:8790/` | Both machines on the tailnet, and its access rules letting them reach yours |
| On the same Wi-Fi or LAN | `http://<this machine's address>:8790/` | Your firewall letting port 8790 in |
| Anywhere else | The link `mise run share on` prints | Nothing on their side |

They open the address in a browser, or type it on the Multiplayer screen of the desktop app. One of you makes a room and reads out its four-letter code, or presses Copy link beside it and sends the link (`/r/CODE` on your address): it opens the game straight in that room.

A page served over plain `http` cannot keep a phone's screen awake during a battle, so there the phone sleeps on its own timer; over `https` or on `localhost` it can.

**Someone outside your network.** `mise run share on` starts a [Cloudflare quick tunnel](https://try.cloudflare.com/) beside the game and prints an `https://<four-words>.trycloudflare.com/` address. It is free and needs no account, no open port and no change to a firewall: the tunnel dials out.

- Anyone who has the link can play on your machine until `mise run share off` or `mise run down`. There are no accounts; a private room is private by its code only.
- The tunnel joins Cloudflare in some city, and players enter it in the one nearest them. When those differ every message crosses Cloudflare twice more: from Israel, a tunnel that joined in Marseille cost about 150 ms of round trip against 65 in Tel Aviv. So `share on` uses HTTP/2 (which lands near far more often than QUIC) and opens the tunnel again, up to six times, until it joins in the city where people near this machine enter, and says where it joined.
- The address is new every time, and the tunnel is not restarted after a reboot, so a link never comes back on its own.
- Cloudflare offers quick tunnels for testing, with no promise of uptime. For friends on a game night it is right; for a server that is always public, use a named tunnel on a domain of your own.
- Play goes host → Cloudflare → player, so it adds a little delay next to a direct address. People who can use a tailnet or LAN address should.

**On Windows**, run it inside WSL, from a clone in the Linux home. `localhost` on the same PC always works; phones and other machines reach it only with WSL's mirrored networking (`networkingMode=mirrored` under `[wsl2]` in `%UserProfile%\.wslconfig`, then `wsl --shutdown`) and the port allowed through the Windows firewall.

## What it costs

No money: the game, Docker, a tailnet and the quick tunnel are all free. What it uses is network and a little of one CPU core. `mise run stats` measures it on your machine, on a server of its own, in about a minute; these are from one run (two players a battle who move and shoot the whole time; one player's share shown):

| Battle | Soldiers | Down, kbit/s | Up, kbit/s | MB an hour, one player | Server CPU, one core |
|---|---|---|---|---|---|
| Duel | 2 | 11 | 19 | 14 | 11% |
| Dead Orbit | 52 | 20 | 19 | 18 | 12% |
| Capture the Flag | 12 | 34 | 19 | 24 | 13% |
| Team Deathmatch | 12 | 40 | 19 | 27 | 13% |
| Co-op drill | 80 | 104 | 19 | 55 | 15% |
| Versus | 80 | 158 | 19 | 80 | 17% |

- The host carries every player's share: three people in a Team Deathmatch are about 80 MB an hour through the host's connection.
- A first visit downloads the page, 1.9 MB (about 1.1 MB wherever it is compressed on the way). After that the browser keeps it.
- The server holds about 25 MB of memory idle and about 120 MB after many battles. An open tunnel with nobody on it moves about 1 MB an hour.
- Cheapest on the network: a Duel, then Dead Orbit. Most expensive: the two 80-soldier battles, which cost four to seven times a Team Deathmatch.
- The numbers leave out TCP/IP and TLS headers; add about a tenth.

## What a room costs

`mise run load` (or `node tools/load.mjs`) measures it, on a server of its own, with scripted players: no browser, nothing from the live game. For each combination of people per room, soldiers per room and rooms at once it starts a fresh server on a free port with temp folders, makes the rooms, takes sides, starts the battles and sends commands at the page's rate (30 a second) for 20 seconds. `--quick` is a short matrix (about a minute); `--noise light|heavy` (or `board=12,add=0.5,...`) also uses the Board, Tell us, play moments, the status page and the page's own files on the same server while the battles run, each combination run quiet and then noisy, back to back; `--json run.json` keeps a run with the machine described (CPU, cores, RAM, Node, OS, the game's version and protocol); `--compare a.json b.json` lays two runs side by side, so the same measurement on two machines can be read together. The default matrix takes about 12 minutes.

One run, on a shared 4-core cloud machine (AMD EPYC, 8 GB, other work running beside it; the scripted players ran on the same cores, so on a quiet machine the CPU is lower), game 0.63.1. CPU is the server process as a share of one core. Network is per player, after compression, without TCP/IP headers. Memory is the server's resident set at its peak.

| People | Soldiers | Rooms | CPU, % of a core | Memory peak, MB | To each player, kbit/s | Step mean, ms | Step worst, ms |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 2 | 8 | 1 | 14 | 106 | 30 | 0.5 | 10 |
| 8 | 40 | 1 | 36 | 123 | 110 | 1.3 | 13 |
| 16 | 80 | 1 | 61 | 149 | 253 | 2.3 | 18 |
| 8 | 40 | 4 | 76 | 160 | 113 | 0.8 | 7 |
| 16 | 80 | 4 | 145 | 185 | 264 | 1.5 | 9 |
| 8 | 40 | 8 | 123 | 177 | 122 | 0.6 | 6 |
| 8 | 80 | 8 | 169 | 302 | 202 | 1.5 | 9 |

- **What costs the CPU is soldiers, then rooms; people add little.** One room of 8 soldiers is about 14% of a core; 40 soldiers 30 to 40%; 80 soldiers 40 to 60%. Going from 2 to 8 people in the same room added 2 to 7 points.
- **Network per player grows with soldiers, not with people:** about 30 kbit/s to a player in an 8-soldier room, 100 to 150 in a 40-soldier room, about 250 in an 80-soldier room. What a player sends is the same 19 kbit/s whatever the room.
- **Memory is about 100 MB for the server alone**, 120 to 190 MB with up to four rooms or eight of 40 soldiers; eight 80-soldier rooms took 180 to 500 MB.
- **A room step takes 0.5 to 2.3 ms on average**, inside the 8.3 ms that a visit of the 120 a second timer allows; the worst steps (5 to 20 ms) are what makes a visit late. Late visits: 1 to 3 of about 2,700 up to four rooms of 40 soldiers; 9 to 15 with eight rooms of 40 or four of 80; 67 to 94 of about 2,400 (3 to 4%) with eight rooms of 80.
- **Where it gave out on this machine:** eight rooms of 80 soldiers (640, the server's default cap) used more than one core and the snapshots to each player fell from 20 to 16 a second with 8 people a room and to 11 with 16 (the server skipped snapshots to players it could not keep up with). Four 80-soldier rooms held 20 a second; plan a core and a half for it.
- The tool raises the server's per-address budgets (every scripted player comes from one address), so it measures the machine, not the live game's limits.

Run it on the machine you intend to host on, keep the JSON, and compare it with this one.

### What the extras cost the rooms

The Board, Tell us, play moments and the page's own files are served by the same single thread that steps the rooms. One run with `--noise heavy` (about 20 requests and 3 to 6 MB a second, far above today's real use), each combination quiet then noisy, on the same kind of shared machine, game 0.63.1:

- With one room, or four rooms of 8 people and 40 soldiers: no difference that could be measured. Snapshots stayed at 20 a second to every player.
- The biggest rooms (16 people, 80 soldiers, four rooms, already using 90 to 150 % of a core) got about 10 % slower steps and more late visits with the extras on (119 to 180 of 2,267 in one run, 6 to 19 in its repeat).
- What takes the time is the Board's pictures and films and the page's big files: nearly all the bytes (about 689 of the 716 MB moved) are read and written back through that one thread. Tell us notes and Board changes are heavy for a request but rare.
- The machine was shared and busy, and two runs of the same pair differed by up to 10 points of CPU: only a difference that shows in both runs means anything. The cost grows with the number of rooms, not with the extras alone.

If it ever matters, this is the order in which taking things off the game's thread would pay, most first:

1. Pictures, films and the page's files, from a static file server or a CDN in front (the Board's `pics/` folder on one): about 96 % of the bytes and the longest waits, and no rule or protocol touched.
2. Tell us, in a small process of its own or a mail or queue endpoint: the largest single bodies, parsed on the game's thread; rare, so a small win.
3. The Board's changes, in a process that owns `board.json`: each change clones and writes the whole Board, which grows with its notes (150 at most).
4. Play moments, batched and appended without blocking: a synchronous disk write per batch, growing with the number of players.
5. The status page and Board reads: leave them, they cost almost nothing.

Not measured: light noise on its own, one endpoint at a time, real pictures (the tool sends random bytes, which do not compress), a browser, and more than four rooms. The scripted players ran on the same machine and took CPU from the server in both halves of every pair.

## Settings

Put them in a file named `.env` next to `compose.yaml` (git ignores it), then `mise run up`. The tasks and the server read the same file.

| Setting | Default | Meaning |
|---|---|---|
| `PORT` | `8790` | Where the game is served |
| `PORT2` | `5174` | A second port for the same game; set it to another free port if 5174 is taken |
| `MULTIPLAYER` | `1` | `0` serves single player only |
| `MAX_ROOMS`, `MAX_CLIENTS` | `32`, `256` | Caps for the whole server |
| `MAX_SOLDIERS`, `MAX_SOLDIERS_PER_IP` | `640`, `240` | The soldiers, bots and people, of every room not yet over: on the whole server, and in the rooms one address opened (about eight full 40-against-40 rooms, and three for one address). A room that would not fit is refused with a sentence saying so, and the status page counts the refusals |
| `ALLOWED_ORIGINS` | empty: any | Comma-separated page origins that may connect |
| `STATUS_TOKEN` | made by `mise run up` | The key of the host's status page on `/status`. `mise run up` makes it once, keeps it in `.env` (mode 600) and never prints it; `mise run status` in a terminal prints the link with it. Your own must be at least 16 characters, or the page stays off. A line `STATUS_TOKEN=` with nothing after it keeps the page off. The page shows how the server is doing: how long a room takes to step, how big its snapshots are, how often the room timer ran late, and the most soldiers it has held |
| `INBOX`, `INBOX_DIR` | `./inbox`, on | Where players' reports land (Tell us): their words, a picture, and a name, a contact and a voice note if they gave them. Read them with `mise run inbox`. `INBOX` names another folder; `INBOX_DIR=` turns reports off. Through `mise run share` every player arrives from one address, so the five reports in ten minutes are for all of them together |
| `BOARD_DIR` | `/app/inbox/board`, on | Where the Board on the title is kept: `board.json`, and `history.jsonl` with every change. Anybody who can open the game can write on it. Empty: no board |
| `JOURNEY_DIR`, `JOURNEY_MAX_MB` | empty: off, `50` | Where anonymous play moments are kept (the first move, the first freeze, a match won or lost), one file a day, `journey-YYYY-MM-DD.jsonl`; past the cap the oldest days are deleted. No name, no address, no text. Players can turn it off in Settings, Extras, "Play moments" (a browser that sends Do Not Track starts with it off). Not set: nothing is kept and the page sends nothing. Read it with `node tools/journey-report.mjs <folder>`; what is and is not collected is in AGENTS.md |
| `DIAGNOSTICS`, `LOGS_TOKEN` | `0`, empty | The page's own diagnostics log; see "Server settings" in the [Developer guide](Developer-guide) |

**Players' reports are on by default, and they are other people's data.** A report can hold a player's voice, a name and a contact. When you host for people outside your own home, tell them their reports come to you, keep the inbox folder to yourself, and close reports when you are done with them (`mise run inbox status <id> merged`, or `declined`, deletes the voice). If you do not want to hold any of it, put `INBOX_DIR=` in `.env`: the game then offers no report. The folder also holds `tries.log`, a line for each report tried, kept to 1 MB with one older copy `tries.log.1`; a refusal for too many reports leaves no line.

The Board folder (`BOARD_DIR`) belongs to one server at a time: it holds a `board.lock` with that server's process number, and a second server started on the same folder refuses it. A voice note recorded for the Board and never put on a note is deleted after an hour.

## For a script or an AI agent

`mise run -q status --json` prints one object and nothing else:

```json
{
  "running": true, "version": "0.11.4", "protocol": 10, "multiplayer": true, "rooms": 1, "clients": 2, "port": 8790,
  "container": { "state": "running", "health": "healthy", "since": "Up 3 minutes" },
  "addresses": [
    { "who": "this machine", "url": "http://localhost:8790/" },
    { "who": "anyone on your tailnet", "url": "http://host.example.ts.net:8790/" }
  ],
  "share": { "on": false, "url": null }
}
```

| | |
|---|---|
| `running` | What the server itself answered on `GET /api/info`, so it is true however the server was started |
| `container` | Null when Docker is not what runs it |
| `mise run -q stats --json` | The cost table above as numbers |
| `node tools/host.mjs --require` | Exits 1 when the game is down |

## The server image

Each release also publishes the server as a container image, `ghcr.io/omershachar/hold-that-server`, tagged with the version and `latest`. It is built from the repository's Dockerfile: the game page and the room server, on port 8790, with a health check on `/healthz`, and without the MCP tools.

## Without Docker

`npm run build && npm start` runs the same server in the foreground, for trying a change. Nothing restarts it and `logs`, `down` and `rollback` do not apply; `status` still works.
