# ShazamKit Reference

SHManagedSession (iOS 17+), all result cases, metadata extraction. Legacy SHSession path for iOS 15-16.

---

## iOS 17+ — SHManagedSession (Always Prefer)

SHManagedSession handles everything automatically: microphone setup, audio session configuration, signature generation, matching, and result delivery via async/await. No AVAudioEngine setup needed.

```swift
import ShazamKit

// REQUIRED: SHManagedSession only exists on iOS 17+
@available(iOS 17.0, *)
@MainActor
func recognizeMusic() async {
    let session = SHManagedSession()

    // Single async call — blocks until a result is available
    let result = await session.result()

    switch result {
    case .match(let match):
        if let item = match.mediaItems.first {
            // All metadata from the matched song
            let title      = item.title ?? "Unknown"
            let artist     = item.artist ?? "Unknown"
            let album      = item.album
            let genres     = item.genres  // [String]
            let artworkURL = item.artworkURL
            let appleMusicURL = item.appleMusicURL
            let shazamURL  = item.shazamID.flatMap {
                URL(string: "https://www.shazam.com/track/\($0)")
            }
        }
    case .noMatch(_):
        // Listened but could not match — not an error
        break
    case .error(let error, _):
        // Recognition failed (e.g., no microphone permission, network error)
        print("ShazamKit error:", error.localizedDescription)
    }
}

// Continuous recognition loop
@available(iOS 17.0, *)
@MainActor
func continuousRecognition() async {
    let session = SHManagedSession()

    // results() is an AsyncSequence — yields results as they arrive
    for await result in session.results {
        switch result {
        case .match(let match):
            // Handle each match
            break
        case .noMatch(_): break
        case .error(_, _): break
        }
    }
}

// Cancel mid-recognition
@available(iOS 17.0, *)
func cancelRecognition(session: SHManagedSession) {
    session.cancel()
}
```

---

## iOS 15-16 — Manual SHSession (Legacy Path)

Use when supporting iOS 15 or 16. ~40 lines vs 3 lines for SHManagedSession.

```swift
import ShazamKit

@MainActor
class LegacyShazamRecognizer: NSObject, SHSessionDelegate {
    private let session = SHSession()
    private let engine = AVAudioEngine()
    private var generator = SHSignatureGenerator()

    func start() throws {
        session.delegate = self

        let session = AVAudioSession.sharedInstance()
        try session.setCategory(.record, mode: .default)
        try session.setActive(true)

        let input = engine.inputNode
        let format = input.outputFormat(forBus: 0)

        input.installTap(onBus: 0, bufferSize: 8192, format: format) { [weak self] buffer, time in
            try? self?.generator.append(buffer, at: time)
        }

        try engine.start()

        // After enough audio (typically 5-10 seconds), generate signature and match
        DispatchQueue.main.asyncAfter(deadline: .now() + 5) { [weak self] in
            self?.matchNow()
        }
    }

    private func matchNow() {
        engine.inputNode.removeTap(onBus: 0)
        engine.stop()

        guard let signature = try? generator.signature() else { return }
        session.match(signature)

        // Reset generator for next recognition
        generator = SHSignatureGenerator()
    }

    // MARK: - SHSessionDelegate (background thread — must bridge to MainActor)

    nonisolated func session(_ session: SHSession, didFind match: SHMatch) {
        Task { @MainActor in
            if let item = match.mediaItems.first {
                // Handle match: item.title, item.artist, item.artworkURL
            }
        }
    }

    nonisolated func session(
        _ session: SHSession,
        didNotFindMatchFor signature: SHSignature,
        error: Error?
    ) {
        Task { @MainActor in
            // No match found
        }
    }
}
```

---

## Availability Guard Pattern

Always guard SHManagedSession usage. Failure to do so causes a dyld crash on iOS 16:

```swift
func recognizeMusic() async {
    if #available(iOS 17.0, *) {
        await recognizeWithManagedSession()
    } else {
        await recognizeWithLegacySession()
    }
}
```

---

## Metadata Available on SHMediaItem

| Property | Type | Description |
|---|---|---|
| `title` | `String?` | Song title |
| `artist` | `String?` | Artist name |
| `album` | `String?` | Album name |
| `genres` | `[String]` | Genre list |
| `artworkURL` | `URL?` | Album artwork URL |
| `appleMusicURL` | `URL?` | Direct Apple Music link |
| `appleMusicID` | `String?` | Apple Music track ID |
| `shazamID` | `String?` | Shazam database ID |
| `isrc` | `String?` | International Standard Recording Code |
| `explicitContent` | `Bool` | Whether content is explicit |

---

## Key Rules

- `SHManagedSession` is iOS 17+ only. Always wrap in `#available(iOS 17.0, *)`. Not wrapping causes a dyld symbol-not-found crash on iOS 16 devices.
- For apps supporting iOS 15-16, implement both code paths guarded with `#available`.
- `NSMicrophoneUsageDescription` in Info.plist is required — SHManagedSession requests microphone permission automatically if not already granted.
- `SHSessionDelegate` methods are called on a background thread. Mark them `nonisolated` and bridge to `@MainActor`.
- `.noMatch` is not an error — it means the audio was captured successfully but the song was not in Shazam's catalog. Handle it gracefully.
