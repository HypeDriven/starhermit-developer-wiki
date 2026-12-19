# Best practices for making a game

Advice that applies to any game, whatever engine or platform it uses. Where StarHermit has a tool or
page for a practice, it is linked; the practice applies without it.

## Scope and plan

- **Start smaller than you think.** Finish a game you can build in a few weeks before starting one
  that takes a year. A finished small game teaches more than an unfinished large one.
- **Find the core loop first.** Write down the 30-second action the player repeats (aim, shoot,
  collect; place, wait, harvest). Prototype only that, with placeholder shapes, until it is fun.
  Content, menus and art come after.
- **Make a vertical slice before scaling content.** One level or match with final-quality art,
  audio, UI and feel shows what a full level really costs to make.
- **Keep a cut list.** Decide what you will drop when time runs short before you are short of time.

## Structure the code

- **Separate simulation from presentation.** Game rules update state; rendering, audio and UI read
  it. That separation makes save files, replays, multiplayer, tests and headless servers possible.
- **Step the simulation at a fixed rate** (for example 60 Hz) and draw at the display's rate,
  interpolating between the last two steps. Cap catch-up steps so a slow device drops time instead
  of spiralling. The [engine tutorial](tutorials/starhermit-engine.md#4-write-the-first-version)
  shows the pattern.
- **Keep the simulation deterministic** if you want lockstep multiplayer or replays: one seeded random
  generator, no wall-clock time or iteration order of unordered maps in rules, and no reading back
  from the GPU.
- **Map inputs to actions, never to keys.** Rules ask "is `jump` pressed", so keyboard, gamepad and
  touch all work and players can rebind. See [game controls](tutorials/game-controls.md).
- **Use data for content.** Levels, items, tuning numbers and strings belong in data files, not code,
  so designers can change them without a rebuild and translators can reach every string.
- **Profile before optimising.** Measure frame time on your weakest target device, find the hot spot,
  then fix it. Batch or instance repeated meshes, pool short-lived objects, and move bulk per-entity
  or per-cell work out of script ([native performance](native-performance.md)).

## Feel and readability

- **Respond to every input within a frame**, with sound, animation or a visual cue, even when the
  action is refused.
- **Tune "game feel" deliberately:** acceleration curves, input buffering, coyote time, hit-stop,
  screen shake and camera easing are often the difference between stiff and satisfying.
- **Teach by play, not text.** Introduce one mechanic at a time in a safe space before testing it
  under pressure.
- **Make state readable at a glance:** health, objectives and threats should be clear from shape,
  colour and motion, not colour alone.

## Players on every device

- **Offer accessibility options early**, when they are cheap to add: rebindable controls, subtitles
  with size and background options, colour-blind-safe palettes, reduced screen shake and flashing,
  hold-to-toggle alternatives, and adjustable game speed or difficulty.
- **Provide Graphics, Audio, Controls and Language settings**, with an Auto default that fits the
  device. See [graphics options](tutorials/graphics-options.md), [audio options](tutorials/audio-options.md)
  and [localization](tutorials/game-localization.md).
- **Plan for localization from the start:** no text baked into images, room for longer strings,
  right-to-left layouts, and every string in a translation table.
- **Design for interruption:** pause on focus loss, save often, and resume cleanly after a phone call
  or a closed lid.
- **Set a budget per target** (frame time, memory, download size) and test on the weakest device you
  support, not only your development machine.

## Saves and data

- **Version your save format** and migrate old saves forward; validate a save before you adopt it.
- **Save at checkpoints and on exit**, and never overwrite a newer save with an older one. See
  [safe cloud saves](tutorials/cloud-save-sync.md).
- **Never trust the client** for anything that matters to other players: scores, currency, rankings
  and match results must be decided or checked by a server.

## Multiplayer

- **Choose the authority model first:** server-authoritative for competitive play, host-authoritative
  or lockstep for co-op and small groups. It shapes every system after it
  ([choosing an integration](choosing-an-integration.md)).
- **Send inputs or compact state, not everything.** Predict the local player, interpolate remote
  ones, and reconcile on server updates ([client-side prediction](tutorials/kart-racer.md#client-side-prediction)).
- **Test under bad networks** — latency, jitter, packet loss and disconnects — from the first
  networked build, and handle leavers and reconnection ([sessions and recovery](session-lifecycle.md)).

## Test, ship and keep going

- **Playtest early and often** with people who have not seen the game. Watch silently, note where they
  get stuck, and fix the game before the tutorial text.
- **Automate what you can:** unit tests for rules, a headless run of the simulation, and a build that
  packages and checks the game on every change ([CI/CD builds](tutorials/ci-cd-build-upload.md)).
- **Collect crash and bug reports from players** with enough context to reproduce them
  ([reports](api/reports.md)).
- **Use version control from day one**, with large binary assets in LFS or outside the repository.
- **Ship, then iterate.** Release a small, stable version, then improve it in regular updates driven
  by what players actually do. Keep a changelog players can read.
- **Respect licences.** Track the licence of every asset, font, library and sound you use, and credit
  them as their licences require.

## See also

- [Game development resources](game-development-resources.md) — third-party tools and references.
- [Engine features](engine-features.md) — what the StarHermit engine provides for each area.
