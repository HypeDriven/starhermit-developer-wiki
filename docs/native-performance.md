# Native performance for script games

A StarHermit engine game runs the same package in browsers and natively. The two run your code very
differently, so choose where heavy work lives before you port or write it. This page covers script
speed, WebAssembly, GPU-bound scenes, workers, and measurement.

## How your code runs

| | In browsers | Natively |
|---|---|---|
| Game JavaScript | The browser's own engine, full speed | The engine's own interpreter, no JIT (by design, for security) |
| WebAssembly, main realm | The browser's WebAssembly | Platform-compiled native code ([details](#compiled-webassembly)); otherwise the engine's interpreter |
| `starhermit:script` workers' JavaScript, `sandbox()` and `authority()` | The browser's own engine from host API 1.72; the engine's interpreter for older games | The engine's interpreter |
| WebAssembly in `starhermit:script` workers | The browser's WebAssembly from host API 1.72, with the engine's results and memory limit; the engine's interpreter for older games | Platform-compiled native code, as in the main realm |

- Natively, real game JavaScript is about **15–25× slower than V8**. Micro-benchmarks can suggest
  about 8×. Don't rely on them.
- Native WebAssembly that the platform has compiled runs at **roughly V8 speed**: about 7× faster
  than the interpreter on the engine's simulation benchmark, about 1.4× V8's time. Interpreted
  WebAssembly is about 8–18× slower than V8.
- `starhermit check` runs JavaScript exactly as a windowed game does. Benchmark with a `--release`
  engine build only.

## Compiled WebAssembly

When you publish a game containing `.wasm` modules, the platform compiles each module ahead of time in
a sandboxed build and signs the result. The native runtime downloads it, verifies the signature,
caches it, and runs it as native code. You don't need to change the game; just publish it.

- **Where:** Windows x86-64, Linux x86-64, macOS (Intel and Apple Silicon), and Android (arm64 and
  x86-64), SIMD modules included. x86-64 CPUs need x86-64-v2 or newer (SSE4.2 and POPCNT). Older CPUs,
  32-bit ARM Android and clients distributed through Google Play interpret.
- **When:** an instance created before the compiled code has downloaded keeps interpreting. Later
  instances run compiled, including the next launch, which loads it from the disk cache.
- **Same results:** compiled code matches the interpreter bit for bit, including fuel and traps.
- **Check and disable:** `stats().wasm` reports whether each instantiated module is running
  `"native"` or `"interpreted"`. With `--dev`, the log also shows why. `STARHERMIT_WASM_AOT=0` turns
  compilation off.
- **Only WebAssembly:** the platform does not compile game JavaScript or TypeScript. Natively it always
  runs in the interpreter.
- **Engine kernels:** a module named with `engine.kernels` (`volume`, `water` and others, host API 1.72) is
  compiled into the native runtime itself, so it needs no download and runs compiled everywhere.

## Heavy per-frame work

Simulation, meshing, pathfinding, and entity builds are the usual hot spots.

1. **Write the hot code in Rust or another WASM language** and run it as WebAssembly, ideally in a
   `starhermit:script` worker. Once the game is published, it runs natively at close to V8 speed,
   while plain JavaScript stays about 15–25× slower.
2. **Choose a path with `runtime()`** from `starhermit:engine`. `"web"` means V8, so JavaScript is
   fine there. `"native"` means you should prefer the WASM path. Workers can't import
   `starhermit:engine`, so pass them the answer in a message.
3. **Keep plain JavaScript for game logic, UI, and orchestration.** Spread rare heavy work across
   frames.
4. **Don't compile JavaScript or TypeScript to WebAssembly for speed.** The result still needs a
   JavaScript object model, so it gains nothing.

For many similar entities, [`starhermit:world` kernels](tutorials/starhermit-engine.md#6-many-things-at-once-starhermitworld)
run natively too. For work over a 2D grid of cells (water, erosion, heat, smoke, pollution),
`starhermit:flow` programs run natively across threads with bit-identical results (see
[Engine features](engine-features.md#grid-simulation-starhermitflow)). For your own tile-map loops over typed
arrays, `grid.kernel` in `starhermit:world` (host API 1.72) compiles a function of one cell and its
neighbours: on 2048 × 2048 maps the engine's benchmarks ran 22–27× faster than in the interpreter, about
1.4–2.2× V8's time.

Before writing a system in script, check whether host API 1.72 already runs it natively: skeletal animation
(`starhermit:animation`), characters (`stepMovers`), behaviour trees, perception, traffic, crowds and flow
fields, projectiles, and scattering (`starhermit:procgen`). See [Engine features](engine-features.md).

If the fixed-step simulation itself is slower than its rate on a weak device, cap the catch-up with
`setFixedRate(hz, { maxSteps })` (host API 1.71) so a slow frame drops time instead of running up to
five slow steps.

## GPU-bound scenes

Natively, the GPU usually becomes the limit only after script time is under control.

- Use `InstancedMesh.setLevels([...])` (or `generateLods`) with low-poly levels and a draw distance,
  three's `LOD`, and a scene-wide `renderer.lodBudget` (`LodBudget`).
- From host API 1.72, occlusion culling is on by default. Use `BatchedMesh` or `renderer.batchObjects` for many
  objects over few meshes, `buildClusterGeometry` for dense models, `buildProxy` for distant groups, and
  `engine.textures.stream=true` when textures outgrow the budget.
- Turn `castShadow` off for small or distant props, and mark static geometry with `movable = false`
  and `shadow.cascades.cached` where appropriate.
- Limit shadow cascades with `shadow.cascades = { count, maxDistance }`, an engine extension.
- Set `engine.pipelines=async` in `starhermit.txt` and call `renderer.compileAsync(...)` to avoid
  pipeline-compilation hitches on startup and scene transitions. From host API 1.71 Vulkan, like
  browsers and Direct3D 12, draws objects from the frame their pipelines are ready instead of waiting.
- Set `STARHERMIT_GPU_PASS_TIMES=1` to print GPU time for each pass.

## Workers

- In both native and browser runtimes, `starhermit:script` workers run on their own thread, so long
  entries do not block game frames.
- A worker with listeners lives until `terminate()`, and `await worker.terminate()` settles once it
  exits.
- Workers can read package files (`files`), send binary and transferable messages, and report progress
  with `reportProgress`.

## Measuring

- Compare native and web using the same build.
- `stats()` reports frame percentiles (`frameP50Ms`, `frameP95Ms`, `frameP99Ms`, `framesOver33Ms`,
  `framesOver50Ms`), script vs GPU time (`stats().gpu`, with `approximate` where hardware timestamps
  are unavailable), backend, upscaler/frame-generation state, and Auto dynamic-resolution activity
  (`stats().auto`).
- `starhermit <game> --trace` records threads, GPU passes, loading and script as a timeline that
  [ui.perfetto.dev](https://ui.perfetto.dev) opens. `--trace-on-hitch 50` keeps only the seconds around
  frames of 50 ms or more, and `--dev --inspect` lets Chrome DevTools take CPU profiles.
- Natively, keep live script data (`stats().heapBytes`) under `stats().heapTargetBytes` where it
  is set (host API 1.71); past it the collector runs more often and the device is likelier to end
  the game.
