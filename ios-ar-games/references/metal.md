# Metal Reference

Metal is Apple's GPU API for iOS. Use it for custom rendering pipelines, compute shaders, SwiftUI visual effects, and high-performance canvas drawing. Core Graphics and UIGraphicsImageRenderer render on the CPU — Metal is the only path to sustained 120 Hz brush rendering with pressure.

---

## Device Setup — 3 Lines

```swift
import Metal
import MetalKit

guard let device = MTLCreateSystemDefaultDevice() else {
    fatalError("Metal is not supported on this device")
}
let commandQueue = device.makeCommandQueue()!
let library      = device.makeDefaultLibrary()!
```

Compile pipeline states at startup. Never inside `draw(in:)` or a game loop.

---

## Render Pipeline Descriptor

```swift
let descriptor = MTLRenderPipelineDescriptor()
descriptor.vertexFunction   = library.makeFunction(name: "vertexShader")
descriptor.fragmentFunction = library.makeFunction(name: "fragmentShader")
descriptor.colorAttachments[0].pixelFormat = .bgra8Unorm
descriptor.depthAttachmentPixelFormat      = .depth32Float

// Alpha blending for transparent layers
descriptor.colorAttachments[0].isBlendingEnabled         = true
descriptor.colorAttachments[0].rgbBlendOperation         = .add
descriptor.colorAttachments[0].sourceRGBBlendFactor      = .sourceAlpha
descriptor.colorAttachments[0].destinationRGBBlendFactor = .oneMinusSourceAlpha

let pipeline = try device.makeRenderPipelineState(descriptor: descriptor)
```

Compile on background queue — synchronous GPU driver operation, 100-500 ms on complex shaders:

```swift
Task.detached(priority: .userInitiated) {
    let pipeline = try device.makeRenderPipelineState(descriptor: descriptor)
    await MainActor.run { self.renderPipeline = pipeline }
}
```

---

## Vertex + Fragment Shaders (MSL)

```metal
#include <metal_stdlib>
using namespace metal;

struct VertexIn {
    float4 position [[attribute(0)]];
    float2 texCoord [[attribute(1)]];
};

struct VertexOut {
    float4 position [[position]];
    float2 texCoord;
};

vertex VertexOut vertexShader(VertexIn in [[stage_in]],
                               constant float4x4& mvp [[buffer(0)]]) {
    VertexOut out;
    out.position = mvp * in.position;
    out.texCoord = in.texCoord;
    return out;
}

fragment float4 fragmentShader(VertexOut in [[stage_in]],
                                texture2d<float> tex [[texture(0)]]) {
    constexpr sampler s(filter::linear, address::clamp_to_edge);
    return tex.sample(s, in.texCoord);
}
```

---

## Render Frame (MTKViewDelegate)

```swift
func draw(in view: MTKView) {
    guard let commandBuffer    = commandQueue.makeCommandBuffer(),
          let renderDescriptor = view.currentRenderPassDescriptor,
          let encoder          = commandBuffer.makeRenderCommandEncoder(descriptor: renderDescriptor)
    else { return }

    encoder.setRenderPipelineState(renderPipeline)
    encoder.setVertexBuffer(vertexBuffer, offset: 0, index: 0)
    encoder.setFragmentTexture(texture, index: 0)
    encoder.drawPrimitives(type: .triangle, vertexStart: 0, vertexCount: vertexCount)
    encoder.endEncoding()

    if let drawable = view.currentDrawable {
        commandBuffer.present(drawable)
    }
    commandBuffer.commit()  // Asynchronous — GPU executes after this returns
}
```

---

## Compute Shader — Kernel (MSL)

```metal
kernel void processImage(
    texture2d<float, access::read>  inTexture  [[texture(0)]],
    texture2d<float, access::write> outTexture [[texture(1)]],
    uint2 gid [[thread_position_in_grid]]
) {
    // ALWAYS guard against out-of-bounds — texture dims rarely divide evenly by thread group size
    if (gid.x >= outTexture.get_width() || gid.y >= outTexture.get_height()) {
        return;
    }
    float4 color = inTexture.read(gid);
    // Grayscale conversion
    float gray = dot(color.rgb, float3(0.2126, 0.7152, 0.0722));
    outTexture.write(float4(gray, gray, gray, color.a), gid);
}
```

---

## Dispatch Compute Work from Swift

```swift
let commandBuffer = commandQueue.makeCommandBuffer()!
let encoder       = commandBuffer.makeComputeCommandEncoder()!

encoder.setComputePipelineState(computePipeline)
encoder.setTexture(inputTexture,  index: 0)
encoder.setTexture(outputTexture, index: 1)

// Thread group: 16x16 covers most GPU architectures efficiently
let tgSize  = MTLSize(width: 16, height: 16, depth: 1)
// Ceiling division: covers full texture even when dims are not multiples of 16
let tgCount = MTLSize(
    width:  (outputTexture.width  + tgSize.width  - 1) / tgSize.width,
    height: (outputTexture.height + tgSize.height - 1) / tgSize.height,
    depth:  1
)
encoder.dispatchThreadgroups(tgCount, threadsPerThreadgroup: tgSize)
encoder.endEncoding()
commandBuffer.commit()
```

Both the ceiling division AND the in-kernel bounds guard are required. Missing either causes GPU crashes or corrupted output.

---

## SwiftUI ShaderLibrary Effects

No MTKView, no command queue — SwiftUI handles the Metal integration:

```swift
// Distortion effect — displaces pixel sampling coordinates
Text("Wavy")
    .distortionEffect(
        ShaderLibrary.wave(.float(time), .float(amplitude)),
        maxSampleOffset: .init(width: 20, height: 20)
    )

// Color effect — modifies pixel color in place
Image("photo")
    .colorEffect(ShaderLibrary.grayscale(.float(intensity)))

// Layer effect — blends with background
view.layerEffect(
    ShaderLibrary.bloom(.float(threshold), .float(strength)),
    maxSampleOffset: .init(width: 50, height: 50)
)
```

Shader functions for ShaderLibrary use specific function signatures in the .metal file. The function type must match the SwiftUI modifier used.

---

## Canvas Architecture — Metal Drawing App

### Layer Model

```swift
import Metal
import CoreImage

enum BlendMode {
    case normal, multiply, screen, overlay, hardLight, softLight
}

struct CanvasLayer {
    var texture:   MTLTexture     // rgba16Float
    var opacity:   Float          // 0.0 – 1.0
    var blendMode: BlendMode
    var name:      String
    var isVisible: Bool = true
}
```

### Texture Creation (rgba16Float)

```swift
let descriptor = MTLTextureDescriptor.texture2DDescriptor(
    pixelFormat: .rgba16Float,    // 16-bit per channel — wide color, no banding
    width:  4096,
    height: 4096,
    mipmapped: false
)
descriptor.usage       = [.shaderRead, .shaderWrite, .renderTarget]
descriptor.storageMode = .shared  // .shared for CPU readback (undo); .private for GPU-only
let layerTexture = device.makeTexture(descriptor: descriptor)!
// Memory cost: 4096 * 4096 * 8 bytes = 128 MB per layer
// Plan your layer budget: 4 active layers = 512 MB on device
```

### Region-Based Undo Snapshot

Never snapshot the full texture. At 128 MB per layer, 5 steps = 640 MB — kills the app.

```swift
struct UndoSnapshot {
    var dirtyRect:  MTLRegion     // Only the changed pixels
    var data:       Data          // Compressed bytes for dirty region
    var layerIndex: Int
}

func captureUndoSnapshot(layer: CanvasLayer, dirtyRect: CGRect) -> UndoSnapshot {
    let region = MTLRegionMake2D(
        Int(dirtyRect.origin.x), Int(dirtyRect.origin.y),
        Int(dirtyRect.width),    Int(dirtyRect.height)
    )
    let bytesPerRow = region.size.width * 8  // rgba16Float = 8 bytes/pixel
    var pixels = [UInt8](repeating: 0, count: bytesPerRow * region.size.height)
    layer.texture.getBytes(
        &pixels,
        bytesPerRow: bytesPerRow,
        from: region,
        mipmapLevel: 0
    )
    // Typical stroke dirty rect ~200x200 px = 320 KB. 50 steps = 16 MB.
    return UndoSnapshot(dirtyRect: region, data: Data(pixels), layerIndex: 0)
}
```

Note: `getBytes` only works with `.shared` or `.managed` storage mode. `.private` textures must be blitted to a staging buffer first.

### Brush Engine — Catmull-Rom Spline

```swift
struct BrushPoint {
    var position:  CGPoint
    var force:     Float    // 0.0 – 1.0 Apple Pencil pressure
    var azimuth:   Float    // pen direction
    var altitude:  Float    // pen tilt
}

func catmullRomInterpolate(
    p0: CGPoint, p1: CGPoint, p2: CGPoint, p3: CGPoint,
    t: CGFloat
) -> CGPoint {
    let t2 = t * t
    let t3 = t2 * t
    return CGPoint(
        x: 0.5 * ((2*p1.x) + (-p0.x+p2.x)*t + (2*p0.x-5*p1.x+4*p2.x-p3.x)*t2 + (-p0.x+3*p1.x-3*p2.x+p3.x)*t3),
        y: 0.5 * ((2*p1.y) + (-p0.y+p2.y)*t + (2*p0.y-5*p1.y+4*p2.y-p3.y)*t2 + (-p0.y+3*p1.y-3*p2.y+p3.y)*t3)
    )
}
```

---

## Storage Modes

| Mode      | CPU Access | GPU Access | Use For                                   |
|-----------|------------|------------|-------------------------------------------|
| .private  | No         | Yes        | Render targets, intermediate buffers      |
| .shared   | Yes        | Yes        | Textures needing CPU readback (undo)      |
| .managed  | Yes (sync) | Yes        | Large buffers on Apple Silicon            |

---

## MTKView Setup with SwiftUI

```swift
import MetalKit
import SwiftUI

struct MetalView: UIViewRepresentable {
    func makeUIView(context: Context) -> MTKView {
        let view = MTKView()
        view.device = MTLCreateSystemDefaultDevice()
        view.delegate = context.coordinator
        view.preferredFramesPerSecond = 120  // ProMotion devices only; others clamp to 60
        view.colorPixelFormat = .bgra8Unorm
        view.clearColor = MTLClearColorMake(0, 0, 0, 1)
        return view
    }

    func updateUIView(_ uiView: MTKView, context: Context) {}

    func makeCoordinator() -> Renderer { Renderer() }
}
```
