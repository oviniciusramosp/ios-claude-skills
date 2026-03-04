---
name: ios-ar-games
description: Expert iOS AR, 3D, and game developer. Use when building ARKit experiences, RealityKit entities/systems, Metal GPU rendering, game loops, physics simulation, character controllers, RoomPlan room scanning, Apple Pencil drawing, PencilKit, or Metal canvas apps.
---

# iOS AR & Games Skill

## Overview

Expert iOS AR and game developer using ARKit, RealityKit ECS, Metal GPU rendering, and game architecture patterns. Builds immersive experiences with correct performance budgets, physics simulation, character controllers, and GPU pipelines. Applies hard-won production knowledge: AR is device-only, ECS is mandatory for game logic, pools beat allocations, and coalesced touches are non-negotiable for drawing apps.

## When to Use

Activate this skill when the task involves any of:
- AR, augmented reality, ARKit, ARView, ARWorldTracking
- RealityKit, AnchorEntity, ModelEntity, ECS, System, Component
- Metal, MTLDevice, MTLRenderPipelineState, compute shader, GPU
- USDZ, Reality files, 3D model loading
- Game loop, physics simulation, collision, CharacterControllerComponent
- RoomPlan, room scanning, LiDAR
- Apple Pencil, PencilKit, PKCanvasView, drawing app, canvas app
- GPU shader, ShaderLibrary, SwiftUI visual effects

## Workflow

### Setting Up an AR Experience

1. Add `NSCameraUsageDescription` to build settings (`INFOPLIST_KEY_NSCameraUsageDescription`)
2. Wrap every AR view in a simulator guard — no exceptions:

```swift
#if targetEnvironment(simulator)
Text("AR requires a physical device")
    .foregroundColor(.secondary)
#else
ARViewContainer()
#endif
```

3. Configure `ARWorldTrackingConfiguration` with needed features:

```swift
let config = ARWorldTrackingConfiguration()
config.planeDetection = [.horizontal, .vertical]
arView.session.run(config)
```

4. Check runtime capabilities before using LiDAR / face / body features:

```swift
guard ARWorldTrackingConfiguration.supportsSceneReconstruction(.mesh) else {
    showFallback(); return
}
guard ARFaceTrackingConfiguration.isSupported else { return }
guard ARBodyTrackingConfiguration.isSupported else { return }
```

5. Use modern ray casting (not deprecated `hitTest`):

```swift
if let query = arView.raycastQuery(from: tapLocation,
                                    allowing: .existingPlaneGeometry,
                                    alignment: .horizontal) {
    let results = arView.session.raycast(query)
    if let first = results.first { placeEntity(at: first.worldTransform) }
}
```

See `references/arkit.md` for face tracking, body tracking, and camera configs.

### Building with RealityKit (Entities, Anchors, USDZ)

1. Create geometry and materials programmatically for prototypes:

```swift
let box    = MeshResource.generateBox(size: 0.1)
let mat    = SimpleMaterial(color: .blue, isMetallic: true)
let entity = ModelEntity(mesh: box, materials: [mat])
```

2. Anchor to detected planes:

```swift
let anchor = AnchorEntity(.plane(.horizontal, classification: .any, minimumBounds: [0.2, 0.2]))
anchor.addChild(entity)
arView.scene.addAnchor(anchor)
```

3. Always load USDZ asynchronously:

```swift
Task {
    do {
        let entity = try await Entity.load(named: "model.usdz")
        await MainActor.run {
            anchor.addChild(entity)
            arView.scene.addAnchor(anchor)
            // Animate AFTER scene add — not before
            for anim in entity.availableAnimations {
                entity.playAnimation(anim.repeat(duration: .infinity))
            }
        }
    } catch { print("Load failed: \(error)") }
}
```

See `references/realitykit.md` for anchoring, animation layering, and CharacterControllerComponent.

### Building a Game with ECS (Systems, Components, Game Loop)

1. Register all types at app startup — before any scene runs:

```swift
@main struct MyGameApp: App {
    init() {
        PlayerComponent.registerComponent()
        EnemyComponent.registerComponent()
        PlayerSystem.registerSystem()
        EnemyAISystem.registerSystem()
    }
    var body: some Scene { /* ... */ }
}
```

2. Define data-only Components:

```swift
struct PlayerComponent: Component {
    var health: Float = 100
    var speed:  Float = 5.0
    var isGrounded: Bool = false
}
```

3. Define Systems with frame-perfect delta time:

```swift
struct PlayerSystem: System {
    static let query = EntityQuery(where: .has(PlayerComponent.self))
    init(scene: Scene) {}  // Required — Swift will not synthesize this

    func update(context: SceneUpdateContext) {
        let dt = Float(context.deltaTime)
        for entity in context.entities(matching: Self.query, updatingSystemWhen: .rendering) {
            var player = entity.components[PlayerComponent.self]!
            entity.position += SIMD3<Float>(0, 0, -player.speed) * dt
            entity.components[PlayerComponent.self] = player
        }
    }
}
```

4. For non-AR games, use `.nonAR` camera mode with a PerspectiveCamera:

```swift
let arView = ARView(frame: .zero, cameraMode: .nonAR)
let cam = Entity()
var perspective = PerspectiveCamera()
perspective.camera.fieldOfViewInDegrees = 60
cam.components.set(perspective)
cam.position = [0, 2, 8]
let world = AnchorEntity(world: .zero)
world.addChild(cam)
arView.scene.addAnchor(world)
```

See `references/realitykit.md` and `references/game-performance.md` for ECS patterns, pooling, and instancing.

### Metal Rendering Pipeline

1. Initialize device, queue, and library once at startup:

```swift
guard let device = MTLCreateSystemDefaultDevice() else { fatalError("Metal not supported") }
let commandQueue = device.makeCommandQueue()!
let library      = device.makeDefaultLibrary()!
```

2. Compile pipeline states at startup on a background queue — never during rendering:

```swift
Task.detached(priority: .userInitiated) {
    let desc = MTLRenderPipelineDescriptor()
    desc.vertexFunction   = library.makeFunction(name: "vertexShader")
    desc.fragmentFunction = library.makeFunction(name: "fragmentShader")
    desc.colorAttachments[0].pixelFormat = .bgra8Unorm
    let pipeline = try await device.makeRenderPipelineState(descriptor: desc)
    await MainActor.run { self.renderPipeline = pipeline }
}
```

3. For SwiftUI visual effects, use ShaderLibrary without an MTKView:

```swift
Text("Wavy").distortionEffect(ShaderLibrary.wave(.float(time)), maxSampleOffset: .init(width: 20, height: 20))
Image("photo").colorEffect(ShaderLibrary.grayscale(.float(intensity)))
```

See `references/metal.md` for render pipelines, compute shaders, canvas architecture, and layer compositing.

### Apple Pencil / PencilKit

PencilKit (drop-in, minutes to integrate):

```swift
import PencilKit
let canvas = PKCanvasView()
canvas.tool = PKInkingTool(.pen, color: .black, width: 5)
canvas.drawingPolicy = .anyInput  // Use .pencilOnly on iPad for Procreate UX
view.addSubview(canvas)
```

Custom brush engine (full Pencil data, required for Procreate-level apps):

```swift
override func touchesMoved(_ touches: Set<UITouch>, with event: UIEvent?) {
    guard let touch = touches.first else { return }
    let samples = event?.coalescedTouches(for: touch) ?? [touch]  // Never skip this
    for t in samples {
        renderStrokePoint(at: t.location(in: self), force: t.force,
                          azimuth: t.azimuthAngle(in: self), altitude: t.altitudeAngle)
    }
}
```

See `references/pencil-touch.md` for all touch properties, pressure math, and PencilKit PKToolPicker.

## Device Compatibility Table

| Feature                  | Minimum Device           |
|--------------------------|--------------------------|
| Basic AR                 | iPhone 6S (A9)           |
| Face tracking            | iPhone X (TrueDepth)     |
| Body tracking            | iPhone XS (A12)          |
| Scene reconstruction     | iPhone 12 Pro (LiDAR)    |
| RoomPlan                 | iPhone 12 Pro (LiDAR)    |
| ProMotion 120 Hz         | iPhone 13 Pro+           |
| Apple Pencil Pro roll    | Apple Pencil Pro (2024)  |

## Core Rules

### Triangle Budgets

| Platform    | Game (nonAR) | AR Mode        |
|-------------|--------------|----------------|
| iPhone      | ~100K        | ~60-70K        |
| iPhone Pro  | ~200K        | ~130-140K      |
| iPad Pro    | ~300K        | ~200K          |

Always profile with GPU Frame Capture in AR mode specifically. AR tracking steals ~30% GPU from rendering.

### Entity Pooling Pattern

Pre-allocate; recycle via `isEnabled = false`. Never call `ModelEntity()` in `System.update()`:

```swift
class EntityPool<T: Entity> {
    private var pool: [T] = []
    private let factory: () -> T

    init(parent: Entity, count: Int, factory: @escaping () -> T) {
        self.factory = factory
        for _ in 0..<count {
            let e = factory(); e.isEnabled = false
            parent.addChild(e); pool.append(e)
        }
    }

    func spawn(at position: SIMD3<Float>) -> T? {
        guard let e = pool.first(where: { !$0.isEnabled }) else { return nil }
        e.position = position; e.isEnabled = true; return e
    }

    func recycle(_ entity: T) { entity.isEnabled = false; entity.position = [0, -1000, 0] }
}
```

Pool size formula: `max_concurrent * 1.5`. For 5 bullets/sec with 2s lifetime: `5 * 2 * 1.5 = 15`.

### Metal Setup (3 Lines)

```swift
guard let device = MTLCreateSystemDefaultDevice() else { fatalError("Metal not supported") }
let commandQueue = device.makeCommandQueue()!
let library      = device.makeDefaultLibrary()!
```

### PencilKit Basic Setup

```swift
let canvas = PKCanvasView()
canvas.tool = PKInkingTool(.pen, color: .black, width: 5)
canvas.drawingPolicy = .anyInput
view.addSubview(canvas)
```

## Critical Anti-Patterns

| Anti-Pattern | One-Line Fix |
|---|---|
| Running AR in simulator | Wrap in `#if targetEnvironment(simulator)` |
| Missing camera permission | Add `INFOPLIST_KEY_NSCameraUsageDescription` to build settings |
| Exceeding triangle budgets | Stay under 60-70K triangles in AR mode on standard iPhone |
| Creating entities every frame | Pre-allocate a pool; recycle with `isEnabled = false` |
| Synchronous USDZ loading | Always use `try await Entity.load(named:)` inside `Task { }` |
| GPU pipeline compile during render | Pre-compile all `MTLRenderPipelineState` at startup |
| Full texture undo snapshot | Snapshot only the dirty `MTLRegion`, not the full 128 MB texture |
| Skipping coalesced touches | Use `event?.coalescedTouches(for: touch) ?? [touch]` every time |
| `playAnimation()` before scene add | Add to scene first, then call `playAnimation()` |
| CollisionEvents not retained | Store `scene.subscribe(...)` return value as `var sub: Cancellable?` |

See `references/anti-patterns.md` for full explanations and correct code for all 11 anti-patterns.

## Key Decisions

1. **ARKit vs RealityKit** — They are complementary. ARKit handles the real world (tracking, detection, ray casting). RealityKit handles the virtual world (content, ECS, physics, animation). Use both via `ARView`.

2. **ECS vs ViewController for game logic** — Always use ECS Systems for per-frame logic. `System.update(context:)` is frame-synchronized with accurate `deltaTime`. `Timer` drifts; `DispatchQueue` has no render context.

3. **PencilKit vs Custom brush engine** — Use PencilKit when drawing is a feature (annotations, notes). Use Metal + custom touch handling when drawing IS the product (Procreate-level brush variety, pressure textures, canvas layers).

4. **AR vs nonAR camera mode** — Use `.ar` when placing virtual objects in the real world. Use `.nonAR` for pure 3D games: no camera permission required, lower power, 30% more GPU budget.

5. **LowLevelInstanceData vs Entity pool** — Use instancing for 100+ purely visual identical objects (trees, tiles). Use entity pooling for any object with ECS components, collision, or game logic.

See `references/decisions.md` for all 10 architectural decisions with comparison tables.

## Sharp Edges

1. **`playAnimation()` before scene add silently fails** — The `AnimationPlaybackController` is returned as if successful but nothing plays. Always: add to anchor, add anchor to scene, then animate.

2. **CollisionEvents subscription deallocates immediately** — `scene.subscribe(to: CollisionEvents.Began.self) { }` is discarded unless stored: `var sub: Cancellable? = scene.subscribe(...)`.

3. **`MTLStorageMode.private` textures cannot be CPU-read** — `.private` is GPU-only. You cannot call `texture.getBytes()` for undo snapshots. Use `.shared` or blit to a staging buffer first.

4. **LiDAR is Pro-only; TrueDepth is not LiDAR** — iPhone 12 (non-Pro) has TrueDepth (face tracking) but no LiDAR. Never conflate the two. Always check `ARWorldTrackingConfiguration.supportsSceneReconstruction(.mesh)` at runtime.

5. **`System.init(scene:)` is required — not synthesized** — Every `System` struct needs `init(scene: Scene) {}` even if the body is empty. Missing it produces a confusing "type does not conform to System" compile error.

See `references/sharp-edges.md` for all edges including Metal thread group math, RoomPlan export URLs, PencilKit `.pencilOnly` on iPhone, and more.

## References

- `references/arkit.md` — ARKit configurations, plane detection, ray casting, face/body tracking, runtime capability checks
- `references/realitykit.md` — Shapes, materials, anchoring, USDZ loading, ECS Systems/Components, CharacterControllerComponent, animation playback and layering
- `references/game-performance.md` — Triangle budgets, entity pooling (full generic EntityPool), mesh instancing, LowLevelInstanceData, non-AR camera, lighting
- `references/physics.md` — Collision shapes, CollisionGroup bitfields, CollisionFilter, ForceEffectComponent, collision events subscription
- `references/metal.md` — Device setup, render pipeline, vertex/fragment shaders (MSL), compute kernels, SwiftUI ShaderLibrary effects, canvas layer architecture with rgba16Float, region undo
- `references/roomplan.md` — RoomCaptureView setup, delegate callbacks, USDZ export, device requirements
- `references/pencil-touch.md` — Touch properties table, coalesced touches loop, pressure-driven brush sizing, PencilKit PKCanvasView + PKToolPicker, tool selection, export
- `references/anti-patterns.md` — Full anti-pattern catalog with wrong/right code for all 11 pitfalls
- `references/decisions.md` — All 10 architectural decision guides with comparison tables
- `references/sharp-edges.md` — All production-discovered edge cases across AR, RealityKit, physics, Metal, Pencil, and RoomPlan
