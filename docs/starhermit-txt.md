# The `starhermit.txt` Manifest

`starhermit.txt` is a small plain-text file that tells StarHermit what your game is called, how to
launch it, and what kind of server (if any) it runs. It is the one file the platform looks for in
everything you publish.

**It belongs at the root of what you upload** — both for a game's client files and for a dedicated
server.

You do not strictly have to author the file yourself. The Windows client and the web dashboard both
show the manifest as **editable fields**: whatever your build already carries prefills them, and
whatever they hold when you press Upload is written into the bundle as the manifest. So a build with
no `starhermit.txt` is still publishable, and a `.tar` — which you cannot edit in place — is as
editable as a folder. Shipping the file inside your build is still worth doing: it travels with the
artifact, so the values are right the next time anyone uploads it.

## The rule that surprises people

> **Everything sitting next to the manifest is uploaded.**

The folder you pick is not a project directory the platform digs through for a build — the folder's
contents **are** the published game, copied as-is. Every file and every subfolder adjacent to
`starhermit.txt`, at any depth, goes up and is served to players.

So pick your **distributable build output**, not your source tree. Uploading a working directory
means shipping your source, your notes, your unminified assets and your half-finished experiments to
every player, and burning your game's disk allowance on files nobody loads.

A handful of names are always skipped, because they are never part of a published game:
`.git`, `node_modules`, `.DS_Store`, `Thumbs.db`. Everything else is fair game — including
`README.md`, `.env` files, `*.psd` sources and `*.map` files. If you would not hand it to a player,
do not leave it next to the manifest.

![Build a distributable client folder with starhermit.txt at its root, publish it, and serve its contents at the game subdomain.](images/publish-build.svg)

## Where it goes

### A game client

```text
my-game-dist/
  starhermit.txt        <- belongs at this level
  index.html            <- your launch file
  game.js
  assets/
    sprites.png
    music.ogg
```

Pick `my-game-dist/`. The contents become the game, served at
`https://<slug>.starhermit.com/`, and `index.html` is what a player loads.

**Or pick a single `.tar` of exactly that layout** — "Add from .tar" in the desktop client, the
`.tar` field in the dashboard. The client reads the archive's entries, re-homes them into the bundle
for you, and prefills the manifest fields from a `starhermit.txt` inside it. Use `--format=ustar`:

```bash
tar --format=ustar -cf my-game.tar -C my-game-dist .
```

Archives using GNU long-name or PAX extended headers are refused. Those formats store an entry's real
path in a *separate* metadata block, so re-homing them means rewriting metadata — and getting that
subtly wrong would publish a corrupt game. If your build hits the ustar path limits (100 bytes for a
name, 155 for its directory prefix), shorten the deepest folder names or upload the folder instead.

### A dedicated server

```text
my-server-dist/
  starhermit.txt        <- belongs at this level
  image.tar            <- docker save output of your server image
```

Pick `my-server-dist/` — **or pick `image.tar` on its own**, since the manifest can come from the
dialog's fields instead. Unlike the client folder, a server distribution has exactly two meaningful
files: the manifest, and the container image produced by

```bash
docker save my-server:latest > image.tar
```

Anything else in a server folder is left behind rather than uploaded — the platform runs your
container, so the image already contains your server's files. Keeping the manifest here anyway means
a server build is self-describing and can be re-uploaded on its own.

## Format

Lines of `key=value`. Blank lines are ignored, `#` starts a comment, and whitespace around keys and
values is trimmed. Key names are case-insensitive, except that folder paths in `cache.<folder>` are case-sensitive; unknown keys are ignored, so a typo fails quietly —
check your spelling against the tables below.

```text
# My Game - browser-only
name=My Game
launch=index.html
```

### Keys every game may set

| Key | Aliases | Meaning |
|---|---|---|
| `name` | — | The display name players see. Required unless you pass a display name in the upload form. |
| `launch` | `launch_path`, `html` | Path to the entry `.html`, relative to the manifest. Defaults to `index.html` when a file by that name sits at the root. |
| `cover` | `cover_art`, `coverart` | Artwork on the game's library tile. A path relative to the launch file (`cover.png`, `art/box.jpg`) or an `https://` URL on GitHub (`github.com`, `*.githubusercontent.com`, `*.github.io`) or `starhermit.com`; art on other hosts is not fetched. Optional — without one the tile shows the favicon. A bad value is dropped rather than refusing the game. |
| `banner` | `banner_art`, `bannerart`, `hero` | The wide image across the top of your game's details page. Same rules as `cover`. Optional — without one the page shows the cover art. See [Details page](#details-page-banner-tags-and-links). |
| `tags` | — | Comma-separated labels shown as chips on the banner, e.g. `tags=Multiplayer, Co-op, Puzzle`. At most 8, each at most 24 characters. |
| `link.<label>` | — | A button on the details page: `link.Discord=https://discord.gg/...`. `_` in the label reads as a space (`link.Patch_Notes=`). At most 6, `https://` only. |
| `description` | — | The store-page text players read about your game. One line; write `\n` for a line break. Or use `description.file` to keep it in a file. See [Description and release notes](#description-and-release-notes). |
| `release_notes` | `releasenotes` | What changed in this build. Same rules as `description`; `release_notes.file` points at a file instead. |
| `owner` | `username`, `user` | **Repository flow only.** The owning StarHermit **user ID (UUID)** from `GET /api/v1/me`, not a username. Lets you [claim a listing someone else added](tutorials/claim-existing-game.md) by proving you control the repository. Ignored on an upload — see [Who owns an uploaded game](#who-owns-an-uploaded-game). |

### Description and release notes

Two optional pieces of text shown alongside your game: a **description** (what the game is) and
**release notes** (what changed in the build you are publishing). Each can be written in the
manifest itself or kept in its own file.

**Inline**, for short text. The manifest is one line per key, so write `\n` wherever you want a
line break (and `\\` for a literal backslash):

```text
name=Asteroid Garden
launch=index.html
description=Tend a garden on a drifting asteroid.\nPlant, water, and dodge the meteor showers.
release_notes=- New: night cycle\n- Fixed: seeds vanishing after a reload
```

**From a file**, for anything longer — this is the form to use for real release notes:

```text
name=Asteroid Garden
launch=index.html
description.file=DESCRIPTION.md
release_notes.file=CHANGELOG.md
```

```text
my-game-dist/
  starhermit.txt
  DESCRIPTION.md
  CHANGELOG.md
  index.html
```

| Key | Aliases | Meaning |
|---|---|---|
| `description` | — | Description text, inline. |
| `description.file` | — | Path to a `.md`, `.markdown` or `.txt` file holding the description. |
| `release_notes` | `releasenotes` | Release notes text, inline. |
| `release_notes.file` | `releasenotes.file` | Path to a `.md`, `.markdown` or `.txt` file holding the release notes. |

The rules:

- **File paths are relative to `starhermit.txt`** (the repository root for a repository game), not
  to the launch file. No `..`, no leading `/`, and only `.md`, `.markdown` or `.txt`; any other path
  is ignored rather than refusing the game. The file has to be *inside* what you publish, so it is
  served to players like every other file next to the manifest. Do not put anything in it you
  would not show them.
- **A file wins over the inline line.** Declare both and the inline text is only a fallback, used
  when the file cannot be found.
- **The text is re-read every time the manifest is**: every upload or push that carries a
  manifest, and every repository deploy (from the commit being deployed). Delete both lines and the
  text is cleared. A file that is declared but missing, with no inline fallback, leaves the text the
  game already had.
- **Why a file and not multi-line text in the manifest?** Every other key is read line by line. If a
  paragraph of release notes could sit inside the manifest, a note that happened to say
  `owner=someone` would be read as an `owner=` line.
- **Size**: a description is cut at 4,000 characters and release notes at 20,000. Longer text is
  shortened, not refused. Line endings are normalized and leading and trailing blank lines trimmed.
- **Formatting**: the text is stored exactly as written. Markdown is a sensible choice, but whether
  it is rendered or shown as plain text is up to the client displaying it.
- **Release notes replace, not accumulate.** Each publish carries the notes for *that* build. Keep
  your full history in your own changelog and publish the part players need.

Clients read the description from the game listing and release notes from
[`GET /api/v1/github-games/{id}/release-notes`](api/github-games.md#description-and-release-notes).

### Browser asset caching

Use `cache.<folder>=<seconds>` to set `Cache-Control: public, max-age=<seconds>` on hosted static
files. Durations are integers **0–31536000** (one year):

```ini
cache..=0
cache.audio=31536000
cache.audio/live=0
cache.assets/textures=604800
```

Here `cache..` sets the whole-site default to zero (revalidate on reuse), `audio/` caches for a year,
`audio/live/` revalidates, and `assets/textures/` caches for a week. Use content-hashed filenames for
long-lived assets: redeploying does not invalidate copies already cached in players' browsers.

Paths are case-sensitive, relative to the hosted root (repository root or the bundle's `client/`
directory), and match whole folders including descendants. `audio` does not match `audiobooks`.
A trailing slash is optional; the most-specific folder wins, and the last duplicate wins. Use `.`
only for the root default; absolute paths, empty segments, `.`/`..` segments, backslashes, `%`, `?`,
`#`, `:` and control characters are refused. Without a matching rule there is no explicit static
`Cache-Control` header. API calls and WebSockets are unaffected.

### Allowing another website to access your hosted game

For a browser client on another origin, declare up to **five** exact HTTP/HTTPS origins:

```ini
cors.origins=https://example.com,https://play.example.org,http://localhost:5173
```

For example, after publishing this manifest, a development page on `http://localhost:5173` can fetch
an asset from your hosted game:

```js
const response = await fetch('https://YOUR_GAME_UID.starhermit.com/assets/levels.json');
if (!response.ok) throw new Error(`Asset request failed: ${response.status}`);
const levels = await response.json();
```

Each origin is a scheme, exact hostname and optional port. Wildcards, bare domains, credentials,
paths (even a trailing `/`), queries and fragments are refused. Scheme and port must match;
subdomains are not implicitly included. Repeated `cors.origins` lines combine, with at most five
entries across the manifest (duplicates also count). Omit the key to allow no additional origins;
an empty value is invalid.

This applies to static assets and `/api/` requests on **your game's host**.
Allowed origins receive credentialed CORS headers; OPTIONS preflights permit GET, HEAD, POST, PUT,
PATCH, DELETE and OPTIONS with the requested headers. API authentication and authorization still
apply. This does not configure CORS on `api.starhermit.com`, change WebSocket origin rules, or widen
the return URLs permitted by browser game sign-in. A game running on its own hosted origin needs no
extra CORS declaration.

### Publishing cache and CORS settings

Both policies publish with the client files. Repository deployments read the pinned commit.
In bundles, root `starhermit.txt` takes precedence over `client/starhermit.txt`.
A merge upload without a manifest retains existing policies; a supplied manifest replaces them
(omitting a setting clears it). A full replacement without a manifest clears both policies.
Invalid settings reject publication before replacing live files (`422` for uploads; a failed
repository deployment). See [bundle updates](api/github-games.md#partial-updates-modemerge).

### Controls

Declare the keyboard actions your game uses, with default keys players can rebind:

```text
control.left=KeyA+ArrowLeft | Move left
control.jump=Space+KeyW | Jump
```

`control.<action>=<code>[+<code>...][ | <label>]`: action ids are lowercase letters, digits and
`_`; codes are `KeyboardEvent.code` values (`KeyA`, `Space`, `ArrowLeft`), up to 4 per action joined
with `+`; at most 32 actions, and no key on two actions. Invalid lines are skipped silently, and a
game with no valid line has no controls — its controls API answers
`404 "This game declares no controls."`. They take effect when you publish a build containing them.
See [Tutorial: add controls to your game](tutorials/game-controls.md).

### Keys for a StarHermit engine game

A game played by the [StarHermit engine](tutorials/starhermit-engine.md) (a script game) declares the
engine it runs on with `engine.*` keys. The engine reads them together with `name=`, `server=`, and
the `control.*` lines; the StarHermit client plays a game natively when it finds `engine.version` and
`engine.entry`, and browsers play it from the loader page `starhermit package --web` writes.

| Key | Meaning |
|---|---|
| `engine.api` | The host API's major version the game is written for (`1`). |
| `engine.entry` | The module the engine starts, such as `src/main.ts`. |
| `engine.version` | The exact [engine release](api/engine.md) the game runs on, `X.Y.Z`; its major is `engine.api`. The platform records it at every publish and serves a script game's pages under the engine's [Content-Security-Policy](api/engine.md#script-games-on-the-platform). |
| `engine.minor` | Optional: the host API minor version the game requires (`72` for engine 1.73.0); an engine that offers less refuses it. |
| `engine.capabilities` | Optional, comma-separated: `platform`, `voice`, `clipboard`, `storage`, `motion`. |
| `engine.gamepad.<action>` | Default gamepad controls for an action declared with `control.*`. |
| `engine.mouse.<action>` | Default mouse inputs for an action, at most two, such as `MouseLeft` or `MouseRight+WheelUp` (host API 1.72). |
| `engine.hold` | Actions the player's "Held actions: Toggle" setting latches, such as `aim,crouch` (host API 1.72). |
| `engine.axis.<name>` | A 1D, 2D or 3D axis from the mouse, sticks, triggers, `Keys(...)` or `Actions(...)`, each with a chain of modifiers (host API 1.72; [example](engine-features.md#input-starhermitinput)). |
| `engine.context.<id>` / `engine.context.<id>.when` | A mapping context and the devices it applies to. `control.<action>@<id>`, `engine.gamepad.<action>@<id>` and `engine.mouse.<action>@<id>` bind actions in it (host API 1.72). |
| `engine.group.<action>` | Starts a named section heading at `<action>` in Options → Controls. |
| `engine.movement` | Optional: `walk`, `fly`, or action names to add the engine's built-in movement actions (`starhermit:controls`). |
| `engine.option.*` / `engine.strings` | Optional: declare game-specific settings shown in the runtime's Options menu and JSON string tables used to localize them. |
| `engine.link.<id>` | Optional: declare up to 16 staff-reviewed external HTTPS links opened via `openLink(id)` ([External links](api/game-links.md)). |
| `engine.limits.<name>` | Optional: adjust engine budgets (`fuel_ms`, `gpu_mib`, `heap_mib`, `image_mib`, `images`, `mesh_mib`, `meshes`, `instanced_meshes`, `audio_clips`, `effect_mib`, and more). |
| `engine.remote.files` / `engine.remote.urls` | Optional: declare large remote assets hash-pinned by packaging and fetched on demand (`platform` hosts them on StarHermit). |
| `engine.textures.compress` | Optional: `bc` tells packaging to generate BC-compressed KTX2 files beside PNG/WebP textures; `universal` (host API 1.72) makes one UASTC file for every device, phones included. |
| `engine.textures.stream` / `engine.textures.groups.<name>` | Optional: `true` streams KTX2 mip levels as cameras need them; groups set size limits, bias and streaming for named files (host API 1.72). |
| `engine.meshes.build` | Optional: a JSON file of rules by which packaging compresses `.glb` files and adds levels of detail and collision shapes (host API 1.72). |
| `engine.kernels` | Optional: engine WebAssembly kernels the game uses, such as `volume@2,water@1`, read with `engineKernel(name)` (host API 1.72). |
| `engine.level.<name>` / `engine.levels.startup`, `.server`, `.transition` | Optional: named level files, and which of them play those roles, for `openLevel` (host API 1.72). |
| `engine.tag.<name>` / `engine.tag_redirect.<old>` / `engine.tags` | Optional: gameplay tags with a comment, renamed tags, and JSON files of tags (host API 1.72). |
| `engine.table.<name>` (`.schema`, `.id`, `.base`) | Optional: CSV or JSON data tables that `starhermit check` validates (host API 1.72). |
| `engine.dev.script.<name>` | Optional: a development console script (host API 1.72). |
| `engine.pipelines` | Optional: `async` enables off-frame pipeline creation in browsers, on Direct3D 12 and on Vulkan. |
| `engine.ray_tracing` | Optional: set `off` to opt out of the hardware ray-traced shadow tier. |
| `engine.drop_in` / `engine.agents` / `engine.agents.max` | Optional: enable allied drop-in (`allies`) and AI crew seats (`allies`, with an optional seat cap). |

### Keys for a game with server logic

Pick **one** server style. Declaring both `server=` and `container.image=` is refused.

These work in an **uploaded folder** as well as a repository. A `server=` script travels inside the
folder you upload and its source is read straight out of the archive, so a game with authoritative
rules needs no repository at all. If the declaration cannot be honoured — the script is missing,
points outside the folder, or asks for a container you are not approved to run — the whole upload is
refused rather than a half-configured game being created.

| Key | Meaning |
|---|---|
| `server` (alias `server_script`) | Path to a JavaScript file that runs as the authoritative server in StarHermit's sandbox. See [Game Scripts](api/game-scripts.md). |
| `container.image` | A **digest-pinned** image (`name@sha256:<64 hex>`) to run as the server. Tags are refused. See [Container Game Servers](api/container-games.md). |
| `container.port` | Port your container listens on. |
| `container.memory_mb` | Requested memory in MiB, clamped to operator limits. |
| `container.cpu` | CPU limit for the container. |
| `container.health` | Path the platform probes for readiness. |
| `container.env.<NAME>` | An environment variable passed to your container. |

### Starting matchmaking before every human seat is filled

These settings apply to an authoritative game using StarHermit matchmaking, with either a
JavaScript or container server:

```ini
matchmaking.max_wait_seconds=30
matchmaking.ai_players=2
```

| Key | Meaning |
|---|---|
| `matchmaking.max_wait_seconds` | Integer **0–86400**. Start an underfilled match when the oldest selected ticket has waited this many seconds. `0` starts immediately. Omit to keep the default full-human-match-or-expire behavior. |
| `matchmaking.ai_players` | Integer **0–31**, default **0**. At the deadline, fill up to this many vacant seats with AI; leave any further vacant seats empty. Requires `matchmaking.max_wait_seconds`. |

The queue's capacity comes from a script's `game.queues`; without a declaration it is 1v1.
The current container `/describe` reader does not import `queues`, so container matchmaking uses
the implicit 1v1 shape. For example, in a script-declared eight-seat queue with three humans waiting,
the settings above start with three humans, two AI players and three empty seats. A full human
match can start before the deadline and gets no AI. Setting AI to `0` allows a human-only match
with empty seats, including a single human if the game supports that.

The platform checks on enqueue and during periodic matchmaking checks (default every **5 seconds**),
so a start may follow the deadline by up to a sweep interval under normal load. Elo compatibility
and each ticket's allowed queue subset still apply. Parties stay together on one team; at the
deadline a smaller party or solo player may occupy a larger team, with the remaining seats
available for AI or left empty. Tickets are not combined into one team.

**Your game server must accept underfilled matches and implement AI behavior.** StarHermit marks
the AI players; it does not generate their moves. A rejected session cancels the selected tickets.
The frozen seat layout is provided as `ctx.matchmaking`, and occupied seats appear in `ctx.players`;
see [the server context](api/game-scripts.md#matchmaking-seat-layout). Empty seats are not automatically
filled by late joins.

Repository redeploys and uploads apply these settings. A supplied manifest without the keys resets
them; a patch with no manifest preserves them. Invalid values are refused (upload `422`, or a failed
repository deployment). These settings do not affect explicit practice games or realtime-room
quick-join/backfill.


## How to create one

1. Open a plain-text editor — Notepad, TextEdit, VS Code, anything. Not Word.
2. Type the keys your game needs, one per line (start from an example below).
3. Save it as `starhermit.txt` in the folder you are going to upload, encoded as UTF-8.

On Windows, Notepad's "Text Documents" save type appends `.txt` to whatever you type, so naming the
file `starhermit.txt` yields `starhermit.txt.txt`. Either choose **All Files** in the save dialog, or
turn on File Explorer's **File name extensions** view and rename it afterwards. A file named
`starhermit.txt.txt` is not found and the upload is refused.

The name is exact: all lower case, no spaces. `Starhermit.txt` and `starhermit.TXT` work because the
lookup is case-insensitive, but `starhermit.text`, `starhermit.cfg` and `manifest.txt` do not.

## Examples

### Browser-only game

```text
name=Asteroid Garden
launch=index.html
```

### Game with cover art

```text
name=Asteroid Garden
launch=index.html
cover=art/cover.png
```

A relative path is resolved against the launch file (no `..`, no leading `/`, no query string) and
must end in `.png`, `.jpg`/`.jpeg`, `.gif`, `.webp` or `.svg`. An absolute URL must be `https://` —
`http://` is dropped — and on GitHub or `starhermit.com`, as no other host is contacted. The bytes are sniffed, so the URL itself needs no image extension.

The line is re-read on every deploy, so changing it changes the cover and removing it removes the
cover. An image set from **Manage → Cover art** in the web dashboard (or by a StarHermit operator)
overrides it: that choice lives outside the build, so a redeploy never undoes it. Removing the
upload falls back to this line again.

#### Library tiles

Cover art is poster art: both libraries **scale it to fill the tile and centre-crop** whatever does
not fit. The tiles are not the same shape.

| Surface | Tile | Crop |
|---|---|---|
| Windows client | 136×136 square | Fills the square; other shapes lose their edges |
| Web dashboard | Square | Fills the square; other shapes lose their edges |

Keep the subject in the **centre**. Letterboxing is never applied — empty
margins you add around the art are cropped away with everything else.

SVG covers show on the web library. The Windows client has no SVG decoder, so that tile falls back
to the favicon while the web tile still shows the cover. Prefer PNG, JPEG or WEBP when you want
the same tile on both.

### Details page: banner, tags and links

Selecting your game in a library's **list** view opens its details page. The top of it is yours to
dress:

```text
name=Asteroid Garden
launch=index.html
cover=art/cover.png
banner=art/banner.jpg
tags=Singleplayer, Puzzle, Relaxing
link.Discord=https://discord.gg/asteroid-garden
link.Patch_Notes=https://example.com/asteroid-garden/changelog
```

- **`banner`** follows the `cover` rules exactly (relative to the launch file or an absolute
  `https://` URL, at most 6 MB). It is shown **full width at about 3.2:1** and centre-cropped to the
  window, so a 1920×600 image fits best. The game's name is drawn over the **bottom-left** and the
  tags over the **top-right** — keep those corners quiet. Without a banner the page uses your cover
  art. SVG banners show on the web only, as with covers.
- **`tags`** are shown as chips. A game with a server backend is also marked *Multiplayer*.
- **`link.<label>`** lines become buttons under the play bar, in the order you write them.

Everything else on the page — play time, last played, achievements, friends who play, reviews,
activity and your release notes — comes from the platform. All three lines are re-read on every
deploy, and removing one removes it.

### Game with a description and release notes

```text
name=Asteroid Garden
launch=index.html
description=Tend a garden on a drifting asteroid.
release_notes.file=CHANGELOG.md
```

### Static site whose entry point is not at the root

```text
name=Tower Rush
launch=public/game.html
```

### Game with a sandboxed JavaScript server

```text
name=Correspondence Chess
launch=index.html
server=server.js
```

### Game with a container server

```text
name=Voxel Skirmish
launch=index.html
container.image=ghcr.io/octocat/voxel-server@sha256:9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08
container.port=8080
container.memory_mb=512
container.health=/healthz
container.env.LOG_LEVEL=info
```

### Claiming a listing you own — repository games only

Set `owner` to the immutable StarHermit user ID returned as `id` by `GET /api/v1/me`—not the
profile username or nickname:

```text
name=My Game
launch=index.html
owner=3fa85f64-5717-4562-b3fc-2c963f66afa6
```

## Who owns an uploaded game

**The account that uploads it.** Always, and there is nothing to configure.

An upload has no repository behind it, so there is nothing for anyone to prove control of: the
platform records the uploading account as the submitter and leaves the GitHub owner field empty, so
no claim can ever match the row. An `owner=` line in an uploaded build is ignored, and the clients do
not offer a field for it — putting a game in another person's name would assign them responsibility
for content they did not publish, which is not something an upload form should be able to do.

Handing a game you already own to someone else is a separate, deliberate action from its Manage menu
after the fact, not a decision made while adding it.

## Publishing from a GitHub repository instead

If your game lives in a `github.com` repository, put `starhermit.txt` at the **repository root** and
submit the repo URL — the platform reads the manifest straight from the repo and no upload is
involved. Everything above applies unchanged, except that "everything adjacent" means everything in
the repository, which is a good reason to keep build output and sources in separate repos (or to use
the folder upload for your built output).

See [GitHub Games](api/github-games.md) for the repository flow, and
[Add a game from a local folder](api/github-games.md#add-a-game-from-a-local-folder) for the upload
endpoints the clients call.

## Limits

One game may occupy **2 GB** on starhermit.com (allowance may vary by deployment), and that is
also the ceiling on a single replace upload. A [`?mode=merge`](api/github-games.md#partial-updates-modemerge)
patch is bounded by the resulting tree, so a small upload that would make the live game exceed the
allowance is refused. Deeply
nested paths are refused: the archive format caps a path at 100 characters for the file name plus 155
for its directory prefix, so shorten very long folder chains.

## Troubleshooting

| What you see | Why |
|---|---|
| The client says your build has no manifest | No `starhermit.txt` at the root of what you picked (a copy deeper inside does not count). This is a prompt, not a refusal — fill in the dialog's fields and one is written for you. |
| Your `.tar` is refused as "extended headers" | The *client* packer that re-homes a single `.tar` into `client/` still refuses GNU long-name and PAX blocks (rewriting those metadata blocks is how the next entry is named). `git archive` and `tar -czf .` are accepted by the platform itself. Re-create with `tar --format=ustar`, or upload the folder. |
| You edited a field but the old value is live | The manifest inside your build is unchanged; only the bundle got the new one. Update the file in your build so the next upload starts from the right values. |
| "A display name is required" | No `name=` line, and no display name typed into the form. |
| "A launch path is required" | No `launch=` line and no `index.html` at the folder root. |
| "The upload's files do not contain the launch file" | `launch=` names a file that is not in the folder. Check the spelling and that it is relative to the manifest, not absolute. |
| Your game published but is missing files | Those files were not adjacent to the manifest. The upload starts at the folder holding `starhermit.txt`; nothing above it is included. |
| The library tile shows the favicon, not your cover | `cover=` is missing, is not a usable image path/`https://` URL, names a host other than GitHub or `starhermit.com`, or the file is not beside the launch file. Bad values are dropped silently — the game still publishes. SVG appears on the web library only; the Windows tile falls back to the favicon. An image from **Manage → Cover art** overrides the manifest until you remove it there. |
| Your description or release notes did not appear | The key is misspelled (unknown keys are ignored), the `*.file` path is not a `.md`/`.markdown`/`.txt` file relative to `starhermit.txt`, or the file was not in what you published. A missing file keeps the previous text. |
| Your release notes show `\n` literally | Only the inline form turns `\n` into a line break. Text read from a `*.file` is used exactly as written. |
| `container.image` refused | It is not digest-pinned. Use `name@sha256:<64 hex>`, not a tag. |
| The controls API says "This game declares no controls." | No valid `control.*` line in the build that is live. Check the lines against [Controls](#controls) and publish a new build — see [Tutorial: add controls to your game](tutorials/game-controls.md). |
