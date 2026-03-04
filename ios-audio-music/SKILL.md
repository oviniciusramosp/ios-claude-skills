---
name: ios-audio-music
description: Expert iOS audio and music developer. Use when building recording apps, music players, audio effects chains, MIDI instruments, sound classifiers, voice recognition, or any feature using AVFoundation, AVAudioEngine, CoreMIDI, SoundAnalysis, ShazamKit, or Speech framework.
---

# iOS Audio & Music Skill

## Overview

This skill covers the full Apple audio stack: AVFoundation for file-based recording and playback, AVAudioEngine for real-time node graphs and effects chains, CoreMIDI for hardware instrument input, SoundAnalysis for ambient sound classification, ShazamKit for music recognition, and the Speech framework for voice transcription. All patterns enforce Swift concurrency threading rules — the audio render thread is real-time and cannot touch Swift actors, locks, or memory allocation. Delegates and state updates always bridge to `@MainActor` via a serial queue + `Task { @MainActor in }`.

## When to Use

Triggers for this skill:
- audio recording, voice memo, podcast recording
- music app, music player, background audio
- MIDI, instrument app, sound pad, piano keyboard
- AVAudioEngine, AVAudioRecorder, audio effects
- reverb, EQ, delay, pitch shift, effects chain
- ShazamKit, song recognition, music recognition
- speech recognition, voice transcription, dictation
- microphone, audio buffer, waveform
- sound analysis, sound classification, ambient sound

## Workflow

### 1. Simple Recording to File (AVAudioRecorder path)

Use when you only need the final file — no real-time buffer access.

1. Configure `AVAudioSession` with `.record` or `.playAndRecord` category
2. Build settings dict (format, sample rate, channels, quality)
3. Create `AVAudioRecorder(url:settings:)`, set `isMeteringEnabled = true`
4. Assign delegate — mark methods `nonisolated`, bounce to `@MainActor`
5. Call `recorder.record()` — call `recorder.stop()` to finish
6. Deactivate session after stop

See `references/avaudiorecorder.md` for full @Observable class.

### 2. Real-Time Audio Processing (AVAudioEngine + tap)

Use when you need raw buffers: SoundAnalysis, Speech, FFT, custom DSP, file + analysis simultaneously.

1. Configure `AVAudioSession` with `.playAndRecord`
2. Query hardware format: `engine.inputNode.outputFormat(forBus: 0)` — never hardcode 44100
3. Install tap: `input.installTap(onBus: 0, bufferSize: 4096, format: format) { ... }`
4. Inside tap: immediately hand off to `processingQueue.async` — never touch actors
5. From processingQueue: compute, then `Task { @MainActor in }` for UI updates
6. Before stopping: `removeTap(onBus: 0)` THEN `engine.stop()` — order is mandatory

See `references/avaudioengine.md` for full patterns.

### 3. Adding an Audio Effects Chain

1. Create effect nodes: `AVAudioUnitReverb`, `AVAudioUnitEQ`, `AVAudioUnitDelay`, `AVAudioUnitTimePitch`
2. Attach each node: `engine.attach(node)`
3. Connect in chain order: source -> eq -> reverb -> delay -> pitch -> mainMixerNode
4. Use `nil` format on `engine.connect()` to auto-negotiate format
5. Adjust parameters while running (wetDryMix, delayTime, etc. are live-safe)
6. Topology changes (connect/disconnect) require stop + reconfigure + start

See `references/avaudioengine.md` for effects chain and reverb presets.

### 4. MIDI Instrument Input (CoreMIDI)

1. Create `MIDIClientRef` with `MIDIClientCreateWithBlock`
2. Create input port: `MIDIInputPortCreateWithProtocol(client, name, ._1_0, &port) { eventList, _ in ... }`
3. Parse packet words: status byte (high nibble = message type), note, velocity
4. Note-on: `(status & 0xF0) == 0x90 && vel > 0`; Note-off: `(status & 0xF0) == 0x80` or vel == 0
5. Connect sources: `MIDIPortConnectSource(port, MIDIGetSource(i), nil)` for each available source
6. Bridge to MainActor with `Task { @MainActor in }` (CoreMIDI thread allows Task creation)

See `references/coremidi.md` for full client setup and note table.

### 5. Sound/Music Recognition (ShazamKit)

**iOS 17+ (SHManagedSession — always prefer this):**
1. Guard with `#available(iOS 17.0, *)`
2. `let session = SHManagedSession()`
3. `let result = await session.result()` — switch on `.match`, `.noMatch`, `.error`

**iOS 15-16 fallback (manual SHSession):**
1. Set up AVAudioEngine + tap
2. Feed buffers to `SHSignatureGenerator.append(_:at:)`
3. After ~5s, call `generator.signature()` then `session.match(sig)`
4. Handle `SHSessionDelegate` callbacks

See `references/shazamkit.md` for both paths.

### 6. Speech-to-Text (Speech framework)

1. Request permission: `SFSpeechRecognizer.requestAuthorization` + microphone permission
2. Create `SFSpeechAudioBufferRecognitionRequest`, set `shouldReportPartialResults = true`
3. Set `requiresOnDeviceRecognition = true` if iOS 16+ and privacy matters
4. Start `recognitionTask(with:resultHandler:)` — bridge results to `@MainActor`
5. Install tap on `engine.inputNode`, `request.append(buffer)` from tap
6. On stop: `task.cancel()`, `request.endAudio()`, `removeTap`, `engine.stop()`

See `references/speech.md` for full implementation.

---

## THE MOST IMPORTANT RULE

**Audio callbacks run on a real-time background thread. NEVER update UI or @Observable properties directly.**

The audio render thread operates under strict real-time constraints. It cannot:
- Take any lock (including Swift's `@Observable` property observation locks)
- Allocate heap memory
- Call `DispatchQueue.main.async` (takes a lock — priority inversion)
- Create a `Task {}` directly (allocates memory)
- Post a `NotificationCenter` notification

The correct bridge — always use this pattern:

```swift
private let processingQueue = DispatchQueue(label: "com.app.audio.processing", qos: .userInitiated)

nonisolated func startTap() {
    let input = engine.inputNode
    let format = input.outputFormat(forBus: 0)
    input.installTap(onBus: 0, bufferSize: 4096, format: format) { [weak self] buffer, time in
        // Step 1: hand off to non-real-time serial queue immediately
        self?.processingQueue.async {
            // Step 2: do work (compute level, write file, feed analyzer)
            let level = Self.computeRMS(buffer)
            // Step 3: jump to MainActor for @Observable state
            Task { @MainActor in
                self?.levelMeter = level
            }
        }
    }
}
```

The `[weak self]` in the tap capture list is also mandatory — strong capture creates a retain cycle.

---

## Audio Session Configuration

| Category | Records | Plays BG | Silences Others | Notes |
|---|---|---|---|---|
| `.soloAmbient` | No | No | Yes | Default — useless for audio apps |
| `.ambient` | No | No | No | Mixes with other apps |
| `.playback` | No | Yes* | Yes | *Needs UIBackgroundModes=audio in Info.plist |
| `.record` | Yes | No | Yes | Recording only, no playback |
| `.playAndRecord` | Yes | Yes* | Yes | Most music apps — add `.defaultToSpeaker`, `.allowBluetooth` |

Activation and interruption handling:

```swift
// Activate session (always before recorder/engine start)
let session = AVAudioSession.sharedInstance()
try session.setCategory(.playAndRecord, mode: .default, options: [.defaultToSpeaker, .allowBluetooth])
try session.setActive(true)

// Handle interruptions (phone call, Siri, alarm)
NotificationCenter.default.addObserver(
    forName: AVAudioSession.interruptionNotification,
    object: AVAudioSession.sharedInstance(), queue: .main
) { [weak self] notification in
    guard let typeValue = notification.userInfo?[AVAudioSessionInterruptionTypeKey] as? UInt,
          let type = AVAudioSession.InterruptionType(rawValue: typeValue) else { return }
    switch type {
    case .began: self?.pausePlayback()
    case .ended:
        let opts = AVAudioSession.InterruptionOptions(
            rawValue: (notification.userInfo?[AVAudioSessionInterruptionOptionKey] as? UInt) ?? 0)
        if opts.contains(.shouldResume) { try? self?.resumePlayback() }
    @unknown default: break
    }
}
```

Background audio requires BOTH the session category AND `UIBackgroundModes = ["audio"]` in Info.plist. The category alone is not enough.

---

## Core Patterns: Key Code Snippets

### AVAudioRecorder Start

```swift
let settings: [String: Any] = [
    AVFormatIDKey: Int(kAudioFormatMPEG4AAC),
    AVSampleRateKey: 44100,
    AVNumberOfChannelsKey: 1,
    AVEncoderAudioQualityKey: AVAudioQuality.high.rawValue
]
recorder = try AVAudioRecorder(url: url, settings: settings)
recorder?.delegate = self
recorder?.isMeteringEnabled = true  // Required — without this averagePower() returns -160 always
recorder?.record()
```

### AVAudioEngine Node Attach + Connect

```swift
let engine = AVAudioEngine()
let player = AVAudioPlayerNode()

engine.attach(player)
engine.connect(player, to: engine.mainMixerNode, format: nil)
try engine.start()

let file = try AVAudioFile(forReading: url)
player.scheduleFile(file, at: nil)
player.play()
```

### installTap with MainActor Bridge

```swift
private let processingQueue = DispatchQueue(label: "com.app.audio.processing", qos: .userInitiated)

let input = engine.inputNode
let format = input.outputFormat(forBus: 0)  // Always query — never hardcode 44100
input.installTap(onBus: 0, bufferSize: 4096, format: format) { [weak self] buffer, time in
    self?.processingQueue.async {
        let level = Self.computeRMS(buffer)
        Task { @MainActor in self?.levelMeter = level }
    }
}
```

### Effects Chain Connection Order

```swift
let reverb = AVAudioUnitReverb()
reverb.loadFactoryPreset(.largeHall)
reverb.wetDryMix = 40

let eq = AVAudioUnitEQ(numberOfBands: 3)
let delay = AVAudioUnitDelay()
delay.delayTime = 0.3; delay.feedback = 40; delay.wetDryMix = 25

let pitch = AVAudioUnitTimePitch()
pitch.pitch = 200  // cents, range -2400 to +2400

[player, eq, reverb, delay, pitch].forEach { engine.attach($0 as! AVAudioNode) }
engine.connect(player, to: eq, format: nil)
engine.connect(eq, to: reverb, format: nil)
engine.connect(reverb, to: delay, format: nil)
engine.connect(delay, to: pitch, format: nil)
engine.connect(pitch, to: engine.mainMixerNode, format: nil)
```

### CoreMIDI Client + Port Setup

```swift
import CoreMIDI
var client: MIDIClientRef = 0
var inputPort: MIDIPortRef = 0

MIDIClientCreateWithBlock("com.app.midi" as CFString, &client) { _ in }

MIDIInputPortCreateWithProtocol(client, "Input" as CFString, ._1_0, &inputPort) { eventList, _ in
    var iter = eventList.pointee.makeIterator()
    while let packet = iter.next() {
        let word0 = packet.words.0
        let status = UInt8((word0 >> 16) & 0xFF)
        let note   = UInt8((word0 >> 8) & 0xFF)
        let vel    = UInt8(word0 & 0xFF)
        let isNoteOn = (status & 0xF0) == 0x90 && vel > 0
        Task { @MainActor in /* update state */ }
    }
}

for i in 0..<MIDIGetNumberOfSources() {
    MIDIPortConnectSource(inputPort, MIDIGetSource(i), nil)
}
```

### ShazamKit SHManagedSession (iOS 17+)

```swift
@available(iOS 17.0, *)
@MainActor
func recognizeMusic() async {
    let session = SHManagedSession()
    let result = await session.result()
    switch result {
    case .match(let match):
        if let item = match.mediaItems.first {
            print(item.title ?? "Unknown", item.artist ?? "Unknown")
        }
    case .noMatch(_): break
    case .error(let error, _): print(error)
    }
}
```

### Speech Recognizer + Audio Buffer Request

```swift
import Speech

let recognizer = SFSpeechRecognizer(locale: .current)
let request = SFSpeechAudioBufferRecognitionRequest()
request.shouldReportPartialResults = true
if #available(iOS 16.0, *) { request.requiresOnDeviceRecognition = true }

let task = recognizer?.recognitionTask(with: request) { result, _ in
    Task { @MainActor in
        self.transcript = result?.bestTranscription.formattedString ?? ""
    }
}

let format = engine.inputNode.outputFormat(forBus: 0)
engine.inputNode.installTap(onBus: 0, bufferSize: 1024, format: format) { buffer, _ in
    request.append(buffer)  // append is real-time-safe (no lock)
}
```

---

## Critical Anti-Patterns

| # | Anti-Pattern | One-Line Fix |
|---|---|---|
| 1 | Update UI / @Observable from audio callback | `processingQueue.async { Task { @MainActor in self.prop = val } }` |
| 2 | `engine.stop()` before `removeTap` | Always call `removeTap(onBus: 0)` immediately before `engine.stop()` |
| 3 | Audio session not configured before recording | Set category and `setActive(true)` before creating recorder or starting engine |
| 4 | Hardcoded 44100 Hz sample rate | `let format = engine.inputNode.outputFormat(forBus: 0)` |
| 5 | `SHManagedSession` without `#available(iOS 17.0, *)` | Wrap in availability guard; implement SHSession fallback for iOS 15-16 |
| 6 | `SNAudioStreamAnalyzer.analyze()` called from tap thread | Funnel all `analyze()` calls through a dedicated serial `analysisQueue` |
| 7 | Strong self capture in tap closure | Use `[weak self]` in every tap and processingQueue closure |
| 8 | `frameLength` not set on manually created `AVAudioPCMBuffer` | Set `buffer.frameLength = frameCount` after allocation — not just `frameCapacity` |

See `references/anti-patterns.md` for the full detailed guide with WRONG/RIGHT examples.

---

## Key Decisions

| Decision | Choice | When |
|---|---|---|
| Recording to file only | AVAudioRecorder | No buffer access needed; simplest path |
| Recording + real-time processing | AVAudioEngine + installTap | SoundAnalysis, Speech, effects, FFT |
| Music recognition, iOS 17+ | SHManagedSession | Eliminates 40 lines of manual engine/tap/generator |
| Music recognition, iOS 15-16 | SHSession + SHSignatureGenerator | Legacy path; wrap in #available |
| Speech recognition | On-device (iOS 16+) if privacy matters; network otherwise | On-device: private + offline; network: higher accuracy, more languages |

See `references/decisions.md` for the full decision guide (8 decision records).

---

## Sharp Edges

1. **Audio Thread Rule**: `installTap` closures are on a real-time render thread. No locks, no allocation, no `DispatchQueue.main.async`, no `Task {}` directly. Use `processingQueue.async` as the bridge.
2. **removeTap before stop**: `engine.stop()` with a tap installed causes an assertion failure. `removeTap` with no tap is a safe no-op — call it unconditionally.
3. **Hardware sample rate**: iPhones run at 48000 Hz, not 44100. Hardcoding 44100 causes format assertion failures, pitch shifts, or degraded SoundAnalysis/Speech accuracy.
4. **Audio session interruptions**: Phone calls and Siri deactivate your session. You must observe `interruptionNotification` and reactivate + restart engine after `.ended` + `.shouldResume`. Headphone removal requires observing `routeChangeNotification` and pausing.
5. **Background audio double gate**: `setCategory(.playback)` alone does not enable background audio. You also need `UIBackgroundModes = ["audio"]` in Info.plist. Both gates must be open.

See `references/sharp-edges.md` for deep-dive prose on all 8 sharp edges.

---

## Permissions Required

| Framework | Info.plist Keys Required |
|---|---|
| AVAudioRecorder / AVAudioEngine (mic) | `NSMicrophoneUsageDescription` |
| Speech framework | `NSMicrophoneUsageDescription` + `NSSpeechRecognitionUsageDescription` (both required) |
| ShazamKit (SHManagedSession) | `NSMicrophoneUsageDescription` |
| Background playback | `UIBackgroundModes` array containing `"audio"` |
| CoreMIDI | No special Info.plist key — MIDI access is automatic |
| SoundAnalysis | `NSMicrophoneUsageDescription` (when fed from mic via engine tap) |

## References

- `references/avaudiorecorder.md` — Full @Observable AVAudioRecorder class
- `references/avaudioengine.md` — Engine node graph, effects chain, tone generation, interruption handling
- `references/coremidi.md` — CoreMIDI client, port, packet parsing, note table
- `references/soundanalysis.md` — SNAudioStreamAnalyzer, SNClassifySoundRequest, serial queue
- `references/shazamkit.md` — SHManagedSession (iOS 17+), SHSession legacy path, metadata
- `references/speech.md` — SFSpeechRecognizer, on-device recognition, partial results
- `references/anti-patterns.md` — Full anti-patterns guide with WRONG/RIGHT examples
- `references/decisions.md` — 8 architectural decision records
- `references/sharp-edges.md` — 8 deep-dive sharp edges with prose explanations
