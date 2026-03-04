# CoreMIDI Reference

Modern CoreMIDI client creation, input port with protocol, source connection, packet parsing, note detection.

---

## Full Client + Port Setup

```swift
import CoreMIDI

class MIDIManager {
    private var client: MIDIClientRef = 0
    private var inputPort: MIDIPortRef = 0

    // MARK: - Setup

    func setup() {
        // Create MIDI client (block called on MIDI thread — safe to ignore for most apps)
        MIDIClientCreateWithBlock("com.app.midi.client" as CFString, &client) { _ in }

        // Create input port using modern protocol API (iOS 14+)
        // ._1_0 = MIDI 1.0 packets; ._2_0 = MIDI 2.0 Universal MIDI Packets
        MIDIInputPortCreateWithProtocol(
            client,
            "com.app.midi.input" as CFString,
            ._1_0,
            &inputPort
        ) { [weak self] eventList, srcConnRefCon in
            // CoreMIDI background system thread — NOT the audio render thread
            // Task creation is allowed here (unlike installTap closures)
            self?.handleEventList(eventList)
        }

        connectAllSources()
    }

    // MARK: - Source Connection

    func connectAllSources() {
        let sourceCount = MIDIGetNumberOfSources()
        for i in 0..<sourceCount {
            let source = MIDIGetSource(i)
            MIDIPortConnectSource(inputPort, source, nil)
        }
    }

    // MARK: - Event Parsing

    private func handleEventList(_ eventList: UnsafePointer<MIDIEventList>) {
        var iterator = eventList.pointee.makeIterator()
        while let packet = iterator.next() {
            parsePacket(packet)
        }
    }

    private func parsePacket(_ packet: MIDIEventPacket) {
        // word0 encodes the Universal MIDI Packet for MIDI 1.0
        let word0 = packet.words.0
        let status = UInt8((word0 >> 16) & 0xFF)
        let data1  = UInt8((word0 >> 8) & 0xFF)   // note number or CC number
        let data2  = UInt8(word0 & 0xFF)           // velocity or CC value

        let messageType = status & 0xF0
        let channel     = status & 0x0F            // MIDI channel 0-15

        switch messageType {
        case 0x90:  // Note On (vel=0 is treated as Note Off by convention)
            let isNoteOn = data2 > 0
            Task { @MainActor in
                if isNoteOn {
                    // Handle note on: note=data1, velocity=data2
                } else {
                    // Handle note off
                }
            }
        case 0x80:  // Note Off
            Task { @MainActor in /* handle note off: note=data1 */ }
        case 0xB0:  // Control Change
            Task { @MainActor in /* cc=data1, value=data2 */ }
        case 0xE0:  // Pitch Bend (14-bit value in data1+data2)
            let bend = (Int(data2) << 7) | Int(data1)  // 0–16383, center=8192
            Task { @MainActor in /* handle bend */ }
        case 0xC0:  // Program Change
            Task { @MainActor in /* program=data1 */ }
        default:
            break
        }
    }

    // MARK: - Teardown

    func teardown() {
        MIDIPortDispose(inputPort)
        MIDIClientDispose(client)
    }
}
```

---

## Note Number Reference

| Note | MIDI # | Note | MIDI # | Note | MIDI # |
|---|---|---|---|---|---|
| C4 (Middle C) | 60 | C5 | 72 | C3 | 48 |
| D4 | 62 | D5 | 74 | D3 | 50 |
| E4 | 64 | E5 | 76 | E3 | 52 |
| F4 | 65 | F5 | 77 | F3 | 53 |
| G4 | 67 | G5 | 79 | G3 | 55 |
| A4 (440 Hz) | 69 | A5 | 81 | A3 | 57 |
| B4 | 71 | B5 | 83 | B3 | 59 |

Formula: `frequency = 440.0 * pow(2.0, Double(note - 69) / 12.0)`

---

## Common CC Numbers

| CC | Function |
|---|---|
| 1 | Modulation Wheel |
| 7 | Volume |
| 10 | Pan |
| 11 | Expression |
| 64 | Sustain Pedal (>63 = on) |
| 74 | Filter Cutoff |
| 71 | Filter Resonance |
| 123 | All Notes Off |

---

## Threading Rules

CoreMIDI callbacks run on a **background system thread** — not the audio render thread.

This is less restrictive than the audio render thread:
- `Task { @MainActor in }` is allowed directly (Task creation allocates memory, safe on CoreMIDI thread)
- You must NOT write to `@Observable` properties directly (still needs MainActor)
- You CAN do light computation before bridging to MainActor

Contrast with `installTap` (audio render thread):
- `Task {}` directly is FORBIDDEN (allocates memory)
- Must use `processingQueue.async` first, then `Task { @MainActor in }`

---

## Detecting Virtual MIDI Sources

```swift
// List all available MIDI sources (hardware + virtual)
func listSources() -> [(name: String, ref: MIDIEndpointRef)] {
    (0..<MIDIGetNumberOfSources()).compactMap { i in
        let source = MIDIGetSource(i)
        var name: Unmanaged<CFString>?
        MIDIObjectGetStringProperty(source, kMIDIPropertyName, &name)
        let displayName = (name?.takeRetainedValue() as String?) ?? "Unknown"
        return (displayName, source)
    }
}

// Connect to a specific source by ref
func connect(to source: MIDIEndpointRef) {
    MIDIPortConnectSource(inputPort, source, nil)
}

// Disconnect
func disconnect(from source: MIDIEndpointRef) {
    MIDIPortDisconnectSource(inputPort, source)
}
```

---

## Key Rules

- Use `MIDIInputPortCreateWithProtocol` (iOS 14+) — the old `MIDIInputPortCreate` is deprecated and lacks MIDI 2.0 support.
- Velocity 0 on a Note On (0x90) message is standard MIDI's shorthand for Note Off — always check `vel > 0`.
- CoreMIDI requires no special Info.plist permissions — MIDI hardware access is automatic.
- Call `MIDIPortDispose` and `MIDIClientDispose` in deinit or teardown to release resources.
