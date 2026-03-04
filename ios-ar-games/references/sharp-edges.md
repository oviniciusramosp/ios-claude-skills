# iOS AR & Games — Sharp Edges

The subtle, non-obvious traps that cause hours of debugging. Each one has been encountered in production iOS AR and game development.

---

## AR & Device

### AR is a Device-Only Technology — Period

ARKit requires the physical camera, CoreMotion, and in many cases the Neural Engine or LiDAR. There is absolutely no way to make AR work in the Xcode simulator. No configuration, no mock, no workaround. Every AR view must be wrapped in `#if targetEnvironment(simulator)`.

This matters for CI/CD: if your CI pipeline builds for simulator (common for unit tests), any `ARWorldTrackingConfiguration.run()` call in the code path will fail. The guard is not optional.

### LiDAR Features Are iPhone Pro / iPad Pro Only

Not just "newer devices" — specifically Pro models:
- iPhone 12 Pro and 12 Pro Max (first iPhones with LiDAR)
- iPhone 13 Pro, 14 Pro, 15 Pro, 16 Pro (all Pro variants)
- iPad Pro 2020 and later (all iPad Pros after 2020)
- Standard iPhone 12, 13, 14, 15, 16 — NO LiDAR

Features that require LiDAR:
- `RoomPlan` (entire framework)
- `ARWorldTrackingConfiguration.sceneReconstruction = .mesh`
- `ARMeshAnchor`

Always check at runtime, never assume based on iOS version:
```swift
guard ARWorldTrackingConfiguration.supportsSceneReconstruction(.mesh) else {
    showNonLiDARFallback()
    return
}
```

### TrueDepth Camera (Face Tracking) vs LiDAR Are Different Hardware

A common confusion: face tracking uses the front TrueDepth camera (iPhone X+). LiDAR uses the rear scanner (iPhone 12 Pro+). An iPhone 12 (non-Pro) has TrueDepth but not LiDAR. Do not conflate the two capability checks.

---

## RealityKit

### `playAnimation()` Requires Entity in Active Scene

This is the most common "my animation doesn't work" bug in RealityKit. The sequence must be:
1. `anchor.addChild(entity)`
2. `arView.scene.addAnchor(anchor)`
3. `entity.playAnimation(...)`

Reversing steps 2 and 3 (animating before scene add) silently fails. No error, no warning — the `AnimationPlaybackController` is returned as if the call succeeded, but no animation ever plays.

The safe pattern is to always trigger animation after scene insertion. If loading asynchronously, use `await MainActor.run` after the load completes and the anchor is added.

### `CharacterControllerComponent` Requires Physics World Active

CharacterControllerComponent simulates against the physics world. If the scene has no physics bodies (nothing with `PhysicsBodyComponent`), or if the physics world is not running, the character controller has nothing to collide against. The character will either fall through all geometry or not move.

The minimum viable setup for a working character controller:
1. Floor entity with `CollisionComponent` + `PhysicsBodyComponent(mode: .static)`
2. Character entity with `CollisionComponent` + `CharacterControllerComponent`
3. Scene must be running (entity in active ARView scene)

### ECS `System.init(scene:)` Must Be Implemented

Swift will not give you a default initializer for a type conforming to `System`. Every System struct needs `init(scene: Scene) {}` even if empty. Forgetting it causes a compile error that may appear as a confusing "type does not conform to protocol System" message.

### Entity Queries Are Case-Sensitive

`EntityQuery(where: .has(PlayerComponent.self))` matches the exact type. If you subclass or create a similar-but-different component type, the query will not match. Always use the exact registered component type.

---

## Physics

### CollisionGroup Bitfields Must Not Overlap Between Independent Groups

If you assign `CollisionGroup(rawValue: 1 << 1)` to both `enemyGroup` and `pickupGroup`, they are the same group. Collision filters will treat them identically. Always use distinct bit positions:

```swift
let playerGroup  = CollisionGroup(rawValue: 1 << 0)
let enemyGroup   = CollisionGroup(rawValue: 1 << 1)
let wallGroup    = CollisionGroup(rawValue: 1 << 2)
let pickupGroup  = CollisionGroup(rawValue: 1 << 3)
let bulletGroup  = CollisionGroup(rawValue: 1 << 4)
// Maximum 32 distinct groups (UInt32)
```

### `CollisionEvents` Subscription Requires Holding the Subscription

```swift
// WRONG — subscription deallocates immediately, no events received
scene.subscribe(to: CollisionEvents.Began.self) { event in
    handleCollision(event)
}

// RIGHT — store the subscription
var collisionSubscription: Cancellable?
collisionSubscription = scene.subscribe(to: CollisionEvents.Began.self) { event in
    handleCollision(event)
}
```

---

## Metal

### Thread Group Size Must Divide Evenly Into Dispatch Groups (or You Guard)

The `dispatchThreadgroups(threadGroups, threadsPerThreadgroup: threadGroupSize)` API requires you to dispatch enough groups to cover the entire texture. Since texture dimensions are rarely exact multiples of 16, you must always round up:

```swift
let tgCount = MTLSize(
    width:  (texture.width  + 15) / 16,  // Ceiling division
    height: (texture.height + 15) / 16,
    depth:  1
)
```

AND guard in the kernel:
```metal
if (gid.x >= outTexture.get_width() || gid.y >= outTexture.get_height()) { return; }
```

Both are required. Missing either causes GPU crashes or corrupted output.

### Pipeline State Compilation Is Slow — Never Compile During Rendering

`device.makeRenderPipelineState(descriptor:)` and `device.makeComputePipelineState(function:)` are synchronous GPU driver operations that can take 100-500 ms. If called inside `MTKViewDelegate.draw(in:)` or a game loop, they will stall the render thread and drop frames.

Always pre-compile all pipeline states at app startup, ideally on a background thread, before the first render frame.

### `MTLStorageMode.private` Textures Cannot Be Read by the CPU

If you create a texture with `.storageMode = .private` (GPU-only, most efficient), you cannot call `texture.getBytes()` to read pixel data on the CPU. This matters for undo snapshot captures.

Solutions:
- Use `.shared` storage for textures that need CPU readback (slightly less efficient)
- Use a blit encoder to copy `.private` texture data to a `.shared` staging buffer, then read the staging buffer

### `MTKView.preferredFramesPerSecond = 120` Requires ProMotion Display

120 Hz requires iPhone 13 Pro or later, iPad Pro with ProMotion. Setting `preferredFramesPerSecond = 120` on older devices silently clamps to 60. Verify with Instruments if you need to guarantee 120 Hz.

---

## Apple Pencil and Touch

### `coalescedTouches` Returns Empty Array for Non-Pencil Touches on Some Devices

On finger touches (not Pencil), some iOS versions and some devices return `nil` or an empty array from `coalescedTouches(for:)`. Always fall back:

```swift
let samples = event?.coalescedTouches(for: touch) ?? [touch]
```

This single line ensures your drawing code works for both Pencil and finger input on all devices.

### `rollAngle` (Barrel Rotation) Is Apple Pencil Pro Only

`UITouch.rollAngle` is available starting iOS 17.5 on Apple Pencil Pro (the 2024 model that supports squeeze, hover, and barrel roll). On all other Pencil models and finger touches, `rollAngle` returns 0. Do not use it as a primary input — use it as an enhancement for users with Pencil Pro.

### `force` Is Normalized Differently for Pencil vs Finger

Apple Pencil `force` is calibrated to the maximum force the tip sensor can detect. A human finger `force` is calibrated to the maximum force UIKit estimates from the touch footprint size. They are not the same scale. If your brush engine uses `force` to drive brush size, test with both Pencil and finger — you may need separate scaling factors.

### PencilKit `drawingPolicy = .pencilOnly` Hides Finger Input Completely

With `.pencilOnly`, finger touches on the PKCanvasView are forwarded as scroll gestures (scroll the canvas). This is the correct UX for Procreate-style apps where fingers pan/zoom and only the Pencil draws. However, on iPhone (no Pencil support), this setting makes the canvas completely non-interactive for drawing. Always use `.anyInput` on iPhone.

---

## Performance

### Entity Pooling: Check `isEnabled`, Not `nil`

Pooled entities are never `nil`. They are disabled (`isEnabled = false`) but remain in the scene graph. Searching for `nil` entries will find nothing. The only correct availability check:

```swift
pool.first { \!$0.isEnabled }  // Find first available slot
```

### AR Tracking and Rendering Compete for GPU Budget

ARKit's tracking pipeline (plane detection, world tracking, scene reconstruction) runs on the GPU alongside your 3D rendering. The combined GPU load is greater than either alone. A scene that runs at solid 60 fps in `.nonAR` mode may drop frames in `.ar` mode at the same triangle count.

Rule of thumb: subtract 30% from your triangle budget when targeting AR mode vs pure 3D. Use Xcode's GPU Frame Capture in AR mode specifically to verify.

### `Entity.load()` Without `await` Is Synchronous and Blocks

Even though `Entity.load(named:)` has a non-throwing, non-async overload (the `loadAsync` publisher API), the simple `try Entity.load(named:)` call is synchronous. It blocks the calling thread for the entire parse duration. In a SwiftUI app, this means blocking the main thread. Always use `try await Entity.load(named:)` inside a `Task`.

---

## RoomPlan

### `RoomCaptureView` Requires Camera Permission in Info.plist

Both camera usage string and LiDAR (via ARKit) are required:
```
INFOPLIST_KEY_NSCameraUsageDescription = "Used for room scanning"
```

LiDAR access is implicit through the ARKit session, but the camera usage string is mandatory. Missing it causes the RoomCaptureView to fail silently.

### `capturedRoom.export(to:)` Must Write to a Writable URL

The exported USDZ must go to a location your app can write to — `FileManager.default.temporaryDirectory` or your app's Documents directory. Writing to the bundle or a read-only path will throw. Always construct the export URL from `FileManager.default.temporaryDirectory` or `FileManager.default.urls(for: .documentDirectory, in: .userDomainMask).first`.
