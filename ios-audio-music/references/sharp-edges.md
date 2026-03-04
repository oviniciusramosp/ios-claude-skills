# iOS Audio & Music Sharp Edges

Deep-dive prose on the trickiest pitfalls in iOS audio development. These are the problems that bite even experienced iOS engineers.

---

## 1. The Audio Thread Rule

### Why AVAudioEngine Tap Closures Crash When They Touch Swift Concurrency Naively

When you call `engine.inputNode.installTap(onBus:bufferSize:format:block:)`, the block you provide is not called on the main thread, the main actor, or any thread managed by Swift's cooperative concurrency system. It is called on a **real-time audio render thread** — a high-priority thread that the operating system schedules with strict timing guarantees.

This thread exists inside a real-time audio context. The OS guarantees it will be scheduled at precise intervals regardless of what the rest of the system is doing. To maintain this guarantee, the thread operates under severe constraints:

**What you must NEVER do on the audio render thread:**
- Lock a mutex or take any lock (this blocks, which defeats the real-time guarantee)
- Allocate memory on the heap (Swift's allocator takes a lock internally)
- Call any Objective-C messaging that might allocate or take a lock
- Write to a Swift `@Observable` property (the observation infrastructure takes locks)
- Call `DispatchQueue.main.async {}` (this takes a lock on the main run loop)
- Throw or catch Swift errors
- Call `Task { @MainActor in }` directly from inside the tap (creating a Task allocates memory)
- Access a `@Published` property or fire a `NotificationCenter` post

**Why this causes crashes or data races:**

Swift's `@Observable` macro instruments property setters with observation tracking code that takes a lock. If your tap closure writes to an observed property, it attempts to take this lock from the real-time thread. If the main thread holds that lock at the same moment, the real-time thread blocks — which the OS cannot allow. The result is either a deadlock or undefined behavior that manifests as EXC_BAD_ACCESS.

**The correct bridge pattern:**

```swift
private let processingQueue = DispatchQueue(label: "com.app.audio.processing", qos: .userInitiated)

input.installTap(onBus: 0, bufferSize: 4096, format: format) { [weak self] buffer, time in
    // Step 1: Offload to a serial non-real-time queue immediately
    // processingQueue.async is lock-free from the caller's perspective
    // (it enqueues a work item without blocking the calling thread)
    self?.processingQueue.async {
        // Step 2: Do work on the serial queue
        let level = Self.computeLevel(buffer)
        // Step 3: Jump to MainActor for UI updates
        Task { @MainActor in
            self?.levelMeter = level
        }
    }
}
```

The `[weak self]` is essential — a strong capture creates a retain cycle between the tap closure (held by the engine) and self (which holds the engine).

**Why not DispatchQueue.main.async directly?**

`DispatchQueue.main.async` is not a real-time-safe operation. It takes a lock on the main dispatch queue's internal data structure. While this rarely causes an actual deadlock, it is a real-time violation — a potential priority inversion — and is explicitly documented as prohibited in Apple's Core Audio documentation.

---

## 2. The removeTap Requirement

### What the Assertion Failure Looks Like and Exactly When to Call It

If you call `engine.stop()` while a tap is installed on the input node, AVAudioEngine fires an internal assertion:

```
Assertion failed: (tapCount == 0), function ~AVAudioEngine(), file AVAudioEngine.mm
```

Or, in newer OS versions:
```
*** Assertion failure in -[AVAudioEngine stop], AVAudioEngine.mm
required condition is false: _tapCount > 0
```

The crash occurs inside AVAudioEngine's cleanup path. When you stop the engine, it needs to tear down its internal rendering graph. Part of this teardown verifies that all taps have been removed before the render thread is stopped. If a tap is still installed, the assertion fires.

**When must you call removeTap?**

Whenever you call `engine.stop()`, `removeTap(onBus:)` must have been called on every bus that has a tap. The correct order is rigid:

```swift
// CORRECT ORDER — always:
engine.inputNode.removeTap(onBus: 0)  // 1st
engine.stop()                          // 2nd
```

This applies in every shutdown path:
- `deinit` of your audio manager class
- App going to background (if you stop audio on background)
- Error recovery (engine failure — recreate the engine)
- User tapping "Stop recording"
- Switching between recording modes

**What if I'm not sure a tap is installed?**

`removeTap(onBus:)` is safe to call when no tap is installed. It is a no-op in that case. Call it unconditionally before every `engine.stop()`.

```swift
func teardownEngine() {
    engine.inputNode.removeTap(onBus: 0)  // Safe even if no tap installed
    engine.stop()
}
```

**Multiple taps on different buses?**

If you have taps on multiple buses (e.g., both bus 0 and bus 1), remove all of them:

```swift
engine.inputNode.removeTap(onBus: 0)
engine.inputNode.removeTap(onBus: 1)
engine.stop()
```

---

## 3. Hardware vs Requested Sample Rate

### Why You Must Use inputNode.outputFormat(forBus: 0) Instead of Hardcoded 44100

The sample rate is not a choice you make — it is a property of the hardware. Different iPhone models, connected audio devices, and system configurations produce different sample rates:

- Most iPhone hardware: **48000 Hz** (not 44100)
- Some older configurations: 44100 Hz
- Connected USB audio interface: device-specific (44100, 48000, 88200, 96000, etc.)
- AirPods: variable, negotiated by the system

**What happens when you hardcode 44100:**

```swift
// Wrong — assumes 44100
let format = AVAudioFormat(standardFormatWithSampleRate: 44100, channels: 1)!
engine.inputNode.installTap(onBus: 0, bufferSize: 4096, format: format) { buffer, _ in
    // If hardware runs at 48000, AVAudioEngine either:
    // a) Inserts a sample rate converter (quality loss, latency)
    // b) Fires an assertion: "required condition is false: format.sampleRate == ..."
    // c) Produces audio that's pitch-shifted by 48000/44100 ratio
}
```

**The correct approach — always query the hardware:**

```swift
let input = engine.inputNode
// This returns the ACTUAL hardware format — sample rate, channel count, interleaving
let format = input.outputFormat(forBus: 0)

input.installTap(onBus: 0, bufferSize: 4096, format: format) { buffer, time in
    // buffer.format.sampleRate == actual hardware rate
    // No conversion needed, no quality loss
}
```

**When building PCM buffers for playback, match the engine's format:**

```swift
let engineFormat = engine.mainMixerNode.outputFormat(forBus: 0)
// Use engineFormat.sampleRate when generating sine waves or any PCM data
let buffer = makeSineBuffer(frequency: 440, sampleRate: engineFormat.sampleRate)
```

**Why does this matter for SoundAnalysis and Speech?**

Both `SNAudioStreamAnalyzer` and `SFSpeechAudioBufferRecognitionRequest` are initialized with a specific format. If you initialize them with a hardcoded 44100 format but the hardware produces 48000 Hz buffers, the analyzer receives mismatched data. The result is degraded accuracy or crashes.

```swift
// WRONG
let analyzer = SNAudioStreamAnalyzer(format: AVAudioFormat(standardFormatWithSampleRate: 44100, channels: 1)!)

// RIGHT
let actualFormat = engine.inputNode.outputFormat(forBus: 0)
let analyzer = SNAudioStreamAnalyzer(format: actualFormat)
```

---

## 4. Audio Session Interruption Recovery

### What Happens During a Phone Call and How to Resume

When an incoming phone call arrives while your app is playing audio, iOS dispatches an `AVAudioSession.interruptionNotification` with type `.began`. At this point:

1. Your audio session is deactivated by the system
2. AVAudioEngine stops rendering (the render thread is suspended)
3. Your `AVAudioPlayerNode` or `AVAudioRecorder` is paused
4. Nothing in your code is called automatically — you must handle this

When the call ends, iOS dispatches another notification with type `.ended`. This notification includes a `shouldResume` option in its userInfo. If `shouldResume` is true, it means the system thinks it's appropriate to resume audio. However:

- You still need to reactivate the audio session
- You may need to restart the AVAudioEngine (it may need to be restarted after interruption)
- You need to resume AVAudioPlayerNode manually

**The complete interruption handler:**

```swift
NotificationCenter.default.addObserver(
    forName: AVAudioSession.interruptionNotification,
    object: AVAudioSession.sharedInstance(),
    queue: .main
) { [weak self] notification in
    guard let self else { return }
    guard let typeValue = notification.userInfo?[AVAudioSessionInterruptionTypeKey] as? UInt,
          let type = AVAudioSession.InterruptionType(rawValue: typeValue) else { return }

    switch type {
    case .began:
        // Interruption started — pause everything
        self.player.pause()
        self.wasPlayingBeforeInterruption = self.isPlaying
        self.isPlaying = false

    case .ended:
        let optionsValue = notification.userInfo?[AVAudioSessionInterruptionOptionKey] as? UInt
        let options = AVAudioSession.InterruptionOptions(rawValue: optionsValue ?? 0)

        if options.contains(.shouldResume) && self.wasPlayingBeforeInterruption {
            do {
                // Reactivate the session
                try AVAudioSession.sharedInstance().setActive(true)
                // Restart engine if needed (some interruptions stop it)
                if !self.engine.isRunning {
                    try self.engine.start()
                }
                // Resume player
                self.player.play()
                self.isPlaying = true
            } catch {
                // Handle failure to restart
            }
        }

    @unknown default: break
    }
}
```

**What about headphone unplugging?**

When AirPods or wired headphones are disconnected, iOS dispatches `AVAudioSession.routeChangeNotification` with reason `.oldDeviceUnavailable`. The standard iOS behavior (followed by all Apple apps) is to pause — never automatically switch to speaker and continue playing. Users find it jarring and potentially embarrassing if audio blasts from the speaker unexpectedly.

```swift
NotificationCenter.default.addObserver(
    forName: AVAudioSession.routeChangeNotification,
    object: nil,
    queue: .main
) { [weak self] notification in
    guard let reason = notification.userInfo?[AVAudioSessionRouteChangeReasonKey] as? UInt,
          AVAudioSession.RouteChangeReason(rawValue: reason) == .oldDeviceUnavailable else { return }
    self?.player.pause()
    self?.isPlaying = false
}
```

---

## 5. SoundAnalysis Serial Queue Requirement

### What "Not Thread-Safe" Means in Practice

Apple's documentation for `SNAudioStreamAnalyzer` states that it is not thread-safe. This means its internal state is modified without locking on the assumption that all calls come from a single thread. If two threads call `analyze(_:atAudioFramePosition:)` simultaneously, they corrupt the analyzer's internal state.

The AVAudioEngine tap fires the callback from the audio render thread. If you call `analyze()` directly from the tap closure, you are calling it from a potentially inconsistent context. Worse, if you also call `analyzer.add(_:withObserver:)` from a different thread (say, the main thread while setting up), you have a concurrent modification.

**What the corruption looks like:**

- EXC_BAD_ACCESS inside `SoundAnalysis` private framework code — no source available, impossible to debug
- Intermittent wrong classifications
- Occasional nil crashes on internal pointers

These bugs are nearly impossible to reproduce reliably in a unit test environment.

**The fix — a dedicated serial queue:**

```swift
private let analysisQueue = DispatchQueue(label: "com.app.sound.analysis", qos: .userInitiated)

func start(engine: AVAudioEngine) throws {
    let input = engine.inputNode
    let format = input.outputFormat(forBus: 0)

    // Create analyzer on the analysis queue to establish it as the "home" thread
    analysisQueue.sync {
        self.analyzer = SNAudioStreamAnalyzer(format: format)
    }

    // Also add the request on the analysis queue
    let request = try SNClassifySoundRequest(classifierIdentifier: .version1)
    analysisQueue.sync {
        try? self.analyzer?.add(request, withObserver: self)
    }

    input.installTap(onBus: 0, bufferSize: 8192, format: format) { [weak self] buffer, time in
        // All analyze() calls through the same serial queue
        self?.analysisQueue.async {
            self?.analyzer?.analyze(buffer, atAudioFramePosition: time.sampleTime)
        }
    }
}
```

The `SNResultsObserving` delegate methods (`request(_:didProduce:)`) are also called on the analysis queue, not the main thread. This is why those methods must be `nonisolated` and bounce UI updates to `@MainActor`.

---

## 6. ShazamKit iOS 17 Simplification

### Before vs After API Comparison

**Before iOS 17 (iOS 15–16) — SHSession + SHSignatureGenerator:**

```swift
// Everything is manual:
class OldShazam: SHSessionDelegate {
    let session = SHSession()
    let engine = AVAudioEngine()
    var generator = SHSignatureGenerator()

    func start() throws {
        session.delegate = self
        let input = engine.inputNode
        let format = input.outputFormat(forBus: 0)
        // Must install tap manually
        input.installTap(onBus: 0, bufferSize: 8192, format: format) { [weak self] buffer, time in
            // Must feed generator manually — can throw, must try?
            try? self?.generator.append(buffer, at: time)
        }
        try engine.start()
        // Must decide when to stop and generate signature
        DispatchQueue.main.asyncAfter(deadline: .now() + 5) { self.matchNow() }
    }

    func matchNow() {
        engine.inputNode.removeTap(onBus: 0)
        engine.stop()
        guard let sig = try? generator.signature() else { return }
        session.match(sig)  // Async via delegate
    }

    // Delegate on unknown background thread
    func session(_ session: SHSession, didFind match: SHMatch) { ... }
    func session(_ session: SHSession, didNotFindMatchFor sig: SHSignature, error: Error?) { ... }
}
```

**After iOS 17 (SHManagedSession) — 3 lines:**

```swift
// SHManagedSession handles everything:
// - Microphone permission request
// - Audio session configuration
// - Engine setup and teardown
// - Signature generation
// - Matching

guard #available(iOS 17.0, *) else { return }
let session = SHManagedSession()
let result = await session.result()  // Single async call, no delegates needed

switch result {
case .match(let match):
    let item = match.mediaItems.first
    // item.title, item.artist, item.artworkURL, item.appleMusicURL, item.genres
case .noMatch(_):
    break
case .error(let error, _):
    break
}
```

**Key differences:**

| Aspect | iOS 15-16 | iOS 17+ |
|--------|----------|---------|
| Microphone setup | Manual | Automatic |
| Audio session | Manual | Automatic |
| Engine/tap | Manual | Automatic |
| Signature timing | Manual decision | Automatic |
| Result delivery | Delegate callbacks | async/await |
| Cancellation | Stop engine + remove tap | session.cancel() |

Always wrap `SHManagedSession` in `#available(iOS 17.0, *)`. For apps supporting iOS 15-16, implement both code paths.

---

## 7. Background Audio Double Gate

### setCategory(.playback) Alone Is Not Enough

Background audio on iOS is gated by two independent mechanisms:

**Gate 1: AVAudioSession category**
`setCategory(.playback)` tells the operating system that your audio is intentional playback (not accidental). This alone does not grant background execution.

**Gate 2: UIBackgroundModes entitlement**
The `UIBackgroundModes` array in `Info.plist` must contain `"audio"`. This is a protected entitlement that tells the App Store reviewer your app has a legitimate reason to continue running audio in the background.

**What happens when only one gate is open:**

- Only `setCategory(.playback)`, no `UIBackgroundModes`: Audio stops when the user switches apps or locks the device. No crash, no error — just silence.
- Only `UIBackgroundModes audio`, no `setCategory(.playback)`: Background execution is available, but the system may still suspend audio depending on other factors.

**How to add the Background Mode in Xcode:**

1. Select your app target
2. Go to "Signing & Capabilities"
3. Click "+ Capability"
4. Add "Background Modes"
5. Check "Audio, AirPlay, and Picture in Picture"

This automatically adds to `Info.plist`:
```xml
<key>UIBackgroundModes</key>
<array>
    <string>audio</string>
</array>
```

**In code:**

```swift
// This alone is NOT sufficient for background audio:
try session.setCategory(.playback)
try session.setActive(true)

// BOTH the code above AND the UIBackgroundModes entitlement are required.
```

**Testing background audio:**

Do not test background audio in the simulator — it does not accurately replicate background behavior. Always test on a real device: start audio, press the Home button or lock the screen, and verify audio continues.

---

## 8. CoreMIDI Callback Threading

### Why MIDIInputPortCreateWithProtocol Callbacks Are on a Background Thread

CoreMIDI is a system-level framework that manages MIDI hardware at the OS level. When a MIDI device sends a message, the OS receives it at the kernel level and dispatches it to registered MIDI clients through CoreMIDI's internal thread pool. The callback you provide to `MIDIInputPortCreateWithProtocol` is invoked on one of these system MIDI threads — a background thread over which you have no control.

This has the same implications as the audio render thread rule:

**You must not:**
- Write to `@Observable` properties directly
- Call any function that takes a lock
- Interact with UIKit or SwiftUI
- Call Swift actor-isolated functions directly

**The bridging pattern for CoreMIDI:**

```swift
MIDIInputPortCreateWithProtocol(
    client,
    "InputPort" as CFString,
    ._1_0,
    &inputPort
) { [weak self] eventList, srcConnRefCon in
    // We are on a CoreMIDI system thread

    // Parse the MIDI event immediately (no allocations, no locks)
    let word0 = eventList.pointee.packet.words.0
    let status = UInt8((word0 >> 16) & 0xFF)
    let note   = UInt8((word0 >> 8) & 0xFF)
    let vel    = UInt8(word0 & 0xFF)
    let isOn   = (status & 0xF0) == 0x90 && vel > 0

    // Bridge to MainActor for state update
    // Task creation is safe here because we are not on a real-time audio thread —
    // CoreMIDI threads are background threads, not real-time render threads.
    // Task { } can allocate memory on CoreMIDI threads (unlike audio render threads).
    Task { @MainActor in
        self?.lastNote = MIDINote(number: note, velocity: vel, isOn: isOn)
    }
}
```

**Important distinction — CoreMIDI vs audio render thread:**

CoreMIDI callbacks are on a *background* system thread. This is less restrictive than the audio render thread. On a CoreMIDI callback thread, you *can* create a `Task {}` directly (which allocates memory). This is different from `installTap` callbacks where creating a `Task` directly is forbidden.

The rule of thumb:
- `installTap` (audio render thread): Cannot allocate, cannot create Task directly, must use processingQueue.async first
- CoreMIDI callback (background system thread): Can create Task directly, but must not update @Observable without MainActor

**Why the deprecated `MIDIInputPortCreate` makes threading worse:**

The old API uses a C function pointer callback (`MIDIReadProc`) which cannot capture Swift context. This forced developers to use a `refCon` void pointer and unsafe type casting to access their objects — a pattern prone to memory safety errors. The new block-based `MIDIInputPortCreateWithProtocol` API accepts a Swift closure that captures context naturally and safely.
