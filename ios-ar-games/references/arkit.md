# ARKit Reference

ARKit handles the real world: session configuration, plane detection, ray casting, face tracking, body tracking, and camera feed. Use ARView (from RealityKit) as the bridge between ARKit sessions and RealityKit content.

---

## Device Compatibility

| Feature                  | Minimum Device           |
|--------------------------|--------------------------|
| Basic AR (plane detect)  | iPhone 6S (A9)           |
| Face tracking            | iPhone X (TrueDepth)     |
| Body tracking            | iPhone XS (A12)          |
| Scene reconstruction     | iPhone 12 Pro (LiDAR)    |
| RoomPlan                 | iPhone 12 Pro (LiDAR)    |

---

## Simulator Guard — Required on Every AR File

CI pipelines build for simulator. Every file that constructs an ARView or runs an ARKit session must have this guard:

```swift
#if targetEnvironment(simulator)
VStack {
    Image(systemName: "camera.metering.none")
        .font(.largeTitle)
    Text("AR requires a physical device")
        .foregroundColor(.secondary)
}
#else
ARViewContainer()
#endif
```

---

## Camera Permission

Add to Xcode build settings (INFOPLIST_KEY_NSCameraUsageDescription) or Info.plist:

```
INFOPLIST_KEY_NSCameraUsageDescription = "This app uses the camera to place virtual objects in your space.";
```

Without this key, iOS silently denies camera access. ARKit initializes but delivers no frames. The AR view is black with no error or crash log.

---

## ARWorldTrackingConfiguration — Plane Detection

```swift
import ARKit

let config = ARWorldTrackingConfiguration()
config.planeDetection = [.horizontal, .vertical]
arView.session.run(config)
```

---

## Ray Casting — Place Objects on Detected Planes

Always use `raycastQuery` + `session.raycast()`. The deprecated `hitTest()` method has been removed in newer SDK versions.

```swift
// In a tap gesture handler
if let query = arView.raycastQuery(
    from: tapLocation,
    allowing: .existingPlaneGeometry,
    alignment: .horizontal
) {
    let results = arView.session.raycast(query)
    if let first = results.first {
        placeEntity(at: first.worldTransform)
    }
}
```

`allowing: .existingPlaneInfinite` if you want to extend detected planes infinitely. `.estimatedPlane` if you want surfaces even before full plane detection.

---

## Runtime Capability Checks

Never assume features based on iOS version alone. Always check at runtime:

```swift
// LiDAR / scene reconstruction
guard ARWorldTrackingConfiguration.supportsSceneReconstruction(.mesh) else {
    showUnsupportedAlert("This feature requires LiDAR (iPhone 12 Pro or later)")
    return
}

// Face tracking (TrueDepth front camera — iPhone X+)
guard ARFaceTrackingConfiguration.isSupported else {
    showUnsupportedAlert("Face tracking requires iPhone X or later")
    return
}

// Body tracking (A12 chip — iPhone XS+)
guard ARBodyTrackingConfiguration.isSupported else { return }
```

---

## Face Tracking Configuration

```swift
import ARKit

let config = ARFaceTrackingConfiguration()
// Optionally enable world tracking alongside face tracking
config.isWorldTrackingEnabled = true
arView.session.run(config)
```

ARFaceAnchor provides 52 blend shape coefficients for facial expressions.

---

## Body Tracking Configuration

```swift
let config = ARBodyTrackingConfiguration()
arView.session.run(config)
```

Body tracking detects a full human skeleton with joint positions. Use ARBodyAnchor to access the skeleton. Requires A12 Bionic chip (iPhone XS minimum).

---

## Scene Reconstruction (LiDAR Mesh)

```swift
guard ARWorldTrackingConfiguration.supportsSceneReconstruction(.mesh) else { return }

let config = ARWorldTrackingConfiguration()
config.sceneReconstruction = .mesh
config.planeDetection = [.horizontal, .vertical]
arView.session.run(config)
```

With scene reconstruction active, `ARMeshAnchor` objects appear in the session. The mesh represents real-world geometry — walls, floors, furniture.

---

## ARSession Delegate

```swift
class ARSessionHandler: NSObject, ARSessionDelegate {
    func session(_ session: ARSession, didAdd anchors: [ARAnchor]) {
        for anchor in anchors {
            if let planeAnchor = anchor as? ARPlaneAnchor {
                print("Detected plane: \(planeAnchor.alignment)")
            }
        }
    }

    func session(_ session: ARSession, didFailWithError error: Error) {
        print("AR session error: \(error)")
    }

    func sessionWasInterrupted(_ session: ARSession) {
        // Pause game, show overlay
    }

    func sessionInterruptionEnded(_ session: ARSession) {
        // Resume session
        arView.session.run(config, options: [.resetTracking, .removeExistingAnchors])
    }
}
```

---

## World Map — Persistent AR

Save and restore AR world state across app launches:

```swift
// Save
arView.session.getCurrentWorldMap { map, error in
    guard let map = map else { return }
    let data = try? NSKeyedArchiver.archivedData(withRootObject: map, requiringSecureCoding: true)
    UserDefaults.standard.set(data, forKey: "ARWorldMap")
}

// Restore
if let data = UserDefaults.standard.data(forKey: "ARWorldMap"),
   let map = try? NSKeyedUnarchiver.unarchivedObject(ofClass: ARWorldMap.self, from: data) {
    let config = ARWorldTrackingConfiguration()
    config.initialWorldMap = map
    arView.session.run(config, options: [])
}
```
