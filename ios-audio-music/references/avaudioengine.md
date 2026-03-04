# AVAudioEngine Reference

Node graph, real-time recording with tap, effects chains, tone generation, interruption handling.

---

## Basic Playback

```swift
import AVFoundation

let engine = AVAudioEngine()
let player = AVAudioPlayerNode()

engine.attach(player)
engine.connect(player, to: engine.mainMixerNode, format: nil)
try engine.start()

let file = try AVAudioFile(forReading: url)
player.scheduleFile(file, at: nil)
player.play()
```

---

## Real-Time Recording with Tap (Thread-Safe)

```swift
@Observable
@MainActor
class AudioEngine: NSObject {
    var isRecording = false
    var levelMeter: Float = -160.0

    private let engine = AVAudioEngine()
    private let processingQueue = DispatchQueue(label: "com.app.audio.processing", qos: .userInitiated)
    private var audioFile: AVAudioFile?

    func startRecording() throws {
        let session = AVAudioSession.sharedInstance()
        try session.setCategory(.playAndRecord, mode: .default, options: [.defaultToSpeaker])
        try session.setActive(true)

        let input = engine.inputNode
        let format = input.outputFormat(forBus: 0)  // CRITICAL: query hardware — never hardcode

        let docs = FileManager.default.urls(for: .documentDirectory, in: .userDomainMask)[0]
        let url = docs.appendingPathComponent("recording-\(Date().timeIntervalSince1970).caf")
        audioFile = try AVAudioFile(forWriting: url, settings: format.settings)

        input.installTap(onBus: 0, bufferSize: 4096, format: format) { [weak self] buffer, time in
            // Real-time render thread — hand off immediately
            self?.processingQueue.async {
                try? self?.audioFile?.write(from: buffer)
                let level = Self.computeRMS(buffer)
                Task { @MainActor in self?.levelMeter = level }
            }
        }

        try engine.start()
        isRecording = true
    }

    func stopRecording() {
        engine.inputNode.removeTap(onBus: 0)  // MUST be before engine.stop()
        engine.stop()
        audioFile = nil
        isRecording = false
        try? AVAudioSession.sharedInstance().setActive(false)
    }

    private static func computeRMS(_ buffer: AVAudioPCMBuffer) -> Float {
        guard let data = buffer.floatChannelData?[0] else { return -160 }
        let frameCount = Int(buffer.frameLength)
        guard frameCount > 0 else { return -160 }
        var sum: Float = 0
        for i in 0..<frameCount { sum += data[i] * data[i] }
        let rms = sqrt(sum / Float(frameCount))
        return rms > 0 ? 20 * log10(rms) : -160
    }
}
```

---

## Effects Chain

```swift
// Nodes
let reverb = AVAudioUnitReverb()
let eq = AVAudioUnitEQ(numberOfBands: 3)
let delay = AVAudioUnitDelay()
let pitch = AVAudioUnitTimePitch()
let distortion = AVAudioUnitDistortion()

// Attach all nodes
[player, eq, reverb, delay, pitch].forEach { engine.attach($0 as! AVAudioNode) }

// Connect in chain order — use nil format to auto-negotiate
engine.connect(player, to: eq, format: nil)
engine.connect(eq, to: reverb, format: nil)
engine.connect(reverb, to: delay, format: nil)
engine.connect(delay, to: pitch, format: nil)
engine.connect(pitch, to: engine.mainMixerNode, format: nil)

// Configure parameters (safe to change while engine is running)
reverb.loadFactoryPreset(.largeHall)
reverb.wetDryMix = 40  // 0–100, percentage of wet signal

delay.delayTime = 0.3    // seconds (0–2)
delay.feedback = 40.0    // percent (-100–100)
delay.lowPassCutoff = 15000  // Hz (10–22050)
delay.wetDryMix = 25     // 0–100

pitch.pitch = 200        // cents (-2400–+2400)
pitch.rate = 1.0         // playback rate (0.03125–32.0)

eq.bands[0].filterType = .lowShelf
eq.bands[0].frequency = 80
eq.bands[0].gain = 4.0
eq.bands[0].bypass = false
```

### AVAudioUnitReverb Presets

| Preset | Description |
|---|---|
| `.smallRoom` | Small room ambience |
| `.mediumRoom` | Medium room |
| `.largeRoom` | Large room |
| `.largeRoom2` | Large room variant |
| `.mediumHall` | Medium hall |
| `.largeHall` | Large hall |
| `.largeHall2` | Large hall variant |
| `.mediumChamber` | Chamber reverb |
| `.largeChamber` | Large chamber |
| `.cathedral` | Cathedral, very long tail |
| `.plate` | Classic plate reverb |

### Topology Changes While Running

Parameter changes (wetDryMix, pitch, etc.) are safe while the engine is running.
Connection changes require stop + reconfigure + restart:

```swift
func switchEffectPreset(to preset: AVAudioUnitReverbPreset) {
    let wasRunning = engine.isRunning
    engine.inputNode.removeTap(onBus: 0)
    engine.stop()

    engine.disconnectNodeOutput(player)
    reverb.loadFactoryPreset(preset)
    engine.connect(player, to: reverb, format: nil)
    engine.connect(reverb, to: engine.mainMixerNode, format: nil)

    if wasRunning { try? engine.start() }
}
```

---

## Tone Generation (Sine Wave Buffer)

```swift
func makeSineBuffer(
    frequency: Double,
    duration: Double,
    sampleRate: Double
) -> AVAudioPCMBuffer? {
    let frameCount = AVAudioFrameCount(sampleRate * duration)
    guard let format = AVAudioFormat(standardFormatWithSampleRate: sampleRate, channels: 1),
          let buffer = AVAudioPCMBuffer(pcmFormat: format, frameCapacity: frameCount)
    else { return nil }

    buffer.frameLength = frameCount  // CRITICAL: must set — default is 0, buffer plays silence

    guard let data = buffer.floatChannelData?[0] else { return nil }
    for frame in 0..<Int(frameCount) {
        data[frame] = Float(sin(2.0 * Double.pi * frequency * Double(frame) / sampleRate))
    }
    return buffer
}

// MIDI note to frequency
func midiNoteToFrequency(_ note: Int) -> Double {
    440.0 * pow(2.0, Double(note - 69) / 12.0)
}

// Usage — always use hardware sample rate
let hwFormat = engine.mainMixerNode.outputFormat(forBus: 0)
if let buffer = makeSineBuffer(frequency: 440, duration: 1.0, sampleRate: hwFormat.sampleRate) {
    player.scheduleBuffer(buffer, at: nil, options: .loops)
    player.play()
}
```

---

## Interruption Handling

```swift
private var interruptionObserver: NSObjectProtocol?
private var routeObserver: NSObjectProtocol?

func setupInterruptionHandling() {
    interruptionObserver = NotificationCenter.default.addObserver(
        forName: AVAudioSession.interruptionNotification,
        object: AVAudioSession.sharedInstance(),
        queue: .main
    ) { [weak self] notification in
        guard let self else { return }
        guard let typeValue = notification.userInfo?[AVAudioSessionInterruptionTypeKey] as? UInt,
              let type = AVAudioSession.InterruptionType(rawValue: typeValue) else { return }

        switch type {
        case .began:
            self.player.pause()
            self.wasPlayingBeforeInterruption = self.isPlaying
            self.isPlaying = false
        case .ended:
            let optValue = notification.userInfo?[AVAudioSessionInterruptionOptionKey] as? UInt ?? 0
            let options = AVAudioSession.InterruptionOptions(rawValue: optValue)
            if options.contains(.shouldResume) && self.wasPlayingBeforeInterruption {
                do {
                    try AVAudioSession.sharedInstance().setActive(true)
                    if !self.engine.isRunning { try self.engine.start() }
                    self.player.play()
                    self.isPlaying = true
                } catch { /* handle failure */ }
            }
        @unknown default: break
        }
    }

    // Pause when headphones are unplugged (standard iOS behavior)
    routeObserver = NotificationCenter.default.addObserver(
        forName: AVAudioSession.routeChangeNotification,
        object: nil,
        queue: .main
    ) { [weak self] notification in
        guard let reason = notification.userInfo?[AVAudioSessionRouteChangeReasonKey] as? UInt,
              AVAudioSession.RouteChangeReason(rawValue: reason) == .oldDeviceUnavailable
        else { return }
        self?.player.pause()
        self?.isPlaying = false
    }
}

deinit {
    [interruptionObserver, routeObserver].compactMap { $0 }.forEach {
        NotificationCenter.default.removeObserver($0)
    }
}
```

---

## Key Rules

- `removeTap(onBus: 0)` MUST come before `engine.stop()`. Reverse order causes an assertion failure. `removeTap` when no tap is installed is a safe no-op.
- Always query the hardware format with `input.outputFormat(forBus: 0)`. Never hardcode 44100 — iPhones run at 48000 Hz.
- Use `[weak self]` in every tap closure. Strong capture creates a retain cycle (tap held by engine held by self).
- `buffer.frameLength` must be set explicitly after allocation. The default is 0 — the buffer will play silence even if `floatChannelData` is populated.
- Only change node parameters (gain, mix, etc.) while running. Topology changes (connect/disconnect) require stop + reconfigure + restart.
