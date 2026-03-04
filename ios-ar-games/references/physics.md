# Physics Reference

RealityKit physics: collision shapes, selective filtering with bitfield groups, force effects, and collision event subscriptions.

---

## Collision Shapes

```swift
import RealityKit

let boxShape     = ShapeResource.generateBox(width: 0.2, height: 0.1, depth: 0.3)
let sphereShape  = ShapeResource.generateSphere(radius: 0.1)
let capsuleShape = ShapeResource.generateCapsule(height: 1.8, radius: 0.3)

// Attach to entity
entity.components.set(CollisionComponent(shapes: [sphereShape]))
```

---

## Physics Body Modes

```swift
// Dynamic — moves under physics forces, gravity, collisions
entity.components.set(PhysicsBodyComponent(
    massProperties: .init(mass: 1.0),
    material: .default,
    mode: .dynamic
))

// Static — immovable, collides with dynamic bodies (floors, walls)
floor.components.set(CollisionComponent(
    shapes: [.generateBox(size: [100, 0.1, 100])]
))
floor.components.set(PhysicsBodyComponent(
    massProperties: .default,
    material: .default,
    mode: .static
))

// Kinematic — moved by code, not forces; pushes dynamic bodies
entity.components.set(PhysicsBodyComponent(
    massProperties: .default,
    material: .default,
    mode: .kinematic
))
```

---

## CollisionGroup Bitfields

Use bitfield groups as soon as you have more than two entity types that should not all collide with each other.

```swift
// Define groups — each must use a unique bit position
let playerGroup  = CollisionGroup(rawValue: 1 << 0)  // bit 0
let enemyGroup   = CollisionGroup(rawValue: 1 << 1)  // bit 1
let wallGroup    = CollisionGroup(rawValue: 1 << 2)  // bit 2
let bulletGroup  = CollisionGroup(rawValue: 1 << 3)  // bit 3
let pickupGroup  = CollisionGroup(rawValue: 1 << 4)  // bit 4
// Maximum 32 distinct groups (UInt32 bitfield)

// Player: collides with enemies, walls, and pickups — NOT bullets or other players
entity.components.set(CollisionComponent(
    shapes: [.generateCapsule(height: 1.8, radius: 0.3)],
    filter: CollisionFilter(
        group: playerGroup,
        mask:  CollisionGroup([enemyGroup, wallGroup, pickupGroup])
    )
))

// Bullet: collides with enemies and walls — NOT players or other bullets
bullet.components.set(CollisionComponent(
    shapes: [.generateSphere(radius: 0.02)],
    filter: CollisionFilter(
        group: bulletGroup,
        mask:  CollisionGroup([enemyGroup, wallGroup])
    )
))
```

**Critical:** Assigning the same bit value to two groups makes them identical. Always use distinct bit positions. If you assign `1 << 1` to both `enemyGroup` and `pickupGroup`, they are indistinguishable to the collision filter.

---

## CollisionFilter — Default vs Custom

```swift
// Default: entity collides with everything
entity.components.set(CollisionComponent(shapes: [shape]))

// Custom: entity belongs to group, only collides with mask groups
entity.components.set(CollisionComponent(
    shapes: [shape],
    filter: CollisionFilter(group: playerGroup, mask: CollisionGroup([wallGroup, enemyGroup]))
))
```

---

## ForceEffectComponent

Apply persistent forces to physics bodies:

```swift
// Radial: negative strength = attraction (gravity well), positive = repulsion (explosion)
entity.components.set(ForceEffectComponent(effects: [
    ForceEffect(effect: ConstantRadialForceEffect(strength: -5.0))
]))

// Directional constant force (custom gravity direction)
entity.components.set(ForceEffectComponent(effects: [
    ForceEffect(effect: ConstantForceEffect(force: SIMD3<Float>(0, -9.8, 0)))
]))
```

---

## Collision Events — Subscription

CRITICAL: The return value from `scene.subscribe(to:)` is a `Cancellable`. If you do not store it, it deallocates immediately and you receive no events.

```swift
// WRONG — immediately deallocated, events never received
scene.subscribe(to: CollisionEvents.Began.self) { event in
    handleCollision(event)
}

// RIGHT — stored property keeps subscription alive
class GameManager {
    var collisionSubscription: Cancellable?

    func setupCollisionHandling(scene: Scene) {
        collisionSubscription = scene.subscribe(to: CollisionEvents.Began.self) { event in
            self.handleCollision(event)
        }
    }

    func handleCollision(_ event: CollisionEvents.Began) {
        print("Collision: \(event.entityA.name) hit \(event.entityB.name)")
        print("Normal: \(event.normal)")
        print("Impulse: \(event.impulse)")
    }
}
```

### Collision Events in a System

```swift
struct CollisionSystem: System {
    var subscription: Cancellable?

    init(scene: Scene) {
        subscription = scene.subscribe(to: CollisionEvents.Began.self) { event in
            guard event.entityA.components.has(BulletComponent.self) ||
                  event.entityB.components.has(BulletComponent.self) else { return }
            // Handle bullet collision
            let bullet = event.entityA.components.has(BulletComponent.self) ? event.entityA : event.entityB
            bullet.isEnabled = false  // Recycle to pool
        }
    }

    func update(context: SceneUpdateContext) {}
}
```

---

## Physics Impulse and Force

Apply one-time impulse (jump, explosion knockback):

```swift
// Requires PhysicsBodyComponent with mode .dynamic
entity.applyImpulse([0, 5, 0], relativeTo: nil)

// Apply angular impulse (spin)
entity.applyAngularImpulse([0, 1, 0], relativeTo: nil)

// Apply linear force every frame (in System.update)
entity.applyForce(SIMD3<Float>(0, 9.8, 0) * mass, relativeTo: nil)
```

---

## CharacterController Physics Requirements

CharacterControllerComponent requires a physics world with at least one static body. Without a floor:

```swift
// Required: static floor for character to stand on
let floor = ModelEntity(
    mesh: .generatePlane(width: 100, depth: 100),
    materials: [SimpleMaterial(color: .gray, isMetallic: false)]
)
floor.components.set(CollisionComponent(
    shapes: [.generateBox(size: [100, 0.1, 100])]
))
floor.components.set(PhysicsBodyComponent(
    massProperties: .default,
    material: .default,
    mode: .static
))
```
