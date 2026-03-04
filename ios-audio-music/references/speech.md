# Speech Framework Reference

SFSpeechRecognizer, SFSpeechAudioBufferRecognitionRequest, on-device recognition (iOS 16+), recognitionTask, partial results, permissions.

---

## Full Implementation

```swift
import Speech
import AVFoundation

@Observable
@MainActor
class SpeechRecognizer {
    var transcript = ""
    var isRecognizing = false
    var isAvailable = false

    private let recognizer: SFSpeechRecognizer?
    private var request: SFSpeechAudioBufferRecognitionRequest?
    private var task: SFSpeechRecognitionTask?
    private let engine = AVAudioEngine()

    init(locale: Locale = .current) {
        recognizer = SFSpeechRecognizer(locale: locale)
        isAvailable = recognizer?.isAvailable ?? false
    }

    // MARK: - Permissions

    static func requestPermissions() async -> Bool {
        // Request both speech recognition and microphone
        let speechStatus = await withCheckedContinuation { continuation in
            SFSpeechRecognizer.requestAuthorization { status in
                continuation.resume(returning: status)
            }
        }

        guard speechStatus == .authorized else { return false }

        // iOS 17+ uses AVAudioApplication; iOS 16 and below uses AVAudioSession
        if #available(iOS 17.0, *) {
            return await AVAudioApplication.requestRecordPermission()
        } else {
            return await withCheckedContinuation { continuation in
                AVAudioSession.sharedInstance().requestRecordPermission { granted in
                    continuation.resume(returning: granted)
                }
            }
        }
    }

    // MARK: - Start Recognition

    func start() throws {
        // Cancel any existing task
        stop()

        let session = AVAudioSession.sharedInstance()
        try session.setCategory(.record, mode: .measurement, options: .duckOthers)
        try session.setActive(true, options: .notifyOthersOnDeactivation)

        request = SFSpeechAudioBufferRecognitionRequest()
        guard let request else { return }

        request.shouldReportPartialResults = true

        // On-device recognition (iOS 16+) — keeps audio private, works offline
        if #available(iOS 16.0, *) {
            if recognizer?.supportsOnDeviceRecognition == true {
                request.requiresOnDeviceRecognition = true
            }
        }

        // Start recognition task — resultHandler called on background thread
        task = recognizer?.recognitionTask(with: request) { [weak self] result, error in
            Task { @MainActor in
                if let result {
                    self?.transcript = result.bestTranscription.formattedString
                }
                if error != nil || result?.isFinal == true {
                    self?.handleCompletion()
                }
            }
        }

        // Install tap on engine input — append buffers to request
        let input = engine.inputNode
        let format = input.outputFormat(forBus: 0)
        input.installTap(onBus: 0, bufferSize: 1024, format: format) { [weak self] buffer, _ in
            // request.append is real-time-safe — no lock taken
            self?.request?.append(buffer)
        }

        if !engine.isRunning {
            try engine.start()
        }

        isRecognizing = true
    }

    // MARK: - Stop Recognition

    func stop() {
        task?.cancel()
        task = nil
        request?.endAudio()
        request = nil
        engine.inputNode.removeTap(onBus: 0)
        if engine.isRunning { engine.stop() }
        try? AVAudioSession.sharedInstance().setActive(false)
        isRecognizing = false
    }

    private func handleCompletion() {
        isRecognizing = false
    }
}
```

---

## On-Device vs Network Recognition

| | On-Device (iOS 16+) | Network |
|---|---|---|
| API flag | `requiresOnDeviceRecognition = true` | `false` (default) |
| Privacy | Audio stays on device | Sent to Apple servers |
| Offline | Yes | No |
| Accuracy | Slightly lower (improving) | Higher |
| Latency | Lower | Slightly higher |
| Rate limits | None | ~1 min/request |
| Language support | Limited | Broader |

### Checking on-device support

```swift
if #available(iOS 16.0, *) {
    if recognizer?.supportsOnDeviceRecognition == true {
        request.requiresOnDeviceRecognition = true
    } else {
        // Fall back to network — not all locales have on-device models
    }
}
```

---

## Accessing Alternative Transcriptions

```swift
task = recognizer?.recognitionTask(with: request) { result, error in
    Task { @MainActor in
        guard let result else { return }

        // Best transcription
        let best = result.bestTranscription.formattedString

        // All alternatives (sorted by confidence)
        let alternatives = result.transcriptions.map { $0.formattedString }

        // Individual segments with timing
        for segment in result.bestTranscription.segments {
            let word = segment.substring
            let confidence = segment.confidence  // 0.0–1.0
            let timestamp = segment.timestamp    // seconds from start
            let duration = segment.duration
        }

        // Is this the final result?
        if result.isFinal {
            // No more results will arrive — save/process transcript
        }
    }
}
```

---

## Language Support

```swift
// Get all locales with Speech support
let supported = SFSpeechRecognizer.supportedLocales()

// Check if a specific locale is supported
let isSupported = supported.contains(Locale(identifier: "es-ES"))

// Create recognizer for specific language
let spanishRecognizer = SFSpeechRecognizer(locale: Locale(identifier: "es-ES"))
```

---

## Permissions Required (Info.plist)

BOTH keys are required. Missing either causes a crash at request time:

```xml
<key>NSMicrophoneUsageDescription</key>
<string>We need microphone access to record your voice.</string>

<key>NSSpeechRecognitionUsageDescription</key>
<string>We use speech recognition to transcribe your audio.</string>
```

---

## Key Rules

- `recognitionTask(with:resultHandler:)` calls the handler on a background thread. Always wrap state updates in `Task { @MainActor in }`.
- `request.append(buffer)` is called from the audio tap — it is real-time-safe and does not take a lock. This is safe to call directly from the tap closure (unlike most other operations).
- `task.cancel()` and `request.endAudio()` must be called before `removeTap` and `engine.stop()` to cleanly finish recognition.
- On-device recognition (`requiresOnDeviceRecognition = true`) requires iOS 16+ AND the locale's on-device model to be downloaded. Check `supportsOnDeviceRecognition` before setting the flag.
- Speech recognition imposes system rate limits on the network path (approximately 1 minute per request, limited requests per hour). For long-form dictation, prefer on-device recognition.
- `.measurement` audio session mode is recommended for speech — it optimizes for voice input with less audio processing applied.
