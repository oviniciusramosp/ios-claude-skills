# iOS Accessibility Reference

## VoiceOver

Always provide labels for non-text elements. VoiceOver reads the label instead of attempting to infer meaning from visual content.

```swift
// WRONG: VoiceOver says "Image" — useless
Image("profile_photo")

// RIGHT: VoiceOver says "Profile photo of Jane"
Image("profile_photo")
    .accessibilityLabel("Profile photo of Jane")
```

### Decorative elements

```swift
// WRONG: VoiceOver announces the decoration, cluttering navigation
Image(systemName: "sparkles")

// RIGHT: VoiceOver skips it entirely
Image(systemName: "sparkles")
    .accessibilityHidden(true)
```

### Values for sliders and progress

```swift
Slider(value: $volume, in: 0...1)
    .accessibilityLabel("Volume")
    .accessibilityValue("\(Int(volume * 100))%")

ProgressView(value: progress)
    .accessibilityLabel("Download progress")
    .accessibilityValue("\(Int(progress * 100))%")
```

### Hints

Hints are optional and should describe the result of an action, not the action itself.

```swift
Button(action: openDetail) {
    Image(systemName: "chevron.right")
}
.accessibilityLabel("Order details")
.accessibilityHint("Opens full order summary")
```

### Grouping elements

```swift
// WRONG: VoiceOver visits icon and label separately — two stops for one concept
HStack {
    Image(systemName: "star.fill")
    Text("Favorites")
}

// RIGHT: VoiceOver reads the whole row as one element
HStack {
    Image(systemName: "star.fill")
    Text("Favorites")
}
.accessibilityElement(children: .combine)
```

### Traits

```swift
Text("Section Header")
    .accessibilityAddTraits(.isHeader)

Text(isSelected ? "Selected" : "")
    .accessibilityAddTraits(isSelected ? .isSelected : [])

Text("Live score: \(score)")
    .accessibilityAddTraits(.updatesFrequently)

// Mark a custom view as a button so VoiceOver announces "double tap to activate"
MyCustomCard()
    .accessibilityAddTraits(.isButton)
    .onTapGesture { openCard() }
```

---

## Dynamic Type

### Text styles — always use, never hardcode point sizes

```swift
// WRONG: fixed size, does not scale
Text("Welcome back")
    .font(.system(size: 24))

// RIGHT: scales with user preference
Text("Welcome back")
    .font(.title2)
```

### Custom fonts that must scale

```swift
// WRONG: custom font ignores Dynamic Type
Text("Hello")
    .font(Font.custom("Merriweather-Bold", size: 17))

// RIGHT: scales relative to the .body text style
Text("Hello")
    .font(Font.custom("Merriweather-Bold", size: 17, relativeTo: .body))
```

### Allow text to shrink before truncating

```swift
Text("Very long label that might not fit")
    .font(.body)
    .minimumScaleFactor(0.7)
    .lineLimit(1)
```

### Scale icons and spacing with text

```swift
struct RowView: View {
    @ScaledMetric(relativeTo: .body) var iconSize: CGFloat = 24
    @ScaledMetric(relativeTo: .body) var spacing: CGFloat = 8

    var body: some View {
        HStack(spacing: spacing) {
            Image(systemName: "bell")
                .frame(width: iconSize, height: iconSize)
            Text("Notifications")
                .font(.body)
        }
    }
}
```

### Limiting the Dynamic Type range

```swift
// Prevents layout from breaking at extreme accessibility sizes
Text("Badge")
    .font(.caption)
    .dynamicTypeSize(.small ... .accessibility2)
```

---

## Reduce Motion

Never run animations without checking the user's preference.

```swift
// WRONG: always animates, regardless of accessibility settings
@State private var isExpanded = false

var body: some View {
    content
        .scaleEffect(isExpanded ? 1.1 : 1.0)
        .animation(.spring(), value: isExpanded)
}

// RIGHT: respects Reduce Motion
@Environment(\.accessibilityReduceMotion) private var reduceMotion
@State private var isExpanded = false

var body: some View {
    content
        .scaleEffect(isExpanded ? 1.1 : 1.0)
        .animation(reduceMotion ? nil : .spring(), value: isExpanded)
}
```

For transitions, provide a non-animated alternative:

```swift
@Environment(\.accessibilityReduceMotion) private var reduceMotion

var transition: AnyTransition {
    reduceMotion ? .opacity : .slide
}

if isVisible {
    DetailView()
        .transition(transition)
}
```

---

## Color, Contrast, and State

### Never use color as the sole state indicator

```swift
// WRONG: colorblind users cannot distinguish states
Circle()
    .fill(isOnline ? Color.green : Color.red)

// RIGHT: color paired with an icon and label
HStack {
    Circle()
        .fill(isOnline ? Color.green : Color.red)
        .frame(width: 10, height: 10)
    Image(systemName: isOnline ? "wifi" : "wifi.slash")
    Text(isOnline ? "Connected" : "Disconnected")
}
```

### Use semantic colors

```swift
// WRONG: breaks in dark mode or high contrast mode
Text("Description")
    .foregroundColor(Color(red: 0.4, green: 0.4, blue: 0.4))

// RIGHT: adapts automatically
Text("Description")
    .foregroundColor(.secondary)
```

---

## Modifier Reference

| Modifier | Purpose |
|---|---|
| `.accessibilityLabel("text")` | VoiceOver reads this instead of view content |
| `.accessibilityHidden(true)` | VoiceOver skips this element |
| `.accessibilityValue("75%")` | Current value for sliders and progress indicators |
| `.accessibilityHint("Double-tap to open")` | Describes the result of an action |
| `.accessibilityElement(children: .combine)` | Groups children into a single VoiceOver element |
| `.accessibilityAddTraits(.isButton)` | Marks element as button, header, selected, etc. |
| `@ScaledMetric` | Scales numeric values with Dynamic Type |
| `.dynamicTypeSize(.small ... .accessibility3)` | Restricts the Dynamic Type size range |
| `.minimumScaleFactor(0.7)` | Allows text to shrink before truncating |
