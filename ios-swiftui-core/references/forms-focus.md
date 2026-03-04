# Forms, Focus, and Modal Presentation Reference

## @FocusState — Field Chaining Pattern

Use an enum to chain focus through multiple fields. This is the standard pattern for login, sign-up, and checkout forms.

```swift
enum Field: Hashable {
    case name, email, password
}

struct SignUpForm: View {
    @State private var name = ""
    @State private var email = ""
    @State private var password = ""
    @FocusState private var focusedField: Field?

    var body: some View {
        VStack {
            TextField("Name", text: $name)
                .focused($focusedField, equals: .name)
                .submitLabel(.next)
                .onSubmit { focusedField = .email }

            TextField("Email", text: $email)
                .focused($focusedField, equals: .email)
                .keyboardType(.emailAddress)
                .textContentType(.emailAddress)
                .submitLabel(.next)
                .onSubmit { focusedField = .password }

            SecureField("Password", text: $password)
                .focused($focusedField, equals: .password)
                .textContentType(.newPassword)
                .submitLabel(.done)
                .onSubmit { submit() }
        }
        .onAppear { focusedField = .name }
    }

    func submit() {
        focusedField = nil
    }
}
```

---

## @FocusState with Bool — Single Field

For a single focusable field, a `Bool` binding is sufficient.

```swift
struct SearchBar: View {
    @State private var query = ""
    @FocusState private var isSearchFocused: Bool

    var body: some View {
        HStack {
            TextField("Search", text: $query)
                .focused($isSearchFocused)

            Button("Cancel") {
                query = ""
                isSearchFocused = false
            }
        }
        .onAppear { isSearchFocused = true }
    }
}

// Programmatically focus from a parent:
Button("Search") { isSearchFocused = true }
```

---

## .submitLabel Options

| Label | Use case |
|---|---|
| `.next` | More fields below |
| `.done` | Last field / dismiss keyboard |
| `.search` | Search action |
| `.send` | Message or chat |
| `.go` | URL or navigation |
| `.return` | Default newline |
| `.continue` | Multi-step flow |

---

## Keyboard Types

```swift
.keyboardType(.emailAddress)    // @ and . on primary row
.keyboardType(.numberPad)       // Numbers only, no decimal
.keyboardType(.decimalPad)      // Numbers with decimal point
.keyboardType(.phonePad)        // Phone digits and symbols
.keyboardType(.URL)             // .com key, no space bar
```

---

## Text Content Types (Autofill)

Always set `textContentType` so iOS can offer autofill from Keychain, Contacts, and Messages.

```swift
.textContentType(.emailAddress)
.textContentType(.password)
.textContentType(.newPassword)    // triggers strong password suggestion
.textContentType(.username)
.textContentType(.telephoneNumber)
.textContentType(.oneTimeCode)    // enables SMS OTP autofill
.textContentType(.name)
.textContentType(.givenName)
.textContentType(.familyName)
.textContentType(.streetAddressLine1)
.textContentType(.postalCode)
```

---

## sheet(item:) — Data-Driven Sheets

Always prefer `sheet(item:)` over `sheet(isPresented:)` when the sheet requires data. The `item` variant eliminates the race condition between the boolean and the data state, and the item inside the closure is non-optional.

```swift
// WRONG: two state variables, potential for mismatch
@State private var showDetail = false
@State private var selectedItem: Item?

Button("Open") {
    selectedItem = item
    showDetail = true
}
.sheet(isPresented: $showDetail) {
    if let item = selectedItem {
        DetailView(item: item)
    }
}

// RIGHT: single source of truth, item is non-optional inside the closure
@State private var selectedItem: Item?

Button("Open") { selectedItem = item }
.sheet(item: $selectedItem) { item in
    DetailView(item: item)
}
```

Sheet is dismissed automatically when `selectedItem` is set to `nil`, either by the system swipe gesture or programmatically.

---

## .fullScreenCover — Full Screen Modal

Same API as `sheet`, but covers the entire screen and cannot be dismissed by swiping down.

```swift
// Boolean-driven (appropriate when no data is needed)
.fullScreenCover(isPresented: $showOnboarding) {
    OnboardingView(dismiss: { showOnboarding = false })
}

// Data-driven
.fullScreenCover(item: $selectedPhoto) { photo in
    PhotoViewer(photo: photo)
}
```

---

## Dismissing a Sheet from Inside

Use `@Environment(\.dismiss)` inside the presented view. Do not pass a binding or closure from the parent.

```swift
// WRONG: unnecessary coupling to parent state
struct DetailSheet: View {
    @Binding var isPresented: Bool

    var body: some View {
        Button("Close") { isPresented = false }
    }
}

// RIGHT: self-contained dismiss
struct DetailSheet: View {
    @Environment(\.dismiss) private var dismiss

    var body: some View {
        Button("Close") { dismiss() }
    }
}
```

---

## Common Form Pitfalls

Avoid wrapping forms in a `ScrollView` manually — `Form` already scrolls. Do not set `.keyboardType` on `SecureField` as it is ignored by the system. Always clear sensitive fields (passwords, OTP codes) after successful submission by resetting the bound `@State` to an empty string.
