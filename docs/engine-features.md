# Engine features

Engine **1.73.0** (host API 1.72) provides built-in simulation, world building, AI, animation, rendering,
post-processing, audio, UI, and platform features for script games. This page gives an overview of each area and what to expect
from it. Every module, member, option, unit, and limit is documented in the
[engine API reference](engine-api/index.md) and in your game's `.starhermit/starhermit.d.ts`
(`starhermit types` writes it); this page does not repeat them.

## Turning them on

Declare the current release and host API minor in `starhermit.txt`:

```text
engine.api=1
engine.version=1.73.0
engine.minor=72
```

Raising `engine.minor` opts your game into host API 1.72's modules and behaviour. A game that declares
an older minor keeps its behaviour, and importing a newer module throws a `TypeError`. Test on the new
runtime before publishing (see
[moving to a newer engine](tutorials/starhermit-engine.md#9-move-to-a-newer-engine), which lists what
changes for an existing game).

Some APIs follow three.js r185 and keep its names and behaviour. Others are **engine extensions**,
marked as such in the declarations: they have no three.js equivalent and do not run on plain three.js.

## What to expect on every device

- **Every visual feature has a fallback ladder** (full → reduced → minimal → off) on every runtime,
  native and browser. When the device or the player's graphics settings cannot run a tier, the engine
  steps down and records a note in **Options → Graphics** saying what was lowered. You do not need to
  detect capabilities yourself, though `renderer.capabilities` and properties such as `ocean.tier`
  report what was chosen.
- **Simulation is deterministic.** Physics, vehicles, traffic, navigation, perception, destruction,
  destructible voxels, procedural generation, native animation, grid simulation (`starhermit:flow`,
  without `timeCapMs`), the water's wave field (`heightAt`, `sampleAt`, `buoyancy`), the wind's
  `velocityAt`, procedural surfaces, and CPU particles give bit-identical results natively and in
  browsers, so lockstep multiplayer can rely on them. GPU particles and everything drawn are not
  deterministic and cannot be read by gameplay.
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
  snapping. For complete movement see `CharacterMover` [below](#controls-and-cameras-starhermitcontrols).

From host API 1.72:

- **Materials and live settings:** `PhysicalMaterial` (friction, restitution, density, surface type),
  per-triangle and per-cell materials, one-way platforms, conveyor `surfaceVelocity`, named collision
  profiles, and mass, damping, gravity scale, CCD and axis locks on live bodies.
- **Contacts and queries:** `world.contacts` with points, impulses and materials, `castRayAll`,
  `castShapeAll`, batched `castRays`, and `sweepNextKinematicPose`.
- **Joints:** six-degree-of-freedom joints, drives, soft limits, joint profiles, `substeps`, and
  `PhysicsHandle` for grabbing bodies.
- **Ragdolls:** `PhysicsAsset.fromSkeleton` fits bodies and joints to a skinned mesh and `Ragdoll` blends
  between animation and simulation. `starhermit-tools physics-asset` fits one at build time.
- **Gameplay helpers:** `ProjectilePool` (up to 65,536 shots a pool), `GameplayVolume` triggers with their
  own gravity and friction, and `world.killY`.
- **Ground:** `createHeightfieldTiles` turns a `FlowGrid` into tiled colliders that rebuild only where the
  ground changed, with holes and a material per layer.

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
drivers. `RouteAutopilot` drives a car along a lane graph's route (see [Roads and traffic](#roads-and-traffic-starhermitlanes)).

## Controls and cameras: `starhermit:controls`

- **three.js camera controls:** `OrbitControls`, `MapControls`, `PointerLockControls`,
  `FirstPersonControls`, and `TrackballControls`, wired to engine input and gamepads.
- **Camera rigs and director:** `FollowRig`, `ChaseRig`, `OrbitRig`, `FirstPersonRig`, `TopDownRig`,
  `SideScrollerRig`, `CameraCollision`, `CameraDirector`, and damping helpers (`smoothDamp`,
  `smoothDampVector`, `smoothDampAngle`, `smoothstep`).
- **Player movement:** `PlayerController`, plus built-in movement actions (`engine.movement=walk`,
  `fly`, or specific action names in `starhermit.txt`) read via `readMovement`, `MOVEMENT_ACTIONS`,
  and `WALK_ACTIONS`.
- **`CharacterMover` (host API 1.72):** native characters that walk, fall, swim, fly, crouch and ride moving
  platforms, with any `up` direction (walls, planets) and your own modes. `stepMovers` steps many in one
  call, and `readState` / `writeState` hold a mover's whole state for prediction and rollback.
- **Camera shakes and layers (host API 1.72):** `defineShake`, `CameraDirector.shake`, `ShakeSource`,
  weighted rigs with `push`, and modifiers (`PoseFilter`, `LookAt`, `AxisLock`). Shakes shrink under the
  player's reduced-motion setting.
- **Scene editing:** `TransformGizmo` draws interactive handles over an object for mouse or touch
  translate, rotate, and scale manipulation.

## Input: `starhermit:input`

Actions come from `control.*` lines in `starhermit.txt`, and players rebind them in Options. From host API
1.72 the manifest also declares mouse defaults, held actions, axes and contexts:

```text
control.fire=KeyF | Fire
control.aim=KeyV | Aim
engine.mouse.fire=MouseLeft
engine.mouse.aim=MouseRight
engine.hold=aim
engine.axis.look=2d look | MouseDelta:scale(0.1) RightStick:deadzone(0.15),curve(1.6),rate(180)
engine.axis.move=2d | Keys(KeyW,KeyS,KeyA,KeyD) LeftStick | Walk
engine.context.vehicle=Vehicle
control.fire@vehicle=KeyG | Fire the cannon
```

- **Axis actions:** `input.axis(name)` and `input.vector(name)` read a 1D, 2D or 3D value after its modifier
  chain (dead zone, curve, scale, smoothing, rate, yaw). A `look` axis follows the player's pointer
  sensitivity and inverted look.
- **Mapping contexts:** `input.contexts.add("vehicle")` layers other bindings over the usual ones, for each
  player slot. `engine.context.<id>.when=` picks variants by device.
- **Held actions:** `engine.hold` names the actions that the player's "Held actions: Toggle" setting latches.
- **Preferences:** `input.preferences()` returns the player's sensitivity, inversion, dead zone and hold
  setting.

## Navigation: `starhermit:nav`

Deterministic native pathfinding and crowd steering (an engine extension):

- **`NavMesh`:** built from triangles with voxelisation and walkable-area filters (`NavQueryFilter`),
  or pre-baked with `toBytes` / `NavMesh.fromBytes`. Supports A\* pathfinding with string pulling,
  area costs, off-mesh links (jumps, drops, ladders), nearest-point queries, mesh raycasts, and random
  points.
- **`NavGrid`:** A\* pathfinding on 2D tile grids.
- **`Crowd`:** local steering for up to 256 agents per crowd with arrival, separation, collision, and
  off-mesh link traversal.

From host API 1.72:

- **`TiledNavMesh`:** a navigation mesh in tiles for worlds that stream. Tiles are baked, added and removed
  while the game runs, `findRoute` plans across tiles that are not loaded, and the mesh can rebuild itself
  around moving obstacles and area modifiers near its invokers.
- **`NavGrid` at scale:** up to 8,192 cells a side, hierarchical search, cost classes per unit type, queued
  path requests, and `flowField` steering for thousands of units.
- **Larger crowds:** `new Crowd(nav, { max: 4096, avoidance: "adaptive" })` adds reciprocal avoidance,
  priorities, groups and moving obstacles. `LocalAvoidance` offers the solver alone.
- **`EnvironmentQuery`:** generates, filters and scores places (cover, flanks, spawn points) and picks the
  best.

## AI: `starhermit:behavior`, `starhermit:perception`

Both modules need host API 1.72.

- **`starhermit:behavior`** runs behaviour trees, state machines and rules written as JSON. `BehaviorHost`
  takes your conditions, actions and tasks, and `BehaviorPool` steps many agents with typed blackboards,
  entering script only when a graph asks your game something. Idle agents sleep until an event wakes them.
- **`starhermit:perception`** tells agents what they see, hear, are hurt by and are told. Sight has a cone and
  range and is blocked by physics, terrain or grid fields. `known`, `threats` and `target` give each agent's
  memory.

## Roads and traffic: `starhermit:lanes`

`LaneGraph` (host API 1.72) builds tagged lanes, junctions, pavements and crossings from road lines, finds
routes, and moves thousands of followers in one call. `Traffic` runs cars, signals, parking and walkers on
it: cars follow, change lanes and give way, and `density` keeps streets full around the cameras but out of
sight. `promote` hands a car over to a full `Vehicle` near the player.

## Destructible voxels: `starhermit:voxel`

`VoxelWorld` and `VoxelDebris` provide deterministic destructible voxel levels with palette materials
(`hardness`, `density`, `anchor`, `indestructible`), box/sphere/cut edits, explosions that detach
unsupported islands into rigid-body debris, and optional hooks into `ParticleEmitter` and
`VolumeEffects` for blast dust, smoke, and fire. From host API 1.72 a `break` event reports each island
that comes loose.

## Destruction and mesh editing: `starhermit:fracture`, `starhermit:destruction`, `starhermit:mesh-ops`

These modules need host API 1.72.

- **`starhermit:fracture`** cuts a mesh into closed pieces (Voronoi, planes, slices, bricks) with interior
  materials and break levels, while the game runs or ahead of time with `starhermit-tools fracture`.
- **`starhermit:destruction`**: a `GeometryCollection` is one body and one mesh until impacts, strain or
  explosions break it level by level. Unanchored parts fall, `effects` add particles and sound, and
  `takeDelta` / `applyDelta` keep copies in step across a network.
- **`starhermit:mesh-ops`**: `boolean`, `planeCut`, `remesh`, `bevelEdges`, `voxelMesh`, `offset`,
  `splitParts`, distance queries with `MeshBvh`, and `LiveBoolean` for shapes that keep moving. The
  `…Async` versions work off the game's thread.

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
- **Heightmaps (host API 1.72):** `loadHeightmap`, `loadWeights`, `encodeHeightmap` and `encodeWeights` move
  PNG, raw and EXR files in and out of a grid, tiled sets included. `starhermit-tools terrain convert`
  does the same on the command line.
- **`TerrainLayers` (host API 1.72)** composes noise, sculpted tiles, patches and splines (roads, rivers,
  ridges) into height and weight fields without destroying what lies below, recomputing only changed tiles.
- **`FlowTexture`** and **`FlowMesh`** draw fields without per-frame read-back: a `DataTexture` whose
  changed tiles alone are uploaded, and chunked terrain or water meshes with distance strides, skirts
  and a dry-cell mask.

Results are bit-identical natively and in browsers at any thread count (browsers use one). Leave
`timeCapMs` out of lockstep games, and do not branch on `threads`.

For loops over tile maps in your own typed arrays, `grid.kernel` in `starhermit:world` (host API 1.72)
compiles a function of one cell and its neighbours and runs it natively over a rectangle.

## Terrain: `starhermit:terrain`, `starhermit:virtualtexture`

Both modules need host API 1.72.

- **`Terrain`** draws a `FlowGrid`'s heights on the GPU with levels of detail that change without pops or
  cracks, holes, per-pixel layers, `heightAt`, `raycast`, and shadows. Changes to the grid show the same frame.
- **Terrain packs:** `starhermit-tools terrain build` bakes heights, holes and layers into one file, and
  `Terrain.open` streams its tiles around the cameras. Browsers fetch the pack whole.
- **`createTerrainMaterial`** (`starhermit:surfaces`) blends 1 to 16 layers by weight, height or alpha, with
  triplanar projection.
- **`RuntimeVirtualTexture`** draws the blended ground into pages once and reuses them, and blends objects
  into the ground at their foot.

```ts
import { onRender } from "starhermit:engine";
import { FlowGrid } from "starhermit:flow";
import { renderer, scene } from "starhermit:scene";
import { Terrain } from "starhermit:terrain";

const grid = new FlowGrid({ width: 512, depth: 512 }).addField("ground");
grid.write("ground", heights); // a Float32Array of 512 × 512 heights in metres
const terrain = new Terrain(grid);
scene.add(terrain);
onRender(() => terrain.update(renderer.camera!));
```

## Levels and large worlds: `starhermit:level`

These features need host API 1.72.

- **glTF levels:** Blender custom properties place other files, colliders, start points, navigation and data
  layers. `loadLevel(url)` checks the whole graph, and `level.spawn({ scene, physics, nav })` makes it as one
  instance that `dispose()` takes back. `starhermit check` validates a package's levels.
- **`StreamedLevel` and `openLevel`:** load, show, hide and unload levels in slices, by request or by volume,
  and travel between levels declared with `engine.level.<name>`.
- **`WorldPartition`:** streams a world's cells around its sources, with grids, priorities and budgets.
- **Leased models:** `assets.acquire(url)` in `starhermit:scene` shares one load between users and frees the
  model when the last lease ends.
- **Large coordinates:** scenes draw correctly thousands of kilometres from the origin.
  `shiftWorldOrigin` and `setAutoOrigin` move the origin itself, so physics stays precise far out.
- **`starhermit:proxy`:** `buildProxy` bakes many meshes into one mesh and material for distant views.

## Procedural content: `starhermit:procgen`, `starhermit:polygon`, `starhermit:buildings`, `starhermit:splines`

These modules need host API 1.72.

- **`starhermit:procgen`:** seeded noise, `PointSet` (up to 1,048,576 attributed points sampled, filtered and
  projected natively), `BiomeScatter` for foliage and props by rule, `CellGenerator` for worlds made around
  the player, and `DetailScatter` for grass and litter around the camera.
- **`starhermit:polygon`:** `Polygon2` unions, differences, offsets, cuts and triangulation, curve helpers, and
  density `Region`s.
- **`starhermit:buildings`:** `createBuildings` turns footprints and a JSON style into buildings with roofs,
  modular fronts and levels of detail.
- **`starhermit:splines`:** `SplineMesh`, `sweep`, `bend` and `taper` along a `SplineCurve3`, for roads, rails
  and pipes.

## Tile maps: `starhermit:tilemap`

`TileMap` (host API 1.72) holds orthogonal, isometric, staggered and hexagonal maps of up to 16,384 cells a side
and 64 layers. `createTileMapObject` draws one with any material, building only what the camera sees.
`TileMapLoader` reads Tiled (`.tmx`, `.tmj`) and LDtk (`.ldtk`) maps with their objects and properties, and
`paintTerrain` is Tiled's terrain brush.

## Gameplay data and sequences: `starhermit:gameplay`, `starhermit:cinematics`

Both modules need host API 1.72.

- **`starhermit:gameplay`:** dotted gameplay tags with queries and counts, a message bus addressed by tag, and
  typed `dataTable`s and `curveTable`s from CSV or JSON, checked against a JSON Schema by `starhermit check`.
  `starhermit types` also writes `.starhermit/starhermit-gameplay.js`, the same tag logic to prepend to a
  server script.
- **`starhermit:cinematics`:** `Sequence` holds tracks of keyed sections and markers, and `SequencePlayer` plays,
  seeks and loops it on objects, materials and settings.
- **Time scale:** `setTimeScale`, `hitStop` and `createTimeDomain` in `starhermit:engine` slow or stop the
  game's clock while input, UI and audio keep real time.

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

From host API 1.72:

- **Spawning and motion:** more shapes, spawning on meshes, bones and curves, force and kill volumes, curves
  over life, sorting, and spawning per distance travelled.
- **Looks:** ribbons, particle trails, shaped beams, facing modes, and particles that light the scene.
  `Trail` draws a strip behind any object.
- **Life cycles and events:** `duration`, `loops`, `play`, `stop` and `seek`, spawns, deaths and collisions
  that start other emitters, and `read` / `readAsync` for particle data. `particlePresets` has ready-made
  sparks, smoke, fire and more.

## Building games: `starhermit:rooms`, `starhermit:runs`

- **`starhermit:rooms`** finds enclosed rooms in a grid with stable ids, scores furniture themes and
  conflict rules loaded from JSON, reports each room's best theme and tier, and emits the events
  between two classifications (host API 1.60).
- **`starhermit:runs`**: `buildRun` lays one continuous mesh (walls, fences, hedges, kerbs, pipes) along
  polylines or occupied grid cells, from a cross-section or a repeated section mesh (host API 1.60). From
  host API 1.72 paths can be curves, and `parseGrammar`, `subdivide` and `facade` fit modules of set lengths
  along them.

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
| Fog (host API 1.72) | `HeightFog`, `volumetric`, `LocalFogVolume` | Exponential height fog in one or two layers, volumetric fog with light shafts, and local fog volumes |
| Lights (host API 1.72) | `maxDrawDistance`, `setTemperature`, `LightUnits`, `renderer.lightCutoff`, `shadow.cascades.fade` / `.far` | Distance fades, physical units, blended cascades, and far shadow maps for marked casters |
| Captured light (host API 1.72) | `LightProbeGrid`, `CubeCamera`, `Reflector`, `GroundedSkybox` | three.js r185's baked diffuse probes, live cube captures and planar mirrors |
| Culling and batching (host API 1.72) | `renderer.occlusionCulling`, `BatchedMesh`, `renderer.batchObjects`, `instantiateRepeats` | CPU occlusion culling (on by default), three.js r185's batched meshes, and instancing of repeated meshes |
| Cluster detail (host API 1.72) | `buildClusterGeometry`, `renderer.clusterLod` | Per-cluster levels of detail without cracks, for dense meshes |
| Custom depth and stencil (host API 1.72) | `object.customDepth`, `object.customStencil` | Marked meshes in a separate target, for outlines and x-ray views |
| Shader library (host API 1.72) | WGSL functions in hooks, `starhermit:materials` | Noise, blending, triplanar, flow and view helpers, the engine's lighting (`engine_brdf`, `environment_light`), ready-made hooks and `composeHooks` |
| Async pipelines & dynamic resolution | `engine.pipelines=async`, `renderer.compileAsync`, `asyncPipelines`, `setTargetFps`, `stats().auto` | Off-frame pipeline compilation in browsers, on Direct3D 12 and (host API 1.71) on Vulkan, custom material programs generated on a background thread, dynamic render-scale management, and per-game frame-rate caps |

## Textures, media, animation, and LOD

- **Compressed textures and images:** KTX2 (BC1/BC3/BC4/BC5/BC7, up to 22.3 MiB, unpacked to RGBA8
  where BC is unsupported), `CompressedArrayTexture`, mipmapped `DataArrayTexture`, JPEG/PNG/WebP
  images, glTF `KHR_texture_basisu`, `Texture.preserveCoverage` for alpha-tested foliage, and
  `engine.textures.compress=bc` automatic packaging. Inspect GPU allocations with `imageUsage()`.
- **Video textures:** `VideoTexture` plays WebM (VP8 and VP9) video with Opus or Vorbis audio onto any
  scene texture.
- **Texture formats and streaming (host API 1.72):** `KTX2Loader` reads UASTC, ETC1S, ASTC, ETC2 and BC6H, and
  `engine.textures.compress=universal` packages one file for every device, phones included.
  `engine.textures.stream=true` loads fine levels only as cameras need them, within
  `renderer.textureStreaming`'s pool.
- **Models (host API 1.72):** `OBJLoader`, `STLLoader`, `PLYLoader`, glTF, OBJ, STL, PLY, EXR and KTX2 exporters,
  UV sets `uv1` to `uv3`, and glTF meshopt compression. `engine.meshes.build` quantizes and compresses `.glb`
  files and adds levels of detail and collision shapes at packaging; `starhermit import` converts OBJ, STL,
  PLY and common image formats.
- **Native characters: `starhermit:animation` (host API 1.72).** `Animator` and `updateAnimators` pose many
  characters natively, sampling small ones less often within a time budget. It covers cross-fades and inertial
  blends, masks, additive clips, blend spaces, montages and notifies, root motion with warping, paired moves,
  `AnimatorGraph` state machines, and `Rig` (IK, aim, constraints, full body). `AnimationMixer` stays as it
  was.
- **Crowds (host API 1.72):** `InstancedSkinnedMesh.setLevels` adds levels of detail, and `playAt` plays a clip on
  an instance with no script per frame.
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
- **Mixing (host API 1.72):** `AudioBus` with effect chains and sends, `SoundAttenuation` (falloff shapes, air
  absorption, Doppler, focus), `AudioOcclusion` behind walls, `SoundConcurrency` groups, and voices chosen by
  loudness and priority.
- **Speech (`starhermit:speech`, host API 1.72):** `speak(text)` reads English text aloud on the player's device,
  with captions, a position and eight voices. `prepare()` loads its files on a loading screen.
- **2D canvas (`starhermit:canvas`):** Off-screen `CanvasRenderingContext2D` with CSS `filter`
  (`blur()`, `drop-shadow()`, colour filters), `imageSmoothingQuality`, extended font properties, and
  wide-gamut colours (`lab()`, `lch()`, `oklab()`, `oklch()`, `color()`).
- **UI & Options (`starhermit:ui`, `starhermit:storage`):** Immediate-mode widgets with CSS-like
  styles, touch fling momentum in `scrollArea`, layout queries (`rectOf`, `hitTest`, `focusedId`),
  `openMenu({ tab })`, `ui.richText` for styled runs, inline images and widgets in one paragraph (host API
  1.72), and game-declared settings in the runtime's Options menu (`engine.option.*`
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
- **Engine kernels (host API 1.72):** `engine.kernels=volume@2` names one of the engine's own WebAssembly kernels, and
  `engineKernel("volume")` returns it, so the game ships no copy. Native runtimes, Google Play builds
  included, run it compiled from the first launch.
- **WebAssembly entry modules:** Games can run native-speed AOT-compiled WebAssembly modules in the
  main realm or in multi-threaded `starhermit:script` workers (see
  [Native performance](native-performance.md)).

## Developing and debugging

These work in development runs (`--dev`) or checks only and never reach players. The
[tutorial](tutorials/starhermit-engine.md#development-tools) has the commands.

- **`starhermit:dev`:** typed console commands and variables, and tools and values offered to a coding agent.
- **`starhermit:debug`:** `debugDraw`, `PhysicsHelper`, and views of physics, navigation and skeletons that need
  no game code.
- **Reloading, script debugger, traces and agent link:** saved files reload in the running game, Chrome
  DevTools or VS Code can attach, a run can be recorded as a timeline, and an MCP client can drive the game.

## Where to read more

- [Engine API reference](engine-api/index.md) — every module, member, option, unit, and limit.
- [Tutorial: build a game with the StarHermit engine](tutorials/starhermit-engine.md) — start from an
  empty folder and publish.
- [Native performance for script games](native-performance.md) — where heavy per-frame work belongs.
