---
name: ios-swiftui-core
description: Expert iOS app developer. Use when building iOS features that need platform APIs: SwiftData persistence, CoreLocation, MapKit, WeatherKit, WidgetKit, Vision/CoreML, Foundation Models (iOS 26+), camera, capabilities/entitlements, Swift concurrency patterns. Complements swiftui-expert-skill with the full iOS platform layer.
---

# iOS SwiftUI Core

## Overview
This skill covers the full iOS platform layer for SwiftUI apps: data persistence with SwiftData, location and maps, weather data, widgets, computer vision, on-device AI, camera capture, and the capabilities/entitlements system. It works alongside `swiftui-expert-skill`, which owns view composition, animations, and state management. Use this skill when a feature requires a platform framework beyond pure SwiftUI.

Minimum target: iOS 17. iOS 26+ APIs (Foundation Models, Liquid Glass) require `@available` guards. Always use modern Swift APIs — `@Observable` over `ObservableObject`, `NavigationStack` over `NavigationView`.

## When to Use This Skill
- Persisting structured data with SwiftData (`@Model`, `@Query`, ModelContext)
- Adding location features (CoreLocation, CLLocationManager, geocoding)
- Showing maps (MapKit SwiftUI Map, markers, local search)
- Fetching weather (WeatherKit — requires Xcode capability + developer portal activation)
- Building home screen widgets (WidgetKit, TimelineProvider, AppIntentConfiguration)
- Text recognition, face detection, or subject lifting (Vision framework)
- On-device AI generation or structured output (Foundation Models, iOS 26+)
- Camera capture pipeline (AVFoundation, AVCaptureSession)
- Adding capabilities/entitlements (WeatherKit, HealthKit, push, iCloud, app groups)
- Configuring permission keys (camera, location, microphone, photos, health)
- Swift concurrency patterns (@MainActor ViewModels, nonisolated delegates, async let parallelism)
- Rendering animated Canvas graphics or particle systems with TimelineView
- Managing keyboard focus, form field chaining, and modal sheet presentation
- Applying accessibility labels, Dynamic Type scaling, and Reduce Motion support

This skill now also covers accessibility, forms/focus, and canvas particles via `references/accessibility.md`, `references/forms-focus.md`, and `references/canvas-particles.md`.

---

## Workflow

### Building a new iOS feature
1. Identify which platform frameworks are needed (SwiftData, CoreLocation, WeatherKit, etc.)
2. Check capabilities and entitlements — see `references/capabilities.md`
3. Build the data layer first (@Model definitions, service classes, @MainActor ViewModels)
4. Apply Swift concurrency patterns — `@MainActor` on ViewModel, `nonisolated` on delegates, `.task` in views
5. Wire up to SwiftUI views using `@Query` (SwiftData) or `@State private var vm = ViewModel()`

### Adding persistence with SwiftData
1. Define `@Model class` with explicit `init` — see `references/swiftdata.md`
2. Add `.modelContainer(for: [Model.self])` to App entry point
3. Use `@Query` in views for live-updating data, `@Environment(\.modelContext)` for CRUD
4. Add `@Relationship(deleteRule: .cascade)` for parent-child models
5. See `references/swiftdata.md` for dynamic predicates, FetchDescriptor in ViewModels, and CloudKit sync

### Adding location/maps
1. Add `NSLocationWhenInUseUsageDescription` to Info.plist
2. Create `@Observable class LocationService: NSObject, CLLocationManagerDelegate`
3. Use `nonisolated` on delegate methods + `Task { @MainActor in }` to bounce updates to main actor
4. Use MapKit `Map(position: $position)` with `Marker`, `UserAnnotation`, `.mapStyle`
5. See `references/platform-apis.md` for geocoding, local search, and camera position patterns

### Adding platform APIs (WeatherKit, Widgets, Vision, Camera)
1. **WeatherKit:** Add Xcode capability AND activate in developer.apple.com App ID — both required. Batch all needed data types in a single `service.weather(for:including:)` call. See `references/platform-apis.md`.
2. **Widgets:** Implement `TimelineProvider` with `placeholder`, `getSnapshot`, `getTimeline`. Use `AppIntentConfiguration` for interactive widgets (iOS 17+). See `references/platform-apis.md`.
3. **Vision:** Use `VNImageRequestHandler` + request type (`VNRecognizeTextRequest`, `VNDetectFaceRectanglesRequest`). For camera, call from `nonisolated captureOutput` delegate. See `references/platform-apis.md`.
4. **Camera:** Create `AVCaptureSession`, add `AVCaptureDeviceInput`, add `AVCaptureVideoDataOutput`. Use `UIViewRepresentable` with `AVCaptureVideoPreviewLayer` for SwiftUI preview. See `references/platform-apis.md`.

---

## Core Rules

### SwiftData
```swift
// @Model MUST be class, never struct
@Model
class Item {
    var name: String
    var timestamp: Date
    init(name: String) { self.name = name; self.timestamp = Date() }
}

// App entry point:
.modelContainer(for: [Item.self])

// View — live updating query:
@Query(sort: \Item.timestamp, order: .reverse) private var items: [Item]

// View — CRUD:
@Environment(\.modelContext) private var context
context.insert(Item(name: "X"))
context.delete(item)

// Relationships with cascade:
@Relationship(deleteRule: .cascade, inverse: \Child.parent)
var children: [Child] = []
```
See `references/swiftdata.md` for full patterns including dynamic predicates, CloudKit sync, and ViewModel usage.

### Swift Concurrency
```swift
// ViewModel — always @MainActor for UI-touching state
@MainActor
@Observable
class FeedViewModel {
    var posts: [Post] = []
    var isLoading = false

    func load() async {
        isLoading = true
        posts = try await PostService.fetchAll()
        isLoading = false
    }
}

// Delegate bounce — nonisolated + Task @MainActor
nonisolated func locationManager(_ mgr: CLLocationManager, didUpdateLocations locs: [CLLocation]) {
    guard let loc = locs.last else { return }
    Task { @MainActor in self.location = loc }
}

// Parallel fetches:
async let user = fetchUser()
async let posts = fetchPosts()
let (u, p) = try await (user, posts)

// Heavy background work:
await Task.detached(priority: .background) { heavyWork() }.value

// In views — always .task, never .onAppear + Task:
.task { await vm.load() }
.task(id: selectedCategory) { await vm.loadCategory(selectedCategory) }
```
See `references/concurrency.md` for TaskGroup, actors, cancellation, and modern sleep API.

### Capabilities & Entitlements
- Camera, microphone, location, photos: Info.plist usage description key only — no entitlement needed
- WeatherKit, HealthKit, push, iCloud: Xcode capability tab adds entitlement key to `.entitlements` file
- WeatherKit additionally requires manual portal activation at developer.apple.com (the step everyone forgets)
- App Groups: required for widget ↔ main app data sharing via `UserDefaults(suiteName:)` or shared file container

See `references/capabilities.md` for the full capability-to-key table and entitlements XML examples.

### Platform APIs
- **CoreLocation:** `CLLocationManager` + `CLLocationManagerDelegate` with `nonisolated` delegate methods
- **MapKit:** SwiftUI `Map(position: $position)` with `Marker`, `UserAnnotation`, `MapCamera`; `MKLocalSearch` for search
- **WeatherKit:** `WeatherService.shared.weather(for:including:)` — always batch, single network call; requires two-step setup
- **WidgetKit:** `TimelineProvider` protocol, `containerBackground` modifier on widget view, `.after` refresh policy
- **Vision:** `VNImageRequestHandler` + request object; runs synchronously on calling thread; use `Task.detached` for off-main processing
- **Camera:** `AVCaptureSession` + `AVCaptureVideoDataOutput` + `UIViewRepresentable` preview layer

See `references/platform-apis.md` for all property tables, full code examples, and setup requirements.

### iOS 26+ APIs
Always use two gates — compile-time `@available` AND runtime availability check:

```swift
// Foundation Models — BOTH gates required:
@available(iOS 26, *)
func generate() async throws -> String {
    guard SystemLanguageModel.default.isAvailable else { throw ModelError.unavailable }
    return try await LanguageModelSession().respond(to: prompt).content
}

// Liquid Glass — if #available with fallback:
if #available(iOS 26, *) {
    Button { } label: { Image(systemName: "play") }
        .glassEffect(in: .circle)
} else {
    Button { } label: { Image(systemName: "play").frame(width: 44, height: 44) }
        .background(.regularMaterial, in: .circle)
}
```

Foundation Models can be unavailable on iOS 26+ if the model is not downloaded, device lacks hardware, or MDM policy restricts AI. Always handle the `!isAvailable` case with a meaningful fallback.

### Accessibility
```swift
// Always label non-text interactive elements
Image(systemName: "heart")
    .accessibilityLabel("Favorite")
    .accessibilityAddTraits(.isButton)

// Decorative images — hide from VoiceOver
Image("background-pattern")
    .accessibilityHidden(true)

// Scale icons with Dynamic Type
@ScaledMetric(relativeTo: .body) var iconSize: CGFloat = 24

// Respect Reduce Motion
@Environment(\.accessibilityReduceMotion) private var reduceMotion
view.animation(reduceMotion ? nil : .spring(), value: isExpanded)
```

### Forms & Focus
```swift
// @FocusState enum for field chaining
enum Field: Hashable { case email, password }
@FocusState private var focus: Field?

TextField("Email", text: $email)
    .focused($focus, equals: .email)
    .submitLabel(.next)
    .onSubmit { focus = .password }

// sheet(item:) is preferred over sheet(isPresented:) + separate @State
.sheet(item: $selectedItem) { item in DetailView(item: item) }
```

See `references/accessibility.md`, `references/forms-focus.md`, and `references/canvas-particles.md` for full patterns.

---

## Critical Anti-Patterns

1. **`@Model` on struct** → compile error; must be `class`
2. **WeatherKit without portal activation** → `com.apple.weatherkit.client.error 1` silently in production; Xcode capability alone is not enough
3. **Foundation Models without runtime check** → crashes on iOS 26+ devices where model isn't available; need `SystemLanguageModel.default.isAvailable` in addition to `@available`
4. **`@State` for values passed from parent** → captures initial value, ignores parent changes; use `let` (read-only) or `@Binding` (mutable)
5. **`ObservableObject` / `@StateObject` / `@ObservedObject`** → obsolete since iOS 17; use `@Observable` + `@State`
6. **`ForEach(items.indices)`** → breaks animation, row state, and diffing; use `ForEach(items)` with `Identifiable` or explicit `id:` keypath
7. **Sorting/filtering in view `body`** → runs on every render; compute in `.task(id:)` and cache in `@State`
8. **`.onAppear + Task { }` for async work** → doesn't cancel on view disappear; use `.task { }` instead
9. **Three separate WeatherKit calls** → 3x API quota usage; batch `.current, .hourly, .daily` in one call
10. **Missing `nonisolated` on delegate methods** → compiler error when class is `@MainActor` and delegate method is called from a non-main thread

See `references/anti-patterns.md` for the full list with WRONG/RIGHT code examples for all 18 anti-patterns.

---

## Key Decisions

1. **`@State` vs `@Observable`:** Simple local value (`Bool`, `Int`, `String`) → `@State`. Complex object with multiple properties or shared across views → `@Observable` class + `@State` to own it in the root view.

2. **`@AppStorage` vs SwiftData:** Single simple value (flag, setting, preference) → `@AppStorage`. Collection of model objects, relationships, filtering, or iCloud sync → SwiftData.

3. **`StaticConfiguration` vs `AppIntentConfiguration` for widgets:** No user interaction → `StaticConfiguration`. Interactive buttons/toggles OR user-configurable options → `AppIntentConfiguration` (iOS 17+).

4. **Vision vs Foundation Models for AI tasks:** Structured extraction from images (OCR, face detection, subject lifting) → Vision. Language understanding, generation, summarization → Foundation Models (iOS 26+). Need iOS 17–25 support → Vision or CoreML only.

5. **Individual vs batch WeatherKit calls:** Loading a full weather screen → always batch everything in one call. Compact widget with only current conditions → individual `.current` call acceptable.

6. **Canvas vs SpriteKit vs Metal for 2D graphics:** Simple custom drawing and visualizations → `Canvas` with `TimelineView`. Game-quality 2D with sprites, physics, and scene management → SpriteKit. Real-time GPU compute or extreme particle counts (10,000+) → Metal. Canvas is the right default for dashboards, waveforms, and lightweight particle effects.

See `references/decisions.md` for full decision trees including List vs LazyVStack, NavigationStack vs NavigationSplitView, .task vs .onAppear, and @Environment vs init parameters.

---

## Sharp Edges

1. **Sheet scroll trap:** Sheet with multiple detents + `ScrollView` → swipes resize the sheet instead of scrolling. Fix: `.presentationContentInteraction(.scrolls)` + `.presentationDragIndicator(.visible)`.

2. **Modifier order is semantics, not style:** `Text().background(.blue).frame(maxWidth: .infinity)` gives a narrow background. `Text().frame(maxWidth: .infinity).background(.blue)` gives a full-width background. Layout modifiers must come before styling modifiers.

3. **`LazyVStack` resets `@State` on scroll:** Rows are deallocated when scrolled off screen. Any `@State` in a row (e.g., expand/collapse, tap counter) resets when the row returns. Move persistent state to the model or a ViewModel.

4. **`matchedGeometryEffect` requires both views in tree simultaneously:** `if/else` removes the source view before animation completes, breaking the effect. Use `ZStack` with two `if` conditions so both views coexist during the transition.

5. **`@Observable` requires iOS 17+:** Using `@Observable` with a deployment target of iOS 16 or lower causes compile errors or runtime crashes. Raise the minimum deployment target to iOS 17, or use `#if canImport(Observation)` conditional compilation.

See `references/sharp-edges.md` for detailed explanations of all 10 sharp edges including WeatherKit portal setup, `contentMargins` vs padding, Foundation Models double gate, and `ForEach` identity stability.
