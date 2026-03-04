# iOS SwiftUI Core — Decision Guides

Use these decision trees to choose the right API or approach for common design decisions.

---

## 1. @State vs @Observable

**Question:** Where should I store this state?

```
Is the state simple and local to one view only?
├── Yes → @State
│   Examples: isExpanded, selectedTab, showSheet, searchText, offset
│   @State private var isExpanded = false
│   @State private var selectedIndex = 0
│
└── No — Is it a complex object with multiple properties OR shared across views?
    ├── Yes → @Observable class
    │   @Observable class ProfileViewModel {
    │       var user: User?
    │       var isLoading = false
    │       var posts: [Post] = []
    │   }
    │   // In owning view:
    │   @State private var vm = ProfileViewModel()
    │   // In child views (just pass the object):
    │   var vm: ProfileViewModel  // No wrapper needed
    │
    └── Is it a simple value that needs to persist across launches?
        ├── Yes (key-value) → @AppStorage
        │   @AppStorage("hasSeenOnboarding") private var hasSeenOnboarding = false
        │   @AppStorage("preferredTheme") private var theme = "system"
        │
        └── Yes (restore scene state) → @SceneStorage
            @SceneStorage("selectedTab") private var selectedTab = 0
```

**Key rule:** @State for view-local values. @Observable for objects shared between views or with complex multi-property state.

**NEVER:** @State on a value passed from a parent — use `let` (read-only) or `@Binding` (mutable).

---

## 2. List vs LazyVStack+ScrollView

**Question:** Should I use List or a custom scroll container?

```
Do you need system List styling? (inset grouped, separators, swipe actions, edit mode)
├── Yes → Use List
│   Advantages:
│   - .swipeActions (delete, archive, etc.)
│   - Section headers with sticky positioning
│   - Edit mode + multi-select with .environment(\.editMode)
│   - .searchable integration
│   - Automatic cell separators
│   - .refreshable (pull-to-refresh)
│
└── No — Do you need fully custom styling or non-standard layout?
    └── Yes → Use ScrollView + LazyVStack
        Advantages:
        - Full control over appearance (no default insets, no separators)
        - Horizontal scroll with LazyHStack
        - Grid layouts with LazyVGrid
        - Custom spacing and padding
        - .scrollTransition effects
        - .contentMargins control
```

**Hybrid:** Use List for structured data with interactions; use ScrollView for feeds, galleries, and custom cards.

**Performance:** Both LazyVStack and List are lazy (only render visible cells). VStack (non-lazy) renders ALL items — avoid for more than ~50 items.

---

## 3. Implicit vs Explicit Animation

**Question:** Should I use .animation() or withAnimation()?

```
Are you animating a single value change?
├── Yes → Implicit .animation() modifier
│   Rectangle()
│       .frame(height: isExpanded ? 200 : 100)
│       .animation(.spring, value: isExpanded)
│   
│   When isExpanded changes (from any source), the height animates.
│
└── Are you changing multiple values that should animate together?
    └── Yes → Explicit withAnimation {}
        withAnimation(.spring(response: 0.3, dampingFraction: 0.7)) {
            isExpanded.toggle()
            scale = isExpanded ? 1.1 : 1.0
            offset = isExpanded ? -20 : 0
        }
        
        Use withAnimation when:
        - Multiple state variables must animate as a unit
        - You need animation in a button action or event handler
        - The animation is triggered by an event, not a binding change
```

**Rule of thumb:** Implicit for "whenever this binding changes, animate it". Explicit for "when this action occurs, animate these things together".

---

## 4. NavigationStack vs NavigationSplitView

**Question:** Which navigation container should I use?

```
Is this app primarily for iPhone or a simple single-column layout?
├── Yes → NavigationStack
│   NavigationStack(path: $path) {
│       RootView()
│           .navigationDestination(for: Item.self) { ItemDetailView(item: $0) }
│   }
│
└── Does the app run on iPad or does it need a sidebar?
    └── Yes → NavigationSplitView
        NavigationSplitView {
            SidebarView(selection: $selectedCategory)
        } content: {
            ItemListView(category: selectedCategory)
        } detail: {
            ItemDetailView(item: selectedItem)
        }
        
        NavigationSplitView advantages:
        - Automatic collapse to NavigationStack on iPhone
        - Sidebar with selection state
        - Three-column layouts (sidebar + content + detail)
        - iPad multitasking optimized
```

**Universal apps:** NavigationSplitView collapses gracefully on iPhone. Use it if your app targets both iPhone and iPad.

---

## 5. SwiftData vs @AppStorage

**Question:** How should I persist this data?

```
Is the data a single simple value? (Bool, Int, String, Data)
├── Yes → @AppStorage (UserDefaults-backed)
│   @AppStorage("isDarkMode") private var isDarkMode = false
│   @AppStorage("username") private var username = ""
│   @AppStorage("launchCount") private var launchCount = 0
│
└── Is the data a collection, has relationships, or needs querying?
    └── Yes → SwiftData
        @Model class Task {
            var title: String
            var dueDate: Date
            var isCompleted: Bool
            @Relationship(deleteRule: .cascade) var subtasks: [Subtask] = []
        }
        
        Use SwiftData for:
        - Collections of model objects
        - Relationships between objects (Author -> [Book])
        - Sorted/filtered queries
        - Large datasets
        - Undo/redo support
        - iCloud sync (CloudKit integration)
```

**Rule:** @AppStorage for settings and simple flags. SwiftData for everything that looks like a database.

**Note:** @AppStorage stores to UserDefaults — not suitable for sensitive data (use Keychain) or large blobs.

---

## 6. .task vs .onAppear for Async Work

**Question:** How should I trigger async work when a view appears?

```
Always prefer .task { } over .onAppear + Task { }

WHY:
- .task automatically cancels the async work when the view disappears
- .onAppear does NOT cancel — tasks leak if view is dismissed quickly
- .task(id:) re-runs when a dependency changes

// AVOID:
.onAppear {
    Task {
        await viewModel.load()  // Leaks if user navigates away quickly
    }
}

// PREFER:
.task {
    await viewModel.load()  // Auto-cancelled on view disappear
}

// Re-runs when dependency changes:
.task(id: selectedCategory) {
    await viewModel.loadCategory(selectedCategory)
}

// Multiple tasks:
.task { await viewModel.loadPosts() }
.task { await viewModel.loadUser() }
```

**Exception:** If you genuinely need the work to survive view disappearance (e.g., saving data), use a background Task on a service object, not in the view.

---

## 7. StaticConfiguration vs AppIntentConfiguration for Widgets

**Question:** Which widget configuration type should I use?

```
Does the widget need user interaction (buttons, taps that trigger actions)?
├── No → StaticConfiguration (simpler)
│   struct MyWidget: Widget {
│       var body: some WidgetConfiguration {
│           StaticConfiguration(kind: "MyWidget", provider: Provider()) { entry in
│               WidgetView(entry: entry)
│           }
│           .supportedFamilies([.systemSmall, .systemMedium])
│       }
│   }
│
└── Yes → AppIntentConfiguration (iOS 17+)
    struct MyWidget: Widget {
        var body: some WidgetConfiguration {
            AppIntentConfiguration(
                kind: "MyWidget",
                intent: WidgetIntent.self,
                provider: Provider()
            ) { entry in
                WidgetView(entry: entry)
            }
        }
    }

    struct WidgetView: View {
        var entry: Provider.Entry

        var body: some View {
            Button(intent: ToggleIntent()) {
                Image(systemName: entry.isOn ? "lightbulb.fill" : "lightbulb")
            }
        }
    }
```

**Note:** AppIntentConfiguration also enables user-configurable widgets — users can choose options in the widget configuration screen.

---

## 8. WeatherKit Individual vs Batch Calls

**Question:** How should I request weather data?

```
Always batch unless you have a specific reason not to.

// INEFFICIENT: Three separate network calls
let current = try await service.weather(for: location, including: .current)
let hourly = try await service.weather(for: location, including: .hourly)
let daily = try await service.weather(for: location, including: .daily)

// EFFICIENT: One network call, destructured tuple
let (current, hourly, daily) = try await service.weather(
    for: location,
    including: .current, .hourly, .daily
)

// All available batched options:
let (current, hourly, daily, minute, alerts) = try await service.weather(
    for: location,
    including: .current, .hourly, .daily, .minute, .alerts
)

DECISION:
- Loading just current conditions for a compact widget? → Individual .current call
- Loading a full weather screen? → Batch everything you need in ONE call
- Updating widget timeline? → Batch current + daily in one call
```

**Free tier:** 500,000 calls/month. Batching 3 data types as one call uses 1 of your 500K. Three separate calls uses 3. Always batch.

---

## 9. Vision vs Foundation Models for Text Understanding

**Question:** Which AI framework should I use for processing text or images?

```
Are you extracting TEXT from an image (OCR)?
└── Vision — VNRecognizeTextRequest
    Fast, structured, works offline, returns precise bounding boxes

Are you detecting faces or objects in an image?
└── Vision — VNDetectFaceRectanglesRequest, VNRecognizeAnimalsRequest
    Efficient, low latency, designed for real-time camera use

Are you separating a subject from background?
└── Vision — VNGenerateForegroundInstanceMaskRequest (iOS 17+)

Are you understanding MEANING of text, summarizing, or generating natural language?
└── Foundation Models (iOS 26+) — LanguageModelSession
    On-device LLM, handles nuance, context, and generation
    Requires: @available(iOS 26, *) + SystemLanguageModel.default.isAvailable

Are you classifying or labeling image content?
├── Quick taxonomy → Vision + CoreML with pre-trained model
└── Complex natural language description → Foundation Models with image input (iOS 26+)

RULE OF THUMB:
- Structured extraction from images = Vision
- Language understanding, generation, summarization = Foundation Models (iOS 26+)
- Need to run on iOS 17-25? = Vision or CoreML (no Foundation Models available)
```

---

## 10. @Environment Injection vs Init Parameter Passing

**Question:** How should I pass a dependency to a view?

```
Is this dependency used by MANY views throughout the app hierarchy?
├── Yes → @Environment injection
│   // Define key:
│   private struct AnalyticsKey: EnvironmentKey {
│       static let defaultValue = AnalyticsService.shared
│   }
│   extension EnvironmentValues {
│       var analytics: AnalyticsService {
│           get { self[AnalyticsKey.self] }
│           set { self[AnalyticsKey.self] = newValue }
│       }
│   }
│   // Inject at root:
│   ContentView().environment(\.analytics, AnalyticsService())
│   // Use anywhere in hierarchy:
│   @Environment(\.analytics) private var analytics
│
└── Is this a focused dependency for a specific view or small set of views?
    └── Yes → Init parameter passing (explicit dependency)
        struct ProfileView: View {
            let profileService: ProfileService  // Explicit, testable
            let user: User
        }
        // Call site:
        ProfileView(profileService: profileService, user: currentUser)
        
        Use init parameters for:
        - Small, focused dependencies
        - Making dependencies visible and testable
        - Avoiding hidden "action at a distance" bugs
        - SwiftData @Model objects passed between views
```

**Rule:** @Environment for cross-cutting concerns (analytics, theming, feature flags, SwiftData ModelContext). Init parameters for focused, explicit dependencies that make the view's contract clear.

**SwiftData note:** `.modelContext` is already provided via @Environment — never pass ModelContext through init parameters.
