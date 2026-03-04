# RealityKit Reference

RealityKit handles the virtual world: 3D content, ECS architecture, physics, animation, and rendering. ARKit and RealityKit communicate via ARView, which bridges the AR session with the RealityKit scene.

---

## Programmatic Shapes and Materials

```swift
import RealityKit

// Geometry primitives
let box      = MeshResource.generateBox(size: 0.1)
let sphere   = MeshResource.generateSphere(radius: 0.05)
let cylinder = MeshResource.generateCylinder(height: 0.2, radius: 0.05)
let plane    = MeshResource.generatePlane(width: 1.0, depth: 1.0)

// Materials
let pbr    = SimpleMaterial(color: .blue, isMetallic: true)
let unlit  = UnlitMaterial(color: .white)

// Combine into entity
let entity = ModelEntity(mesh: box, materials: [pbr])
```

---

## Anchoring

```swift
// Anchor to detected horizontal plane
let anchor = AnchorEntity(
    .plane(.horizontal, classification: .any, minimumBounds: [0.2, 0.2])
)
anchor.addChild(entity)
arView.scene.addAnchor(anchor)

// Anchor at a specific world transform (from ray cast result)
let anchor = AnchorEntity(world: hitResult.worldTransform)
anchor.addChild(entity)
arView.scene.addAnchor(anchor)

// Anchor at world origin
let anchor = AnchorEntity(world: .zero)
arView.scene.addAnchor(anchor)
```

---

## Async USDZ Loading

ALWAYS async. The synchronous `try Entity.load(named:)` blocks the main thread for the full parse duration.

```swift
Task {
    do {
        let entity = try await Entity.load(named: "model.usdz")
        await MainActor.run {
            // 1. Build hierarchy
            anchor.addChild(entity)
            // 2. Add to scene FIRST
            arView.scene.addAnchor(anchor)
            // 3. Animate AFTER scene is active
            for anim in entity.availableAnimations {
                entity.playAnimation(anim.repeat(duration: .infinity))
            }
        }
    } catch {
        print("Model load error: \(error)")
    }
}
```

---

## ECS — Entity Component System

### Defining Components

Components are plain data structs. No logic in components.

```swift
import RealityKit

struct PlayerComponent: Component {
    var health: Float    = 100
    var speed:  Float    = 5.0
    var isGrounded: Bool = false
    var score: Int       = 0
}

struct EnemyComponent: Component {
    var health:        Float = 50
    var patrolRadius:  Float = 3.0
    var alertState:    AlertState = .idle
    enum AlertState { case idle, chasing, attacking }
}

struct BulletComponent: Component {
    var lifetime: Float = 2.0
    var velocity: SIMD3<Float> = .zero
}
```

### Defining Systems

```swift
struct PlayerSystem: System {
    static let query = EntityQuery(where: .has(PlayerComponent.self))

    // Required — Swift will NOT synthesize this initializer
    init(scene: Scene) {}

    func update(context: SceneUpdateContext) {
        let dt = Float(context.deltaTime)
        for entity in context.entities(matching: Self.query, updatingSystemWhen: .rendering) {
            var player = entity.components[PlayerComponent.self]!
            // Scale by delta time for frame-rate independence
            entity.position += SIMD3<Float>(0, 0, -player.speed) * dt
            entity.components[PlayerComponent.self] = player
        }
    }
}
```

### Registering at App Startup

Must be called before any scene instantiates entities or systems:

```swift
@main
struct MyGameApp: App {
    init() {
        PlayerComponent.registerComponent()
        EnemyComponent.registerComponent()
        BulletComponent.registerComponent()
        PlayerSystem.registerSystem()
        EnemyAISystem.registerSystem()
        BulletSystem.registerSystem()
    }
    var body: some Scene { WindowGroup { ContentView() } }
}
```

### SceneUpdateContext deltaTime

```swift
// Always scale motion by dt — ensures consistent speed at 30 fps and 120 fps
let velocity: SIMD3<Float> = [inputX, 0, inputZ] * player.speed
entity.position += velocity * Float(context.deltaTime)
```

---

## Non-AR 3D Game Camera

```swift
// No camera permission required; no AR tracking overhead
let arView = ARView(frame: .zero, cameraMode: .nonAR)
arView.environment.background = .color(.black)

let cameraEntity = Entity()
var camera = PerspectiveCamera()
camera.camera.fieldOfViewInDegrees = 60
cameraEntity.components.set(camera)
cameraEntity.position = [0, 2, 8]
cameraEntity.look(at: .zero, from: cameraEntity.position, relativeTo: nil)

let worldAnchor = AnchorEntity(world: .zero)
worldAnchor.addChild(cameraEntity)
arView.scene.addAnchor(worldAnchor)
```

---

## Lighting

```swift
// Directional (sun) with shadows
var sun = DirectionalLight()
sun.light.intensity = 10_000
sun.light.color = .white
sun.shadow = DirectionalLightComponent.Shadow()
let sunEntity = Entity()
sunEntity.components.set(sun)
sunEntity.orientation = simd_quatf(angle: -.pi / 3, axis: [1, 0, 0])

// Point light
var point = PointLight()
point.light.intensity = 5_000
point.light.color = .orange
point.light.attenuationRadius = 5.0
let lampEntity = Entity()
lampEntity.components.set(point)
lampEntity.position = [0, 2, 0]
```

---

## CharacterControllerComponent

Physics-driven character movement with slope limiting, step-up, and ground detection. Requires a floor with CollisionComponent + PhysicsBodyComponent(.static).

```swift
// Setup — add CollisionComponent first
character.components.set(CollisionComponent(
    shapes: [.generateCapsule(height: 1.8, radius: 0.3)]
))
character.components.set(CharacterControllerComponent(
    radius: 0.3,
    height: 1.8,
    slopeLimit: .pi / 4   // 45-degree max walkable slope
))

// In System.update():
let velocity = SIMD3<Float>(inputX, 0, inputZ) * player.speed
character.moveCharacter(
    by: velocity * Float(context.deltaTime),
    deltaTime: context.deltaTime,
    relativeTo: nil,
    collisionHandler: { collision in
        if collision.normal.y > 0.7 {
            player.isGrounded = true
        }
    }
)
```

---

## Animation Playback

Entity MUST be in an active scene before calling playAnimation. Calling it on a detached entity silently does nothing.

```swift
// Loop all available animations
for anim in entity.availableAnimations {
    entity.playAnimation(anim.repeat(duration: .infinity))
}

// Play specific animation by name
if let walkAnim = entity.availableAnimations.first(where: { $0.name == "Walk" }) {
    entity.playAnimation(walkAnim.repeat(duration: .infinity))
}
```

### Animation Layering — Blend Walk + Aim

```swift
guard let walkAnim = character.availableAnimations.first(where: { $0.name == "Walk" }),
      let aimAnim  = character.availableAnimations.first(where: { $0.name == "Aim" })
else { return }

let walkController = character.playAnimation(
    walkAnim.repeat(duration: .infinity)
)
let aimController = character.playAnimation(
    aimAnim.repeat(duration: .infinity),
    separateAnimatedValue: true
)
aimController.blendFactor = 0.8   // 80% aim on top of walk
```

### Stop an Animation

```swift
let controller = entity.playAnimation(anim)
// Later:
controller.stop()
// Or pause:
controller.pause()
```
