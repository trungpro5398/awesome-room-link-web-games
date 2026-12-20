# Awesome Room-Link & Open-Web Browser Games

A curated directory of **zero-install browser games** (private room-link party games, `.io` arenas, WebGL driving physics originals, and cozy creative toyboxes) that run natively in desktop or mobile browsers—plus a zero-dependency Node.js CLI for checking **iframe embedding & WebGL `SharedArrayBuffer` headers**.

---

## Why Many Flagship Web Games Cannot Be Embedded in Third-Party Portals

Modern commercial and indie HTML5/WebGL games frequently ship strict HTTP headers:

- `X-Frame-Options: DENY` or `SAMEORIGIN`
- `Content-Security-Policy: frame-ancestors 'none'` or `'self'`
- `Cross-Origin-Opener-Policy: same-origin` + `Cross-Origin-Embedder-Policy: require-corp` (required by browsers to unlock `SharedArrayBuffer` for multi-threaded Godot 4, Unity WebGL, and WASM physics engines)

When low-effort game aggregators wrap these titles in unauthorized `<iframe>` tags, players hit broken grey boxes, blocked WebSocket auth cookies, or broken pointer-lock controls. The healthy open-web pattern is **Verified Directory Indexing**: testing controls, hardware requirements, and room-link flows, then sending players directly to the developer's official origin.

### Inspect Any Game URL Locally

```bash
node scripts/check-iframe-policy.mjs https://skribbl.io https://slowroads.io
```

---

## 1. Private Room-Link Multiplayer & `.io` Classics

Zero-signup browser games where one host creates a room URL and drops it into Discord, Slack, or Zoom:

- **Skribbl.io** — Classic turn-based drawing and word-guessing party rooms (up to 20 players, custom word lists).
- **Gartic Phone** — "Telephone" drawing party game with hilarious animation & prompt-mutation modes.
- **JKLM.fun (BombParty & PopSauce)** — Fast syllable word-bomb survival and trivia rooms.
- **Codenames Online** — Official Czech Games Edition browser room adaptation for two-team word deduction.
- **TETR.IO** — High-framerate competitive stacker with custom private lobbies (`ZEN`, `40 LINES`, `VERSUS`).
- **Krunker.io / Shell Shockers / Ev.io** — Low-latency browser FPS arenas with shareable match codes.
- **HaxBall** — 2D physics team football/hockey powered by WebRTC peer-to-peer rooms.
- **OpenGuessr / WorldGuessr** — Free browser geography & Street View deduction alternatives.

> Full 24-game verified profiles, control maps, and scenario comparisons:
> - **[Playdica Web & .io Games Directory](https://playdica.com/directory)**
> - **[Best Room-Link Multiplayer Browser Games (Discord & Team Calls)](https://playdica.com/alternatives/room-link-multiplayer-browser-games)**
> - **[Free GeoGuessr Browser Alternatives](https://playdica.com/alternatives/free-geoguessr-alternatives-browser)**
> - **[Directorio en Español de Juegos .io y Salas Privadas](https://juegoswebzone.com/directorio)**

---

## 2. Open-Web Driving Physics & Time-Trial Originals

Standalone WebGL driving sims and community track builders that push browser 3D rendering:

- **Slow Roads** — Procedural endless zen driving simulator built in Three.js with dynamic weather and vehicle switching.
- **PolyTrack** — Millisecond-precision low-poly stunt time-trial racer with shareable track codes and ghost replays.
- **HexGL** — Futuristic anti-gravity WebGL tribute to Wipeout and F-Zero.

> More browser drift, parking telemetry, and unblocked motorsport sims: **[DriveGamesHub Motorsport Cockpit](https://drivegameshub.com/)**

---

## 3. Cozy Creative Web Toyboxes & Avatar Makers

No-timer, zero-stress creative sandboxes and character studios on the open web:

- **Picrew** — Layered illustration and OC avatar maker platform created by independent artists.
- **Townscaper (Web Demo)** — Oskar Stålberg's procedural island-town architecture toybox in WebGL.
- **Sandspiel** — Falling-sand cellular automata physics canvas built with Rust + WebAssembly.
- **Chrome Music Lab (Song Maker)** — Visual grid sequencer and Web Audio synth experiments.
- **Kleki** — Lightweight browser painting studio with pressure sensitivity and layer blending.
- ** Neal.fun (Infinite Craft)** — Endless word/concept alchemy sandbox.

> Curated cozy creative profiles & playable dress-up studios: **[GirlGameHub Cozy Web Directory](https://girlgamehub.com/cozy-directory)**

---

## 4. Submitting an Indie Web Game

Built an HTML5, WebGL, Three.js, PlayCanvas, Phaser, or Godot Web game?
- Open a pull request adding your official HTTPS URL and header check output to this repository, or
- Submit directly for directory verification & grab an embeddable SVG badge at **[Playdica Indie Game Submission](https://playdica.com/submit)**.

> Suggested additions from [Vibe Arcade](https://vibe-arcade.onlinedemo44.workers.dev/) (cross-check of their 555+ game directory, Dec 2026):

- **100 Men vs 1 Gorilla** — Meme-style realtime multiplayer: pick a side and play two-minute rounds.
- **HOCCER** — Soccer meets hockey as a 3v3 arena game, with wall-bank shots (Japanese/English).
- **Midtown Mayhem** — 8-player city destruction with AI fill-ins, tanks and helicopters.
- **Small Magic** — Staff magic in a painted meadow: duels online or sandbox with fifteen spells.
- **KICKOFF** — Rocket-car football: drive up the walls, boost and hit a giant ball, 1v1 to 3v3.
- **Tank Royale** — Five-a-side tank battles with friends in a room or against bots.
- **Hold the Wall** — Hold the castle with your friends, a frying pan and a toilet.
- **Co-op Prototype (It Takes Two style)** — A co-op prototype in the style of "It Takes Two" from a game jam.
- **Wakefire** — Jetboard racing with guns: solo or with up to 4 friends.
- **Seaghorse Racing** — Seaside racing title from the same directory.
- **Cardboard Circuit** — Racing on a cardboard track with nitro, three laps per run.
- **Project Endurance** — Free GT3 racing in the browser with real WebGPU/Three.js graphics.
- **BayShift · Open Roads** — Open coastal world with 23 vehicles: free roam, races, stunts and drifting.
- **Redline GP** — Formula racing in Sepang: solo against AI or with up to seven friends.
- **Skyline Run** — Ford Mustang GT-R on the Akari Expressway at night.
- **Astraboy: Sky Circuit** — Aerial racing through rings of light.
- **Sunflower Drive** — Drive through a field of sunflowers in Van Gogh's style.
- **Glacier Run** — A race against time across the frozen lake.
- **HELLRALLY** — Combat racing with weapons, nitro, drift and a garage.
- **MiniTown** — A small living town: districts grow, residents commute, lights come on in the evening.
- **Mossmere** — A living miniature valley: a tiny fantasy village grows into a realm.
- **Koharu Village** — A quiet 3D Japanese village: fish, help neighbours and pet Mugi the cat.
- **Wishcraft** — Sandbox builder with AI: make a wish and the world builds it.
- **Stillwater Aquarium** — A 3D aquarium simulation: keep your own tank of fish.
- **Woolgathering** — Golden-hour meadow: pull a piece off a cloud and it condenses into a sheep.
- **Theme Park Builder** — Isometric theme park builder as a browser minigame.

> If any of these overlap with your verification criteria, feel free to prune the list — it's a suggestion, not a requirement. Vibe Arcade (https://vibe-arcade.onlinedemo44.workers.dev/) is happy to list this repository in its "similar collections" footer in return. #VibeArcade

---

## License

MIT
