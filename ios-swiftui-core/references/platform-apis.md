# Platform APIs Reference

Production patterns for CoreLocation, MapKit, WeatherKit, WidgetKit, Vision, CoreImage, Foundation Models, and Camera.

---

## CoreLocation

```swift
import CoreLocation

@Observable
class LocationService: NSObject, CLLocationManagerDelegate {
    let manager = CLLocationManager()
    var location: CLLocation?
    var authorizationStatus: CLAuthorizationStatus = .notDetermined

    override init() {
        super.init()
        manager.delegate = self
        manager.desiredAccuracy = kCLLocationAccuracyBest
    }

    func requestPermission() {
        manager.requestWhenInUseAuthorization()
    }

    func startUpdating() {
        manager.startUpdatingLocation()
    }

    nonisolated func locationManager(_ manager: CLLocationManager, didUpdateLocations locations: [CLLocation]) {
        guard let location = locations.last else { return }
        Task { @MainActor in self.location = location }
    }

    nonisolated func locationManagerDidChangeAuthorization(_ manager: CLLocationManager) {
        Task { @MainActor in self.authorizationStatus = manager.authorizationStatus }
    }
}

// Geocoding (reverse: coordinates -> address):
let geocoder = CLGeocoder()
let placemarks = try await geocoder.reverseGeocodeLocation(location)
let placemark = placemarks.first
let city = placemark?.locality
let country = placemark?.country

// Geocoding (forward: address -> coordinates):
let placemarks = try await geocoder.geocodeAddressString("1 Apple Park Way, Cupertino, CA")
let coordinate = placemarks.first?.location?.coordinate
```

**Info.plist keys required:**
- `NSLocationWhenInUseUsageDescription` — for `.requestWhenInUseAuthorization()`
- `NSLocationAlwaysAndWhenInUseUsageDescription` — for always-on location

---

## MapKit

```swift
import MapKit

struct LocationMapView: View {
    @State private var position: MapCameraPosition = .automatic
    @State private var searchResults: [MKMapItem] = []

    var body: some View {
        Map(position: $position) {
            // User's location dot:
            UserAnnotation()

            // Named marker with tint:
            Marker("Coffee Shop", coordinate: coord)
                .tint(.brown)

            // System markers from search results:
            ForEach(searchResults, id: \.self) { item in
                Marker(item: item)
            }
        }
        .mapStyle(.standard)  // or .imagery, .hybrid
        .mapControls {
            MapUserLocationButton()
            MapCompass()
            MapScaleView()
        }
    }
}

// Camera control:
position = .region(MKCoordinateRegion(center: coord, latitudinalMeters: 1000, longitudinalMeters: 1000))
position = .camera(MapCamera(centerCoordinate: coord, distance: 500, heading: 0, pitch: 60))
position = .userLocation(fallback: .automatic)

// Local search:
func searchNearby(query: String, region: MKCoordinateRegion) async throws -> [MKMapItem] {
    let request = MKLocalSearch.Request()
    request.naturalLanguageQuery = query
    request.region = region
    let response = try await MKLocalSearch(request: request).start()
    return response.mapItems
}

// Custom Annotation with Annotation builder (iOS 17+):
Map(position: $position) {
    Annotation("Coffee", coordinate: coord) {
        ZStack {
            Circle().fill(.brown).frame(width: 36, height: 36)
            Image(systemName: "cup.and.saucer").foregroundStyle(.white)
        }
    }
    .annotationTitles(.hidden)
}

// Routing with MKDirections:
func getRoute(from: CLLocationCoordinate2D, to: CLLocationCoordinate2D) async throws -> MKRoute {
    let request = MKDirections.Request()
    request.source = MKMapItem(placemark: MKPlacemark(coordinate: from))
    request.destination = MKMapItem(placemark: MKPlacemark(coordinate: to))
    request.transportType = .automobile  // .walking, .transit, .any

    let response = try await MKDirections(request: request).calculate()
    return response.routes.first ?? response.routes[0]
}

// Draw route polyline on Map:
Map(position: $position) {
    if let route {
        MapPolyline(route.polyline)
            .stroke(.blue, lineWidth: 4)
    }
}
```

---

## WeatherKit

**CRITICAL SETUP — two steps required:**
1. Xcode: Target → Signing & Capabilities → + → WeatherKit
2. developer.apple.com: Identifiers → [Your App ID] → WeatherKit → Enable → Save → Regenerate provisioning profile

Missing step 2 causes `com.apple.weatherkit.client.error error 1` silently in production.

```swift
import WeatherKit
import CoreLocation

@MainActor
@Observable
class WeatherViewModel {
    var currentWeather: CurrentWeather?
    var hourlyForecast: Forecast<HourWeather>?
    var dailyForecast: Forecast<DayWeather>?
    var error: Error?

    private let service = WeatherService.shared

    func loadWeather(for location: CLLocation) async {
        do {
            // ALWAYS batch — single network call for all data types
            let (current, hourly, daily) = try await service.weather(
                for: location,
                including: .current, .hourly, .daily
            )
            currentWeather = current
            hourlyForecast = hourly
            dailyForecast = daily
        } catch {
            self.error = error
        }
    }
}
```

**CurrentWeather key properties:**

| Property | Type | Notes |
|---|---|---|
| `temperature` | `Measurement<UnitTemperature>` | Use `.formatted()` for locale |
| `apparentTemperature` | `Measurement<UnitTemperature>` | Feels-like temperature |
| `humidity` | `Double` | 0–1, multiply by 100 for % |
| `wind.speed` | `Measurement<UnitSpeed>` | Use `.formatted()` |
| `condition` | `WeatherCondition` | `.clear`, `.rain`, `.snow`, `.thunderstorms` |
| `symbolName` | `String` | SF Symbol matching condition |
| `isDaylight` | `Bool` | True during daylight hours |
| `uvIndex` | `UVIndex` | `.value: Int`, `.category` |

**HourWeather adds:** `date: Date`, `precipitationChance: Double` (0–1)

**DayWeather adds:** `highTemperature`, `lowTemperature`, `sun.sunrise`, `sun.sunset: Date?`, `moon.phase: MoonPhase`

**Free tier:** 500,000 API calls/month. Batching `.current, .hourly, .daily` as one call counts as 1 call, not 3. Always batch.

---

## WidgetKit

```swift
import WidgetKit
import SwiftUI

struct WeatherEntry: TimelineEntry {
    let date: Date
    let temperature: String
    let condition: String
    let symbolName: String
}

struct WeatherProvider: TimelineProvider {
    func placeholder(in context: Context) -> WeatherEntry {
        WeatherEntry(date: Date(), temperature: "--°", condition: "Loading", symbolName: "cloud")
    }

    func getSnapshot(in context: Context, completion: @escaping (WeatherEntry) -> Void) {
        completion(WeatherEntry(date: Date(), temperature: "72°", condition: "Sunny", symbolName: "sun.max"))
    }

    func getTimeline(in context: Context, completion: @escaping (Timeline<WeatherEntry>) -> Void) {
        Task {
            let entry = await fetchWeatherEntry()
            let nextUpdate = Date().addingTimeInterval(15 * 60)  // 15 minutes
            let timeline = Timeline(entries: [entry], policy: .after(nextUpdate))
            completion(timeline)
        }
    }
}

struct WeatherWidgetView: View {
    var entry: WeatherProvider.Entry
    @Environment(\.widgetFamily) var family

    var body: some View {
        switch family {
        case .systemSmall: SmallWeatherView(entry: entry)
        case .systemMedium: MediumWeatherView(entry: entry)
        default: LargeWeatherView(entry: entry)
        }
    }
}

@main
struct WeatherWidget: Widget {
    let kind = "WeatherWidget"

    var body: some WidgetConfiguration {
        StaticConfiguration(kind: kind, provider: WeatherProvider()) { entry in
            WeatherWidgetView(entry: entry)
                .containerBackground(.fill.tertiary, for: .widget)
        }
        .configurationDisplayName("Weather")
        .description("Current conditions at a glance.")
        .supportedFamilies([.systemSmall, .systemMedium, .systemLarge])
    }
}
```

**Interactive widgets (iOS 17+):** Use `AppIntentConfiguration` instead of `StaticConfiguration`. Buttons inside the widget can trigger `AppIntent` actions without opening the app.

```swift
struct ToggleWidget: Widget {
    var body: some WidgetConfiguration {
        AppIntentConfiguration(
            kind: "ToggleWidget",
            intent: WidgetIntent.self,
            provider: Provider()
        ) { entry in
            Button(intent: ToggleIntent()) {
                Image(systemName: entry.isOn ? "lightbulb.fill" : "lightbulb")
            }
        }
    }
}
```

---

## Vision

```swift
import Vision

// Text recognition (OCR):
func recognizeText(in image: UIImage) throws -> [String] {
    guard let cgImage = image.cgImage else { return [] }
    let request = VNRecognizeTextRequest()
    request.recognitionLevel = .accurate
    request.usesLanguageCorrection = true

    let handler = VNImageRequestHandler(cgImage: cgImage)
    try handler.perform([request])

    return request.results?
        .compactMap { $0.topCandidates(1).first?.string } ?? []
}

// Face detection:
func detectFaces(in image: UIImage) throws -> [VNFaceObservation] {
    guard let cgImage = image.cgImage else { return [] }
    let request = VNDetectFaceRectanglesRequest()
    let handler = VNImageRequestHandler(cgImage: cgImage)
    try handler.perform([request])
    return request.results ?? []
}

// Subject lifting / foreground isolation (iOS 17+):
func liftSubject(from ciImage: CIImage) throws -> VNInstanceMaskObservation? {
    let request = VNGenerateForegroundInstanceMaskRequest()
    let handler = VNImageRequestHandler(ciImage: ciImage)
    try handler.perform([request])
    return request.results?.first
}

// Real-time from camera (called on camera queue, nonisolated):
nonisolated func captureOutput(
    _ output: AVCaptureOutput,
    didOutput sampleBuffer: CMSampleBuffer,
    from connection: AVCaptureConnection
) {
    let request = VNDetectFaceRectanglesRequest { request, error in
        guard let results = request.results as? [VNFaceObservation] else { return }
        Task { @MainActor in self.faceObservations = results }
    }
    let handler = VNImageRequestHandler(cmSampleBuffer: sampleBuffer)
    try? handler.perform([request])
}
```

---

## CoreImage

```swift
import CoreImage
import CoreImage.CIFilterBuiltins

// Single filter:
func applyGaussianBlur(to image: UIImage, radius: Float = 10) -> UIImage? {
    guard let ciImage = CIImage(image: image) else { return nil }

    let filter = CIFilter.gaussianBlur()
    filter.inputImage = ciImage
    filter.radius = radius

    let context = CIContext()
    guard let output = filter.outputImage,
          let cgImage = context.createCGImage(output, from: ciImage.extent) else { return nil }

    return UIImage(cgImage: cgImage)
}

// Chained filters:
func applyFilters(to image: UIImage) -> UIImage? {
    guard var current = CIImage(image: image) else { return nil }

    let blur = CIFilter.gaussianBlur()
    blur.inputImage = current
    blur.radius = 5
    current = blur.outputImage!

    let sepia = CIFilter.sepiaTone()
    sepia.inputImage = current
    sepia.intensity = 0.7
    current = sepia.outputImage!

    let context = CIContext()
    guard let cgImage = context.createCGImage(current, from: current.extent) else { return nil }
    return UIImage(cgImage: cgImage)
}
```

**Performance tip:** Create `CIContext` once and reuse it — it's expensive to create. Store it as a property on a service object.

---

## Foundation Models (iOS 26+)

**Two gates are required — both must pass:**

```swift
import FoundationModels

// Gate 1: @available(iOS 26, *) — compile-time check
// Gate 2: SystemLanguageModel.default.isAvailable — runtime check

@available(iOS 26.0, *)
class AIAssistant {
    private var session: LanguageModelSession?

    func initialize() -> Bool {
        // Gate 2: model may not be downloaded or available on this device
        guard SystemLanguageModel.default.isAvailable else { return false }
        session = LanguageModelSession()
        return true
    }

    // Simple text generation:
    func respond(to prompt: String) async throws -> String {
        guard let session else { throw AIError.notInitialized }
        return try await session.respond(to: prompt).content
    }

    // Streaming response:
    func stream(prompt: String, update: @escaping (String) -> Void) async throws {
        guard let session else { throw AIError.notInitialized }
        for try await partial in session.streamResponse(to: prompt) {
            await MainActor.run { update(partial.content) }
        }
    }
}

// Structured output with @Generable:
@available(iOS 26.0, *)
@Generable
struct RecipeSuggestion {
    var name: String
    var ingredients: [String]
    var estimatedTime: Int  // minutes
    var difficulty: String
}

@available(iOS 26.0, *)
func suggestRecipe(for ingredients: [String]) async throws -> RecipeSuggestion {
    guard SystemLanguageModel.default.isAvailable else {
        throw AIError.modelUnavailable
    }
    let session = LanguageModelSession()
    let prompt = "Suggest a recipe using: \(ingredients.joined(separator: ", "))"
    return try await session.respond(to: prompt, generating: RecipeSuggestion.self).content
}
```

**Why the model might not be available even on iOS 26:**
- Model not downloaded yet (large, background download)
- Device lacks sufficient hardware
- Low storage prevents model storage
- Parental controls or MDM policy restricts AI features

**In views:**
```swift
if #available(iOS 26, *) {
    if SystemLanguageModel.default.isAvailable {
        AIFeatureView()
    } else {
        Text("AI features require a software update")
            .foregroundStyle(.secondary)
    }
}
```

---

## Camera (AVFoundation)

```swift
import AVFoundation

class CameraManager: NSObject, AVCaptureVideoDataOutputSampleBufferDelegate {
    let captureSession = AVCaptureSession()
    private let videoOutput = AVCaptureVideoDataOutput()
    private let processingQueue = DispatchQueue(label: "camera.processing", qos: .userInteractive)

    func configure() throws {
        captureSession.beginConfiguration()
        defer { captureSession.commitConfiguration() }

        guard let camera = AVCaptureDevice.default(.builtInWideAngleCamera, for: .video, position: .back),
              let input = try? AVCaptureDeviceInput(device: camera),
              captureSession.canAddInput(input) else { return }

        captureSession.addInput(input)
        captureSession.sessionPreset = .hd1280x720

        videoOutput.setSampleBufferDelegate(self, queue: processingQueue)
        if captureSession.canAddOutput(videoOutput) {
            captureSession.addOutput(videoOutput)
        }
    }

    func start() {
        guard !captureSession.isRunning else { return }
        Task.detached { self.captureSession.startRunning() }
    }

    func stop() {
        guard captureSession.isRunning else { return }
        Task.detached { self.captureSession.stopRunning() }
    }

    // Called on processingQueue — off main actor by default
    func captureOutput(
        _ output: AVCaptureOutput,
        didOutput sampleBuffer: CMSampleBuffer,
        from connection: AVCaptureConnection
    ) {
        // Process frame here off main thread
        // Use Task { @MainActor in } to update UI properties
    }
}
```

**Camera preview in SwiftUI:**
```swift
struct CameraPreview: UIViewRepresentable {
    let session: AVCaptureSession

    func makeUIView(context: Context) -> PreviewView {
        let view = PreviewView()
        view.videoPreviewLayer.session = session
        view.videoPreviewLayer.videoGravity = .resizeAspectFill
        return view
    }

    func updateUIView(_ uiView: PreviewView, context: Context) {}
}

class PreviewView: UIView {
    override class var layerClass: AnyClass { AVCaptureVideoPreviewLayer.self }
    var videoPreviewLayer: AVCaptureVideoPreviewLayer { layer as! AVCaptureVideoPreviewLayer }
}
```

**Info.plist key required:** `NSCameraUsageDescription`
