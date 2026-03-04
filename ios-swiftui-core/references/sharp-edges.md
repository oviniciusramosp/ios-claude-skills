# iOS SwiftUI Core — Sharp Edges (Deep Dive)

Detailed explanations of the trickiest gotchas in iOS SwiftUI development. These are the bugs that consume hours of debugging time. Read them before you hit them.

---

## 1. The Sheet Scroll Trap

You've built a beautiful sheet with multiple detents — say `.medium` and `.large`. Inside, a ScrollView full of content. You run the app, drag the sheet up to `.medium`, and then try to scroll the content. The sheet resizes to `.large` instead. You add more items. Same problem — you cannot scroll at all when the sheet is at `.medium`.

**Why it happens:** When a sheet has multiple detents, every swipe gesture on the sheet content is ambiguous. Is the user trying to resize the sheet to the next detent, or scroll the content? SwiftUI has to pick one. By default, it chooses resize.

**The fix:** `.presentationContentInteraction(.scrolls)` resolves this ambiguity by telling SwiftUI that swipe gestures inside the scroll area should scroll the content, and sheet resizing should only happen via the drag indicator at the top.

```swift
.sheet(isPresented: $showSheet) {
    NavigationStack {
        ScrollView {
            content
        }
    }
    .presentationDetents([.medium, .large])
    .presentationContentInteraction(.scrolls)  // THE FIX
    .presentationDragIndicator(.visible)        // Always show indicator for resize
}
```

**Rule of thumb:** Any sheet with both multiple detents AND a ScrollView almost certainly needs `.presentationContentInteraction(.scrolls)`. The only exception is a sheet where you intentionally want swipe to resize (like a confirmation bottom sheet with minimal content that doesn't scroll).

**The `.visible` drag indicator:** Without `.presentationDragIndicator(.visible)`, users have no affordance to resize the sheet once you've redirected swipe gestures to the scroll view. Always show it when using `.presentationContentInteraction(.scrolls)`.

---

## 2. Why Modifier Order Matters

SwiftUI modifiers don't configure a view — they wrap it. Each modifier returns a new view that contains the previous one. Understanding this model explains almost every modifier order puzzle.

```swift
Text("Hello")
    .background(.red)   // Returns RedBgView(content: Text("Hello"))
    .padding()          // Returns PaddedView(content: RedBgView(...))
    .border(.blue)      // Returns BorderedView(content: PaddedView(...))
```

The rendering happens from outside in. The border wraps the padded view. The padding wraps the red background. The red background wraps the text.

**The classic trap:**

```swift
// The background only covers the text width, not the full row:
Text("Title")
    .background(.blue)          // Applied to text's natural size
    .frame(maxWidth: .infinity) // Frame expands, but background was already applied

// The background fills the full frame:
Text("Title")
    .frame(maxWidth: .infinity) // Frame expands first
    .background(.blue)          // Now applied to the expanded frame
```

This isn't a quirk — it's the system working exactly as designed. The mental model: each modifier creates a wrapper. The wrapper's size is determined by its content plus any layout changes it applies. `.background()` creates a background that's sized to its immediate content at that point in the chain.

**Practical rule:**
1. Layout modifiers first: `.frame()`, `.padding()`, `.fixedSize()`
2. Styling modifiers second: `.background()`, `.clipShape()`, `.border()`
3. Interaction modifiers last: `.onTapGesture()`, `.gesture()`, `.disabled()`

---

## 3. The @Observable iOS Version Cliff

`@Observable` was introduced in iOS 17 as part of the Observation framework. It uses a macro that generates tracking code. On iOS 16, that framework doesn't exist.

**What breaks:** If your minimum deployment target is iOS 16 or lower and you use `@Observable`, one of two things happens:
1. You get a compile error mentioning the Observation framework
2. (More dangerous) The app deploys but crashes at runtime on iOS 16 devices when the class is instantiated

**The diagnostic:** Go to `Build Settings` → `iOS Deployment Target`. If it's 16.x or lower, you cannot use `@Observable` without a guard.

**Options in order of preference:**

Option 1 — Raise minimum deployment target to iOS 17:
```
Build Settings → iOS Deployment Target → 17.0
```
This is the cleanest solution if your market allows dropping iOS 16.

Option 2 — Conditional compilation:
```swift
#if canImport(Observation)
@Observable
class ViewModel {
    var items: [Item] = []
}
#else
class ViewModel: ObservableObject {
    @Published var items: [Item] = []
}
#endif
```

Option 3 — `#available` in view:
```swift
struct ContentView: View {
    // Wrap the view model instantiation
    @State private var vm = ViewModel()
    // And ensure ViewModel doesn't use @Observable if on iOS 16
}
```

**The real answer:** By 2026, iOS 16 market share is negligible. Set minimum deployment target to iOS 17 and use `@Observable` freely.

---

## 4. matchedGeometryEffect Gotchas

`matchedGeometryEffect` is powerful but brittle. Understanding its requirements prevents hours of debugging.

**Gotcha 1: Both views must be in the view tree simultaneously during the transition.**

The effect works by reading the frame of the "source" view and morphing the "destination" view from that frame. If the source is removed before the animation completes, there's nothing to read. The classic mistake:

```swift
// BROKEN: if/else removes the source view before animation ends
if !showDetail {
    ThumbnailView().matchedGeometryEffect(id: "photo", in: ns)
} else {
    FullView().matchedGeometryEffect(id: "photo", in: ns)
}
```

```swift
// CORRECT: Both views exist during transition
ZStack {
    if !showDetail {
        ThumbnailView().matchedGeometryEffect(id: "photo", in: ns)
    }
    if showDetail {
        FullView().matchedGeometryEffect(id: "photo", in: ns)
    }
}
```

**Gotcha 2: The @Namespace must be in the same view scope as both effect sites.**

The namespace is a local token. If source and destination views are in completely different view hierarchy branches that don't share a common ancestor where the namespace is defined, the effect won't connect them.

```swift
// BROKEN: Namespace in different views
struct SourceView: View {
    @Namespace private var ns  // Different namespace than DestView
    var body: some View {
        image.matchedGeometryEffect(id: "x", in: ns)
    }
}

// CORRECT: Namespace flows from parent to both children
struct ParentView: View {
    @Namespace private var ns  // Single namespace

    var body: some View {
        SourceView(namespace: ns)
        DestinationView(namespace: ns)
    }
}
```

**Gotcha 3: Animation timing must be consistent.**

Both the insertion and removal of views should happen within the same `withAnimation` block:

```swift
// Both transition together:
withAnimation(.spring(response: 0.4, dampingFraction: 0.8)) {
    showDetail.toggle()
}
```

**Gotcha 4: IDs must be unique per namespace.**

If you have multiple items in a list and apply `matchedGeometryEffect` to each, every item must have a unique `id`. Using the item's own `id` works well:

```swift
ForEach(items) { item in
    ItemCard(item: item)
        .matchedGeometryEffect(id: item.id, in: namespace)
}
```

---

## 5. LazyVStack State Loss

`LazyVStack` and `LazyHStack` only keep visible views alive. When you scroll an item off-screen, its view is deallocated. When you scroll back, it's recreated from scratch.

**What this means:** Any `@State` in a row view will be reset when the row scrolls off screen and back on. This catches developers by surprise.

```swift
// CounterRow loses its count when scrolled off-screen:
struct CounterRow: View {
    let item: Item
    @State private var tapCount = 0  // RESET to 0 when row comes back into view

    var body: some View {
        HStack {
            Text(item.name)
            Button("Tapped \(tapCount)") { tapCount += 1 }
        }
    }
}
```

**Solutions:**

Option 1 — Move state to the model:
```swift
@Observable class ItemViewModel {
    var items: [Item] = []
    var tapCounts: [UUID: Int] = [:]  // Persists across scroll
}
```

Option 2 — Use SwiftData for persistent state.

Option 3 — If state is truly transient (like a expand/collapse in a row), accept the reset as correct behavior — when an item scrolls off screen, collapsing it is often the right UX.

**Regular VStack** keeps all views alive regardless of visibility — use it when you need to preserve row state for small lists (< 50 items).

---

## 6. WeatherKit Hidden Setup

This is the most common cause of WeatherKit bugs. The code looks correct. The framework is imported. But every call throws an error like:

```
The operation couldn't be completed. (com.apple.weatherkit.client.error error 1.)
```

**Why:** WeatherKit is a paid developer service that requires explicit activation per App ID. `import WeatherKit` just links the framework. The actual service authorization happens server-side via your developer account.

**The two-step setup that most people miss:**

Step 1 — In Xcode:
```
Target → Signing & Capabilities → + (add capability) → WeatherKit
```
This adds `com.apple.developer.weatherkit = true` to your entitlements.

Step 2 — In developer.apple.com (the step everyone forgets):
```
Certificates, Identifiers & Profiles → Identifiers → [Your App ID] → 
Edit → WeatherKit → Enable → Save
```

Then regenerate your provisioning profile. If you skip Step 2, Step 1 alone does nothing.

**Contrast with CoreLocation:** CoreLocation only needs `import CoreLocation` + an Info.plist key. No portal activation. WeatherKit's extra step exists because it's a data service that Apple tracks usage of (free tier: 500K calls/month, paid above that).

**Simulator note:** WeatherKit works in the simulator after proper setup, but you'll need a real device for some debugging since the simulator uses fixed location coordinates.

---

## 7. The contentMargins vs Padding Difference

When building a horizontal scroll view with cards, the natural instinct is to add `.padding(.horizontal)` to give breathing room at the edges. But this creates a clipping problem.

**The trap:**

```swift
ScrollView(.horizontal) {
    HStack(spacing: 16) {
        ForEach(cards) { card in
            CardView(card: card)
        }
    }
    .padding(.horizontal, 16)  // WRONG: clips cards at edges
}
```

What happens: `.padding(.horizontal, 16)` shrinks the HStack's content by 16pt on each side within the ScrollView's clipping frame. When the first card is at the "edge" of its scroll position, it's actually 16pt inside the ScrollView's visible area. But the card extends beyond where the padding ends, and the ScrollView clips it.

**The fix:**

```swift
ScrollView(.horizontal) {
    HStack(spacing: 16) {
        ForEach(cards) { card in
            CardView(card: card)
        }
    }
}
.contentMargins(.horizontal, 16, for: .scrollContent)
```

`.contentMargins()` sets the inset on the scroll region itself. The first and last cards can scroll up to the edge of the viewport with the 16pt inset as breathing room. Crucially, the ScrollView's clipping frame also respects the inset, so cards aren't clipped.

**Visual difference:**
- `.padding()` on content: cards clip at the viewport edge
- `.contentMargins()` on scroll view: cards get full inset breathing room, no clipping

---

## 8. Foundation Models Double Gate

Foundation Models has two independent requirements that must both be satisfied. This catches developers who only check one.

**Gate 1 — Compile-time: `@available(iOS 26.0, *)`**

Foundation Models doesn't exist on iOS 25 and earlier. The compiler enforces this with an availability check. If your minimum deployment target is lower than iOS 26, you'll get a compile error without this gate.

**Gate 2 — Runtime: `SystemLanguageModel.default.isAvailable`**

Even on iOS 26+ devices, the on-device language model may not be available because:
- The model hasn't been downloaded yet (large models download in the background)
- The device doesn't have sufficient hardware to run the model
- Low storage prevents the model from being stored
- Parental controls or MDM policy restricts AI features

If you call `LanguageModelSession()` on an iOS 26+ device where the model isn't available, the session will throw or behave unexpectedly.

**The complete guard:**

```swift
@available(iOS 26.0, *)
func performAITask() async throws -> String {
    // Gate 1: @available(iOS 26.0, *) on the function handles compile-time

    // Gate 2: Runtime check for model availability
    guard SystemLanguageModel.default.isAvailable else {
        // Show fallback UI, use a different approach, or display an informational message
        throw FoundationModelError.modelUnavailable
    }

    let session = LanguageModelSession()
    return try await session.respond(to: prompt).content
}

// In the view:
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

## 9. The Body Purity Rule

SwiftUI's view rendering model expects `body` to be a pure function — given the same state, it should return the same view structure. Breaking this rule in specific ways causes catastrophic bugs.

**Violation 1: Async calls directly in body**

```swift
// CATASTROPHIC: Triggers infinite render loop
var body: some View {
    let result = try? await fetchData()  // Swift won't allow this directly
    // But calling a synchronous function that internally dispatches async work
    // can cause similar infinite loop patterns
}
```

Swift's type system prevents direct async calls in body, but side effects via closures or ObservableObject publishers can still cause loops.

**Violation 2: Side effects in body**

```swift
// BAD: Fires analytics on every render — could be many times per second
var body: some View {
    analytics.track("view_rendered")  // Called every render, not just first appear
    return ContentView()
}
```

Use `.onAppear { }` or `.task { }` for side effects that should trigger on view lifecycle events.

**Violation 3: Non-deterministic body**

```swift
// BAD: Returns different structure on different calls
var body: some View {
    if arc4random() % 2 == 0 {  // Random — SwiftUI can't reconcile
        ViewA()
    } else {
        ViewB()
    }
}
```

SwiftUI uses the view tree structure to determine what changed. If the structure itself varies non-deterministically, view updates break.

**The rule:** body should be a pure transformation from state to view structure. All side effects belong in `.task { }`, `.onAppear { }`, `.onChange { }`, or view model methods.

---

## 10. ForEach Identity Stability

When you use `ForEach`, SwiftUI builds a mapping from each item's identity to its view. This mapping is used to:
- Animate insertions and deletions correctly
- Preserve @State within rows as the data changes
- Efficiently diff the view tree (only re-render changed rows)

**What happens with unstable identity:**

```swift
// Index-based identity — positions 0, 1, 2, 3...
ForEach(items.indices, id: \.self) { index in
    ItemRow(item: items[index])
}
```

If you delete `items[1]`, items at positions 2, 3, 4... shift down to 1, 2, 3. SwiftUI now thinks:
- Position 0: same item (no change)
- Position 1: different item (was position 2's item) — updates with animation AS IF position 1 changed
- Position 2: different item — animates change
- Position 3: item at this position was removed — animates removal at the end

The result: the wrong item appears to animate for deletion, and all subsequent items appear to "shift" with a content-change animation rather than a position-shift animation.

**With stable identity:**

```swift
// Item ID-based identity — stable UUID or ID
ForEach(items) { item in  // items: [Item], Item: Identifiable
    ItemRow(item: item)
}
```

If you delete the item with `id: "abc-123"`, SwiftUI:
- Sees "abc-123" is no longer in the array
- Animates exactly that row's removal (slide out, fade)
- All other rows maintain their identity, only their position changes (slide animation)

**When ID changes cause state reset:**

If you change an item's `id` (e.g., by replacing it with a new object that has a new UUID), SwiftUI treats it as a remove + insert, resetting any `@State` in the row view. This is sometimes desirable, sometimes a bug. Make sure model updates preserve existing IDs when the object is semantically the same item.

**Best practice:** Use stable, meaningful IDs. For database-backed models, use the database primary key. For in-memory models, assign a UUID at creation and never change it.
