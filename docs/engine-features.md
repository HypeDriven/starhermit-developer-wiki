# Engine features

Engine **1.72.0** (host API 1.71) provides built-in simulation, rendering, post-processing, audio, UI,
and platform features for script games. This page gives an overview of each area and what to expect
from it. Every module, member, option, unit, and limit is documented in the
[engine API reference](engine-api/index.md) and in your game's `.starhermit/starhermit.d.ts`
(`starhermit types` writes it); this page does not repeat them.

## Turning them on

Declare the current release and host API minor in `starhermit.txt`:

```text
engine.api=1
engine.version=1.72.0
engine.minor=71
```

Raising `engine.minor` opts your game into host API 1.71's modules and behaviour; test on the new
runtime before publishing (see
[moving to a newer engine](tutorials/starhermit-engine.md#9-move-to-a-newer-engine)).

Some APIs follow three.js r185 and keep its names and behaviour. Others are **engine extensions**,
marked as such in the declarations: they have no three.js equivalent and do not run on plain three.js.

## What to expect on every device

- **Every visual feature has a fallback ladder** (full → reduced → minimal → off) on every runtime,
  native and browser. When the device or the player's graphics settings cannot run a tier, the engine
  steps down and records a note in **Options → Graphics** saying what was lowered. You do not need to
  detect capabilities yourself, though `renderer.capabilities` and properties such as `ocean.tier`
  report what was chosen.
- **Simulation is deterministic.** Physics, vehicles, navigation, destructible voxels, grid
  simulation (`starhermit:flow`, without `timeCapMs`), the water's wave field (`heightAt`, `sampleAt`, `buoyancy`), the wind's `velocityAt`, procedural surfaces, and
  CPU particles give bit-identical results natively and in browsers, so lockstep multiplayer can rely on
  them. GPU particles and everything drawn are not deterministic and cannot be read by gameplay.
- **Native work is charged before it runs.** Calls into native subsystems charge
  [fuel](tutorials/starhermit-engine.md#10-limits-and-the-licence) up front in proportion to their
  work, with hard bounds so an oversized call throws a `RangeError` instead of stalling the frame.
  Counts are capped (for example 64 vehicles, 16 heightfields, 16 tracks, 16 nav meshes, 8 ponds).
- **Render-target budgets degrade gracefully.** `usage().renderTargets` and `budgets().renderTargets`
  report render-target usage. Core scene modules (`SkyAtmosphere`, `WeatherEffects`, `WindField`,
  `Ocean`, `VolumeEffects`) reserve priority over `GPUParticleEmitter`; if a budget fills, modules
  warn once and step down (for example moving GPU particles to the CPU) rather than throwing.

## Physics: `starhermit:physics`

`PhysicsWorld` is a deterministic 3D rigid-body world (an engine extension):

- **Bodies:** dynamic, static, and kinematic, with exact kinematic targets.
- **Colliders:** sphere, box, capsule, cylinder, cone, convex hull, triangle mesh, heightfield, plane,
  and triangle. Meshes and hulls can be built straight from a `BufferGeometry`.
- **Joints:** fixed, ball, hinge, slider, distance, rope, spring, and cone-twist, with limits, motors,
  and breaking.
- **Queries:** ray casts, shape casts, overlaps, and touch events.
- **Characters:** a kinematic `CharacterController` with sliding, slope limits, autostep, and ground
  snapping.

Units are metres, kilograms, and seconds, within 1,000,000 m of the origin. Step from `onFixedUpdate`
and interpolate visuals in `onRender`:

```ts
import { onFixedUpdate, onRender } from "starhermit:engine";
import { PhysicsWorld } from "starhermit:physics";

const world = new PhysicsWorld();
world.createCollider({ shape: { type: "trimesh", geometry: level.geometry } });
const crate = world.createBody({ position: [0, 5, 0], object: crateMesh });
world.createCollider({ shape: { type: "box", halfExtents: [0.5, 0.5, 0.5] } }, crate);
onFixedUpdate((dt) => world.step(dt));
onRender((alpha) => world.sync(alpha));
```

## Vehicles: `starhermit:vehicle`

`Vehicle` simulates driving dynamics from a `.vehicle` text or spec object: Pacejka tyres,
suspension, drivetrain (engine, clutch, gearbox, differential, brakes), aerodynamics, ABS, traction
control, and stability control. Vehicles drive on flat ground, a `Heightfield`, or a `PhysicsWorld`.
`Track`, `LapTimer`, `Autopilot`, and `formatLapTime` provide circuits, lap/sector timing, and AI
drivers.

## Controls and cameras: `starhermit:controls`

- **three.js camera controls:** `OrbitControls`, `MapControls`, `PointerLockControls`,
  `FirstPersonControls`, and `TrackballControls`, wired to engine input and gamepads.
- **Camera rigs and director:** `FollowRig`, `ChaseRig`, `OrbitRig`, `FirstPersonRig`, `TopDownRig`,
  `SideScrollerRig`, `CameraCollision`, `CameraDirector`, and damping helpers (`smoothDamp`,
  `smoothDampVector`, `smoothDampAngle`, `smoothstep`).
- **Player movement:** `PlayerController`, plus built-in movement actions (`engine.movement=walk`,
  `fly`, or specific action names in `starhermit.txt`) read via `readMovement`, `MOVEMENT_ACTIONS`,
  and `WALK_ACTIONS`.
- **Scene editing:** `TransformGizmo` draws interactive handles over an object for mouse or touch
  translate, rotate, and scale manipulation.

## Navigation: `starhermit:nav`

Deterministic native pathfinding and crowd steering (an engine extension):

- **`NavMesh`:** built from triangles with voxelisation and walkable-area filters (`NavQueryFilter`),
  or pre-baked with `toBytes` / `NavMesh.fromBytes`. Supports A\* pathfinding with string pulling,
  area costs, off-mesh links (jumps, drops, ladders), nearest-point queries, mesh raycasts, and random
  points.
- **`NavGrid`:** A\* pathfinding on 2D tile grids.
- **`Crowd`:** local steering for up to 256 agents per crowd with arrival, separation, collision, and
  off-mesh link traversal.

## Destructible voxels: `starhermit:voxel`

`VoxelWorld` and `VoxelDebris` provide deterministic destructible voxel levels with palette materials
(`hardness`, `density`, `anchor`, `indestructible`), box/sphere/cut edits, explosions that detach
unsupported islands into rigid-body debris, and optional hooks into `ParticleEmitter` and
`VolumeEffects` for blast dust, smoke, and fire.

## Grid simulation: `starhermit:flow`

An engine extension (host API 1.71) for anything a game would otherwise loop over a 2D grid of cells
every frame, run natively on the job pool instead of in script:

- **`FlowGrid`** holds named `f32` or `f16` fields (up to 8,192 cells a side) with writes, reads,
  brushes, sums, bilinear `sample`/`samples` and `raycast` against a summed surface. `setStrata`
  describes the ground as material layers over bedrock (erodibility, permeability, porosity, repose).
- **`FlowProgram`** steps a list of built-in ops in order: shallow `water` (mass-conserving, with
  tracers and velocity output), `erode`, `thermal` slides, `seep`, `diffuse`, `advect`, `source`
  brushes, and declarative per-cell `stencil` formulas with deterministic `rand()`. Quiet 16 × 16
  tiles sleep with exactly the results of running them.
- **`FlowTexture`** and **`FlowMesh`** draw fields without per-frame read-back: a `DataTexture` whose
  changed tiles alone are uploaded, and chunked terrain or water meshes with distance strides, skirts
  and a dry-cell mask.

Results are bit-identical natively and in browsers at any thread count (browsers use one). Leave
`timeCapMs` out of lockstep games, and do not branch on `threads`.

## Sky, weather, and volumes: `starhermit:sky`, `starhermit:weather`, `starhermit:volume`

- **`SkyAtmosphere`** renders a physically based sky with sun, moon (with phase), procedural
  anti-aliased stars (`twinkle`), and the Milky Way placed by date, time, and latitude — or at an
  explicit sun direction via `sunOverride`. It drives a `DirectionalLight` and optionally
  `scene.background` and `scene.environment`, applies colour-space-correct aerial perspective, and
  exposes `aerialFunctions` (`atmo_aerial`) for custom fog hooks. three.js's Preetham `Sky` addon is
  also available.
- **`WindField`** generates deterministic veering/gusting wind (`velocityAt`) with material hooks and
  `sway` / `swayMesh` for foliage.
- **`WeatherEffects`** provides volumetric clouds (blended seamlessly with a matching 2D cloud dome),
  roof-occluded rain with `brightness` and sun/moon/punctual-light `forwardScatter`, wet surfaces and
  puddles, and lightning with thunder, driven by `Weather`, `WeatherState`, and `WeatherCycle`.
- **`VolumeEffects` and `VolumeLayer`** render volumetric smoke, fire, explosions, dust, clouds, and
  fog banks from presets, custom WGSL fields with LOD (`vfx_field_lod`, `vfx_field4`), and `.vdb` /
  WebVDB grids. Supports froxel frame lighting with temporal reprojection, dual-lobe phase and
  spectral media, multi-scale scattering (including punctual lights), view-ray `softDepth` /
  `nearFade`, screen-space occlusion and transparent/sprite veiling (`veilTexture`), and level-set /
  point-grid geometry (`LevelSetMesh`, `LevelSetSurface`, `VolumePoints`).

## Water and underwater: `starhermit:water`

- **`Ocean`** draws FFT waves (`"gpu"`, `"cpu"`, `"gerstner"`, or `"off"` tiers) with reflections,
  refraction, foam, whitecaps, and shoaling over a seabed height map (`setSeabed`), driven by a
  `WindField` or `setWind`. Gameplay reads deterministic waves through `heightAt`, `sampleAt`, and
  `buoyancy`.
- **`Pond`** (up to 8) draws wind-rippled still water over a rectangle; **`WaterMaterial`** brings the
  same shading, capillary ripple refraction (`refraction`), physical Snell refraction (`ior`,
  `physicalRefraction`), and underwater transparent refraction (`refractTransparents`) to any mesh
  such as rivers.
- **Underwater rendering:** `renderer.underwater` marches underwater light, shafts, and horizon
  scattering (with `"auto"` / `"half"` / `"full"` depth-aware resolution), and
  `MeshStandardMaterial.underwater` / `MeshPhysicalMaterial.underwater` applies in-water lighting to
  submerged surfaces.

## Surfaces and grass: `starhermit:surfaces`

- `generateSurface` deterministically bakes 20 tiling PBR surfaces (sand, gravel, grass, rock, snow,
  marble, five barks, and more) with colour, normal, AO, roughness, and metalness maps.
- `createSurfaceMaterial` and `createTerrainMaterial` turn baked surfaces into materials with optional
  anti-tiling hooks and three-way vertex-blended terrain.
- `createGrass` builds wind-ready grass breeds (`meadow`, `lawn`, `dry`, `tall`, `verge`, or custom
  `.grass` text) compatible with `generateLods(…, { thin: true })`.

## Particles: `starhermit:scene`, `starhermit:particles`

- **`ParticleEmitter`** (`starhermit:scene`) runs deterministically on the CPU with forces (`wind`,
  `curl`, `buoyancy`, `vortex`, `attract`), plane/heightfield collision, `ring`/`disc` emitters,
  rotation/spin, and `lit`/`soft`/`billboard` sprites. Invalid `set()` values leave settings unchanged,
  and queueing past 256 bursts throws a `RangeError`.
- **`GPUParticleEmitter`** (`starhermit:particles`) simulates up to ~1,000,000 particles per emitter
  on the GPU with forces, scene-depth collision, flipbook texture sheets, velocity-stretched
  billboards, two-point beams, distortion particles, Solstice `.particles` effects
  (`loadParticleEffect`), and automatic state preservation across `deviceResets`. Falls back to CPU
  (up to 4,096 particles) when GPU targets are unavailable.

## Building games: `starhermit:rooms`, `starhermit:runs`

- **`starhermit:rooms`** finds enclosed rooms in a grid with stable ids, scores furniture themes and
  conflict rules loaded from JSON, reports each room's best theme and tier, and emits the events
  between two classifications (host API 1.60).
- **`starhermit:runs`**: `buildRun` lays one continuous mesh (walls, fences, hedges, kerbs, pipes) along
  polylines or occupied grid cells, from a cross-section or a repeated section mesh (host API 1.60).

## Rendering, shadows, and post-processing

| Feature | API | Notes |
|---|---|---|
| Physical materials & subsurface | `MeshPhysicalMaterial`, `renderer.subsurface` | Iridescence, transmission, sheen, specular, anisotropy, subsurface scattering (per-pixel `Surface.subsurface`, phone `tissueFallback`), glTF `KHR_materials_*` |
| Clustered lights & probes | `PointLight`, `SpotLight`, `LightProbe`, `SphericalHarmonics3` | Up to 64 clustered point/spot lights per frame plus diffuse light probes |
| Shadows & ray tracing | `shadow.cascades.cached`, `shadow.penumbra`, `SpotLight` atlas, `PointLightShadow`, `renderer.contactShadows`, `engine.ray_tracing` | Cached cascades, PCSS contact-hardening sun shadows, 4 cascades alongside spot-shadow atlas, contact shadows (`faceAngle`), and hardware ray-traced shadows (including hooked and skinned meshes) on the `raytraced` tier |
| Decals & distortion | Projected decals (`receiveDecals`), `DistortionMaterial` | Scene-depth projected decals and screen-refraction distortion |
| Material hooks | `material.hooks`, `ShaderMaterial` | WGSL vertex/surface hooks with lights, sRGB textures, array uniforms, `frame_time()`/`frame_delta()`, `pass_eye()`, `shSurfaceDepth` / `world` depth output, `vertex_previous()` motion vectors, `Vertex.bind_position`, and SSR/SSGI geometry prepass support |
| Temporal AA, upscalers & frame gen | `renderer.antialias = "taa"`, `renderer.resetHistory()`, `stats().upscaler`, `stats().frameGeneration` | Built-in TAA (falls back to FXAA) plus NVIDIA DLSS/DLAA, Intel XeSS, and AMD FSR 3.1 upscaling and vendor frame generation on supported desktop runtimes; from host API 1.71 these are on by default in native windows unless the player chose otherwise or the game assigns `renderer.antialias` |
| Screen-space effects & exposure | `renderer.ssr`, `renderer.ssgi`, `renderer.exposure.auto` / `.current` | SSR and SSGI (High/Ultra; dropped first under effect budget) and automatic exposure with EV100/scale readback |
| Lens, bloom, grading & motion blur | `renderer.bloom` (`model: "urp"`), `renderer.colorLut`, `renderer.bokeh` (`nearField`, `autofocus`), `renderer.lens` (`lift`), `renderer.lensFlare`, `renderer.sensorNoise`, `renderer.motionBlur`, `Object3D.motionVectors` / `.motionScale` | URP or three.js bloom, 3D colour LUTs, foreground/background bokeh depth of field, pseudo lens flare, per-object/camera velocity motion blur, sharpening, and film grain |
| Post-processing composer | `starhermit:postprocessing` (`EffectComposer`, `RenderPass`, `OutputPass`, `ShaderPass`) | Chainable WGSL post passes with built-in three.js-style shaders (`CopyShader`, `DotScreenPass`, `HalftonePass`, `RGBShiftShader`, `SepiaShader`, `VignetteShader`, `LuminosityShader`, `ColorifyShader`) and full-precision `renderer.sceneDepth` |
| Async pipelines & dynamic resolution | `engine.pipelines=async`, `renderer.compileAsync`, `asyncPipelines`, `setTargetFps`, `stats().auto` | Off-frame pipeline compilation in browsers, on Direct3D 12 and (host API 1.71) on Vulkan, custom material programs generated on a background thread, dynamic render-scale management, and per-game frame-rate caps |

## Textures, media, animation, and LOD

- **Compressed textures and images:** KTX2 (BC1/BC3/BC4/BC5/BC7, up to 22.3 MiB, unpacked to RGBA8
  where BC is unsupported), `CompressedArrayTexture`, mipmapped `DataArrayTexture`, JPEG/PNG/WebP
  images, glTF `KHR_texture_basisu`, `Texture.preserveCoverage` for alpha-tested foliage, and
  `engine.textures.compress=bc` automatic packaging. Inspect GPU allocations with `imageUsage()`.
- **Video textures:** `VideoTexture` plays WebM (VP8 and VP9) video with Opus or Vorbis audio onto any
  scene texture.
- **Animation:** morph targets (including glTF), `AnimationGraph` (layered state machines, blend
  spaces, bone masks, additive layers), `SkeletonUtils.retarget` / `retargetClip` / `clone`,
  `compressClip`, `setUpdateIntervals`, shared `AlembicCache` (`clone()`, `timeOffset`), and
  `InstancedSkinnedMesh` (`bakeSkinnedAnimations`, `fromMatrices`, bone overrides, root offsets).
- **Levels of detail:** `SimplifyModifier`, `generateLods` (for `LOD` and `InstancedMesh`, with
  `impostor` and `lockBorders` options), and scene-wide triangle budgets via `LodBudget` /
  `renderer.lodBudget`.

## Audio, 2D canvas, UI, and platform extensions

- **Audio (`starhermit:audio`):** Web Audio graph with `audio.stream(path)` for Ogg Opus/Vorbis music,
  per-clip and per-stream `filters`, `WaveShaperNode`, `ConvolverNode`, `DynamicsCompressorNode`,
  `AnalyserNode`, channel splitters, and channel mergers.
- **2D canvas (`starhermit:canvas`):** Off-screen `CanvasRenderingContext2D` with CSS `filter`
  (`blur()`, `drop-shadow()`, colour filters), `imageSmoothingQuality`, extended font properties, and
  wide-gamut colours (`lab()`, `lch()`, `oklab()`, `oklch()`, `color()`).
- **UI & Options (`starhermit:ui`, `starhermit:storage`):** Immediate-mode widgets with CSS-like
  styles, touch fling momentum in `scrollArea`, layout queries (`rectOf`, `hitTest`, `focusedId`),
  `openMenu({ tab })`, and game-declared settings in the runtime's Options menu (`engine.option.*`
  localized through `engine.strings`).
- **Allied drop-in and AI crew (`starhermit:platform`):** Opt in with `engine.drop_in=allies` and
  `engine.agents=allies` (`engine.agents.max`) so players' allies and local/hosted AI crew can join
  room seats, receive observations, issue checked actions, and speak in voice chat.
- **Search, menus and model assets (host API 1.60):** `text.fuzzy` ranks fuzzy matches, `searchList`
  and `openContextMenu` / `contextMenu` build searchable lists and command menus, `assets` (`prefetch`,
  `onReady`, `ModelSlot`, `release`) manages model residency, and `renderThumbnail` / `modelIcon` draw
  a model as an icon.
- **Device motion (host API 1.59):** `deviceOrientation()` in `starhermit:input` always returns an
  orientation (sensors with `engine.capabilities=motion`, else a monitor on a desk).
- **Memory budgets follow the device (host API 1.61–1.63):** unset limits derive from the device and
  graphics level, oversized textures are fitted down, and `budgets()` / `usage()` report the result
  (see the [tutorial](tutorials/starhermit-engine.md#10-limits-and-the-licence)).
- **Auto graphics (host API 1.65–1.70):** Auto reacts within seconds to frames far over budget, steps
  down for CPU-bound scenes, prewarms neighbouring levels' pipelines and remembers where it settled per
  game, backend, GPU and window size. Browsers overlap the page's draw with the worker's next frame.
- **Fixed-step catch-up and heap pacing (host API 1.71):** `setFixedRate(hz, { maxSteps })` caps how
  many fixed steps a slow frame catches up (1–5), so a weak device drops time instead of falling
  further behind; natively, the collector paces to `budgets().heapTargetBytes` when `heap_mib` asks
  for more than the device would give.
- **WebAssembly entry modules:** Games can run native-speed AOT-compiled WebAssembly modules in the
  main realm or in multi-threaded `starhermit:script` workers (see
  [Native performance](native-performance.md)).

## Where to read more

- [Engine API reference](engine-api/index.md) — every module, member, option, unit, and limit.
- [Tutorial: build a game with the StarHermit engine](tutorials/starhermit-engine.md) — start from an
  empty folder and publish.
- [Native performance for script games](native-performance.md) — where heavy per-frame work belongs.
