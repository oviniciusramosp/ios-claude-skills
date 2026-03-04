# AVAudioRecorder Reference

Full @Observable class for recording audio to file with metering, pause/resume, and nonisolated delegate.

---

## Full Implementation

```swift
import AVFoundation

@Observable
@MainActor
class AudioRecorder: NSObject, AVAudioRecorderDelegate {
    var isRecording = false
    var isPaused = false
    var recordingURL: URL?
    var averagePower: Float = -160.0
    var peakPower: Float = -160.0

    private var recorder: AVAudioRecorder?
    private var meterTimer: Timer?

    // MARK: - Session Configuration

    func configureSession() throws {
        let session = AVAudioSession.sharedInstance()
        try session.setCategory(.record, mode: .default, options: [])
        try session.setActive(true)
    }

    // MARK: - Recording Control

    func startRecording() throws {
        try configureSession()

        let docs = FileManager.default.urls(for: .documentDirectory, in: .userDomainMask)[0]
        let timestamp = Int(Date().timeIntervalSince1970)
        let url = docs.appendingPathComponent("recording-\(timestamp).m4a")
        recordingURL = url

        let settings = recordingSettings()
        recorder = try AVAudioRecorder(url: url, settings: settings)
        recorder?.delegate = self
        recorder?.isMeteringEnabled = true  // REQUIRED for level data — always set before record()
        recorder?.record()
        isRecording = true
        isPaused = false

        startMeterUpdates()
    }

    func pauseRecording() {
        recorder?.pause()
        isPaused = true
        meterTimer?.invalidate()
    }

    func resumeRecording() {
        recorder?.record()
        isPaused = false
        startMeterUpdates()
    }

    func stopRecording() {
        meterTimer?.invalidate()
        meterTimer = nil
        recorder?.stop()
        recorder = nil
        isRecording = false
        isPaused = false
        try? AVAudioSession.sharedInstance().setActive(false)
    }

    // MARK: - Recording Settings

    func recordingSettings(format: AudioFormatID = kAudioFormatMPEG4AAC) -> [String: Any] {
        switch format {
        case kAudioFormatMPEG4AAC:
            return [
                AVFormatIDKey: Int(kAudioFormatMPEG4AAC),
                AVSampleRateKey: 44100,
                AVNumberOfChannelsKey: 1,
                AVEncoderAudioQualityKey: AVAudioQuality.high.rawValue
            ]
        case kAudioFormatLinearPCM:
            // Lossless — for music or when you need full quality
            return [
                AVFormatIDKey: Int(kAudioFormatLinearPCM),
                AVSampleRateKey: 48000,
                AVNumberOfChannelsKey: 2,
                AVLinearPCMBitDepthKey: 24,
                AVLinearPCMIsFloatKey: false
            ]
        default:
            return [
                AVFormatIDKey: Int(kAudioFormatMPEG4AAC),
                AVSampleRateKey: 44100,
                AVNumberOfChannelsKey: 1,
                AVEncoderAudioQualityKey: AVAudioQuality.high.rawValue
            ]
        }
    }

    // MARK: - Metering

    private func startMeterUpdates() {
        meterTimer = Timer.scheduledTimer(withTimeInterval: 0.05, repeats: true) { [weak self] _ in
            Task { @MainActor in
                self?.updateMeters()
            }
        }
    }

    private func updateMeters() {
        recorder?.updateMeters()
        averagePower = recorder?.averagePower(forChannel: 0) ?? -160.0
        peakPower = recorder?.peakPower(forChannel: 0) ?? -160.0
    }

    // MARK: - AVAudioRecorderDelegate

    // nonisolated is required: AVAudioRecorderDelegate is NOT @MainActor
    nonisolated func audioRecorderDidFinishRecording(
        _ recorder: AVAudioRecorder,
        successfully flag: Bool
    ) {
        Task { @MainActor in
            self.isRecording = false
            self.isPaused = false
            if !flag {
                // Recording failed — handle error
                self.recordingURL = nil
            }
        }
    }

    nonisolated func audioRecorderEncodeErrorDidOccur(
        _ recorder: AVAudioRecorder,
        error: Error?
    ) {
        Task { @MainActor in
            self.isRecording = false
            self.recordingURL = nil
        }
    }
}
```

---

## Audio Session Categories for Recording

```swift
// Recording only (no playback during session):
try session.setCategory(.record, mode: .default, options: [])

// Recording + playback (for monitoring, voice memos with playback):
try session.setCategory(.playAndRecord, mode: .default, options: [.defaultToSpeaker, .allowBluetooth])
// .defaultToSpeaker: routes output to speaker instead of earpiece
// .allowBluetooth: enables AirPods and Bluetooth headset recording
```

---

## Format / Quality Reference

| Use Case | Format | Sample Rate | Channels |
|---|---|---|---|
| Voice memo, podcast | kAudioFormatMPEG4AAC | 44100 | 1 (mono) |
| Music recording (quality) | kAudioFormatMPEG4AAC | 44100 | 2 (stereo) |
| Lossless music mastering | kAudioFormatLinearPCM | 48000 | 2 |
| Speech recognition input | kAudioFormatMPEG4AAC | 44100 | 1 |

---

## Key Rules

- Set `isMeteringEnabled = true` BEFORE calling `record()`. Without it, `averagePower()` and `peakPower()` always return -160 dBFS regardless of input.
- Configure `AVAudioSession` BEFORE creating the `AVAudioRecorder` instance — on device, the default `.soloAmbient` category blocks recording silently.
- Delegate methods (`audioRecorderDidFinishRecording`, `audioRecorderEncodeErrorDidOccur`) are called on a background thread. Always mark them `nonisolated` and bounce to `@MainActor` via `Task`.
- Call `try? AVAudioSession.sharedInstance().setActive(false)` after stopping to release the audio session for other apps.
