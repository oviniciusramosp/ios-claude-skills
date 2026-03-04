# iOS Claude Skills

Native Claude Code skills for iOS development with SwiftUI, RealityKit, ARKit, and audio frameworks.

## Installation

Copy the skill folders into your Claude skills directory:

```bash
# Global (all projects):
cp -r ios-swiftui-core ios-ar-games ios-audio-music ~/.claude/skills/

# Or project-specific:
cp -r ios-swiftui-core ios-ar-games ios-audio-music .claude/skills/
```

Claude will auto-activate the relevant skill based on the task context.

---

## Skills

### `ios-swiftui-core`
Full iOS platform layer for SwiftUI apps.

**Auto-activates for:** SwiftData, CoreLocation, MapKit, WeatherKit, WidgetKit, Vision/CoreML, Foundation Models (iOS 26+), camera, capabilities/entitlements, Swift concurrency, Canvas/particles, forms/focus, accessibility.

**References (11 files):**
- `swiftdata.md` — @Model, @Query, ModelContainer, relationships, CloudKit sync
- `concurrency.md` — @MainActor, nonisolated, async let, TaskGroup, actors
- `platform-apis.md` — CoreLocation, MapKit (custom Annotation, MKDirections), WeatherKit, WidgetKit, Vision, CoreImage, Foundation Models, Camera
- `capabilities.md` — entitlements XML, permission keys, pbxproj
- `accessibility.md` — VoiceOver, @ScaledMetric, Reduce Motion, Dynamic Type
- `forms-focus.md` — @FocusState enum chaining, submitLabel, sheet(item:), fullScreenCover
- `canvas-particles.md` — Canvas drawing, TimelineView, particle systems
- `anti-patterns.md` — 18 WRONG/RIGHT examples
- `decisions.md` — 6 decision trees
- `sharp-edges.md` — 10 deep-dive prose edges

---

### `ios-ar-games`
ARKit, RealityKit, Metal, and game development.

**Auto-activates for:** ARKit experiences, RealityKit entities/systems, Metal GPU rendering, game loops, physics simulation, character controllers, RoomPlan, Apple Pencil, PencilKit.

**References (10 files):**
- `arkit.md` — ARSession, plane detection, image tracking, raycasting
- `realitykit.md` — Entity/Component, ModelEntity, AnchorEntity, ECS systems
- `game-performance.md` — frame budget, LOD, occlusion culling, Instruments
- `physics.md` — PhysicsBodyComponent, CollisionComponent, joints, force effects
- `metal.md` — MTLDevice, render pipeline, shaders, compute kernels
- `roomplan.md` — RoomCaptureView, RoomCaptureSession, USDZ export
- `pencil-touch.md` — Apple Pencil pressure/tilt/azimuth, PencilKit, coalesced touches
- `anti-patterns.md`, `decisions.md`, `sharp-edges.md`

---

### `ios-audio-music`
AVFoundation, AVAudioEngine, CoreMIDI, SoundAnalysis, ShazamKit, Speech.

**Auto-activates for:** recording apps, music players, audio effects chains, MIDI instruments, sound classifiers, voice recognition.

**References (9 files):**
- `avaudiorecorder.md` — AVAudioRecorder setup, permissions, file formats
- `avaudioengine.md` — nodes, connections, effects chain, real-time rendering
- `coremidi.md` — MIDIClientCreate, input/output ports, note numbers
- `soundanalysis.md` — SNClassifySoundRequest, SNAudioStreamAnalyzer, CoreML models
- `shazamkit.md` — SHSession, custom catalog, match results
- `speech.md` — SFSpeechRecognizer, live audio recognition, on-device mode
- `anti-patterns.md`, `decisions.md`, `sharp-edges.md`

---

## Skill Format

Skills follow the native Claude Code format: `SKILL.md` with YAML frontmatter + `references/` subfolder.

```
skill-name/
├── SKILL.md          # frontmatter (name, description) + rules + workflow
└── references/       # deep-dive topic files loaded on demand
    ├── topic.md
    └── ...
```

The `description` field in `SKILL.md` frontmatter is what Claude uses for auto-activation.
