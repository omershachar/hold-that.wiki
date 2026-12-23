# Credits and licences

Hold That is under the [MIT licence](https://github.com/omershachar/hold-that/blob/main/LICENSE). Everything it ships is listed here with the licence that lets it. The texts that must travel with the game are in [`public/licenses/`](https://github.com/omershachar/hold-that/tree/main/public/licenses/), which every build carries (the web page, the Docker image, the desktop app); `test/licences.test.mjs` checks they are the packages' own.

## Made with AI

AI did most of the work on this game, and it touched everything: the code, the graphics, the sounds and music, and the text. It was made with [Claude](https://claude.com/claude-code), by Anthropic, directed by Omer Shachar.

## Made for the game, MIT like the code

| What | Where it comes from |
|---|---|
| Every model, room, suit, weapon and effect | Built from code at run time (`src/client/render.js`, `sphere.js` and the files beside them). The game has no image, model or texture files |
| The music and every sound | Synthesized with WebAudio at run time (`src/client/score.js`, `audio.js`). No recorded audio, except the teaser's film |
| The teaser in the menu (`public/teaser/teaser.mp4`) | Filmed in the game; its radio voices made with Piper's en_US-libritts_r-medium voice, trained on LibriTTS-R, CC BY 4.0 (`public/licenses/teaser.txt`) |
| The arena Cargo Bay (`src/sim/arenas/cargo-bay.js`) | A list of boxes worked out from containers in [Space Base Bits](https://www.kaylousberg.com/game-assets/space-base-bits) by Kay Lousberg, CC0. None of its files are in the game. The Reactor and the Asteroid Field are the game's own |
| The icons in `public/icons/` | Drawn from the logo in `src/client/logo.js` by `mise run icons` |
| The pictures and the video in the wiki's `media/` | Filmed in the game itself (`mise run film`, `tools/advert/`). The video's captions are set in DejaVu Sans, whose licence lets it be used in any work |

## Bundled into what a player gets

| Package | Licence | Where it goes | Text |
|---|---|---|---|
| [three](https://threejs.org) | MIT | The page: everything drawn | [`three.txt`](https://github.com/omershachar/hold-that/blob/main/public/licenses/three.txt) |
| [Big Shoulders Display](https://fonts.google.com/specimen/Big+Shoulders+Display), through `@fontsource/big-shoulders-display` | SIL Open Font License 1.1 | The page: titles and buttons | [`big-shoulders-display.txt`](https://github.com/omershachar/hold-that/blob/main/public/licenses/big-shoulders-display.txt) |
| [IBM Plex Mono](https://github.com/IBM/plex), through `@fontsource/ibm-plex-mono` | SIL Open Font License 1.1 | The page: body text and numbers | [`ibm-plex-mono.txt`](https://github.com/omershachar/hold-that/blob/main/public/licenses/ibm-plex-mono.txt) |
| [ws](https://github.com/websockets/ws) | MIT | The server (its own licence file is in the Docker image's `node_modules`) | |
| [Electron](https://www.electronjs.org) and [electron-updater](https://github.com/electron-userland/electron-builder) | MIT (Chromium's own licences are packed beside the app by electron-builder) | The desktop app | |
| electron-updater's own dependencies | MIT, ISC, `argparse` Python-2.0, `sax` BlueOak-1.0.0: all permissive | The desktop app, each with its licence file in the app's `node_modules` | |
| [@modelcontextprotocol/sdk](https://github.com/modelcontextprotocol/typescript-sdk), [zod](https://zod.dev) | MIT | The MCP server, optional, not in the Docker image | |

The tools used to build and check it (Vite, Playwright, electron-builder) are not shipped.

## Adding something

A new font, picture, sound or package that ships gets a row here in the same pull request, and its licence text in `public/licenses/` if the licence asks for it to travel with copies (OFL and MIT both do). Anything without a licence that allows it does not go in.
