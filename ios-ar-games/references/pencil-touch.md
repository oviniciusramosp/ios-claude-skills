# Apple Pencil and PencilKit Reference

Apple Pencil delivers 240 Hz input with force, azimuth, altitude, and barrel rotation. UIKit batches these samples — always process coalesced touches or you discard 50-75% of input. PencilKit provides a drop-in canvas; use a custom Metal brush engine when drawing is the core product.

---

## Touch Properties Table

| Property              | API                          | Description                               | Range                   |
|-----------------------|------------------------------|-------------------------------------------|-------------------------|
| Position              | `t.location(in:)`            | 2D position in the view                   | View coordinate space   |
| Pressure              | `t.force`                    | Tip pressure                              | 0.0 (none) – 1.0 (max) |
| Pen direction         | `t.azimuthAngle(in:)`        | Direction the tip points in 2D            | 0 – 2π radians          |
| Pen tilt              | `t.altitudeAngle`            | Angle from screen surface                 | 0 (flat) – π/2 (upright)|
| Barrel rotation       | `t.rollAngle`                | Rotation around pen axis (Pencil Pro only)| -π – π radians          |
| Touch type            | `t.type`                     | `.pencil` vs `.direct` (finger)           | UITouch.TouchType enum  |
| Predicted location    | `event.predictedTouches(for:)`| Future samples for low-latency rendering | View coordinate space   |

---

## Coalesced Touches — Always Required

Apple Pencil samples at 240 Hz. UIKit delivers events at 60 or 120 Hz. Each UIEvent batches multiple Pencil samples into `coalescedTouches`. Without processing them you discard 50-75% of input.

```swift
class DrawingView: UIView {

    override func touchesBegan(_ touches: Set<UITouch>, with event: UIEvent?) {
        guard let touch = touches.first else { return }
        startStroke(at: touch.location(in: self))
    }

    override func touchesMoved(_ touches: Set<UITouch>, with event: UIEvent?) {
        guard let touch = touches.first else { return }
        // coalescedTouches may be nil or empty on non-Pencil input — always fall back
        let samples = event?.coalescedTouches(for: touch) ?? [touch]
        for t in samples {
            let location  = t.location(in: self)
            let force     = t.force                        // 0.0 – 1.0
            let azimuth   = t.azimuthAngle(in: self)       // radians, pen direction
            let altitude  = t.altitudeAngle                // radians, tilt (0 = flat)
            let roll      = t.rollAngle                    // Pencil Pro barrel rotation
            addStrokePoint(at: location, force: force,
                           azimuth: azimuth, altitude: altitude, roll: roll)
        }
    }

    override func touchesEnded(_ touches: Set<UITouch>, with event: UIEvent?) {
        finalizeStroke()
    }

    override func touchesCancelled(_ touches: Set<UITouch>, with event: UIEvent?) {
        cancelStroke()  // Restore undo snapshot
    }
}
```

---

## Predicted Touches — Low Latency Rendering

Predicted touches are future sample estimates. Render them as a preview, then replace with real samples when they arrive:

```swift
override func touchesMoved(_ touches: Set<UITouch>, with event: UIEvent?) {
    guard let touch = touches.first else { return }

    // 1. Actual (coalesced) samples
    let actual = event?.coalescedTouches(for: touch) ?? [touch]
    for t in actual { commitStrokePoint(at: t.location(in: self), force: t.force) }

    // 2. Predicted samples — render as temporary preview
    let predicted = event?.predictedTouches(for: touch) ?? []
    clearPredictionLayer()
    for t in predicted { renderPredictedPoint(at: t.location(in: self), force: t.force) }
}
```

---

## Pressure-Driven Brush Size

```swift
func brushRadius(for force: Float, baseRadius: Float = 4.0) -> Float {
    let minRadius = baseRadius * 0.3
    let maxRadius = baseRadius * 2.0
    return minRadius + (maxRadius - minRadius) * force
}
```

Note: Pencil `force` and finger `force` are calibrated differently. Finger force is estimated from touch footprint size — may need separate scaling factors for consistent cross-input behavior.

---

## Detecting Pencil vs Finger

```swift
override func touchesBegan(_ touches: Set<UITouch>, with event: UIEvent?) {
    guard let touch = touches.first else { return }
    switch touch.type {
    case .pencil:
        // Apple Pencil: full force, azimuth, altitude, roll available
        startPencilStroke(touch: touch)
    case .direct:
        // Finger: force estimated from footprint, azimuth/altitude unreliable
        startFingerStroke(touch: touch)
    default:
        break
    }
}
```

---

## PencilKit — Drop-In Canvas

### Basic Setup

```swift
import PencilKit

class DrawingViewController: UIViewController, PKCanvasViewDelegate {
    let canvas    = PKCanvasView()
    let toolPicker = PKToolPicker()

    override func viewDidLoad() {
        super.viewDidLoad()

        canvas.frame = view.bounds
        canvas.autoresizingMask = [.flexibleWidth, .flexibleHeight]
        canvas.delegate    = self
        canvas.drawingPolicy = .anyInput   // Use .pencilOnly on iPad for Procreate-style UX
        view.addSubview(canvas)

        // PKToolPicker — iPad only (shows floating palette)
        // On iPhone: set tool programmatically instead
        toolPicker.setVisible(true, forFirstResponder: canvas)
        toolPicker.addObserver(canvas)
        canvas.becomeFirstResponder()
    }

    func canvasViewDrawingDidChange(_ canvasView: PKCanvasView) {
        let drawing = canvasView.drawing
        let image   = drawing.image(from: drawing.bounds, scale: UIScreen.main.scale)
        // image is ready for display or sharing
    }
}
```

### Tool Selection

```swift
// Pen — precise, pressure-sensitive
canvas.tool = PKInkingTool(.pen,       color: .black,  width: 5)

// Pencil — textured, softer feel
canvas.tool = PKInkingTool(.pencil,    color: .gray,   width: 8)

// Marker — opaque, thick
canvas.tool = PKInkingTool(.marker,    color: .yellow, width: 20)

// Monoline — constant width regardless of pressure
canvas.tool = PKInkingTool(.monoline,  color: .blue,   width: 3)

// Fountain pen — calligraphy style
canvas.tool = PKInkingTool(.fountainPen, color: .black, width: 5)

// Crayon
canvas.tool = PKInkingTool(.crayon,    color: .red,    width: 15)

// Eraser — bitmap erases pixel data
canvas.tool = PKEraserTool(.bitmap)

// Eraser — vector erases whole strokes
canvas.tool = PKEraserTool(.vector)

// Lasso selection
canvas.tool = PKLassoTool()
```

### Export and Persistence

```swift
// As UIImage (for sharing, display)
let image = canvas.drawing.image(from: canvas.drawing.bounds, scale: UIScreen.main.scale)

// As Data (for persistence)
do {
    let data = try canvas.drawing.dataRepresentation()
    UserDefaults.standard.set(data, forKey: "savedDrawing")
} catch {
    print("Failed to encode drawing: \(error)")
}

// Restore from Data
if let data = UserDefaults.standard.data(forKey: "savedDrawing") {
    do {
        canvas.drawing = try PKDrawing(data: data)
    } catch {
        print("Failed to restore drawing: \(error)")
    }
}
```

### Drawing Policy

```swift
// .anyInput — Pencil AND finger draw
canvas.drawingPolicy = .anyInput

// .pencilOnly — Only Pencil draws; finger touches scroll/zoom canvas
// WARNING: On iPhone (no Pencil hardware), this makes canvas completely non-interactive
canvas.drawingPolicy = .pencilOnly  // iPad only — use .anyInput on iPhone
```

---

## Apple Pencil Pro — Barrel Rotation

`rollAngle` (barrel rotation) is only available on Apple Pencil Pro (2024 model) running iOS 17.5+. On all other Pencil models and finger input, `rollAngle` returns 0.0.

```swift
// Check before using as primary input
if touch.type == .pencil && touch.rollAngle != 0 {
    // Pencil Pro barrel rotation available
    applyBrushRotation(angle: touch.rollAngle)
} else {
    // Fall back to azimuth for direction
    applyBrushDirection(angle: touch.azimuthAngle(in: self))
}
```
