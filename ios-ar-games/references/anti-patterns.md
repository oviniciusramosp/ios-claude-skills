# iOS AR & Games — Anti-Patterns

Critical mistakes to avoid when building AR, RealityKit, Metal, and game features on iOS.

---

## 1. Testing AR in the Simulator

**Never do this:**
```swift
// Running any ARKit code in the iOS Simulator
let config = ARWorldTrackingConfiguration()
arView.session.run(config)
// Result: crash or silent failure — no camera, no sensors
```

**Why it fails:** The Xcode iOS Simulator has no physical camera, no CoreMotion hardware, and no GPU path for AR frame processing. There is no workaround — ARKit is hardware-dependent by design.

**Always do this:**
```swift
#if targetEnvironment(simulator)
Text("AR requires a physical device")
    .foregroundColor(.secondary)
    .padding()
#else
ARViewContainer()
#endif
```

**Rule:** Every file that imports ARKit or constructs an ARView must have this guard. CI builds typically target the simulator — without the guard, your build fails.

---

## 2. Forgetting the `#if targetEnvironment(simulator)` Guard

**Never do this:**
```swift
struct ContentView: View {
    var body: some View {
        ARViewContainer()  // Crashes in simulator, fails CI
    }
}
```

**Always do this:**
```swift
struct ContentView: View {
    var body: some View {
        #if targetEnvironment(simulator)
        VStack {
            Image(systemName: "camera.metering.none")
                .font(.largeTitle)
            Text("AR requires a physical device")
        }
        #else
        ARViewContainer()
        #endif
    }
}
```

**Rule:** Add this guard even if you always test on device. It costs two lines and saves CI failures and new team member frustration.

---

## 3. Exceeding Triangle Budgets

**Never do this:**
```swift
// Loading a 2M-triangle architectural visualization model
let entity = try await Entity.load(named: "highpoly_building.usdz")
anchor.addChild(entity)  // Immediately drops to 15 fps on iPhone
```

**Why it fails:** Standard iPhone GPUs target ~100K triangles for 60 fps. In AR mode, the budget is effectively lower because ARKit's tracking also consumes GPU.

**Always do this:**
1. Optimize models in Reality Composer Pro, Blender, or via `xcrun reality-converter` before including them
2. Use LOD (Level of Detail) — load high-poly only when close, swap to low-poly at distance
3. Profile with Xcode GPU Frame Capture before shipping
4. Stay under 60K triangles in AR mode on standard iPhone to leave headroom

| Platform   | Maximum (game) | Maximum (AR)  |
|------------|----------------|---------------|
| iPhone     | ~100K          | ~60-70K       |
| iPhone Pro | ~200K          | ~130-140K     |
| iPad Pro   | ~300K          | ~200K         |

---

## 4. Creating Entities Every Frame

**Never do this:**
```swift
struct BulletSystem: System {
    func update(context: SceneUpdateContext) {
        if playerShooting {
            // WRONG: allocates a new entity 60 times per second
            let bullet = ModelEntity(
                mesh: .generateSphere(radius: 0.02),
                materials: [SimpleMaterial(color: .yellow, isMetallic: false)]
            )
            bullet.position = gunPosition
            sceneAnchor.addChild(bullet)  // Grows scene graph unboundedly
        }
    }
}
```

**Why it fails:** Entity allocation triggers memory allocation, GPU resource uploads, and scene graph mutations — all expensive at 60 Hz. After 10 seconds of shooting at 3 bullets/second you have 1800 active entities. GC pressure causes stutters.

**Always do this:**
```swift
// At scene setup:
let bulletPool = EntityPool(parent: worldAnchor, count: 50) {
    ModelEntity(mesh: .generateSphere(radius: 0.02),
                materials: [SimpleMaterial(color: .yellow, isMetallic: false)])
}

// In System.update():
if playerShooting, let bullet = bulletPool.spawn(at: gunPosition) {
    bullet.components.set(BulletComponent(lifetime: 2.0, velocity: forward * 20))
}
```

**Rule:** Use entity pooling for any object type that spawns more than ~50 times per play session.

---

## 5. Loading USDZ Synchronously

**Never do this:**
```swift
// Blocks main thread — drops AR frames during load
let entity = try Entity.load(named: "character.usdz")  // Can take 500ms+
anchor.addChild(entity)
```

**Why it fails:** `Entity.load(named:)` without `await` is synchronous and runs on the calling thread. Large USDZ files can take hundreds of milliseconds. This freezes the AR session and can trigger the watchdog.

**Always do this:**
```swift
Task {
    do {
        let entity = try await Entity.load(named: "character.usdz")
        await MainActor.run {
            anchor.addChild(entity)
            // Animate only after adding to scene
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

## 6. Missing Camera Permission for ARKit

**Never ship without this in build settings:**
```
// Missing NSCameraUsageDescription = silent denial, no crash
```

**Why it fails:** iOS requires a user-facing description string for camera access. Without `NSCameraUsageDescription`, iOS silently denies camera access. ARKit initializes but never receives frames. There is no crash — just a black AR view.

**Always add:**
```
INFOPLIST_KEY_NSCameraUsageDescription = "This app uses the camera to place virtual objects in your space.";
```

**Verify:** Check Settings > Privacy & Security > Camera on device. Your app should appear there after first launch.

---

## 7. Doing GPU Work on the Main Thread

**Never do this:**
```swift
// On main thread in viewDidLoad:
let pipeline = try device.makeRenderPipelineState(descriptor: descriptor)
// Pipeline compilation can take 200-500ms — freezes UI completely
```

**Why it fails:** `MTLRenderPipelineState` compilation involves shader compilation on the GPU driver. This is a synchronous, CPU-heavy operation that can take 200–500 ms on complex shaders. Doing this on the main thread freezes the UI.

**Always do this:**
```swift
Task.detached(priority: .userInitiated) {
    let pipeline = try device.makeRenderPipelineState(descriptor: descriptor)
    await MainActor.run { self.renderPipeline = pipeline }
}

// commandBuffer.commit() is asynchronous — safe to call from any thread
commandBuffer.commit()  // Returns immediately; GPU executes asynchronously
```

---

## 8. Full Texture Snapshot for Canvas Undo

**Never do this:**
```swift
var undoStack: [MTLTexture] = []

func beginStroke() {
    // WRONG: 128 MB copy for every undo step
    let snapshot = copyEntireTexture(canvasLayer.texture)
    undoStack.append(snapshot)
}
// 20 undo steps = 2.56 GB — crashes immediately on iPhone
```

**Why it fails:** A single 4096x4096 rgba16Float layer is 128 MB. Even 5 undo steps = 640 MB, which exceeds the memory budget of most iOS apps.

**Always do this:**
```swift
struct UndoSnapshot {
    var layerIndex: Int
    var region:     MTLRegion
    var data:       Data           // Only the changed pixels
}

func captureUndoRegion(dirtyRect: CGRect) -> UndoSnapshot {
    let region = MTLRegionMake2D(
        Int(dirtyRect.minX), Int(dirtyRect.minY),
        Int(dirtyRect.width), Int(dirtyRect.height)
    )
    let bytesPerRow = region.size.width * 8  // 8 bytes per rgba16Float pixel
    var buffer = [UInt8](repeating: 0, count: bytesPerRow * region.size.height)
    currentLayer.texture.getBytes(
        &buffer, bytesPerRow: bytesPerRow, from: region, mipmapLevel: 0
    )
    return UndoSnapshot(layerIndex: currentLayerIndex, region: region, data: Data(buffer))
}
// Typical stroke dirty rect: ~200x200 px = 320 KB. 20 steps = 6.4 MB.
```

---

## 9. Skipping Coalesced Touches for Drawing

**Never do this:**
```swift
override func touchesMoved(_ touches: Set<UITouch>, with event: UIEvent?) {
    guard let touch = touches.first else { return }
    // WRONG: Only processes one sample per UIKit delivery (60 Hz)
    let location = touch.location(in: self)
    renderStrokePoint(at: location, force: touch.force)
}
```

**Why it fails:** Apple Pencil samples at 240 Hz. UIKit delivers events at 60 or 120 Hz. Each UIEvent batches multiple Pencil samples into `coalescedTouches`. Without processing them, you discard 50-75% of input, resulting in jagged strokes.

**Always do this:**
```swift
override func touchesMoved(_ touches: Set<UITouch>, with event: UIEvent?) {
    guard let touch = touches.first else { return }
    let samples = event?.coalescedTouches(for: touch) ?? [touch]
    for t in samples {
        renderStrokePoint(
            at:       t.location(in: self),
            force:    t.force,
            azimuth:  t.azimuthAngle(in: self),
            altitude: t.altitudeAngle
        )
    }
}
```

---

## 10. Calling `playAnimation()` Before Adding Entity to Scene

**Never do this:**
```swift
let character = try await Entity.load(named: "hero.usdz")

// WRONG: Entity not in scene yet — animation silently never starts
for anim in character.availableAnimations {
    character.playAnimation(anim.repeat(duration: .infinity))
}

anchor.addChild(character)
arView.scene.addAnchor(anchor)  // Too late
```

**Why it fails:** RealityKit's animation system requires the entity to be part of an active scene. Calling `playAnimation()` on a detached entity silently returns an `AnimationPlaybackController` but performs no animation. No error is thrown.

**Always do this:**
```swift
let character = try await Entity.load(named: "hero.usdz")

// 1. Build the hierarchy
anchor.addChild(character)
// 2. Add to scene FIRST
arView.scene.addAnchor(anchor)
// 3. Then animate
await MainActor.run {
    for anim in character.availableAnimations {
        character.playAnimation(anim.repeat(duration: .infinity))
    }
}
```

---

## 11. Using MTKView Without a Proper Render Pipeline

**Never do this:**
```swift
class MyRenderer: NSObject, MTKViewDelegate {
    func draw(in view: MTKView) {
        guard let commandBuffer = commandQueue.makeCommandBuffer() else { return }
        // WRONG: No render pass, no pipeline, no encoder — nothing renders
        commandBuffer.commit()
    }
}
```

**Why it fails:** MTKView requires a complete render pass with a `MTLRenderCommandEncoder`, a `MTLRenderPipelineState`, vertex data, and a `present()` call to display the drawable. Skipping any step produces a black view with no error.

**Always do this:**
```swift
func draw(in view: MTKView) {
    guard let commandBuffer    = commandQueue.makeCommandBuffer(),
          let renderDescriptor = view.currentRenderPassDescriptor,
          let encoder          = commandBuffer.makeRenderCommandEncoder(descriptor: renderDescriptor)
    else { return }

    encoder.setRenderPipelineState(renderPipeline)
    encoder.setVertexBuffer(vertexBuffer, offset: 0, index: 0)
    encoder.drawPrimitives(type: .triangle, vertexStart: 0, vertexCount: 6)
    encoder.endEncoding()

    if let drawable = view.currentDrawable {
        commandBuffer.present(drawable)
    }
    commandBuffer.commit()
}
```
