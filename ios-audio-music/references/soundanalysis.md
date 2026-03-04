# SoundAnalysis Reference

SNAudioStreamAnalyzer, SNClassifySoundRequest, SNResultsObserving delegate, serial queue requirement, feeding from AVAudioEngine tap.

---

## Full Implementation

```swift
import SoundAnalysis
import AVFoundation

@Observable
@MainActor
class SoundClassifier: NSObject, SNResultsObserving {
    var topClassification = ""
    var topConfidence: Double = 0

    // CRITICAL: SNAudioStreamAnalyzer is NOT thread-safe.
    // All calls to analyze() and add() must go through this serial queue.
    private let analysisQueue = DispatchQueue(label: "com.app.sound.analysis", qos: .userInitiated)
    private var analyzer: SNAudioStreamAnalyzer?
    private let engine = AVAudioEngine()

    // MARK: - Setup

    func start() throws {
        let session = AVAudioSession.sharedInstance()
        try session.setCategory(.record, mode: .default)
        try session.setActive(true)

        let input = engine.inputNode
        let format = input.outputFormat(forBus: 0)  // Always query hardware format

        // Create analyzer and add request on the analysis queue
        let request = try SNClassifySoundRequest(classifierIdentifier: .version1)
        // Optional: control how often results are delivered
        // request.windowDuration = CMTimeMakeWithSeconds(1.5, preferredTimescale: 44100)
        // request.overlapFactor = 0.5  // 50% overlap between windows

        analysisQueue.sync {
            self.analyzer = SNAudioStreamAnalyzer(format: format)
            try? self.analyzer?.add(request, withObserver: self)
        }

        // Install tap — buffer arrives on audio render thread
        input.installTap(onBus: 0, bufferSize: 8192, format: format) { [weak self] buffer, time in
            // Hand off to analysis queue immediately — never call analyze() from tap thread
            self?.analysisQueue.async {
                self?.analyzer?.analyze(buffer, atAudioFramePosition: time.sampleTime)
            }
        }

        try engine.start()
    }

    func stop() {
        engine.inputNode.removeTap(onBus: 0)
        engine.stop()
        analysisQueue.sync { self.analyzer = nil }
        try? AVAudioSession.sharedInstance().setActive(false)
    }

    // MARK: - SNResultsObserving

    // Delegate called on the analysis queue — NOT main thread
    // nonisolated required because SNResultsObserving is not @MainActor
    nonisolated func request(_ request: SNRequest, didProduce result: SNResult) {
        guard let result = result as? SNClassificationResult else { return }
        guard let top = result.classifications.first else { return }

        Task { @MainActor in
            self.topClassification = top.identifier
            self.topConfidence = top.confidence
        }
    }

    nonisolated func request(_ request: SNRequest, didFailWithError error: Error) {
        Task { @MainActor in
            // Handle error
        }
    }

    nonisolated func requestDidComplete(_ request: SNRequest) {
        // Called when analysis is finished (e.g., stream ended)
    }
}
```

---

## Using a Custom Core ML Model

```swift
// Use a custom trained sound classifier model instead of built-in
import CoreML

let modelURL = Bundle.main.url(forResource: "MyCustomSoundClassifier", withExtension: "mlmodelc")!
let mlModel = try MLModel(contentsOf: modelURL)
let request = try SNClassifySoundRequest(mlModel: mlModel)
```

---

## Built-In Classifier Sound Categories (Sample)

The `.version1` classifier recognizes ~300 sound classes. Key categories:

| Category | Identifier |
|---|---|
| Speech | `speech` |
| Music | `music` |
| Laughter | `laughter` |
| Applause | `applause` |
| Dog bark | `dog_barking` |
| Alarm | `alarm` |
| Car horn | `car_horn` |
| Siren | `siren` |
| Rain | `rain` |
| Wind | `wind` |

Use `top.identifier` from the result to get the string label.

---

## Window Duration Control (iOS 16+)

```swift
// Control classification window size
// Shorter = faster response, less accuracy
// Longer = more accurate, more latency
request.windowDuration = CMTimeMakeWithSeconds(1.5, preferredTimescale: 44100)
request.overlapFactor = 0.5  // 0 = no overlap, 1 = maximum overlap (more CPU)
```

---

## Feeding from Existing Engine Tap

If you already have an AVAudioEngine tap for another purpose (e.g., writing to file), feed the same buffers to the analyzer without a second tap:

```swift
input.installTap(onBus: 0, bufferSize: 8192, format: format) { [weak self] buffer, time in
    self?.processingQueue.async {
        // Write to file
        try? self?.audioFile?.write(from: buffer)
        // Also feed analyzer — through its dedicated queue
        self?.analysisQueue.async {
            self?.analyzer?.analyze(buffer, atAudioFramePosition: time.sampleTime)
        }
    }
}
```

Note: only ONE tap can be installed per bus. Use the existing tap to fan out to both purposes.

---

## Key Rules

- `SNAudioStreamAnalyzer` is NOT thread-safe. All `analyze()`, `add()`, and `remove()` calls must go through a single serial `analysisQueue`.
- `SNResultsObserving` delegate methods are called on the `analysisQueue`, not the main thread. Always mark them `nonisolated` and bridge to `@MainActor` for UI updates.
- `bufferSize` of 8192 (vs 4096 for simple level metering) gives the analyzer more context per callback, improving classification accuracy.
- Create the analyzer AFTER querying the hardware format — the format argument to `SNAudioStreamAnalyzer(format:)` must match the actual hardware sample rate.
