# iOS SwiftUI Core — Anti-Patterns

These are the most common mistakes in SwiftUI development. Each has a concrete WRONG and RIGHT example.

---

## 1. @State for Values Passed from Parent

**Problem:** @State captures the initial value once and becomes independent of the parent. Changes to the parent's value are silently ignored.

```swift
// WRONG: @State on a passed value — never syncs with parent
struct UserBadge: View {
    @State var username: String  // Passed from parent but owned locally

    var body: some View { Text(username) }
}

// Parent changes username — UserBadge still shows old value:
@State private var username = "Alice"
UserBadge(username: username)  // Changes to username are IGNORED
```

```swift
// RIGHT: let for read-only, @Binding for mutable
struct UserBadge: View {
    let username: String  // Read-only: just a stored property

    var body: some View { Text(username) }
}

struct EditableField: View {
    @Binding var text: String  // Mutable: two-way binding to parent

    var body: some View { TextField("Name", text: $text) }
}
```

---

## 2. NavigationView

**Problem:** NavigationView is deprecated since iOS 16. It has broken behavior with multiple columns on iPad and doesn't support the modern NavigationPath API.

```swift
// WRONG: NavigationView is deprecated
NavigationView {
    List {
        NavigationLink(destination: DetailView()) {
            Text("Item")
        }
    }
    .navigationTitle("Home")
}
```

```swift
// RIGHT: NavigationStack with value-based navigation
NavigationStack {
    List(items) { item in
        NavigationLink(value: item) { ItemRow(item: item) }
    }
    .navigationTitle("Home")
    .navigationDestination(for: Item.self) { item in
        ItemDetailView(item: item)
    }
}

// With programmatic navigation:
@State private var path = NavigationPath()

NavigationStack(path: $path) {
    // ...
}
// Navigate: path.append(item)
// Pop to root: path = NavigationPath()
```

---

## 3. Inline NavigationLink(destination:)

**Problem:** Inline destination closures tightly couple navigation logic to list rows, making deep-linking and programmatic navigation impossible.

```swift
// WRONG: Inline destination ties navigation to view structure
List(items) { item in
    NavigationLink(destination: ItemDetailView(item: item)) {
        ItemRow(item: item)
    }
}
```

```swift
// RIGHT: Value-based navigation with .navigationDestination
List(items) { item in
    NavigationLink(value: item) {
        ItemRow(item: item)
    }
}
.navigationDestination(for: Item.self) { item in
    ItemDetailView(item: item)
}

// Now you can also navigate programmatically:
path.append(targetItem)
```

---

## 4. .cornerRadius()

**Problem:** .cornerRadius() is deprecated and behaves differently from .clipShape() in some edge cases, particularly with anti-aliasing and shadows.

```swift
// WRONG: Deprecated API
view
    .background(Color.blue)
    .cornerRadius(12)
```

```swift
// RIGHT: clipShape with rect
view
    .background(.blue)
    .clipShape(.rect(cornerRadius: 12))

// Or with RoundedRectangle for more control:
view
    .background(.blue)
    .clipShape(RoundedRectangle(cornerRadius: 12, style: .continuous))
```

---

## 5. .foregroundColor()

**Problem:** .foregroundColor() is deprecated in iOS 17+. .foregroundStyle() supports more rendering options and aligns with modern SwiftUI conventions.

```swift
// WRONG: Deprecated
Text("Hello").foregroundColor(.blue)
Image(systemName: "star").foregroundColor(.yellow)
```

```swift
// RIGHT: foregroundStyle — also supports gradients, materials, and hierarchical
Text("Hello").foregroundStyle(.blue)
Text("Gradient Text").foregroundStyle(.blue.gradient)
Text("Secondary").foregroundStyle(.secondary)  // Semantic style
Image(systemName: "star").foregroundStyle(.yellow)

// Multi-layer SF Symbols:
Image(systemName: "cloud.sun.rain")
    .foregroundStyle(.gray, .yellow, .blue)
```

---

## 6. .accentColor()

**Problem:** .accentColor() is deprecated since iOS 15. .tint() is the modern equivalent and applies more consistently across system controls.

```swift
// WRONG: Deprecated
Button("Tap me").accentColor(.purple)
view.accentColor(.brand)
```

```swift
// RIGHT: tint
Button("Tap me").tint(.purple)
view.tint(.brand)

// Set app-wide tint:
WindowGroup { ContentView() }.tint(.brand)
```

---

## 7. ForEach(items.indices)

**Problem:** Using array indices as identity means SwiftUI thinks "item at position 0" is always the same item, regardless of content. This breaks animations, causes wrong rows to update, and resets state in rows.

```swift
// WRONG: Index-based identity — breaks animations and state
ForEach(items.indices, id: \.self) { index in
    ItemRow(item: items[index])
}

// This is also wrong for the same reason:
ForEach(0..<items.count, id: \.self) { index in
    ItemRow(item: items[index])
}
```

```swift
// RIGHT: Use stable item identity
// If Item conforms to Identifiable:
ForEach(items) { item in
    ItemRow(item: item)
}

// Or with explicit ID key path:
ForEach(items, id: \.id) { item in
    ItemRow(item: item)
}

// Make your model Identifiable:
struct Item: Identifiable {
    let id = UUID()
    var name: String
}
```

---

## 8. .padding() and .background() on Sheet Root

**Problem:** Adding padding or background to the sheet's root view creates a "card inside a card" visual artifact — the sheet already has its own rounded card presentation. The background appears as a separate inner rectangle.

```swift
// WRONG: Modifiers on sheet root create visual artifact
.sheet(isPresented: $show) {
    DetailView()
        .padding()             // Creates floating card appearance
        .background(.red)      // Creates inner colored rectangle
}
```

```swift
// RIGHT: Apply modifiers inside the sheet content, not on root
.sheet(isPresented: $show) {
    ScrollView {
        DetailView()
            .padding()  // Padding is inside the scroll content
    }
    // Sheet-level modifiers (detents, interaction) go here:
    .presentationDetents([.medium, .large])
    .presentationContentInteraction(.scrolls)
}

// If you need a background:
.sheet(isPresented: $show) {
    ZStack {
        Color.red.ignoresSafeArea()  // Background fills the whole sheet properly
        DetailView().padding()
    }
}
```

---

## 9. Heavy Computation in View Body

**Problem:** view body runs on every render — triggered by any state change in the view. Sorting, filtering, or parsing done in body wastes CPU on renders caused by unrelated changes (like an unrelated toggle changing).

```swift
// WRONG: Expensive work in body runs on every render
struct ItemListView: View {
    var items: [Item]

    var body: some View {
        let sorted = items.sorted { $0.name < $1.name }  // Runs every render
        let filtered = sorted.filter { $0.isActive }      // Runs every render
        let grouped = Dictionary(grouping: filtered, by: \.category)  // Runs every render

        List(sorted) { item in ItemRow(item: item) }
    }
}
```

```swift
// RIGHT: Compute in .task and cache in @State
struct ItemListView: View {
    var items: [Item]
    @State private var displayItems: [Item] = []

    var body: some View {
        List(displayItems) { item in ItemRow(item: item) }
            .task(id: items) {
                // Runs only when items changes, not every render
                displayItems = items
                    .filter { $0.isActive }
                    .sorted { $0.name < $1.name }
            }
    }
}

// Or move to @Observable ViewModel:
@Observable class ItemViewModel {
    var rawItems: [Item] = []

    var displayItems: [Item] {
        rawItems.filter { $0.isActive }.sorted { $0.name < $1.name }
    }
}
```

---

## 10. ObservableObject / @StateObject / @ObservedObject

**Problem:** These are the old reactive state pattern from iOS 13-16. @Observable (iOS 17+) is more efficient — it tracks only the specific properties a view reads, not the entire object.

```swift
// WRONG: Old ObservableObject pattern — entire object publishes changes
class ViewModel: ObservableObject {
    @Published var items: [Item] = []       // Any change to ANY @Published
    @Published var isLoading = false         // property re-renders ALL views
    @Published var selectedTab = 0           // that observe this object
}

struct ContentView: View {
    @StateObject private var vm = ViewModel()  // Old
    var body: some View { ItemList(vm: vm) }
}

struct ItemList: View {
    @ObservedObject var vm: ViewModel  // Old — re-renders when ANY @Published changes
    var body: some View { List(vm.items) { item in ... } }
}
```

```swift
// RIGHT: @Observable with @State — renders only when accessed property changes
@Observable
class ViewModel {
    var items: [Item] = []      // No @Published needed
    var isLoading = false
    var selectedTab = 0
}

struct ContentView: View {
    @State private var vm = ViewModel()  // @State, not @StateObject
    var body: some View { ItemList(vm: vm) }
}

struct ItemList: View {
    var vm: ViewModel  // No wrapper needed — @Observable tracks access
    // This view ONLY re-renders when vm.items changes, not isLoading or selectedTab
    var body: some View { List(vm.items) { item in ... } }
}
```

---

## 11. Single-Param .onChange Closure

**Problem:** The single-parameter .onChange(of: value) { newValue in } closure is deprecated in iOS 17. It also had subtle bugs in closures that captured multiple state values simultaneously.

```swift
// WRONG: Deprecated single-param form
.onChange(of: searchText) { newValue in
    performSearch(newValue)
}

.onChange(of: selectedFilter) { newFilter in
    applyFilter(newFilter)
}
```

```swift
// RIGHT: Two-param form with oldValue and newValue
.onChange(of: searchText) { oldValue, newValue in
    performSearch(newValue)
}

// If you only need to run a side effect without reading the value:
.onChange(of: trigger) {
    refreshData()
}

// If you need to compare:
.onChange(of: items) { oldItems, newItems in
    let added = newItems.filter { !oldItems.contains($0) }
    handleNewItems(added)
}
```

---

## 12. Missing .allowsHitTesting(false) on Fill Images

**Problem:** A fill-mode image inside an overlay extends beyond its container via clipping, but before clipping is applied the image's hit-testing area covers a larger region, blocking taps on any interactive elements placed on top of or near the image.

```swift
// WRONG: Fill image blocks taps on the favorite button
struct ItemCard: View {
    var body: some View {
        Color.gray
            .frame(height: 150)
            .overlay {
                AsyncImage(url: imageURL) { phase in
                    if let image = phase.image {
                        image
                            .resizable()
                            .aspectRatio(contentMode: .fill)
                        // Missing .allowsHitTesting(false) — image intercepts taps
                    }
                }
            }
            .clipShape(.rect(cornerRadius: 12))
            .overlay(alignment: .topTrailing) {
                FavoriteButton()  // NEVER RECEIVES TAPS — image blocks them
                    .padding(8)
            }
    }
}
```

```swift
// RIGHT: Disable hit testing on the fill image
struct ItemCard: View {
    var body: some View {
        Color(.secondarySystemBackground)
            .frame(height: 150)
            .overlay {
                AsyncImage(url: imageURL) { phase in
                    if let image = phase.image {
                        image
                            .resizable()
                            .aspectRatio(contentMode: .fill)
                            .allowsHitTesting(false)  // Image passes all taps through
                    }
                }
            }
            .clipShape(.rect(cornerRadius: 12))
            .overlay(alignment: .topTrailing) {
                FavoriteButton()  // Now receives taps correctly
                    .padding(8)
            }
    }
}
```

---

## 13. Hardcoding Font Sizes

**Problem:** Hardcoded point sizes disable Dynamic Type — users who have set larger text sizes in Accessibility settings will see text that doesn't scale. This violates HIG and fails accessibility requirements.

```swift
// WRONG: Hardcoded sizes break Dynamic Type
Text("Title")
    .font(.system(size: 34, weight: .bold))

Text("Body text")
    .font(.system(size: 17))

Text("Caption")
    .font(.system(size: 11))
```

```swift
// RIGHT: Use text style constants — they scale automatically
Text("Title")
    .font(.largeTitle)  // 34pt baseline, scales up

Text("Body text")
    .font(.body)  // 17pt baseline, scales up

Text("Caption")
    .font(.caption)  // 12pt baseline, scales up

// Custom design with Dynamic Type:
Text("Playful Headline")
    .font(.system(.headline, design: .rounded))

// If you truly need a specific size, at least allow scaling:
Text("Custom")
    .font(.system(size: 17))
    .dynamicTypeSize(.small ... .accessibility3)  // Still allows some scaling
```

---

## 14. Missing @available for iOS 26+ APIs

**Problem:** Liquid Glass, Foundation Models, and other iOS 26+ APIs are not available on iOS 25 and earlier. Using them without @available guards causes compile errors or crashes at runtime.

```swift
// WRONG: Using iOS 26+ API without availability check
struct PlayButton: View {
    var body: some View {
        Button(action: play) {
            Image(systemName: "play.fill")
        }
        .glassEffect(in: .circle)  // Compile error on older targets
    }
}

// WRONG: Foundation Models without double check
func generateSummary() async throws -> String {
    let session = LanguageModelSession()  // Crash on iOS 25 or device without model
    return try await session.respond(to: prompt).content
}
```

```swift
// RIGHT: Guard with if #available
struct PlayButton: View {
    var body: some View {
        Group {
            if #available(iOS 26, *) {
                Button(action: play) {
                    Image(systemName: "play.fill")
                }
                .glassEffect(in: .circle)
            } else {
                Button(action: play) {
                    Image(systemName: "play.fill")
                        .frame(width: 44, height: 44)
                }
                .background(.regularMaterial, in: .circle)
            }
        }
    }
}

// RIGHT: Foundation Models needs BOTH @available AND runtime check
@available(iOS 26, *)
func generateSummary() async throws -> String {
    guard SystemLanguageModel.default.isAvailable else {
        throw GenerationError.modelUnavailable
    }
    let session = LanguageModelSession()
    return try await session.respond(to: prompt).content
}
```

---

## 15. SwiftData @Model on Struct

**Problem:** SwiftData models are reference types managed by the persistence framework. The @Model macro requires class semantics. Using @Model on a struct causes a compile error.

```swift
// WRONG: @Model requires class, not struct
@Model
struct Item {           // Compile error: @Model cannot be applied to struct
    var name: String
    var timestamp: Date
}
```

```swift
// RIGHT: @Model on class
@Model
class Item {
    var name: String
    var timestamp: Date
    var isCompleted: Bool

    // SwiftData requires explicit init
    init(name: String) {
        self.name = name
        self.timestamp = Date()
        self.isCompleted = false
    }
}

// Use in View:
@Query(sort: \Item.timestamp, order: .reverse) private var items: [Item]
```

---

## 16. .if() View Extension

**Problem:** Custom `.if()` view extensions conditionally apply modifiers by branching the view type. This changes structural identity — SwiftUI sees a completely different view between branches, destroying all animation state and resetting any `@State` inside the view tree.

```swift
// Common .if() extension that seems convenient but is dangerous:
extension View {
    @ViewBuilder func `if`<T: View>(_ condition: Bool, transform: (Self) -> T) -> some View {
        if condition { transform(self) } else { self }
    }
}

// WRONG: .if() breaks animations and loses @State
struct CardView: View {
    var isHighlighted: Bool

    var body: some View {
        Text("Item")
            .if(isHighlighted) { $0.background(.yellow).scaleEffect(1.05) }
            // When isHighlighted toggles, SwiftUI recreates the entire subtree
            // Any child @State resets, animations pop instead of interpolating
    }
}
```

```swift
// RIGHT: Apply modifiers unconditionally, use ternary for values
struct CardView: View {
    var isHighlighted: Bool

    var body: some View {
        Text("Item")
            .background(isHighlighted ? Color.yellow : Color.clear)
            .scaleEffect(isHighlighted ? 1.05 : 1.0)
            .animation(.spring(), value: isHighlighted)
            // SwiftUI sees one view that changes properties — animates smoothly
    }
}

// RIGHT: For optional modifiers that truly need a different view type, use Group:
Group {
    if isHighlighted {
        Text("Item").bold()
    } else {
        Text("Item")
    }
}
// But only when you accept the animation tradeoff (prefer ternary approach above)
```

---

## 17. .animation() Without a Value

**Problem:** `.animation(_:)` without a `value:` parameter triggers on ANY state change in the view, not just the intended one. This causes unrelated views to animate unexpectedly and makes animations non-deterministic.

```swift
// WRONG: Animates on ANY state change — not just isExpanded
struct ExpandableCard: View {
    @State private var isExpanded = false
    @State private var title = "Item"

    var body: some View {
        VStack {
            Text(title)
            if isExpanded {
                Text("Extra content")
            }
        }
        .animation(.easeInOut)  // Triggers on title changes too — unintended
    }
}
```

```swift
// RIGHT: Tie animation to a specific value
struct ExpandableCard: View {
    @State private var isExpanded = false
    @State private var title = "Item"

    var body: some View {
        VStack {
            Text(title)
            if isExpanded {
                Text("Extra content")
            }
        }
        .animation(.easeInOut, value: isExpanded)  // Only runs when isExpanded changes
    }
}

// RIGHT: withAnimation for imperative state changes
Button("Toggle") {
    withAnimation(.spring()) {
        isExpanded.toggle()
    }
}
```

---

## 18. ContentUnavailableView Inside List

**Problem:** Placing `ContentUnavailableView` as a child inside a `List` or `ForEach` instead of as an `.overlay` breaks its vertical centering. Inside a List, the view is placed at the top of the scroll area — it doesn't visually fill and center within the visible viewport.

```swift
// WRONG: Inside List — ContentUnavailableView renders at top, not centered
struct ItemListView: View {
    var items: [Item]

    var body: some View {
        List {
            if items.isEmpty {
                ContentUnavailableView(
                    "No Items",
                    systemImage: "tray"
                )
                // Renders at the top of the list, NOT centered in the viewport
            }
            ForEach(items) { item in ItemRow(item: item) }
        }
    }
}
```

```swift
// RIGHT: As .overlay on the List — fills the viewport and centers correctly
struct ItemListView: View {
    var items: [Item]

    var body: some View {
        List {
            ForEach(items) { item in ItemRow(item: item) }
        }
        .overlay {
            if items.isEmpty {
                ContentUnavailableView(
                    "No Items",
                    systemImage: "tray",
                    description: Text("Add items to see them here.")
                )
            }
        }
    }
}

// Also works with search — use the built-in search variant:
ContentUnavailableView.search(text: searchText)
```
