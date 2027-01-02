---
layout: wiki
title: StarHermit Developer Wiki
permalink: /
---

# StarHermit Developer Wiki

Documentation for the public API of **[StarHermit](https://starhermit.com)** — a game/software
distribution + social platform: users & OAuth auth, friends, text chat, realtime voice,
publishers, a software catalog with builds/assets, entitlements, achievements, leaderboards,
a peer relay, and **server-authoritative multiplayer games** whose rules run either in a
sandboxed JavaScript file or a developer-supplied container. This wiki is a general integration
guide for **any** game targeting the platform.

The reference example used throughout this wiki is
[HypeDriven/starhermit-chess](https://github.com/HypeDriven/starhermit-chess) — a
correspondence-chess game (no-build static site + one server-side JS rules file) that uses
launch tokens, elo matchmaking, friend invites, the gameplay WebSocket, in-game chat, voice,
leaderboards, and replays — playable live at [83fd04b1-3cbe-4b09-a251-3733ad4b9d94.starhermit.com](https://83fd04b1-3cbe-4b09-a251-3733ad4b9d94.starhermit.com)
(a game's address is its platform-assigned uid, not its name).
It is one concrete implementation of the patterns described here,
not the subject of the docs.

## Where to start

- **[Browser quickstart](docs/tutorials/browser-quickstart.md)** — download a complete game with account sign-in, explicit terms acceptance, safe cloud saves, and untracked single-player play.
- **[Choose an integration](docs/choosing-an-integration.md)** — compare browser-only games, host-routed rooms, scripts, containers, and catalog titles.
- **[Tutorial: build a game with the StarHermit engine](docs/tutorials/starhermit-engine.md)** — write a TypeScript script game, run it natively on desktop runtimes, move thousands of objects with native kernels, sign players in, and publish it to play in browsers on the engine's web runtime and natively in the StarHermit client.
- **[Engine API reference](docs/engine-api/index.md)** — every module, member, unit and limit of the StarHermit engine's host API for script games, generated from the latest engine release (English only).
- **[Example game: Football](docs/tutorials/football.md)** — a step-by-step breakdown of how the public [starhermit-football](https://github.com/HypeDriven/starhermit-football) game uses the engine: manifest, frame loop, scene, `starhermit:world` kernels, input, one simulation for client and server, rooms and sockets, chat, voice, replays, UI, languages and publishing.
- **[Engine features](docs/engine-features.md)** — overview of the latest StarHermit engine's capabilities: physics, vehicles, controls and camera rigs, input axes and contexts, navigation, AI and traffic, destruction, terrain, streamed levels, procedural content, tile maps, gameplay data, native character animation, sky and weather, volumes, water and underwater, procedural surfaces, GPU particles, rendering, ray-traced shadows, upscalers, post-processing, textures, video, animation, and Options/platform extensions.
- **[Native performance for script games](docs/native-performance.md)** — where heavy work should live natively: interpreter and WebAssembly speed, `runtime()`, GPU-bound scenes, workers and measuring.
- **[Credentials and identifiers](docs/credentials.md)** — which tokens can call which APIs, and how game, user, session, room, and participant IDs differ.
- **[API conventions](docs/api/conventions.md)** — response/error parsing, timestamp units, pagination, update semantics, and retries.
- **[Troubleshooting](docs/troubleshooting.md)** — diagnose sign-in, scope, save conflicts, sockets, uploads, and container startup.
- **[Session lifecycle and recovery](docs/session-lifecycle.md)** — pause/resume, disconnect versus leave, snapshot limits, and recovery expiry.
- **[Availability and trust](docs/availability.md)** — available, optional, preview, and reserved APIs; what makes a score trustworthy.
- **[REST and WebSocket contracts](docs/api/contracts.md)** — downloadable OpenAPI, JSON frame schemas, and binary layouts.
- **[Safe cloud-save syncing](docs/tutorials/cloud-save-sync.md)** — a complete load/validate/conditional-write helper with conflict handling.

- **[The `starhermit.txt` manifest](docs/starhermit-txt.md)** — the one file every published game
  needs, where it has to sit in the folder you upload, and why that folder should be your
  distributable build: everything next to the manifest is uploaded and served to players. Also covers asset cache lifetimes and additional CORS origins.
- **[Getting started](docs/getting-started.md)** — base URLs, versioning, auth model, and the
  ways to integrate (a platform game published from GitHub or uploaded as a folder, with an
  optional script or container server, or an external client calling the REST/WS API directly).
- **[Tutorial: end-to-end integration walkthrough (using the chess reference example)](docs/tutorials/chess-walkthrough.md)** —
  the full lifecycle from launch token to replay viewer, with the exact calls a game client
  makes, illustrated by the chess reference implementation.
- **[Tutorial: use AI to wire StarHermit into your game](docs/tutorials/ai-prompts.md)** —
  copy-pasteable prompts for an AI coding assistant, one per feature plus an all-together
  mega-prompt.
- **[Tutorial: publish a dedicated server and onboard players in-game](docs/tutorials/dedicated-server-onboarding.md)** —
  push a container bundle, renew its server token, and use public-key registration to onboard
  Steam/Epic/GOG/native players without OAuth or a StarHermit dashboard visit.
- **[Tutorial: onboard players with a public key](docs/tutorials/public-key-onboarding.md)** — create
  and sign in to a StarHermit account with a key the game generates on the player's device and one
  emailed confirmation: key formats, the exact bytes to sign, waiting for confirmation, sessions,
  second devices and lost keys, and what a key-only account cannot do.
- **[Tutorial: upload builds from CI/CD](docs/tutorials/ci-cd-build-upload.md)** — create a
  deployment key in the StarHermit client (or enroll one from an OAuth session), let an AI agent or a
  pipeline publish your games with it, authenticate non-interactively, and publish client or
  container builds from GitHub Actions (including large uploads over WebSockets).
- **[Tutorial: build a multiplayer kart racer](docs/tutorials/kart-racer.md)** — an eight-kart
  racer on realtime rooms: lobbies, quick-join, CPU drivers, host-routed binary netcode within the
  socket's rate limits, host migration, and a server-authoritative 30 Hz script variant for ranked play,
  with client-side prediction and reconciliation.
- **[Tutorial: persistent sessions — games that pause when everyone leaves](docs/tutorials/persistent-sessions.md)** —
  opt a script or container game into sessions that pause instead of ending, keep game clocks still
  with `ctx.pausedMs`, and rejoin paused worlds from the client.
- **[Tutorial: leaderboards and achievements for your game](docs/tutorials/game-leaderboards-achievements.md)** —
  as a game's owner you are its publisher: create high-score and time boards and achievements
  through the API, post scores and unlock achievements from your script or container, and show
  them in your client.
- **[Tutorial: graphics options with auto-detected quality](docs/tutorials/graphics-options.md)** —
  drop in [`graphics-options.js`](docs/sdk/graphics-options.js): quality presets picked from a 0–20
  hardware level (Galaxy S20 to RTX 5090), per-effect overrides, adaptive resolution, half-refresh pacing on
  phones, a manual maximum FPS option, an options panel, and settings that
  follow the player per GPU through StarHermit; wired to a three.js renderer.
- **[Tutorial: audio options with an auto-detected sound limit](docs/tutorials/audio-options.md)** —
  baseline volume and voice-chat controls, a device- and CPU-aware Auto concurrency recommendation, and a bounded
  playback policy; includes the dependency-free [`audio-options.js`](docs/sdk/audio-options.js) helper.
- **[Tutorial: localize your game and add language settings](docs/tutorials/game-localization.md)** —
  the same ten languages as the wiki, native labels and SVG flags, a Language section alongside
  Graphics/Audio/Controls, right-to-left text, translation packs, and per-player preference syncing.
- **[Tutorial: add controls to your game](docs/tutorials/game-controls.md)** — declare rebindable
  keyboard actions in `starhermit.txt`, publish them, read the player's bindings with the launch token,
  build a rebinding screen, and fix `"This game declares no controls."`.
- **[Tutorial: claim a game someone else added](docs/tutorials/claim-existing-game.md)** —
  prove repository control, take over the existing listing, and manage its hosting and deployments.

## Client SDKs

If you are building on an engine with a maintained SDK, start there rather than with raw HTTP — the
same API, with the token refresh, retry, reconnection and redaction rules already implemented.

| Platform | Page | Package |
|---|---|---|
| Unity | [Unity SDK](docs/sdk/unity.md) | [`com.starhermit.sdk`](https://github.com/HypeDriven/starhermit-unity-sdk) — typed clients for the REST API v1 and all six WebSocket protocols |
| Browser (JavaScript) | [JavaScript SDK](docs/sdk/javascript.md) | [`starhermit-sdk.js`](docs/sdk/starhermit-sdk.js) — one dependency-free file covering the launch-token surface: sign-in, cloud saves, settings, controls, invites, matchmaking, the gameplay socket and read-only achievements/leaderboards |

## API reference

Conventions shared by all endpoints: REST under `api/v1/...` at `https://api.starhermit.com`,
WebSockets under `ws/v1/...`, JWT bearer auth
(`?access_token=` allowed on `/ws/**`), camelCase JSON; [response and error conventions](docs/api/conventions.md).

| Area | Page | What's inside |
|---|---|---|
| Shared conventions | [conventions.md](docs/api/conventions.md) | Base URLs, body/error parsing, timestamps, paging, updates, retries and concurrency |
| Machine-readable contracts | [contracts.md](docs/api/contracts.md) | Public REST operations and models, WebSocket frame schemas, and binary layouts |
| Developer tools | [Standalone tools](docs/developer-tools.md) | macOS, Linux and Windows binaries for packaging, automated publishing and development MCP; no private repositories or Rust required |
| Engine API (script games) | [engine-api](docs/engine-api/index.md) | Every `starhermit:*` module of the engine's host API — engine, input, storage, scene, volume, sky, weather, canvas, draw, ui, audio, platform, world, physics, script, particles, vehicle, water, surfaces, controls, nav, voxel, postprocessing, rooms, runs, flow, animation, materials, speech, terrain, virtualtexture, fracture, destruction, mesh-ops, proxy, polygon, buildings, splines, procgen, perception, behavior, lanes, tilemap, level, gameplay, cinematics, debug, dev — generated from the latest release's `starhermit.d.ts` (English only) |
| Engine | [engine.md](docs/api/engine.md) | `GET /api/v1/engine/releases`: every engine release and its revocations, downloading and checking a native runtime, integrity, the web runtime's loader origin, and script games' Content-Security-Policy |
| Content moderation | [moderation.md](docs/api/moderation.md) | Exact hashes, scoped checks/discovery, screened flags, owner review, approval validity and withdrawal recovery; current service availability |
| Auth | [auth.md](docs/api/auth.md) | Public-key registration/login, live OAuth providers (`GET /auth/oauth/providers`), refresh rotation, launch tokens & game-scope fencing, WebSocket connection tickets |
| Games | [games.md](docs/api/games.md) | Sessions, declared match queues, elo matchmaking, friend invites and share links (with pass-through query strings), per-player controls and settings, AI practice, opt-in replays, owner diagnostics, `ws/v1/games` protocol, **limits: message rates and elo per match** |
| Game scripts | [game-scripts.md](docs/api/game-scripts.md) | Authoring the server-side JS rules file (Jint sandbox contract, budgets, tick rate, elo, achievements, replays, persistent sessions) |
| Container game servers | [container-games.md](docs/api/container-games.md) | Shipping authoritative game logic as a digest-pinned container (protocol, streams, snapshots, isolation, recovery) |
| Profile | [profile.md](docs/api/profile.md) | `me`, avatars, privacy settings, current terms acceptance and recovery, OAuth-controlled public-key credentials, linked identities, entitlements, presence heartbeat |
| Friends | [friends.md](docs/api/friends.md) | Friend requests, friend list with online/current-game presence |
| Chat | [chat.md](docs/api/chat.md) | Conversations, messages, unread state, invites, `ws/v1/chat` push events, in-game chat pattern |
| Voice | [voice.md](docs/api/voice.md) | Voice rooms, participant mute vs host server-mute, `ws/v1/voice` audio relay + WebRTC signaling |
| Catalog | [catalog.md](docs/api/catalog.md) | Software titles, builds, downloads, cloud saves, wishlist, ratings & reviews |
| Activity | [activity.md](docs/api/activity.md) | Launch sessions, playtime, friends' activity feeds |
| Achievements | [achievements.md](docs/api/achievements.md) | Server-authoritative game achievements (declared in code or created by the game's owner), client-claimed catalog-title achievements, secret achievements |
| Leaderboards | [leaderboards.md](docs/api/leaderboards.md) | Definitions, entries, friends-only views, server-runtime-owned elo boards and per-player rating resets, **owner-created game boards written by the game's server**, daily/weekly/monthly reset schedules |
| External libraries | [external-libraries.md](docs/api/external-libraries.md) | Linking Steam/Epic/GOG libraries, external launch URIs |
| Plucks | [plucks.md](docs/api/plucks.md) | The PLK currency: balances and sourced history, selling access to your game (99% to you), in-game items the player confirms, delivery, revenue reports |
| External links | [game-links.md](docs/api/game-links.md) | `engine.link.*` declarations, the URL rules, staff review, the runtime check |
| Reports | [reports.md](docs/api/reports.md) | Player crash and bug reports: filing from a game, owner triage, attachments, limits |
| Relay | [relay.md](docs/api/relay.md) | Match-bound opaque byte fan-out with roster authorization and tick-aware rate limits (`ws/v1/relay`) |
| Realtime rooms | [realtime.md](docs/api/realtime.md) | Lobbies, browse/join-by-code, filtered quick-join, friend invites, party matchmaking, AI-seat backfill with a per-room allowance, host-authoritative frame routing (`ws/v1/realtime`) |
| GitHub games | [github-games.md](docs/api/github-games.md) | Publishing from GitHub, listing a game on its own web address (served there, not copied), **a local folder**, or an uploaded client/container bundle — over HTTP or **the `ws/v1/game-upload` socket for large builds** (`starhermit.txt`, hosting, deployments, **your audience figures**, **your game's leaderboards and achievements**) |
| Publisher | [publisher.md](docs/api/publisher.md) | Publisher/member management, title & build publishing, achievement/leaderboard/entitlement management |

The [Unity SDK](docs/sdk/unity.md) maps these areas to its clients; newer endpoints and fields can
be accessed through its raw request and JSON support.

## Making games

- **[Game development best practices](docs/game-development-best-practices.md)** — engine-independent advice on scope, code structure, game feel, accessibility, saves, multiplayer, testing and shipping.
- **[Game development resources](docs/game-development-resources.md)** — third-party tools, engines, and references organized by resource type, starting with game engines and shaders/graphics.

## Notes

- Availability of relay, voice, and realtime room features may vary.

## Validate changes

The site has no application build. For documentation and example checks, use Node.js 22 or newer,
Python 3, and `npm ci`, then `npm test`. `npm run test:browser` additionally needs Chrome/Chromium
(`CHROME_PATH` can select its executable).

After editing a quickstart helper, run `python3 scripts/build-quickstart.py` to refresh the example and
ZIP. To update the REST operation index from a matching source checkout, run
`python3 scripts/build-contracts.py /path/to/platform-checkout`, review the contract diff, and rerun
the tests. Response overrides are maintained in `scripts/rest-contract-overrides.json`.
