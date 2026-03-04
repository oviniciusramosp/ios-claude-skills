# Game Performance Reference

Performance optimization for iOS AR and 3D games. GPU budgets are tight; tracking your triangle counts, pooling entities, and using instancing correctly separates 60 fps experiences from stuttering ones.

---

## Triangle Budgets

| Platform    | Game (nonAR) | AR Mode     | Notes                                          |
|-------------|--------------|-------------|------------------------------------------------|
| iPhone      | ~100K        | ~60-70K     | AR tracking steals ~30% GPU                    |
| iPhone Pro  | ~200K        | ~130-140K   | A17/A18 Pro GPU                                |
| iPad Pro    | ~300K        | ~200K       | M-series GPU                                   |

**AR mode rule:** Subtract 30% from your triangle budget when targeting AR vs pure 3D. A scene running at 60 fps in `.nonAR` mode can drop to 25 fps in `.ar` mode at the same triangle count. Always profile with Xcode GPU Frame Capture in AR mode specifically.

---

## Entity Pooling — Generic EntityPool

Use when any entity type spawns more than ~50 times per session. Bullets, particles, pickups, enemies.

```swift
class EntityPool<T: Entity> {
    private var pool: [T] = []
    private let factory: () -> T
    private weak var parent: Entity?

    init(parent: Entity, count: Int, factory: @escaping () -> T) {
        self.factory = factory
        self.parent  = parent
        for _ in 0..<count {
            let entity = factory()
            entity.isEnabled = false
            parent.addChild(entity)
            pool.append(entity)
        }
    }

    func spawn(at position: SIMD3<Float>) -> T? {
        guard let entity = pool.first(where: { !$0.isEnabled }) else {
            return nil  // Pool exhausted — increase count at init time
        }
        entity.position  = position
        entity.isEnabled = true
        return entity
    }

    func recycle(_ entity: T) {
        entity.isEnabled = false
        entity.position  = [0, -1000, 0]  // Park off-screen to avoid rendering
    }
}

// Usage
let bulletPool = EntityPool(parent: worldAnchor, count: 50) {
    ModelEntity(
        mesh: .generateSphere(radius: 0.02),
        materials: [SimpleMaterial(color: .yellow, isMetallic: true)]
    )
}

// In gesture handler or System:
if let bullet = bulletPool.spawn(at: gunPosition) {
    bullet.components.set(BulletComponent(lifetime: 2.0, velocity: forward * 20))
}
```

**Pool size formula:** `max_concurrent_entities * 1.5`

Example: 5 bullets/sec, 2s lifetime = 10 max concurrent. Pool size = 15.

---

## Auto-Recycle via System

```swift
struct BulletSystem: System {
    static let query = EntityQuery(where: .has(BulletComponent.self))
    init(scene: Scene) {}

    func update(context: SceneUpdateContext) {
        for entity in context.entities(matching: Self.query, updatingSystemWhen: .rendering) {
            var bullet = entity.components[BulletComponent.self]!
            bullet.lifetime -= Float(context.deltaTime)
            if bullet.lifetime <= 0 {
                entity.isEnabled = false  // Returns to pool — pool.first { !$0.isEnabled } finds it
            } else {
                entity.position += bullet.velocity * Float(context.deltaTime)
            }
            entity.components[BulletComponent.self] = bullet
        }
    }
}
```

---

## Mesh Instancing — 100+ Identical Objects

Use `LowLevelInstanceData` for objects that are visually identical but positioned differently: trees, terrain tiles, crowd backgrounds. A single draw call renders all N instances.

```swift
let prototype = try await Entity.load(named: "tree.usdz")
let instanceData = try LowLevelInstanceData(instanceCount: 200)
prototype.components.set(MeshInstancesComponent())
```

**Important:** Instanced objects do not participate in ECS queries or collision by default. Use entity pools for any object that needs game logic (health, AI, collision events).

---

## When to Use Instancing vs Pooling

| Situation                                      | Use                         |
|------------------------------------------------|-----------------------------|
| 100+ identical visual objects (trees, tiles)   | LowLevelInstanceData        |
| Objects need ECS components (health, AI)       | Entity pool                 |
| Particles — purely visual                      | LowLevelInstanceData        |
| Enemies — need collision events                | Entity pool                 |
| Bullets — need velocity, lifetime components   | Entity pool                 |

---

## Non-AR Camera Setup for 3D Games

```swift
// No AR tracking overhead, no camera permission, 30% more GPU budget
let arView = ARView(frame: .zero, cameraMode: .nonAR)
arView.environment.background = .color(.black)

let cameraEntity = Entity()
var camera = PerspectiveCamera()
camera.camera.fieldOfViewInDegrees = 60
camera.camera.near = 0.1
camera.camera.far  = 100
cameraEntity.components.set(camera)
cameraEntity.position = [0, 2, 8]

let worldAnchor = AnchorEntity(world: .zero)
worldAnchor.addChild(cameraEntity)
arView.scene.addAnchor(worldAnchor)
```

---

## Lighting for Performance

Environment lighting from a skybox is free (IBL). Realtime shadow-casting lights are expensive — limit to 1-2 per scene.

```swift
// Directional sun with shadow (one per scene maximum)
var sun = DirectionalLight()
sun.light.intensity = 10_000
sun.shadow = DirectionalLightComponent.Shadow()
let sunEntity = Entity()
sunEntity.components.set(sun)
sunEntity.orientation = simd_quatf(angle: -.pi / 3, axis: [1, 0, 0])

// Environment (IBL) — cheapest option, covers ambient
arView.environment.lighting.resource = try await EnvironmentResource.load(named: "studio.hdr")
```

---

## Frame Rate Targets and Detection

- 60 fps: Standard target for all devices. Use Instruments > Metal System Trace to confirm.
- 120 fps: ProMotion devices (iPhone 13 Pro+). Set `mtkView.preferredFramesPerSecond = 120`.
- If frame rate stutters correlate with spawn events (not render complexity): you need entity pooling.
- If frame rate drops when AR is enabled with the same scene: triangle budget is too high for AR mode.

---

## LOD — Level of Detail

Swap high-poly for low-poly based on distance from camera. RealityKit does not have automatic LOD. Implement in a System:

```swift
struct LODSystem: System {
    static let query = EntityQuery(where: .has(LODComponent.self))
    init(scene: Scene) {}

    func update(context: SceneUpdateContext) {
        guard let camera = context.scene.findEntity(named: "camera") else { return }
        for entity in context.entities(matching: Self.query, updatingSystemWhen: .rendering) {
            let dist = distance(entity.position(relativeTo: nil), camera.position(relativeTo: nil))
            var lod = entity.components[LODComponent.self]!
            let highPoly = dist < lod.threshold
            if highPoly != lod.isHighPoly {
                lod.isHighPoly = highPoly
                // Swap mesh resource
                entity.components[LODComponent.self] = lod
            }
        }
    }
}
```
