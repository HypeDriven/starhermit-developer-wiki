# GitHub Games

Publish a game from a GitHub repository onto [StarHermit](https://starhermit.com), or list a web game you already host elsewhere. For repository games, the platform reads `starhermit.txt`, clones the repo, and serves it at `<slug>.starhermit.com`. Because `/api` and `/ws` are proxied same-origin from that subdomain, a platform-hosted game needs **no CORS or API-base configuration**. A pinned commit controls which repository version is live. The [chess reference implementation](../tutorials/chess-walkthrough.md) is published this way and serves as the reference example of the model.

Base URL: `https://api.starhermit.com`. All routes are under `api/v1/...` and require a JWT unless noted.

Hosted client files can declare [folder cache lifetimes](../starhermit-txt.md#browser-asset-caching)
and [additional CORS origins](../starhermit-txt.md#allowing-another-website-to-access-your-hosted-game)
in `starhermit.txt`. Those policies publish with the client files; a manifest-free merge retains
existing settings, while a supplied manifest replaces them.

## The manifest: `starhermit.txt`

Place `starhermit.txt` at the repo root. Format: `key=value` lines, `#` starts a comment.

```text
name=Your Game
# (There is no slug key: the platform assigns your game a uid and uses it as the
# slug — the same value as its <uid>.starhermit.com address. Nothing can choose
# it, so two games can never contend for a name. Your client reads its own slug
# from the launch token's game_scope claim.)
launch=index.html        # repo-relative HTML entry
cover=art/cover.png      # optional cover art for the library tile; or a GitHub-hosted https:// URL
description=One-line pitch\nSecond line   # optional; or description.file=DESCRIPTION.md
release_notes.file=CHANGELOG.md          # optional; or release_notes=inline text
owner=<starhermit user id>  # UUID from GET /api/v1/me; do not use username/nickname
# Choose at most one authoritative backend, or omit both for a browser-only game:
server=server.js         # sandboxed JavaScript; see game-scripts.md
# container.image=ghcr.io/owner/game@sha256:<64 lowercase hex>; see container-games.md

control.up=KeyW+ArrowUp | Move forward
control.shoot=Space | Shoot
```

- There is no `slug` key: the platform assigns a uid and uses it as both the subdomain (`<uid>.starhermit.com`) and the game API namespace (`/api/v1/games/<uid>/…`).
- `cover` (aliases `cover_art`, `coverart`) is the artwork shown on the game's library tile: a path relative to the launch file, or an absolute `https://` URL. Optional — without one the tile shows your site's favicon. Re-read on every deploy, so changing the line changes the cover. See [Cover art](#cover-art) for the tile crops.
- `description` / `release_notes` (or `description.file` / `release_notes.file`, which name a `.md`/`.markdown`/`.txt` file relative to the manifest) are optional text for your game. They are re-read on every deploy like `cover`. See [Description and release notes](#description-and-release-notes).
- `server` declares a sandboxed JavaScript backend; see [game-scripts.md](game-scripts.md).
- `container.image` declares a container backend; see [container-games.md](container-games.md). It must be digest-pinned, hosted in the verified GitHub owner's namespace on an allowlisted registry, and may be accompanied by `container.port`, `container.health`, `container.memory_mb`, `container.cpu`, and non-secret `container.env.*` values.
- Both backend keys are optional for a pure browser game, but they are mutually exclusive with each other.

### Default control bindings

A game may declare zero or more desktop-browser actions:

```text
control.<action>=<code>[+<code>...][ | <label>]
```

- Actions are lowercase `[a-z0-9_]{1,32}` identifiers and retain manifest order.
- Codes are `KeyboardEvent.code` values; `+` separates alternate keys for one action.
- The optional label is shown in control-remapping UIs and defaults to the action id.
- A manifest may declare up to 32 actions and 4 codes per action. A code cannot be used by
  two actions. Invalid control lines are ignored.
- Games with no `control.*` declarations have no controls API/UI (`404 "This game declares no
  controls."`). Declarations are re-read from every published build — each deploy, folder upload
  and replacing bundle push. Step by step: [Tutorial: add controls to your game](../tutorials/game-controls.md).

Players can override these defaults per game through the
[Games controls API](games.md#per-player-control-bindings).

## Endpoints

| Method | Path | Auth | Description |
|---|---|---|---|
| POST | `/api/v1/me/github-games` | JWT | Register a game from a repo URL → `201 GitHubGameDto` |
| POST | `/api/v1/me/github-games/upload` | JWT | **Add a game from a local folder** — no repository at all → `201 { game, bytesReceived }` |
| POST | `/api/v1/me/github-games/{id}/claim` | JWT | Take ownership after proving repository control by GitHub link or manifest owner → `GitHubGameDto` |
| PUT | `/api/v1/me/github-games/{id}/url` | JWT | Point an existing game at a different URL; uid and playtime survive |
| GET | `/api/v1/me/github-games` | JWT | List your registered GitHub games → `GitHubGameDto[]` |
| GET | `/api/v1/me/github-games/{id}/stats` | JWT (owner) | **Audience figures for a game you added** → `GameStatsDto` |
| GET | `/api/v1/me/github-games/{id}/sessions` | JWT (owner) | Live sessions of this game's server |
| DELETE | `/api/v1/me/github-games/{id}/sessions/{sessionId}` | JWT (owner) | End one live session (`abandoned` / `operator_ended`) |
| GET/POST | `/api/v1/me/github-games/{id}/achievements` | JWT (owner) | [Your game's achievements](achievements.md#achievements-created-by-the-games-owner): list all, create one |
| PUT/DELETE | `/api/v1/me/github-games/{id}/achievements/{achievementId}` | JWT (owner) | Update / delete one you created |
| GET/POST | `/api/v1/me/github-games/{id}/leaderboards` | JWT (owner) | [Your game's leaderboards](leaderboards.md#your-games-own-leaderboards): list all, create one |
| PUT/DELETE | `/api/v1/me/github-games/{id}/leaderboards/{leaderboardId}` | JWT (owner) | Update / delete one |
| DELETE | `/api/v1/me/github-games/{id}/players/{userId}/elo` | JWT (owner) | [Reset one player's rating](leaderboards.md#resetting-a-players-rating) to 1200 |
| POST | `/api/v1/me/github-games/{id}/transfer` | JWT (owner) | Offer a game to another user → `GameTransferOfferDto` (the game does **not** move yet) |
| GET | `/api/v1/me/github-games/transfers/incoming` | JWT | Offers awaiting your decision → `GameTransferOfferDto[]` |
| GET | `/api/v1/me/github-games/transfers/outgoing` | JWT | Offers you have made and may still cancel → `GameTransferOfferDto[]` |
| POST | `/api/v1/me/github-games/transfers/{offerId}/accept` | JWT (recipient) | Accept an offer; the game becomes yours now → `GitHubGameDto` |
| POST | `/api/v1/me/github-games/transfers/{offerId}/decline` | JWT (recipient) | Decline an offer → `204` |
| POST | `/api/v1/me/github-games/transfers/{offerId}/cancel` | JWT (offerer) | Withdraw an offer you made → `204` |
| DELETE | `/api/v1/me/github-games/{id}` | JWT | Remove a registered game → `204` |
| GET | `/api/v1/me/github-games/removed` | JWT | Your removed games: `restorable` (uploaded games), `filesKept` |
| POST | `/api/v1/me/github-games/{id}/restore` | JWT | Restore a removed uploaded game: same id and history, its files if not yet reclaimed (30 days); `409` for a game with a source — add its URL again |
| POST | `/api/v1/me/github-games/{id}/bundle` | JWT | Publish a raw `.tar.gz` containing client files and/or a saved container image. `?mode=merge` patches live client files instead of replacing them |
| WS | `/ws/v1/game-upload` | JWT (`?access_token=`) | **The same two uploads over a WebSocket** — the transport to use for anything over ~100 MB |
| PUT | `/api/v1/me/github-games/{id}/hosting` | JWT | Enable/disable hosting ("Deploy to starhermit") → `GameHostingView` |
| GET | `/api/v1/me/github-games/{id}/deployment` | JWT | Read deployment/hosting state → `GameHostingView` |
| PUT | `/api/v1/me/github-games/{id}/deployment` | JWT | Pin a commit/branch; queues a redeploy → `GameHostingView` |
| GET | `/api/v1/github-games` | JWT | Public browse of shared GitHub games → `SharedGitHubGameDto[]` |
| GET | `/api/v1/github-games/{id}/release-notes` | JWT | The game's release notes from its manifest → `GitHubGameReleaseNotesDto`, or `404` for an unknown or removed game |
| GET | `/api/v1/github-games/{id}/icon` | Anonymous | Game icon image bytes (favicon or owner avatar); `ResponseCache` 86400 |
| GET | `/api/v1/github-games/{id}/cover` | Anonymous | **Cover art image bytes**, or `404` when the game has none; `ResponseCache` 3600 |
| PUT | `/api/v1/me/github-games/{id}/cover` | JWT (owner) | Upload cover art, overriding the manifest's `cover=` → `204` |
| DELETE | `/api/v1/me/github-games/{id}/cover` | JWT (owner) | Drop the uploaded cover, falling back to the manifest → `204` |
| PUT | `/api/v1/me/github-games/{id}/icon` | JWT (owner) | [Upload an icon](#icon), overriding the one the platform finds → `204` |
| DELETE | `/api/v1/me/github-games/{id}/icon` | JWT (owner) | Drop the uploaded icon → `204` |
| PUT | `/api/v1/me/github-games/{id}/manifest` | JWT (owner) | [Upload `starhermit.txt`](#upload-starhermittxt-for-a-game-on-your-own-site) for a game served from its own address → `204` |
| GET | `/api/v1/me/github` | JWT | GitHub identity link status → `{ linked, login }` |

### Register a game

`POST /api/v1/me/github-games`

```json
{
  "repoUrl": "https://github.com/HypeDriven/starhermit-chess",
  "displayName": "StarHermit Chess",
  "launchPath": "index.html"
}
```

Despite its historical name, `repoUrl` accepts three launch sources:

1. A `github.com/<owner>/<repo>` repository. The backend reads its manifest and can deploy it
   to StarHermit hosting.
2. A GitHub Pages URL such as `https://owner.github.io/game/`. Players open that address. The
   repository is inferred from the URL, so its `starhermit.txt` can still supply the name, cover,
   description and release notes, and its owner can claim the listing.
3. Any other public `http://` or `https://` web-game URL. Players open that address. It does not
   participate in GitHub ownership claiming.

#### Games served from their own address

StarHermit hosts only `github.com` repositories and uploaded builds. A game added by its web address,
GitHub Pages included, is **served where it is**: the platform makes no copy of it.

- `hosting.hostingEnabled` is `false`, `hosting.hostedUrl` is `null`, and `hosting.externalLaunchUrl`
  is the address players open.
- `PUT .../hosting` and `PUT .../deployment` answer `400`.
- Nothing is read from a site outside GitHub: no `starhermit.txt`, title, icon or cover. Send
  `displayName` when you add the game, then upload its [`starhermit.txt`](#upload-starhermittxt-for-a-game-on-your-own-site),
  [cover art](#cover-art) and [icon](#icon).
- Your own server sets the site's caching, CORS and security headers.
- There is no same-origin `/api` or `/ws`, and `https://api.starhermit.com` sends CORS headers only to
  `<uid>.starhermit.com` pages, so browser code on your site cannot call the REST API. A browser game
  that uses StarHermit APIs needs platform hosting.
- To have StarHermit host the game instead, [push a bundle](#push-a-game-bundle) to it, or
  [move it to a repository you control](#move-a-game-to-a-new-url).

#### Upload `starhermit.txt` for a game on your own site

```http
PUT /api/v1/me/github-games/{id}/manifest
Authorization: Bearer <token>
Content-Type: application/json

{ "content": "name=Asteroid Garden\ndescription=Tend a garden on a drifting asteroid.\ntags=Puzzle, Relaxing" }
```

Answers `204`. You can also do this at <https://dashboard.starhermit.com>: choose *starhermit.txt...* in the
game's owner menu, or *Manage → starhermit.txt…* in the [classic dashboard](https://dashboard.starhermit.com/classic/).

- **Applied:** `name`, `description`, `release_notes`, `tags`, `banner`, `link.*`, `cover` and the
  default `control.*` lines. See [the manifest reference](../starhermit-txt.md).
- **Each upload replaces the last one.** A line you leave out clears that value, except `name`, which
  keeps the current title.
- **Write text inline.** `description.file=` and `release_notes.file=` are not read.
- **Art must be an `https://` URL on GitHub or `starhermit.com`.** Any other `cover=` or `banner=`,
  including a relative path, is dropped; [upload the cover](#cover-art) instead.
- `owner=` claims nothing here.
- **Refused with `400`:** an empty file, more than 64 KB, a `server=` or `container.image=` line, or a
  game whose `starhermit.txt` comes from its repository or uploaded build.

Use this for a game you added by its web address, not to change a hosted game: edit the file in that
game's repository or build.

### Registration rules

- `displayName` and `launchPath` are optional fallbacks. They are useful for a third-party repo
  without trusted manifest metadata; a direct hosted URL is itself the launch location.
- For verified repository owners the platform validates `starhermit.txt`.
- An optional `server=` script or `container.image=` backend provisions an authoritative game; see [game-scripts.md](game-scripts.md) and [container-games.md](container-games.md). Container hosting is open to any signed-in user on starhermit.com; a self-hosted deployment can restrict it to an operator allowlist.
- **A declared server backend needs a proven owner.** Submitting a repo that declares `server=` or `container.image=` without GitHub-login or `owner=` proof is `403` (naming both proofs), not a browser-only listing that pretends to have a backend.
- Limits: 100 games per user (operator-overridable per account). Registering a duplicate returns `409`.

Registration/deployment statuses include: `InvalidUrl`, `LimitReached`, `Duplicate`, `MissingManualMetadata`, `MissingStarhermitTxt`, `InvalidLaunchPath`, `InvalidServerScriptPath`, `InvalidContainerImage`, `ServerProvisionConflict`, `RemovedByOwner`.

Errors use the standard shape:

```json
{ "error": "..." }
```

### Add a game from a local folder

`POST /api/v1/me/github-games/upload` → `201`

The counterpart to registering a URL: **there is no repository**, and nothing is cloned. The folder
travels as one `.tar.gz` on the request body and the platform hosts what it contains. Same archive
format as [pushing a bundle](#push-a-game-bundle), so the same packaging works for both.

The created game has a `gameSlug` from the start, whether or not it declares a server, so a
browser-only upload can use [controls](games.md#per-player-control-bindings),
[per-player settings](games.md#per-player-game-settings), its
[cloud-save slot](catalog.md#saving-from-inside-a-game-launch-token), [realtime rooms](realtime.md)
and launch tokens like any other game.

```text
client/           the game's files, published as-is
starhermit.txt    name= and launch= instead of the query parameters
```

The manifest is optional to *this endpoint* — the query parameters can supply the same values — and
the StarHermit clients always send one, built from their manifest fields. Shipping the file inside
your build is still worth doing: it makes the build self-describing and prefills those fields, so it
can be re-uploaded without remembering which values it needed. See
[The `starhermit.txt` manifest](../starhermit-txt.md) for the format, and note that **everything
adjacent to the manifest is uploaded** — upload a distributable build, not a source tree.

Send the bytes directly — not multipart form data — with `Content-Type: application/gzip`:

```bash
tar -czf game.tar.gz client/ starhermit.txt

curl -X POST "https://api.starhermit.com/api/v1/me/github-games/upload?displayName=My%20Game" \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H "Content-Type: application/gzip" \
  --data-binary @game.tar.gz
```

```json
{
  "game": { "id": "...", "displayName": "My Game", "launchPath": "index.html", "hosting": { "hostingEnabled": true } },
  "bytesReceived": 4194304
}
```

Metadata resolves in this order, so most folders need no query parameters at all:

1. `?displayName=` / `?launchPath=` on the request.
2. `name=` / `launch=` in a `starhermit.txt` at the archive root.
3. `index.html` at the root of `client/` — used as the launch path when nothing else names one.

Notes specific to this route:

- **The game is live as soon as the call returns.** There is no separate hosting or deployment
  step: `deployStatus` is `live` and `deployedCommitSha` is `null`, because there is no commit.
- **The files cannot be regenerated**, so the platform never redeploys them from anywhere. A game
  added this way carries `contentSource: upload` and retains its uploaded build until you publish
  another one. Push a new build with
  [the bundle endpoint](#push-a-game-bundle) or upload the folder again.
- **No repository means no claiming.** `ownerLogin` is empty, so no GitHub login can ever match it;
  `repoUrl` carries a synthetic `upload:<random>` value rather than a URL — a fresh opaque token,
  **not** the game's id, so don't parse a game id out of it.
- **A `server/image.tar` is refused here** (`422`). A server image needs a provisioned game to
  attach to, which does not exist until the game does — create the game first, then push the image
  to `/{id}/bundle`.
- A launch path naming a file the archive does not contain is refused (`422`) while the upload is
  still in staging, rather than becoming a 404 for every player.

Limits are the same as any other push: see [Upload limits](#upload-limits).

#### An uploaded folder can bring its own server backend

If the archive's [`starhermit.txt`](../starhermit-txt.md) declares server logic, the upload
provisions it as well — the same thing the repository flow does, without a repository. Pick one
style; declaring both is refused.

| Declaration | What happens |
|---|---|
| `server=path/to/server.js` | A script backend. The file travels **inside the folder you upload**, so its source is read straight out of the archive — there is nothing to fetch. See [game-scripts.md](game-scripts.md). |
| `container.image=name@sha256:…` | A container backend, digest-pinned as always. See [container-games.md](container-games.md). The image itself is pushed afterwards to `/{id}/bundle`. |

Refusals here fail the whole create — no half-made game row survives one:

- `server=` naming a file the archive does not contain.
- `server=` pointing outside the client files (`../`).
- Declaring both `server=` and `container.image=`.
- Asking for a container where containers are disabled, or from an owner not approved for them.

### Cover art

The image shown on your game's tile in the library. Set it either way — whichever you use, the
anonymous `GET /api/v1/github-games/{id}/cover` is what serves it:

- **In your build** — a `cover=` line in `starhermit.txt`, naming an image relative to the launch
  file, or an `https://` URL on GitHub (`github.com`, `*.githubusercontent.com`, `*.github.io`) or
  `starhermit.com`. Art on any other host is not fetched. Re-read on every deploy, so your repository
  stays the source of truth.
- **Uploaded** — `PUT /api/v1/me/github-games/{id}/cover` with the image base64-encoded. This is
  what the web dashboard's *Manage → Cover art* does, and what a StarHermit operator can do for you.

```http
PUT /api/v1/me/github-games/{id}/cover
Authorization: Bearer <token>
Content-Type: application/json

{ "imageBase64": "iVBORw0KGgoAAAANSUhEUg..." }
```

An upload **overrides** the manifest, deliberately: a deploy that re-reads `starhermit.txt` must
never undo art someone chose by hand. `DELETE /api/v1/me/github-games/{id}/cover` is the way back —
it drops the upload and the manifest's `cover=` applies again.

PNG, JPEG, GIF, WEBP, BMP or SVG, up to **4 MB**. The type is sniffed from the bytes, so a
`Content-Type` you assert is neither needed nor believed, and bytes that are not a decodable image
are refused with `400`. A relative `cover=` path must end in `.png`, `.jpg`/`.jpeg`, `.gif`,
`.webp` or `.svg` (no `..`, no leading `/`); an unusable value is dropped rather than failing the
game.

Cover art is poster art: both libraries **scale it to fill the tile and centre-crop** whatever does
not fit. The tiles are not the same shape.

| Surface | Tile | Crop |
|---|---|---|
| Windows client | 96×128 portrait (3:4) | Fills the portrait; wider art loses the sides |
| Web dashboard | Square | Fills the square; taller art loses the top and bottom |

Keep the subject in the centre so both crops look right. SVG covers show on the web library; the
Windows client cannot decode SVG, so that tile shows the favicon instead. A game with no cover at
all falls back to its favicon (`GET /api/v1/github-games/{id}/icon`). The icon is resolved from
the game's repository or GitHub Pages site and, when the platform hosts the game, from the copy it
serves at `<uid>.starhermit.com` — so an uploaded bundle with a favicon in its files still gets an
icon. A game served from any other address gets a default icon until you [upload one](#icon).

### Icon

`PUT /api/v1/me/github-games/{id}/icon` sets the icon of any game you own, with the same
`{ "imageBase64": "..." }` body as cover art. PNG, JPEG, GIF, WEBP, BMP, ICO or SVG, up to **1 MB**;
anything else is refused with `400`. It overrides the icon the platform finds by itself until you
`DELETE` it. On the web, choose *Icon…* in the game's owner menu, or *Manage → Icon…* in the classic
dashboard.

### Audience figures for your game

`GET /api/v1/me/github-games/{id}/stats` → `GameStatsDto`

How many people play a game **you added**. Restricted to the game's owner — anyone else gets `404`,
the same answer as a game that does not exist.

```json
{
  "totalPlayers": 42,
  "playingNow": 3,
  "totalSessions": 130,
  "totalPlaytimeMinutes": 8140,
  "lastPlayedAt": "2026-07-29T08:45:24Z",
  "livenessWindowHours": 4
}
```

- **Aggregate only.** You learn the size of your audience, never who is in it.
- `totalPlayers` counts **distinct people**, not sessions — someone who played six times is one
  player.
- `playingNow` counts distinct players whose session has not ended *and* began inside
  `livenessWindowHours`. The window matters: a client that crashed or lost its network never sends
  the session end, and without it those rows would read as people still playing indefinitely.
- `totalPlaytimeMinutes` counts **completed sessions only**, matching the per-user playtime figures
  in [activity.md](activity.md). A session in flight contributes nothing yet.
- `lastPlayedAt` is `null` for a game nobody has played.

Figures come from the same launch ledger every client writes (see [activity.md](activity.md)), so a
game whose players never report launches will read as zero.

### Claim ownership

`POST /api/v1/me/github-games/{id}/claim` → `GitHubGameDto`

Take over an existing listing when you control its repository. Prove ownership either by linking the
personal GitHub login matching the repository owner, or by committing
`owner=<your StarHermit user ID>` to the repository's `starhermit.txt`. `owner` should be the
immutable UUID returned as `id` by `GET /api/v1/me`, **not** a username or nickname. The manifest
method supports organization-owned repositories, which are not inferred from personal GitHub org
membership.

On success, the existing listing keeps its ID/history, becomes managed by the claimant, refreshes
repository-controlled metadata and backend declarations, and queues hosting where available. The
previous submitter loses owner-scoped management access. Claiming a listing you already manage
re-synchronizes it rather than returning a conflict.

GitHub identity metadata stores `{"login":"…"}`; link your GitHub account via the OAuth flow (see
[auth.md](auth.md)). Check link status with `GET /api/v1/me/github` → `{ linked, login }`. See the
[step-by-step claiming tutorial](../tutorials/claim-existing-game.md) for discovery, both proof
methods, validation, takeover, and troubleshooting.

### Transfer ownership

A transfer is a **pending offer the recipient accepts**, not an immediate move — a game (and its
hosted bytes, which count against the recipient) can't be pushed onto another account without their
say-so.

`POST /api/v1/me/github-games/{id}/transfer` (owner) records the offer and returns a
`GameTransferOfferDto`; the game stays yours until it is accepted.

```json
{ "toUserId": "<user id>" }
```

```jsonc
// GameTransferOfferDto
{
  "id": "<offer id>",
  "gameId": "<game id>",
  "gameTitle": "StarHermit Chess",
  "fromUserId": "<guid>", "fromUsername": "alice",
  "toUserId": "<guid>",   "toUsername": "bob",
  "status": "pending",
  "createdAt": "2026-10-17T16:00:00Z"
}
```

- The recipient sees it under `GET /transfers/incoming` and accepts with
  `POST /transfers/{offerId}/accept`. Acceptance moves the game **now**, checked at that moment
  against the recipient's own game-count and hosting allowance — so an offer can be made and still
  fail to land if the recipient is at their limit. They may instead `POST /transfers/{offerId}/decline`.
- The offerer sees their pending offers under `GET /transfers/outgoing` and may withdraw one with
  `POST /transfers/{offerId}/cancel`.
- Everything is re-checked at accept: a game moved, removed or re-pointed since the offer answers
  `GameUnavailable`, and offering the same game again supersedes a still-pending offer, so two live
  offers of one game can't both be accepted.

### Push a game bundle

`POST /api/v1/me/github-games/{id}/bundle` publishes built output without asking StarHermit to
clone it again. The caller must own the registered game. Send the `.tar.gz` bytes directly—not
multipart form data—with `Content-Type: application/gzip`:

```text
client/            optional static client files; must include the registered launch file
server/image.tar   optional output from `docker save`
starhermit.txt     optional manifest copy for bundle portability
remove.txt         merge only: client-relative paths to delete, one per line
```

At least `client/` or `server/image.tar` must be present (a merge may also be only `remove.txt`). Client files are swapped atomically. A
server image is loaded, digest-pinned by the platform, and queues the container deployment to
restart on that image. An uploaded image takes precedence over the manifest's registry reference,
and over a `server=` line; a manifest declaring both `server=` and `container.image=` is refused
before anything is loaded. Anything else in the archive is ignored.

**Uploading an image is itself the declaration.** If the game has no server backend yet — an
uploaded folder that declared none — pushing `server/image.tar` provisions one from the digest just
loaded, under the `gameSlug` the game already has. You do not have to name a digest-pinned image in a
manifest first, which was circular: the definition had to exist before it could receive an image,
and the image was the only thing that could describe it.

**A re-push applies the container knobs its manifest declares, and only those.** Include
`starhermit.txt` in the bundle with a changed `container.port`, `container.health`,
`container.memory_mb` or `container.cpu` and the deployment picks it up on restart; leave a knob out and
it keeps whatever you set last time. Omit the manifest entirely and nothing about the deployment
changes except the image.

A bundle whose `starhermit.txt` carries a usable `name=` also **renames the game's listing** to it —
the display-name update rides along with the push. Leave `name=` out (or omit the manifest) to keep
the current name.

The StarHermit clients build this bundle for you, from a folder **or a single `.tar`**:

- **Client files** — the game's distribution folder, or a `.tar` of it. A folder is packed under
  `client/`; a `.tar`'s entries are re-homed there (an archive already under `client/` is left
  alone). ustar only — GNU long-name and PAX archives are refused, because re-homing them means
  rewriting the metadata blocks that name the following entry.
- **Dedicated server** — the server's distribution folder, or the `docker save` `.tar` on its own.
  From a folder only the manifest and `image.tar` are uploaded: the image already contains your
  server's own files, so packing the rest would send gigabytes for the platform to discard.

In both cases the [`starhermit.txt`](../starhermit-txt.md) is editable in the dialog. Whatever the
picked build carries prefills the fields, and whatever they hold is written at the bundle root — so
a build with no manifest is publishable, and one that ships as a `.tar` can still have its manifest
updated.

```bash
docker save my-game-server:release -o image.tar
mkdir -p bundle/server
mv image.tar bundle/server/image.tar
cp starhermit.txt bundle/
tar -C bundle -czf game-bundle.tar.gz .

curl -X POST "https://api.starhermit.com/api/v1/me/github-games/$GAME_ID/bundle" \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H "Content-Type: application/gzip" \
  --data-binary @game-bundle.tar.gz
```

```json
{
  "clientPublished": false,
  "serverImageLoaded": true,
  "imageDigest": "sha256:...",
  "bytesReceived": 318767104,
  "mode": "replace",
  "filesRemoved": 0
}
```

#### Partial updates: `?mode=merge`

A push is a **replace** unless you ask otherwise: the archive is the whole game, and anything not in
it is gone. `?mode=merge` (HTTP and the upload socket alike) makes it a **patch** of the live client
files — the answer to re-uploading gigabytes of unchanged assets for a one-file fix.

```bash
printf '%s\n' '# one client-relative path per line; a directory removes everything under it' \
    'assets/old-music.ogg' 'levels/cut/' > remove.txt
tar czf patch.tar.gz client/index.html client/js/app.js remove.txt

curl -X POST "https://api.starhermit.com/api/v1/me/github-games/$GAME_ID/bundle?mode=merge" \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H "Content-Type: application/gzip" \
  --data-binary @patch.tar.gz
```

With `mode=merge`:

- files under `client/` are added or overwritten
- paths in a root `remove.txt` (`#` comments; a directory removes its whole subtree) are deleted
- every other live file stays exactly as it is

The merged tree is staged as a copy and swapped in atomically — players see the old game or the
whole new one, never a mix. The result is bounded by the **game's** allowance, not the upload's, so
a game cannot grow past its limit one small patch at a time. A merge is only about client files; a
`server/image.tar` is loaded exactly as on a replace. A patch carrying no `starhermit.txt` leaves
cover art as it was.

A merge is refused (`409`/`422`, nothing changes) when the game has nothing published yet, when it
would remove the launch file, or when `remove.txt` points outside the game. A `remove.txt` in a
plain replace is also refused (`422`), because there it could only mean something you did not
intend. `mode` must be `replace` (default) or `merge`; anything else is `400`.

The same parameter works on the socket: `ws/v1/game-upload?gameId=…&mode=merge`. The `ready` frame
echoes it as `"apply":"merge"`.

The endpoint updates an existing registered game; it never creates the game record — for that, see
[adding a game from a local folder](#add-a-game-from-a-local-folder). It *can* provision the game's
server backend, as a side effect of loading a server image into a game that had none. See the
[dedicated-server publishing tutorial](../tutorials/dedicated-server-onboarding.md).

### Upload from CI/CD

Do not keep an interactive OAuth token in a repository secret. Sign in through OAuth once and use
that session to add a separately labelled deployment key with `POST /api/v1/me/public-keys`. The CI
job can then sign `/auth/public-key/challenge`, exchange it at `/auth/public-key/complete`, and use
the returned 15-minute access token on this bundle endpoint.

The deployment key acts as its owning account, so that account must own the target game. It cannot
add another key or revoke other keys. It can revoke itself through `/me/public-keys/current`;
manage enrollment and other keys from an OAuth-authenticated session. Use one key per
environment so one workflow can be disabled without stopping the others. Archives over roughly
100 MB must use the WebSocket transport below.

See [Upload builds from CI/CD with an OAuth-enrolled public key](../tutorials/ci-cd-build-upload.md)
for key generation, GitHub secret setup, a complete challenge-signing/uploader script, static and
container bundle layouts, and a GitHub Actions workflow.

### Upload over a WebSocket

`GET /ws/v1/game-upload` (upgrade) — **use this for anything over about 100 MB.**

The CDN in front of the API refuses an HTTP request body over roughly **100 MB** with a `413` of its
own. That refusal never reaches the platform, so it carries no `limitBytes` and appears in no log you
can read — a `413` with no `limitBytes` field is the CDN, not your game's allowance, which is two
orders of magnitude larger. Any realistic `docker save` will hit it.

Frames sent after the WebSocket upgrade are not a request body, so the ceiling does not apply.
**Only the transport differs.** The binary frames concatenate into exactly the bytes the HTTP routes
read, go through the same pipeline, and every refusal, allowance and success body is the one the HTTP
route would have produced — so a client can share one code path across both.

```text
wss://api.starhermit.com/ws/v1/game-upload?gameId=$GAME_ID&access_token=$TOKEN
wss://api.starhermit.com/ws/v1/game-upload?gameId=$GAME_ID&mode=merge&access_token=$TOKEN
wss://api.starhermit.com/ws/v1/game-upload?displayName=My%20Game&launchPath=index.html&access_token=$TOKEN
```

Pass `gameId` to push to a game you own (the `/{id}/bundle` route); omit it and pass
`displayName`/`launchPath` to create one from a folder (the `/upload` route). The token goes in the
query string because a browser cannot set an `Authorization` header on a WebSocket handshake; it is
checked once, at the handshake, so an upload that outlives its access token still finishes.

| Direction | Frame | Meaning |
|---|---|---|
| server → | `{"type":"ready","mode":"bundle","apply":"replace","limitBytes":N,"heartbeatSeconds":15}` | Allowance settled and free space checked. Start sending. `mode` is `bundle` or `create`. `apply` is `merge` when you asked for a partial update. |
| → server | *binary* | Archive bytes, chunked however you like — the server never reassembles messages, so 256 KB–1 MB is a fine default. Concatenated, your frames must be exactly the `.tar.gz`. |
| server → | `{"type":"ack","bytesReceived":N}` | Receipt progress, roughly every 8 MB. Drive your progress bar from this. |
| → server | `{"type":"complete"}` | The archive has been sent in full. |
| → server | `{"type":"abort"}` | Give up. Answered with `status: 499`; nothing is published. |
| server → | `{"type":"progress","phase":"publishing","bytesReceived":N}` | Heartbeat every 15s while the upload lands. Ignore them, but expect them. |
| server → | `{"type":"result","status":200,...}` | Success. The rest of the object is the HTTP response body verbatim (`status` is `201` for a create). |
| server → | `{"type":"error","status":413,"error":"...","limitBytes":N}` | Refusal. `status` and the body are what the HTTP route would have answered. |

**Nothing is published until `{"type":"complete"}` arrives.** This is the one behaviour with no HTTP
equivalent, and it is deliberate: the end-of-archive marker lives *inside* a tar's bytes, so the
platform finishes reading a complete-looking archive without the connection ever ending. A socket
that simply dropped after the last byte would otherwise publish exactly like one that finished —
silently replacing a live game with an abandoned push. Closing the socket without the frame uploads
nothing.

Publication after your last byte can take time, especially for a server image. Expect `progress`
heartbeats while it finishes; do not treat a quiet interval as an upload failure.

### Upload limits

All upload routes — both HTTP endpoints and the WebSocket — share the same rules.

| Limit | Value |
|---|---|
| Disk allowance per game | **2 GB** on starhermit.com (allowance may vary by game/deployment) |
| Hosted files per account | **20 GB** across all of an account's games (operator-tunable per account) |
| Repository deploy | **150 MiB** archive (157,286,400 bytes) |
| `starhermit.txt` / `remove.txt` | **256 KB** each; `remove.txt` lists at most 10,000 paths (`422`) |
| Enforcement | applied **while streaming**, so an oversized push is cut off mid-flight |

An upload or push is cut off at whatever is left of the account's hosting allowance (`413` with
`limitBytes`), and a repository deploy that would pass it fails with a reason naming the allowance.
Per-push and per-game are the same number on a replace. A merge is bounded by the **resulting**
game size, so a small patch that would make the live tree exceed the allowance is refused.

| Status | Meaning |
|---|---|
| `400` | `mode` is neither `replace` nor `merge`. |
| `409` | A merge against a game that has no published files yet. |
| `413` | Over the allowance. Body carries `{ "error", "limitBytes" }`. A `413` **without** `limitBytes` is the CDN's ~100 MB body cap, not this — [use the upload socket](#upload-over-a-websocket). |
| `422` | Malformed archive, or unusable contents (missing launch file, no `client/`, a `server/image.tar` on the create route, a merge that would delete the launch file, `remove.txt` on a replace). Also a **truncated** archive — the ordinary result of a dropped connection mid-upload. |
| `507` | The server does not have room right now. Refused **before the body is read** when publication capacity is unavailable; retry later. |

Archives may not escape their root or contain links, and only regular files and directories are
extracted — symlinks, hard links and device nodes are rejected. `git archive` PAX global headers,
`./`-prefixed names from `tar -czf game.tgz .`, and file names that merely contain `..`
(`sprite..png`) are accepted. A `..` path segment is still refused.

### Rate limit

Submit, claim, change URL, hosting and deployment all reach GitHub on the platform's one token, so
together they are limited to 10 requests a minute per account (`429`, with `Retry-After`). An
operator can raise it for one account.

### Enable hosting

`PUT /api/v1/me/github-games/{id}/hosting` → `GameHostingView` ("Deploy to starhermit")

```json
{ "enabled": true }
```

A game [served from its own address](#games-served-from-their-own-address) cannot be hosted this way
(`400`).

### Pin a deployment

`PUT /api/v1/me/github-games/{id}/deployment` → `GameHostingView`

```json
{ "commit": "<sha or branch>" }
```

`commit` is optional. Pinning a sha/branch queues a redeploy; poll `GET /api/v1/me/github-games/{id}/deployment` for status.

This is refused for a game that names no repository (an uploaded bundle): pinning a commit is what
moves a game onto its repository, and a bundle-created game has none. Redeploying an uploaded game
verifies the files still on the volume rather than fetching github.com.

### Move a game to a new URL

`PUT /api/v1/me/github-games/{id}/url`

```json
{ "repoUrl": "https://github.com/you/new-repo", "displayName": "optional for a hosted URL" }
```

The row survives — uid, `<uid>.starhermit.com`, playtime, ratings — and is redeployed from the
destination. Moving to a web address instead of a repository stops platform hosting: players are sent
to [that address](#games-served-from-their-own-address). A github destination must be one the caller can prove they control (`403` otherwise),
and its `starhermit.txt` must not name a *different* `owner=` (`403`). A scripted or container
backend is disabled unless the destination declares one.

### Live sessions (owner)

`GET /api/v1/me/github-games/{id}/sessions` lists active sessions of the game's server.
`DELETE .../sessions/{sessionId}` ends one through the platform abandonment path (no winner, no
elo, reason `operator_ended`). That returns the capacity seat a stuck session was holding.

### Leaderboards and achievements (owner)

The owner of a game is its publisher: you can create **leaderboards** and **achievements** for it
under `/me/github-games/{id}/leaderboards` and `/achievements` without a publisher account. Only
your game's server writes to them, so the game needs a `server=` script or `container.image=`
backend — a browser-only game gets `409`. See [Leaderboards](leaderboards.md#your-games-own-leaderboards),
[Achievements](achievements.md#achievements-created-by-the-games-owner) and the
[tutorial](../tutorials/game-leaderboards-achievements.md).

## DTOs

```json
// GitHubGameDto
{
  "id": "...",
  "repoUrl": "...",
  "ownerLogin": "...",
  "repoName": "...",
  "displayName": "...",
  "launchPath": "index.html",
  "serverScriptPath": "server.js",
  "gameSlug": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "serverRuntime": "script",
  "isVerifiedOwner": true,
  "metadataSource": "...",
  "createdAt": "...",
  "coverArtSource": "manifest",
  "coverArtUpdatedAt": "...",
  "hosting": { "hostingEnabled": true },
  "description": "Tend a garden on a drifting asteroid.",
  "releaseNotesUpdatedAt": "..."
}
```

- `serverScriptPath` is present only for a JavaScript backend. The current DTO does not expose a container image reference.
- `gameSlug` is present for every game added from a local folder and every game a verified owner added, **with or without a server backend** — it addresses the game's controls, settings, cloud-save slot, rooms and launch tokens. It is `null` only for a repository submission whose owner is not proven. It does not tell you whether the game has a backend; `serverRuntime` does.
- `serverRuntime` says whether the game has a server backend: `"script"`, `"container"`, or `null` for a browser-only game. It agrees with `GET /api/v1/games/{gameSlug}`, which answers `404` exactly when it is `null`.
- For a game added from a local folder, `repoUrl` is a synthetic `upload:<random>` marker (an opaque token, not the game's id) and `ownerLogin`/`repoName` are empty — there is no repository to name, and an empty owner is what makes the listing unclaimable.
- `coverArtSource` is `"upload"`, `"manifest"` or `null`, and `coverArtUpdatedAt` is when that cover last changed — use it to cache-bust the `/cover` URL. Anything non-null means the game has cover art to fetch; `null` means fall back to `/icon`. The two sources are not equal: an upload always wins, and it is the only one `DELETE /cover` can remove.
- `description` is the manifest's description, or `null`. `releaseNotesUpdatedAt` is when the release notes last *changed text* (`null` when the game has none). Redeploying identical notes does not move it, so it is safe to drive a "What's new" badge: remember the value a player last saw and compare. The notes themselves are not in the listing; see [Description and release notes](#description-and-release-notes).
- `SharedGitHubGameDto` extends `GitHubGameDto` with `submittedByUserId` and `submittedByUsername`.

### Description and release notes

Both come from the game's `starhermit.txt`; see
[the manifest reference](../starhermit-txt.md#description-and-release-notes) for how to write them.
The description is in the game listings above. Release notes can run to 20,000 characters, so they
are kept out of the browse list, which returns every game at once, and fetched per game:

```http
GET /api/v1/github-games/{id}/release-notes
Authorization: Bearer <token>
```

```json
// GitHubGameReleaseNotesDto
{
  "id": "...",
  "releaseNotes": "- New: night cycle\n- Fixed: seeds vanishing after a reload",
  "updatedAt": "2026-09-27T10:15:00+00:00",
  "commitSha": "4f2a…"
}
```

- `releaseNotes` and `updatedAt` are `null` when the game declares no notes.
- `commitSha` is the deployed commit for a repository game, and `null` for an uploaded build.
- Only ask when `releaseNotesUpdatedAt` in the listing is newer than what you last showed.
- The text is returned exactly as the developer wrote it (typically Markdown). Rendering it is
  the client's choice, and it should be treated as untrusted input like any user text.

```json
// GameHostingView
{
  "hostingEnabled": true,
  "hostedUrl": "https://yourgame.starhermit.com",
  "deployStatus": "...",
  "pinnedCommitSha": "...",
  "deployedCommitSha": "...",
  "deployError": null,
  "deployedAt": "...",
  "externalLaunchUrl": null
}
```

`hostedUrl`, `pinnedCommitSha`, `deployedCommitSha`, `deployError`, and `deployedAt` are optional.
`externalLaunchUrl` is set only for a game [served from its own address](#games-served-from-their-own-address);
open it when `hostedUrl` is `null`.

```json
// GameStatsDto  (GET /api/v1/me/github-games/{id}/stats — owner only)
{
  "totalPlayers": 42,
  "playingNow": 3,
  "totalSessions": 130,
  "totalPlaytimeMinutes": 8140,
  "lastPlayedAt": "2026-07-29T08:45:24Z",
  "livenessWindowHours": 4
}
```

## Publish your own game: walkthrough

There are two routes in. If your game lives in a git repository, follow the numbered steps below.
If it is just a folder on your machine, one call does all of it:
[add a game from a local folder](#add-a-game-from-a-local-folder) registers the game, publishes the
files, and leaves it live — no hosting toggle and no commit pin, because there is no repository to
track.

1. **Choose a source**: push a repo containing `starhermit.txt` at the root (optionally declaring either a `server.js` script or container image), or have the public URL of a browser game you host yourself.
2. **Link your GitHub identity** via the OAuth flow (see [auth.md](auth.md)); verify with `GET /api/v1/me/github`.
3. **Register the game**: `POST /api/v1/me/github-games` with the repository or hosted-game URL in `repoUrl`.
4. **Repository games only — enable hosting**: `PUT /api/v1/me/github-games/{id}/hosting` with `{ "enabled": true }`.
5. **Repository games only — pin a commit**: `PUT /api/v1/me/github-games/{id}/deployment` with `{ "commit": "<sha>" }`. The pinned commit controls the live version.
6. **Players launch the game**: a deployed repository game is served at `<slug>.starhermit.com`; a game added by its web address opens at that address. Every game with a `gameSlug` — backend or not — receives a launch token from `POST /api/v1/games/<slug>/launch-token` in the URL fragment (optionally with `&session_id=<guid>` for invite deep-links).

For the full client-side contract — how the game reads the launch token and talks to the API — see the [chess walkthrough](../tutorials/chess-walkthrough.md) of the reference implementation.

## See also

- [games.md](games.md) — game endpoints, launch tokens
- [game-scripts.md](game-scripts.md) — sandboxed JavaScript game servers
- [container-games.md](container-games.md) — container-hosted game servers
- [auth.md](auth.md) — JWT and OAuth identity linking
- [tutorials/chess-walkthrough.md](../tutorials/chess-walkthrough.md) — end-to-end reference implementation
- [tutorials/claim-existing-game.md](../tutorials/claim-existing-game.md) — take over an existing listing you own

Shared [API conventions](conventions.md) describe response parsing, timestamps, pagination, and retries.

See [credential compatibility](../credentials.md) and [machine-readable contracts](contracts.md).
