# Canvas, TimelineView, and Particle Systems Reference

## Canvas — Immediate Mode Drawing

`Canvas` draws directly into a graphics context, bypassing the SwiftUI view tree. Use it for waveforms, charts, custom shapes, and anything that redraws frequently with many graphical elements.

```swift
import SwiftUI

struct WaveformView: View {
    let samples: [Float]

    var body: some View {
        Canvas { context, size in
            let path = Path { p in
                guard !samples.isEmpty else { return }
                let step = size.width / CGFloat(samples.count)
                let midY = size.height / 2

                p.move(to: CGPoint(x: 0, y: midY))
                for (i, sample) in samples.enumerated() {
                    let x = CGFloat(i) * step
                    let y = midY - CGFloat(sample) * midY
                    p.addLine(to: CGPoint(x: x, y: y))
                }
            }
            context.stroke(path, with: .color(.blue), lineWidth: 2)
        }
    }
}
```

---

## TimelineView — Scheduled Redraws

`TimelineView` drives its content view to redraw on a schedule. The `timeline.date` value changes each time the view updates, giving you a stable time reference for animation math.

```swift
// Redraws at the display refresh rate (60Hz or 120Hz)
TimelineView(.animation) { timeline in
    AnimatedView(time: timeline.date.timeIntervalSinceReferenceDate)
}

// Redraws every 100ms — appropriate for lower-frequency displays like metronomes
TimelineView(.periodic(from: .now, by: 0.1)) { _ in
    MetronomeView()
}

// Redraws only at explicit dates — for scheduled events
TimelineView(.explicit(scheduledDates)) { timeline in
    CountdownView(next: timeline.date)
}
```

---

## Canvas + TimelineView — Particle System

Combining `Canvas` with `TimelineView` produces a self-contained particle engine. The `symbols:` closure renders SwiftUI views into the context as resolved symbols, avoiding manual path construction per particle.

```swift
struct ParticleSystem: View {
    @State private var particles: [Particle] = []

    struct Particle: Identifiable {
        let id = UUID()
        var position: CGPoint
        var velocity: CGVector
        var opacity: Double
        var scale: Double
        var lifetime: Double = 1.0
        var age: Double = 0
    }

    var body: some View {
        TimelineView(.animation) { timeline in
            Canvas { context, size in
                for particle in particles {
                    var ctx = context
                    ctx.opacity = particle.opacity * (1 - particle.age / particle.lifetime)

                    let resolved = ctx.resolveSymbol(id: particle.id)
                    if let symbol = resolved {
                        ctx.draw(symbol, at: particle.position)
                    }
                }
            } symbols: {
                ForEach(particles) { particle in
                    Circle()
                        .fill(.white)
                        .frame(width: 8 * particle.scale, height: 8 * particle.scale)
                        .id(particle.id)
                }
            }
            .onChange(of: timeline.date) { _, _ in
                updateParticles()
            }
        }
        .onAppear {
            spawnParticles()
        }
    }

    func spawnParticles() {
        particles = (0..<50).map { _ in
            Particle(
                position: CGPoint(x: 200, y: 400),
                velocity: CGVector(
                    dx: CGFloat.random(in: -100...100),
                    dy: CGFloat.random(in: -200...(-50))
                ),
                opacity: Double.random(in: 0.6...1.0),
                scale: Double.random(in: 0.5...2.0)
            )
        }
    }

    func updateParticles() {
        let dt: Double = 1.0 / 60.0
        particles = particles.compactMap { p in
            var p = p
            p.age += dt
            guard p.age < p.lifetime else { return nil }
            p.position.x += p.velocity.dx * dt
            p.position.y += p.velocity.dy * dt
            p.velocity.dy += 200 * dt
            return p
        }
    }
}
```

---

## Canvas Drawing Operations

```swift
Canvas { context, size in
    // Fill a rectangle
    context.fill(
        Path(CGRect(x: 0, y: 0, width: size.width, height: size.height)),
        with: .color(.blue)
    )

    // Stroke a path
    context.stroke(myPath, with: .color(.red), lineWidth: 2)

    // Draw text
    let text = Text("Score: 42").font(.largeTitle).bold()
    context.draw(text, at: CGPoint(x: size.width / 2, y: size.height / 2))

    // Apply a transform (affects all subsequent drawing in this context)
    context.translateBy(x: size.width / 2, y: size.height / 2)
    context.rotate(by: .degrees(45))

    // Save and restore graphics state by copying the context
    var copy = context
    copy.opacity = 0.5
    copy.fill(path, with: .color(.green))
    // original context is unchanged after this block

    // Draw a resolved SwiftUI symbol
    if let symbol = context.resolveSymbol(id: "star") {
        context.draw(symbol, at: center)
    }
}
```

### Shading options

```swift
// Solid color
context.fill(path, with: .color(.orange))

// Linear gradient
let gradient = Gradient(colors: [.blue, .purple])
context.fill(path, with: .linearGradient(
    gradient,
    startPoint: CGPoint(x: 0, y: 0),
    endPoint: CGPoint(x: size.width, y: 0)
))

// Radial gradient
context.fill(path, with: .radialGradient(
    gradient,
    center: center,
    startRadius: 0,
    endRadius: 100
))
```

---

## Performance

Canvas redraws the entire surface every frame. Keep the drawing closure efficient.

- Keep drawing code O(n) or better relative to the number of elements.
- Use the `symbols:` closure for SwiftUI-rendered content (text, images, SF Symbols) rather than re-resolving or re-creating paths each frame.
- Avoid allocating new `Path` objects inside the hot drawing loop when possible — build paths once and reuse.
- Use `TimelineView(.animation)` only when you need display-rate updates. For anything lower frequency (polling, clocks, indicators), use `.periodic`.
- For more than ~500 particles with per-frame physics, move the update loop to a background `Task` or `Actor` and publish results back to `@MainActor`.
- For more than ~1000 particles or GPU-intensive effects, use Metal via `MTKView` or a Metal `CALayer` — Canvas is CPU-rendered.

```swift
// Prefer: build path outside the drawing closure when data changes, not every frame
struct EfficientChart: View {
    let data: [Double]
    private var chartPath: Path {
        Path { p in
            // Build once on data change
        }
    }

    var body: some View {
        Canvas { context, size in
            context.stroke(chartPath, with: .color(.blue), lineWidth: 1.5)
        }
    }
}
```
