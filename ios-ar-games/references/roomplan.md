# RoomPlan Reference

RoomPlan is Apple's LiDAR-powered semantic room scanning framework (iOS 16+). It understands walls, doors, windows, and furniture — not just raw geometry. Use it for architecture, interior design, and real estate apps.

---

## Device Requirements

| Requirement                | Details                                   |
|----------------------------|-------------------------------------------|
| Hardware                   | LiDAR scanner: iPhone 12 Pro+, iPad Pro 2020+ |
| Standard iPhones           | No — iPhone 12, 13, 14, 15, 16 non-Pro do not have LiDAR |
| iOS version                | iOS 16.0+                                 |
| Info.plist                 | NSCameraUsageDescription (mandatory)      |

Always check at runtime — never assume based on iOS version:

```swift
guard ARWorldTrackingConfiguration.supportsSceneReconstruction(.mesh) else {
    showAlert("This feature requires a device with LiDAR scanner (iPhone 12 Pro or later)")
    return
}
```

---

## Required Info.plist Key

```
INFOPLIST_KEY_NSCameraUsageDescription = "Used for room scanning";
```

Without this key, RoomCaptureView fails silently. No crash, no error — the view just does not start.

---

## RoomCaptureView Setup

```swift
import RoomPlan

class RoomScanViewController: UIViewController, RoomCaptureViewDelegate {
    private var captureView: RoomCaptureView!
    private var finalRoom: CapturedRoom?

    override func viewDidLoad() {
        super.viewDidLoad()

        captureView = RoomCaptureView(frame: view.bounds)
        captureView.autoresizingMask = [.flexibleWidth, .flexibleHeight]
        captureView.delegate = self
        view.addSubview(captureView)

        // Start scanning
        captureView.captureSession.run(configuration: .init())
    }

    override func viewWillDisappear(_ animated: Bool) {
        super.viewWillDisappear(animated)
        // Always stop the session when leaving
        captureView.captureSession.stop()
    }
}
```

---

## Delegate Callbacks

```swift
// Live partial result — called as user scans the room
func captureView(
    _ captureView: RoomCaptureView,
    didUpdate room: CapturedRoom
) {
    // Update UI with partial scan progress
    // room.walls.count, room.doors.count, room.furniture.count available
    updateProgressUI(room)
}

// Final result — called after captureSession.stop()
func captureView(
    _ captureView: RoomCaptureView,
    didProvideUpdatedFrame frame: CapturedRoomData
) {
    // frame contains raw sensor data — rarely needed directly
}

// Session completed (after stop() is called and processing finishes)
func captureView(
    _ captureView: RoomCaptureView,
    didAdd room: CapturedRoom
) {
    self.finalRoom = room
    exportRoom(room)
}
```

---

## Stop Scanning and Export

```swift
// Trigger stop from UI (e.g. a Done button)
@IBAction func doneTapped() {
    captureView.captureSession.stop()
}

// Export to USDZ
func exportRoom(_ capturedRoom: CapturedRoom) {
    // MUST write to a writable location — not the bundle
    let url = FileManager.default
        .temporaryDirectory
        .appendingPathComponent("scanned_room.usdz")
    do {
        try capturedRoom.export(to: url)
        presentShareSheet(for: url)
    } catch {
        print("Room export failed: \(error)")
    }
}

// Or export to app's Documents directory for persistence
func exportRoomToDocuments(_ capturedRoom: CapturedRoom) throws -> URL {
    guard let docsDir = FileManager.default
        .urls(for: .documentDirectory, in: .userDomainMask).first else {
        throw ExportError.noDocumentsDirectory
    }
    let url = docsDir.appendingPathComponent("room_\(Date().timeIntervalSince1970).usdz")
    try capturedRoom.export(to: url)
    return url
}
```

---

## CapturedRoom Data Model

```swift
// After scan, the CapturedRoom contains semantic elements:
let room: CapturedRoom = ...

room.walls      // [CapturedRoom.Surface] — wall surfaces with dimensions and transforms
room.doors      // [CapturedRoom.Door] — door openings
room.windows    // [CapturedRoom.Window] — window openings
room.openings   // [CapturedRoom.Opening] — pass-throughs without door
room.furniture  // [CapturedRoom.Object] — furniture items (chair, table, sofa...)
room.floors     // [CapturedRoom.Surface]
room.ceilings   // [CapturedRoom.Surface]

// Each element has:
// .dimensions: SIMD3<Float> — width, height, depth
// .transform: float4x4 — position and orientation in world space
// .confidence: .low / .medium / .high
```

---

## SwiftUI Integration

```swift
import SwiftUI
import RoomPlan

struct RoomScanView: UIViewControllerRepresentable {
    @Binding var scannedRoomURL: URL?

    func makeUIViewController(context: Context) -> RoomScanViewController {
        let vc = RoomScanViewController()
        vc.onScanComplete = { url in
            scannedRoomURL = url
        }
        return vc
    }

    func updateUIViewController(_ uiViewController: RoomScanViewController, context: Context) {}
}
```

---

## Common Pitfalls

1. `capturedRoom.export(to:)` throws if the URL is read-only. Always use `temporaryDirectory` or the app's `documentDirectory`.
2. The session must be stopped before the final exported USDZ is available. Exporting from inside `didUpdate` gives a partial model.
3. LiDAR access is implicit through ARKit — but `NSCameraUsageDescription` is still mandatory in Info.plist. Missing it causes silent failure.
4. RoomPlan is not available in the simulator. Wrap any RoomPlan code in `#if !targetEnvironment(simulator)`.
