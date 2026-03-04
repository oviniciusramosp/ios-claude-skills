# Swift Concurrency Reference

Swift concurrency patterns for iOS 17+ SwiftUI apps — `@MainActor`, `nonisolated`, `async let`, structured and unstructured tasks.

---

## @MainActor ViewModel

All UI-touching view models must be `@MainActor` to prevent data races on the main thread.

```swift
@MainActor
@Observable
class FeedViewModel {
    var posts: [Post] = []
    var isLoading = false
    var error: Error?

    func load() async {
        guard !isLoading else { return }
        isLoading = true
        error = nil
        do {
            posts = try await PostService.fetchAll()
        } catch {
            self.error = error
        }
        isLoading = false
    }

    func refresh() async {
        posts = []
        await load()
    }
}
```

**Why `@MainActor`:** SwiftUI views read `@Observable` properties on the main thread. If you update them off the main actor, you get data races. `@MainActor` makes the class's storage and all its methods run on the main thread by default.

---

## nonisolated for Delegate Methods

Delegate callbacks from system frameworks (CLLocationManager, AVCaptureSession, etc.) arrive on private threads, not the main actor. Marking them `nonisolated` satisfies the compiler and allows the "bounce" pattern:

```swift
class LocationService: NSObject, CLLocationManagerDelegate {
    // @Observable implies @MainActor for all stored properties
    var currentLocation: CLLocation?

    // Delegate called on CLLocationManager's private thread
    nonisolated func locationManager(
        _ manager: CLLocationManager,
        didUpdateLocations locations: [CLLocation]
    ) {
        guard let location = locations.last else { return }
        // Bounce to main actor to update @Observable property:
        Task { @MainActor in
            self.currentLocation = location
        }
    }

    nonisolated func locationManagerDidChangeAuthorization(_ manager: CLLocationManager) {
        Task { @MainActor in
            self.authorizationStatus = manager.authorizationStatus
        }
    }
}
```

**The pattern:** `nonisolated` on the delegate method, `Task { @MainActor in }` inside to jump back to the main actor for state updates.

---

## Parallel Async Fetches with async let

```swift
func loadDashboard() async throws {
    // Sequential — SLOW: each awaits the previous
    // let user = try await fetchUser()
    // let posts = try await fetchPosts()
    // let notifications = try await fetchNotifications()

    // Parallel — FAST: all start simultaneously
    async let user = fetchUser()
    async let posts = fetchPosts()
    async let notifications = fetchNotifications()

    // All three network calls are in flight. This line awaits all of them:
    let (u, p, n) = try await (user, posts, notifications)

    self.user = u
    self.posts = p
    self.notificationCount = n.count
}
```

**Rule:** If two or more async operations don't depend on each other's results, use `async let` to run them in parallel.

---

## Task.detached for Heavy Background Work

```swift
func processImages(_ images: [UIImage]) async -> [ProcessedImage] {
    // Task.detached runs on a background thread, off the main actor
    await Task.detached(priority: .background) {
        return images.map { image in
            applyFilters(to: image)  // CPU-intensive work, off main thread
        }
    }.value
}
```

**When to use:**
- CPU-intensive work (image processing, JSON parsing, cryptography)
- Work that should not inherit the main actor's isolation
- Background priority work that shouldn't block the UI

**Do not use for:** network calls — those are already async and don't block threads.

---

## .task Modifier vs .onAppear

Always prefer `.task` over `.onAppear + Task` for async view work.

```swift
// PREFER: .task — auto-cancels when view disappears
struct PostListView: View {
    @State private var viewModel = PostViewModel()

    var body: some View {
        List(viewModel.posts) { post in PostRow(post: post) }
            .task {
                await viewModel.load()
            }
            // Re-runs automatically when selectedCategory changes:
            .task(id: selectedCategory) {
                await viewModel.loadCategory(selectedCategory)
            }
    }
}

// AVOID: .onAppear for async work — task leaks if view disappears mid-flight
.onAppear {
    Task {
        await viewModel.load()  // No automatic cancellation
    }
}
```

**Exception:** If work genuinely needs to survive view disappearance (e.g., saving user data), use a service object's background `Task`, not a view modifier.

---

## Task Cancellation

```swift
// Manual cancellation with handle:
let handle = Task {
    try await longRunningWork()
}
// Later:
handle.cancel()

// Check cancellation inside a task:
func processItems(_ items: [Item]) async throws {
    for item in items {
        try Task.checkCancellation()  // Throws CancellationError if cancelled
        await processItem(item)
    }
}
```

---

## TaskGroup for Dynamic Parallelism

```swift
func fetchAllItems(_ ids: [UUID]) async throws -> [Item] {
    try await withThrowingTaskGroup(of: Item.self) { group in
        for id in ids {
            group.addTask { try await fetchItem(id: id) }
        }
        var results: [Item] = []
        for try await item in group {
            results.append(item)
        }
        return results
    }
}
```

---

## Modern Sleep API

```swift
// MODERN (preferred):
try await Task.sleep(for: .seconds(1))
try await Task.sleep(for: .milliseconds(500))

// AVOID (old API):
// try await Task.sleep(nanoseconds: 1_000_000_000)
```

---

## Actor for Shared Mutable State

```swift
actor DataCache {
    private var cache: [String: Data] = [:]

    func store(_ data: Data, for key: String) {
        cache[key] = data
    }

    func retrieve(for key: String) -> Data? {
        cache[key]
    }
}

// Usage:
let cache = DataCache()
await cache.store(data, for: "image_1")
let cached = await cache.retrieve(for: "image_1")
```

**Use actors** when multiple async tasks need to read/write shared mutable state without data races.
