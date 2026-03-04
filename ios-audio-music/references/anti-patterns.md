# iOS Audio & Music Anti-Patterns

Common mistakes that cause crashes, silent failures, data races, or poor user experience. Each entry shows the wrong approach and the correct fix.

---

## 1. Updating UI from Audio Callback Thread

The most common and dangerous audio programming mistake on iOS.

### WRONG — Crashes or data races

```swift
// The tap closure runs on a real-time audio render thread.
// It must NEVER touch Swift actors, @Observable properties,
// UI frameworks, or call any function that allocates memory.

input.installTap(onBus: 0, bufferSize: 4096, format: format) { buffer, time in
    // ALL of these are wrong on the real-time thread:
    self.levelMeter = computeRMS(buffer)          // DATA RACE on @Observable
    self.recordings.append(buffer)                 // MEMORY ALLOCATION — forbidden
    DispatchQueue.main.async { self.updateUI() }   // PRIORITY INVERSION
    NotificationCenter.default.post(name: .audioLevel, object: nil)  // LOCK — forbidden
}
```

### RIGHT — Bridged through serial queue

```swift
private let processingQueue = DispatchQueue(label: "com.app.audio.processing", qos: .userInitiated)

input.installTap(onBus: 0, bufferSize: 4096, format: format) { [weak self] buffer, time in
    // Immediately hand off to non-real-time queue
    self?.processingQueue.async {
        let level = Self.computeRMS(buffer)
        Task { @MainActor in
            self?.levelMeter = level  // Safe: on main actor
        }
    }
}

// [weak self] also avoids retain cycles in the capture list
```

---

## 2. Not Removing Tap Before Stopping Engine

### WRONG — Assertion failure

```swift
func stop() {
    // If a tap is installed, this crashes with:
    // "required condition is false: _tapCount > 0"
    engine.stop()
}
```

### RIGHT — Always removeTap first

```swift
func stop() {
    // Safe to call even if no tap is installed
    engine.inputNode.removeTap(onBus: 0)
    engine.stop()
    try? AVAudioSession.sharedInstance().setActive(false)
}

// Even better: a dedicated helper that can't be called in the wrong order
func shutdownEngine() {
    engine.inputNode.removeTap(onBus: 0)
    engine.stop()
}
```

---

## 3. Not Configuring Audio Session Before Recording

### WRONG — Silent failure on device

```swift
// Default category is .soloAmbient — recording is silently blocked
let recorder = try AVAudioRecorder(url: url, settings: settings)
recorder.record()
// On device: file is created but contains silence or 0 bytes
// No error thrown — completely silent failure
```

### RIGHT — Configure session first

```swift
let session = AVAudioSession.sharedInstance()
// Set category before creating recorder or starting engine
try session.setCategory(.record, mode: .default, options: [])
try session.setActive(true)

let recorder = try AVAudioRecorder(url: url, settings: settings)
recorder.record()
// Now actually records on device
```

---

## 4. Using AVAudioRecorder for Real-Time Processing

### WRONG — Can't access audio buffers during recording

```swift
// AVAudioRecorder writes to file — you cannot intercept buffers
let recorder = try AVAudioRecorder(url: url, settings: settings)
recorder.record()

// There is no way to get AVAudioPCMBuffer from AVAudioRecorder while recording.
// You cannot feed its audio to SoundAnalysis or Speech in real-time.
// isMeteringEnabled gives level only — not raw samples.
```

### RIGHT — Use AVAudioEngine + installTap for real-time access

```swift
let input = engine.inputNode
let format = input.outputFormat(forBus: 0)

// Open audio file for writing
let audioFile = try AVAudioFile(forWriting: outputURL, settings: format.settings)

input.installTap(onBus: 0, bufferSize: 4096, format: format) { [weak self] buffer, time in
    // Write to file AND process simultaneously
    self?.fileQueue.async { try? audioFile.write(from: buffer) }
    self?.analyzer?.analyze(buffer, atAudioFramePosition: time.sampleTime)
    // Feed Speech recognition, compute FFT, update level meter — all possible
}
try engine.start()
```

---

## 5. Reconnecting Engine Nodes While Running

### WRONG — Causes assertion failure or distorted audio

```swift
// You cannot connect or disconnect nodes while the engine is running
func switchEffectPreset(to preset: AVAudioUnitReverbPreset) {
    // This may crash or corrupt the audio graph:
    engine.connect(player, to: newReverb, format: nil)
    engine.disconnect(player)
    reverb.loadFactoryPreset(preset)
}
```

### RIGHT — Stop, reconfigure, restart

```swift
func switchEffectPreset(to preset: AVAudioUnitReverbPreset) {
    let wasRunning = engine.isRunning

    // Stop first
    engine.inputNode.removeTap(onBus: 0)
    engine.stop()

    // Reconfigure graph
    engine.disconnectNodeOutput(player)
    reverb.loadFactoryPreset(preset)
    engine.connect(player, to: reverb, format: nil)
    engine.connect(reverb, to: engine.mainMixerNode, format: nil)

    // Restart if it was running
    if wasRunning { try? engine.start() }
}

// Alternative: for simple parameter changes (no topology change), no stop needed
func adjustReverbMix(_ mix: Float) {
    reverb.wetDryMix = mix  // Safe to change while running
    delay.wetDryMix = mix * 0.5
    // Effect parameters can be changed live; only connections require stop+restart
}
```

---

## 6. Strong Self Reference in Audio Callback (Retain Cycle)

### WRONG — Memory leak, AudioRecorder never deallocated

```swift
class AudioProcessor {
    let engine = AVAudioEngine()

    func start() throws {
        let input = engine.inputNode
        // Strong capture of self — AudioProcessor held by engine's tap
        // which is held by engine, which is held by AudioProcessor
        // = retain cycle, memory leak
        input.installTap(onBus: 0, bufferSize: 4096, format: input.outputFormat(forBus: 0)) { buffer, _ in
            self.process(buffer)  // Strong reference cycle
        }
        try engine.start()
    }
}
```

### RIGHT — Weak capture

```swift
func start() throws {
    let input = engine.inputNode
    input.installTap(onBus: 0, bufferSize: 4096, format: input.outputFormat(forBus: 0)) { [weak self] buffer, _ in
        // If self is deallocated, closure is a no-op (safe)
        self?.process(buffer)
    }
    try engine.start()
}
```

---

## 7. frameCapacity vs frameLength Confusion

### WRONG — Buffer appears empty, plays silence

```swift
func makeTone(frequency: Double, sampleRate: Double = 44100) -> AVAudioPCMBuffer {
    let frameCount = AVAudioFrameCount(sampleRate * 0.5)
    let format = AVAudioFormat(standardFormatWithSampleRate: sampleRate, channels: 1)!
    let buffer = AVAudioPCMBuffer(pcmFormat: format, frameCapacity: frameCount)!
    // frameLength is 0 by default — buffer reports ZERO valid frames
    // Data is written to floatChannelData but frameLength=0
    // AVAudioEngine sees the buffer as empty and plays nothing
    let data = buffer.floatChannelData![0]
    for i in 0..<Int(frameCount) { data[i] = Float(sin(2 * .pi * frequency * Double(i) / sampleRate)) }
    return buffer  // Plays silence!
}
```

### RIGHT — Set frameLength after allocation

```swift
func makeTone(frequency: Double, sampleRate: Double = 44100) -> AVAudioPCMBuffer {
    let frameCount = AVAudioFrameCount(sampleRate * 0.5)
    let format = AVAudioFormat(standardFormatWithSampleRate: sampleRate, channels: 1)!
    let buffer = AVAudioPCMBuffer(pcmFormat: format, frameCapacity: frameCount)!
    buffer.frameLength = frameCount  // REQUIRED: mark frames as valid
    let data = buffer.floatChannelData![0]
    for i in 0..<Int(frameCount) { data[i] = Float(sin(2 * .pi * frequency * Double(i) / sampleRate)) }
    return buffer  // Plays correctly
}
```

---

## 8. Calling SHManagedSession on iOS 16

### WRONG — Crashes on iOS 16

```swift
// No availability check
func recognizeMusic() async {
    let session = SHManagedSession()  // Does not exist on iOS 16
    // Crash: dyld: Symbol not found: _OBJC_CLASS_$_SHManagedSession
    let result = await session.result()
}
```

### RIGHT — Availability guard with fallback

```swift
func recognizeMusic() async {
    if #available(iOS 17.0, *) {
        let session = SHManagedSession()
        let result = await session.result()
        handleResult(result)
    } else {
        // iOS 15-16: manual signature-based approach
        await recognizeWithLegacyAPI()
    }
}

private func recognizeWithLegacyAPI() async {
    // Implement SHSession + SHSignatureGenerator
}
```

---

## 9. Not Handling Audio Interruptions

### WRONG — App audio stays paused after phone call

```swift
class MusicPlayer {
    let engine = AVAudioEngine()
    let player = AVAudioPlayerNode()

    // No interruption handling
    // When a phone call ends, audio does not resume
    // Users have to force-quit and reopen the app
}
```

### RIGHT — Observe and handle interruptions

```swift
class MusicPlayer {
    let engine = AVAudioEngine()
    let player = AVAudioPlayerNode()
    private var interruptionObserver: NSObjectProtocol?
    private var routeObserver: NSObjectProtocol?

    func start() throws {
        setupInterruptionHandling()
        try engine.start()
        player.play()
    }

    private func setupInterruptionHandling() {
        interruptionObserver = NotificationCenter.default.addObserver(
            forName: AVAudioSession.interruptionNotification,
            object: AVAudioSession.sharedInstance(),
            queue: .main
        ) { [weak self] notification in
            guard let type = notification.interruptionType else { return }
            switch type {
            case .began:
                self?.player.pause()
            case .ended:
                if notification.shouldResume {
                    try? self?.engine.start()
                    self?.player.play()
                }
            @unknown default: break
            }
        }

        routeObserver = NotificationCenter.default.addObserver(
            forName: AVAudioSession.routeChangeNotification,
            object: nil,
            queue: .main
        ) { [weak self] notification in
            // Pause when headphones are removed (standard iOS behavior)
            if notification.routeChangeReason == .oldDeviceUnavailable {
                self?.player.pause()
            }
        }
    }

    deinit {
        if let obs = interruptionObserver { NotificationCenter.default.removeObserver(obs) }
        if let obs = routeObserver { NotificationCenter.default.removeObserver(obs) }
    }
}

// Convenience extensions
extension Notification {
    var interruptionType: AVAudioSession.InterruptionType? {
        guard let v = userInfo?[AVAudioSessionInterruptionTypeKey] as? UInt else { return nil }
        return AVAudioSession.InterruptionType(rawValue: v)
    }

    var shouldResume: Bool {
        let v = userInfo?[AVAudioSessionInterruptionOptionKey] as? UInt ?? 0
        return AVAudioSession.InterruptionOptions(rawValue: v).contains(.shouldResume)
    }

    var routeChangeReason: AVAudioSession.RouteChangeReason? {
        guard let v = userInfo?[AVAudioSessionRouteChangeReasonKey] as? UInt else { return nil }
        return AVAudioSession.RouteChangeReason(rawValue: v)
    }
}
```

---

## 10. Using Deprecated MIDIInputPortCreate

### WRONG — Deprecated API, no MIDI 2.0 support

```swift
import CoreMIDI

// Deprecated since iOS 14 — compiler warning, no MIDI 2.0 support
MIDIInputPortCreate(client, "Input" as CFString, { packetList, refCon, srcRefCon in
    // Old C-style callback with UnsafePointer<MIDIPacketList>
    var packet = packetList!.pointee.packet
    for _ in 0..<packetList!.pointee.numPackets {
        // Parse MIDIPacket — legacy, error-prone
        packet = MIDIPacketNext(&packet).pointee
    }
}, nil, &inputPort)
```

### RIGHT — Modern protocol-based API

```swift
import CoreMIDI

// iOS 14+ — supports MIDI 1.0 and MIDI 2.0 Universal MIDI Packets
MIDIInputPortCreateWithProtocol(
    client,
    "Input" as CFString,
    ._1_0,  // Use ._2_0 for MIDI 2.0 capable devices
    &inputPort
) { eventList, srcConnRefCon in
    // Swift closure — captures work naturally, no raw C function pointers
    var iterator = eventList.pointee.makeIterator()
    while let packet = iterator.next() {
        let word0 = packet.words.0
        let status = UInt8((word0 >> 16) & 0xFF)
        let data1  = UInt8((word0 >> 8) & 0xFF)
        let data2  = UInt8(word0 & 0xFF)
        // Process note, CC, etc.
    }
}
```
