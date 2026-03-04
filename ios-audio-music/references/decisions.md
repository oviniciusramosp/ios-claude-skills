# iOS Audio & Music Decision Guides

Architectural decision records for common iOS audio choices. Each guide explains when to use each option and what to consider.

---

## 1. AVAudioRecorder vs AVAudioEngine

### The Core Question

Do you need to access raw audio buffers during recording?

| Criterion | AVAudioRecorder | AVAudioEngine + installTap |
|-----------|----------------|---------------------------|
| Setup complexity | Low — 5 lines | Medium — 15–30 lines |
| Record to file | Built-in | Manual (AVAudioFile.write) |
| Real-time buffer access | No | Yes |
| Level metering | Yes (dBFS only, via updateMeters) | Yes (full PCM data, compute anything) |
| Feed SoundAnalysis | No | Yes |
| Feed Speech recognition | No | Yes |
| Apply effects during recording | No | Yes |
| Live monitoring through speakers | No (without extra setup) | Yes |
| Background recording | Yes | Yes (with same session config) |
| Pause / resume | Yes (built-in) | Manual (stop/restart tap) |

### Decision Rule

Use **AVAudioRecorder** when:
- Recording a voice memo, podcast episode, or audio note to a file
- You only need the final file — not the samples during recording
- You want simple level metering (dBFS) for a UI meter
- Simplicity is more important than flexibility

Use **AVAudioEngine + installTap** when:
- You need real-time analysis (SoundAnalysis, Speech, FFT, custom DSP)
- You want to apply effects to the recording
- You need live monitoring through the speaker while recording
- You are building a DAW-style multi-track recorder
- You want to feed raw PCM data to any downstream processor

### Code Volume Comparison

```swift
// AVAudioRecorder — simplest path
let session = AVAudioSession.sharedInstance()
try session.setCategory(.record)
try session.setActive(true)
let recorder = try AVAudioRecorder(url: url, settings: settings)
recorder.record()

// AVAudioEngine — more control
let input = engine.inputNode
let format = input.outputFormat(forBus: 0)
let audioFile = try AVAudioFile(forWriting: url, settings: format.settings)
input.installTap(onBus: 0, bufferSize: 4096, format: format) { [weak self] buffer, _ in
    self?.fileQueue.async { try? audioFile.write(from: buffer) }
}
try engine.start()
```

---

## 2. AVAudioEngine vs AudioKit

### What They Are

- **AVAudioEngine**: Apple's native audio graph framework. Ships with iOS, no dependencies, full control, lower-level API.
- **AudioKit**: Open-source Swift audio framework built on top of AVAudioEngine + AudioToolbox. Adds synthesizers, oscillators, high-level effects, MIDI utilities.

| Criterion | AVAudioEngine (native) | AudioKit |
|-----------|----------------------|----------|
| Dependencies | None | 1 SPM package (large) |
| Bundle size impact | Zero | ~5–15 MB depending on components |
| App Store approval | Instant | Requires review of dependency |
| Synthesis (oscillators, filters) | Manual buffer math | Built-in, ready to use |
| Audio Units available | AVAudioUnitReverb, EQ, Delay, Pitch, Distortion | All native + hundreds of Soundpipe DSP units |
| Learning curve | Moderate | Lower for DSP tasks |
| Community/resources | Apple docs only | Active community, cookbook examples |
| Maintenance risk | None (Apple maintains) | Depends on open-source contributors |
| Custom DSP | Via AVAudioUnit + Audio Component or buffer math | Via Soundpipe units |

### Decision Rule

Use **AVAudioEngine** (native only) when:
- Building a shipping production app where you want zero third-party audio dependencies
- Your audio needs are covered by AVAudioUnitReverb, EQ, Delay, Pitch — the standard suite
- Bundle size matters
- You are recording, playing files, or doing simple effects chains

Use **AudioKit** when:
- Building a synthesizer, drum machine, or music production app with many oscillator types
- You need physical modeling synthesis, granular synthesis, or complex filter topologies
- Development speed is more important than dependency-free shipping
- You need the Soundpipe DSP library for effects not available in native AVAudioUnit

---

## 3. SHManagedSession (iOS 17+) vs Manual ShazamKit

### Always Prefer SHManagedSession When Available

SHManagedSession (iOS 17+) handles:
- Microphone setup and teardown automatically
- Audio session configuration
- Signature generation
- The async result pattern (one call returns a result)

Manual approach (SHSession + SHSignatureGenerator) requires:
- Setting up AVAudioEngine manually
- Installing a tap and appending buffers to SHSignatureGenerator
- Deciding when enough audio has been captured
- Calling session.match() and handling delegate callbacks

```swift
// iOS 17+: Two lines to recognize a song
guard #available(iOS 17.0, *) else { return }
let result = await SHManagedSession().result()

// iOS 15-16: ~40 lines of engine setup, tap, generator, delegate
```

### Decision Rule

- If your deployment target is iOS 17+: use SHManagedSession exclusively.
- If supporting iOS 15–16: implement both, guarded with #available.
- Never drop iOS 15/16 support just to avoid the manual implementation — it is manageable.

---

## 4. On-Device vs Network Speech Recognition

iOS offers two speech recognition modes:

| Criterion | On-Device (iOS 16+) | Network (Server-side) |
|-----------|--------------------|-----------------------|
| API flag | requiresOnDeviceRecognition = true | requiresOnDeviceRecognition = false (default) |
| Availability | iOS 16+, not all languages | iOS 13+, all supported languages |
| Privacy | Audio stays on device | Audio sent to Apple servers |
| Offline | Yes | No — requires network |
| Accuracy | Slightly lower (improving) | Higher, benefits from server models |
| Latency | Lower (no round-trip) | Slightly higher |
| Rate limits | None | System-imposed limits (approx 1 min/request) |
| Language support | Limited — check SFSpeechRecognizer.supportedLocales | Broader |

### Decision Rule

Use **on-device** when:
- User privacy is critical (medical, legal, personal content)
- App must work offline (field apps, airplane mode use cases)
- Low-latency real-time transcription is needed
- Your supported languages are available on-device

Use **network** when:
- Accuracy is critical and on-device quality is insufficient
- You support a wide range of languages
- iOS 15 support is required
- The use case is voice commands with internet availability guaranteed

### Checking On-Device Support

```swift
let recognizer = SFSpeechRecognizer(locale: .current)
if #available(iOS 16.0, *) {
    if recognizer?.supportsOnDeviceRecognition == true {
        request.requiresOnDeviceRecognition = true
    }
}
```

---

## 5. SoundAnalysis Built-In Classifier vs Custom Core ML Model

| Criterion | SNClassifySoundRequest(.version1) | Custom Core ML Model |
|-----------|----------------------------------|---------------------|
| Training required | None | Yes — requires labeled audio dataset |
| Sound classes | ~300 everyday sounds | Only your trained classes |
| Accuracy for general sounds | High | High for your specific domain |
| Accuracy for app-specific sounds | May not include your sounds | Optimized for your sounds |
| Model size | On-device, no download | Bundled in app or downloadable |
| Setup complexity | 3 lines of code | Training pipeline + integration |
| Privacy | On-device | On-device (if bundled) |

### When to Use Built-In Classifier (.version1)

- Detecting common environmental sounds: music, speech, laughter, applause, alarms, dogs, traffic
- Accessibility features that react to any of the ~300 built-in classes
- Rapid prototyping before committing to custom training

### When to Use Custom Core ML Model

- Recognizing proprietary or app-specific sounds not in the built-in classifier
  (specific machine sounds, custom instrument notes, branded audio cues)
- Higher accuracy needed for a subset of sounds
- You have labeled training data and the engineering resources to train

### Hybrid Approach

```swift
// First check built-in classifier; fall back to custom model
func classifySound(buffer: AVAudioPCMBuffer, at time: AVAudioTime) {
    generalAnalyzer.analyze(buffer, atAudioFramePosition: time.sampleTime)
    customAnalyzer.analyze(buffer, atAudioFramePosition: time.sampleTime)
}
```

---

## 6. Background Audio: .playback vs .playAndRecord vs .record

| Category | Can Play Background | Can Record | Silences Other Apps |
|----------|--------------------|-----------|--------------------|
| .playback | Yes (with UIBackgroundModes audio) | No | Yes (by default) |
| .playback + .mixWithOthers | Yes | No | No — mixes with Spotify etc. |
| .playAndRecord | Yes | Yes | Yes (by default) |
| .playAndRecord + .mixWithOthers | Yes | Yes | No |
| .record | No — records only | Yes | Yes |

### .playback

Use for: music players, podcast apps, audio books, ambient sound apps.
- Add UIBackgroundModes = ["audio"] in Info.plist for background playback.
- Use .mixWithOthers option if your audio should layer over the user's music.

### .playAndRecord

Use for: recording apps that also need to monitor or play back, voice memos with playback, karaoke, live effects on input.
- Default route is earpiece — add .defaultToSpeaker option for speaker output.
- Add .allowBluetooth for AirPods and Bluetooth headset recording.

### .record

Use for: recording-only apps where you don't need playback during the session.
- Simplest — no output routing decisions needed.
- Cannot play audio while in this category.

---

## 7. CoreMIDI vs Wrapper Library

### CoreMIDI (Direct)

Pros:
- Zero dependencies
- Full access to all MIDI capabilities
- MIDI 2.0 support via MIDIInputPortCreateWithProtocol
- Ships with every iOS device

Cons:
- C API in Swift — MIDIClientRef, MIDIPortRef, pointer manipulation
- Verbose setup (~30 lines for basic receive)
- Easy to get threading wrong
- No built-in MIDI file parsing or event scheduling

### Wrapper Libraries (AudioKit MIDI, CoreMIDI-Swift)

Pros:
- Cleaner Swift API
- Handle threading automatically
- Often include MIDI file read/write
- Better abstractions for common patterns

Cons:
- Third-party dependency
- May lag behind CoreMIDI API updates
- Less control for edge cases

### Decision Rule

Use **CoreMIDI directly** when:
- Building a shipping app and want zero audio dependencies
- You need MIDI 2.0 or advanced MIDI routing
- The threading patterns in this skill are comfortable

Use a **wrapper** when:
- Rapid prototyping or building a demo
- You need MIDI file parsing (CoreMIDI has no SMF reader)
- Your team is not familiar with CoreMIDI's C API

---

## 8. Mono vs Stereo Recording

| Criterion | Mono (1 channel) | Stereo (2 channels) |
|-----------|-----------------|---------------------|
| File size | Half of stereo | 2x mono |
| CPU/memory | Lower | Higher |
| Voice recording quality | Sufficient | Overkill for voice |
| Music recording quality | Acceptable | Required for stereo instruments |
| SoundAnalysis compatibility | Yes (natively) | Yes (stereo input) |
| Speech recognition | Mono preferred | Stereo accepted |

### Decision Rule

Use **mono** for:
- Voice memos, podcast recordings (single speaker), dictation
- Any scenario where reducing file size matters
- Sending audio to Speech framework (speech is inherently mono)

Use **stereo** for:
- Recording musical instruments or live music
- Sound design recordings where stereo field matters
- When the user's recording environment has meaningful stereo information
- Music apps where the artist cares about stereo width

### Settings Examples

```swift
// Mono AAC (voice, podcast)
let monoSettings: [String: Any] = [
    AVFormatIDKey: Int(kAudioFormatMPEG4AAC),
    AVSampleRateKey: 44100,
    AVNumberOfChannelsKey: 1,
    AVEncoderAudioQualityKey: AVAudioQuality.high.rawValue
]

// Stereo lossless (music, mastering)
let stereoSettings: [String: Any] = [
    AVFormatIDKey: Int(kAudioFormatLinearPCM),
    AVSampleRateKey: 48000,
    AVNumberOfChannelsKey: 2,
    AVLinearPCMBitDepthKey: 24,
    AVLinearPCMIsFloatKey: false
]
```
