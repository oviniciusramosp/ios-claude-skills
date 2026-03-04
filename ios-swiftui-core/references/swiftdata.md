# SwiftData Reference

Comprehensive SwiftData patterns for iOS 17+ production apps.

---

## @Model Definition

```swift
import SwiftData

@Model
class Item {
    var name: String
    var timestamp: Date
    var isCompleted: Bool
    var notes: String?
    var priority: Int

    // SwiftData requires explicit init
    init(name: String, priority: Int = 0) {
        self.name = name
        self.timestamp = Date()
        self.isCompleted = false
        self.priority = priority
    }
}
```

**Rules:**
- `@Model` MUST be applied to a `class`, not a `struct` — compile error otherwise
- Always write an explicit `init` — SwiftData does not synthesize one
- Optional properties (`String?`) are fine — SwiftData handles them correctly
- No need for `@Published` or any observation wrappers — `@Observable` semantics are built in

---

## @Relationship with Cascade Delete

```swift
@Model
class Author {
    var name: String
    var bio: String?

    @Relationship(deleteRule: .cascade, inverse: \Book.author)
    var books: [Book] = []

    init(name: String) { self.name = name }
}

@Model
class Book {
    var title: String
    var publishedDate: Date?
    var author: Author?

    init(title: String) { self.title = title }
}
```

**Delete rules:**
- `.cascade` — deleting Author deletes all its Books
- `.nullify` (default) — deleting Author sets `book.author = nil`
- `.deny` — deletion fails if children exist
- `.noAction` — children are orphaned (use with care)

**Inverse:** Always set `inverse:` on the relationship. SwiftData uses this to maintain referential integrity in both directions.

---

## ModelContainer App Setup

```swift
@main
struct MyApp: App {
    var body: some Scene {
        WindowGroup {
            ContentView()
        }
        .modelContainer(for: [Item.self, Author.self, Book.self])
    }
}
```

For in-memory storage (testing):
```swift
.modelContainer(for: Item.self, inMemory: true)
```

Custom configuration:
```swift
let config = ModelConfiguration(isStoredInMemoryOnly: false, allowsSave: true)
let container = try ModelContainer(for: Item.self, configurations: config)
```

---

## @Query with Sort and Filter

```swift
struct ItemListView: View {
    // Sorted query:
    @Query(sort: \Item.timestamp, order: .reverse)
    private var allItems: [Item]

    // Filtered query:
    @Query(filter: #Predicate<Item> { $0.isCompleted == false },
           sort: \Item.priority, order: .reverse)
    private var activeItems: [Item]

    // High priority only:
    @Query(filter: #Predicate<Item> { $0.priority > 2 })
    private var highPriorityItems: [Item]

    var body: some View {
        List(activeItems) { item in
            ItemRow(item: item)
        }
    }
}
```

Dynamic predicates (pass from parent):
```swift
struct FilteredListView: View {
    let showCompleted: Bool

    var descriptor: FetchDescriptor<Item> {
        FetchDescriptor<Item>(
            predicate: #Predicate { $0.isCompleted == showCompleted },
            sortBy: [SortDescriptor(\.timestamp, order: .reverse)]
        )
    }

    @Query private var items: [Item]

    init(showCompleted: Bool) {
        self.showCompleted = showCompleted
        _items = Query(descriptor)
    }
}
```

---

## CRUD with ModelContext

```swift
struct ItemActionsView: View {
    @Environment(\.modelContext) private var context
    @Query private var items: [Item]

    func addItem(name: String) {
        let item = Item(name: name)
        context.insert(item)
        // Auto-saved on next run loop; explicit save if needed:
        // try? context.save()
    }

    func deleteItem(_ item: Item) {
        context.delete(item)
    }

    func deleteItems(at offsets: IndexSet) {
        for index in offsets {
            context.delete(items[index])
        }
    }
}
```

**Auto-save:** SwiftData saves automatically when the app goes to background or on the next run loop tick. You rarely need `context.save()` explicitly. Call it when you need guarantees before sharing a file.

---

## Updating Model Objects

```swift
// Mutate properties directly — SwiftData tracks changes via @Observable
func markComplete(_ item: Item) {
    item.isCompleted = true
    item.timestamp = Date()
    // No context.update() needed — mutation is tracked automatically
}
```

---

## iCloud Sync (CloudKit)

```swift
// Enable CloudKit sync:
.modelContainer(for: Item.self, cloudKitDatabase: .automatic)

// Restrictions with CloudKit:
// - All properties must be Optional or have default values
// - Relationships must be Optional
// - No unique constraints
// - Requires iCloud capability in Xcode + CloudKit enabled in portal
```

---

## Common Pitfalls

1. `@Model` on struct — compile error, must use class
2. No explicit init — SwiftData won't compile without one
3. Passing `ModelContext` through init parameters — use `@Environment(\.modelContext)` instead
4. Using `@Query` outside a view — `@Query` is a view-only property wrapper; use `FetchDescriptor` in view models
5. Forgetting `.cascade` — orphaned child objects accumulate if parent is deleted without cascade
