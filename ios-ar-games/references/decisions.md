# iOS AR & Games — Decisions

Decision guides for architectural choices in iOS AR, game, and GPU rendering development.

---

## 1. ARKit vs RealityKit — What Each One Does

These are complementary, not alternatives. Use them together.

| Concern                          | Use ARKit                                   | Use RealityKit                           |
|----------------------------------|---------------------------------------------|------------------------------------------|
| Session configuration            | Yes — ARWorldTrackingConfiguration          | No                                       |
| Plane detection                  | Yes — config.planeDetection                 | No                                       |
| Ray casting                      | Yes — arView.raycastQuery + session.raycast | No                                       |
| Face / body tracking config      | Yes — ARFaceTrackingConfiguration etc       | No                                       |
| 3D content placement             | No                                          | Yes — AnchorEntity, ModelEntity          |
| ECS game logic                   | No                                          | Yes — System, Component                  |
| Physics simulation               | No                                          | Yes — PhysicsBodyComponent, CollisionComponent |
| Animation                        | No                                          | Yes — playAnimation, CharacterControllerComponent |
| Lighting and environment         | No                                          | Yes — DirectionalLight, EnvironmentResource |

**Rule:** ARKit handles the real world (tracking, detection). RealityKit handles the virtual world (content, logic, physics). They communicate via ARView, which bridges both.

---

## 2. RealityKit ECS vs Manual ViewController Update Logic

**Always use ECS for game logic.**

| Approach            | When to Use                    | Problem if Misused                                        |
|---------------------|--------------------------------|-----------------------------------------------------------|
| ECS System          | All per-frame game logic       | (correct approach)                                        |
| ViewController      | One-time setup, UI events      | Frame timing is wrong, logic couples to view, not testable|
| Timer/DispatchQueue | Never for game logic           | Not synchronized with render loop, causes tearing/drift   |

**Use ECS when:**
- Any logic that runs every frame (movement, AI, lifetime, collision response)
- State that lives on an entity (health, velocity, score, alert state)
- Systems that query multiple entity types (bullet-enemy intersection, LOD switching)

**Use ViewController for:**
- Scene setup (creating anchors, loading models, registering components)
- Responding to UI events (button taps, gesture recognizers)
- Bridging to SwiftUI (@Published state that drives HUD)

```swift
// WRONG — game logic in ViewController
class GameViewController: UIViewController {
    var timer: Timer?
    override func viewDidAppear(_ animated: Bool) {
        timer = Timer.scheduledTimer(withTimeInterval: 1/60, repeats: true) { _ in
            self.updateGame()  // Wrong timing, may drift, not synchronized with render
        }
    }
}

// RIGHT — game logic in System
struct EnemyAISystem: System {
    static let query = EntityQuery(where: .has(EnemyComponent.self))
    init(scene: Scene) {}
    func update(context: SceneUpdateContext) {
        for entity in context.entities(matching: Self.query, updatingSystemWhen: .rendering) {
            // Frame-synchronized, accurate deltaTime, component-scoped
        }
    }
}
```

---

## 3. Metal Direct vs ShaderLibrary for SwiftUI Effects

| Situation                                              | Use                                              |
|--------------------------------------------------------|--------------------------------------------------|
| Visual effect on a SwiftUI view (distort, colorize)    | ShaderLibrary (.distortionEffect, .colorEffect)  |
| Full custom rendering pipeline (game, canvas, particles)| Metal directly (MTKView, MTLRenderPipelineState)|
| Post-processing a texture or image                     | Metal compute kernel                             |
| Applying Core Image filter to Metal texture            | CIImage(mtlTexture:) + CIContext                 |

**ShaderLibrary (simpler):**
```swift
// No MTKView, no command queue — SwiftUI handles Metal integration
Image("photo")
    .colorEffect(ShaderLibrary.vignetteEffect(.float(strength)))
    .distortionEffect(ShaderLibrary.wave(.float(time)), maxSampleOffset: .init(width: 10, height: 0))
```

**Metal directly (full control):**
```swift
// Required for: custom vertex buffers, depth testing, multi-pass rendering,
// compute pipelines, or canvas layer compositing
let mtkView = MTKView(frame: bounds, device: device)
mtkView.delegate = renderer
mtkView.preferredFramesPerSecond = 120
```

**Decision rule:** If you can express the effect as a per-pixel or per-vertex transform on an existing SwiftUI view, use ShaderLibrary. If you need a custom scene graph, layer compositing, or compute pipeline — use Metal directly.

---

## 4. PencilKit vs Custom Brush Engine

| Situation                                            | Use PencilKit      | Use Custom Brush Engine                 |
|------------------------------------------------------|--------------------|-----------------------------------------|
| Quick drawing integration                            | Yes                | Overkill                                |
| Annotation / markup on documents                     | Yes                | Rarely needed                           |
| Fixed set of inks (pen, pencil, marker, highlighter) | Yes                | Unnecessary                             |
| Pressure-sensitive custom brush textures             | No                 | Yes — Metal compute + stamp textures    |
| Tilt-driven brush angle (azimuth/altitude)           | No                 | Yes — custom touch handling             |
| Barrel rotation (Apple Pencil Pro rollAngle)         | No                 | Yes                                     |
| Procreate-style brush library                        | No                 | Yes                                     |
| Canvas layers with custom blend modes                | No                 | Yes — MTLTexture per layer              |
| Real-time filters (blur, color adjustments per layer)| No                 | Yes — Core Image + Metal                |
| Raster + vector hybrid drawing                       | No                 | Yes                                     |

**Decision rule:**
- Use PencilKit for apps where drawing is a feature, not the product (annotating a PDF, sketching a note).
- Use a custom Metal brush engine when drawing IS the product and quality, pressure response, brush variety, and layer control are core to the UX.

---

## 5. AR vs Non-AR Camera Mode in ARView

```swift
// AR mode — uses device camera as background, ARKit tracking active
let arView = ARView(frame: .zero)                           // Default: .ar
let arView = ARView(frame: .zero, cameraMode: .ar)

// Non-AR — no camera, pure 3D game
let arView = ARView(frame: .zero, cameraMode: .nonAR)
```

| Use Case                                              | Camera Mode  |
|-------------------------------------------------------|--------------|
| Place objects in the real world                       | .ar          |
| Face filters / effects on camera feed                 | .ar          |
| LiDAR room scanning                                   | .ar          |
| 3D game with no real-world integration                | .nonAR       |
| Pure RealityKit rendering (no AR tracking needed)     | .nonAR       |
| Preview 3D model without real-world context           | .nonAR       |

**Non-AR mode advantages:** No camera permission required, lower power consumption, no AR tracking overhead (30% more GPU budget for rendering), works in simulator for UI/logic testing (Pencil and physics testing still need device).

---

## 6. Entity Pooling Threshold

| Spawn Rate                    | Total in Session  | Use Pool? |
|-------------------------------|-------------------|-----------|
| < 10/session                  | < 20 total        | No        |
| 10-50/session                 | 20-100 total      | Consider  |
| > 50/session                  | > 50 total        | Yes       |
| Per frame (bullets, particles)| Hundreds          | Required  |

**Pool size formula:**
```
pool_size = max_concurrent_entities * 1.5
// Example: bullets have 2s lifetime at 5/second fire rate:
// max_concurrent = 5 * 2 = 10 bullets. Pool size = 15.
```

**Signs you need pooling but don't have it:**
- Frame rate stutters correlate with spawn events, not render complexity
- Memory grows continuously during gameplay
- Instruments shows frequent small allocations in System.update()

---

## 7. CollisionGroup Bitfields vs Default Collision

| Approach               | When to Use                                                              |
|------------------------|--------------------------------------------------------------------------|
| Default (no filter)    | Simple scenes, all objects collide with all                              |
| CollisionGroup bitfield| Game with selective collision (bullets hit enemies, not allies; player ignores pickup triggers) |

```swift
// Default: everything collides with everything
entity.components.set(CollisionComponent(shapes: [shape]))

// Selective: player hits walls and enemies, not bullets or pickups
let playerGroup = CollisionGroup(rawValue: 1 << 0)
let wallGroup   = CollisionGroup(rawValue: 1 << 2)
let enemyGroup  = CollisionGroup(rawValue: 1 << 1)

entity.components.set(CollisionComponent(
    shapes: [shape],
    filter: CollisionFilter(group: playerGroup, mask: CollisionGroup([wallGroup, enemyGroup]))
))
```

**Rule:** Use bitfield collision groups as soon as you have more than two entity types that should not all collide. Failing to filter causes unneeded collision pairs and physics simulation overhead.

---

## 8. rgba16Float vs rgba8Unorm for Textures

| Use Case                         | Pixel Format      | Reason                               |
|----------------------------------|-------------------|--------------------------------------|
| Canvas drawing layers            | .rgba16Float      | Wide color gamut, smooth gradients, no banding |
| UI textures, icons               | .rgba8Unorm       | 4x smaller, sufficient for sRGB      |
| HDR rendering / bloom            | .rgba16Float      | Values > 1.0 needed for HDR          |
| Shadow maps                      | .depth32Float     | Precision required                   |
| Normal maps                      | .rgba8Unorm       | -1 to 1 range fits in 8-bit with bias|

**Memory cost:**
- rgba8Unorm at 4096x4096 = 64 MB
- rgba16Float at 4096x4096 = 128 MB
- On iPhone with 4 GB RAM, do not exceed 4-6 active rgba16Float layers.

---

## 9. When to Use LowLevelInstanceData vs Entity Pool

| Situation                                        | Use                                                 |
|--------------------------------------------------|-----------------------------------------------------|
| 100+ truly identical objects (same mesh + material)| LowLevelInstanceData (GPU instancing)              |
| Objects need individual ECS components / logic   | Entity pool                                         |
| Procedural terrain tiles (static, no logic)      | LowLevelInstanceData                                |
| Enemies (need health, AI, collision events)      | Entity pool                                         |
| Particle system (visual only)                    | LowLevelInstanceData or dedicated particle system   |

GPU instancing renders N identical meshes in a single draw call. 10-100x more efficient than N separate entities for purely visual objects. However, instanced objects do not participate in ECS queries or collision by default.

Entity pooling maintains full ECS participation, collision events, and per-entity components. Required for any object that has game logic.

---

## 10. RoomPlan vs Manual ARKit Plane Detection for Room Scanning

| Feature                          | RoomPlan                            | ARKit Plane Detection              |
|----------------------------------|-------------------------------------|------------------------------------|
| Device requirement               | LiDAR (iPhone 12 Pro+)              | Any ARKit-capable iPhone (6S+)     |
| Semantic understanding           | Yes — walls, doors, windows, furniture | No — just planes with normals   |
| USDZ export                      | Yes — structured room model         | No — manual reconstruction needed |
| Accuracy                         | High — LiDAR depth                  | Moderate — visual estimation       |
| Setup complexity                 | Low — RoomCaptureView               | High — manual reconstruction       |

**Decision:** Use RoomPlan when the user explicitly needs to scan and export a room. It is the right tool for architecture, interior design, and real estate apps on LiDAR devices. Always provide a fallback for non-LiDAR devices.
