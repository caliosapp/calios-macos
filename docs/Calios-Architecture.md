# Calios — Architecture

**Version:** 0.1 (derived from PRD v0.2, 2026-05-27)
**Status:** Implementation-ready design for v1 — solo, full-time build
**Scope:** v1 (walking skeleton → full v1), with documented extension seams for
v1.1 (per-speaker diarization), Phase 2 (cloud / WhisperKit plug-ins), and a
forward-compat note for the Phase-3 knowledge graph (its own PRD, PRD §13 #11).

This document turns the PRD into a buildable design: module layout, the core
protocols, concrete data flows, the SQLite schema, the concurrency model, and a
milestone sequence. It is clean-slate; the existing SFSpeechRecognizer prototype
is treated only as a migration note (§14).

---

## 1. Principles & technical baseline

The architecture exists to serve four PRD commitments, in priority order:

1. **Local-first & verifiable.** No network on the default path. All processing,
   storage, and deletion happen on-device; the only egress is the opt-in BYO-API
   notes call and (Phase 2) opt-in cloud ASR. Everything is structured so an
   auditor can confirm this by reading one capture module and one network module.
2. **Pluggable.** Transcription, notes generation, and export are protocol
   boundaries with a registry, so engines are swappable and community-contributable
   (PRD §7.7, §8.2). The default implementations are just the first registered ones.
3. **Native & small.** Swift/SwiftUI, system frameworks first (SpeechAnalyzer,
   Foundation Models, Core Audio, ScreenCaptureKit). One third-party runtime
   dependency in v1 (GRDB for SQLite/FTS5). No Electron, no Python, no Ollama.
4. **No jank in the core flow.** capture → live transcript → notes is the one path
   that must feel instant (PRD §14.3). The concurrency model (§10) is designed
   around that, especially the realtime audio thread and the volatile-segment UI.

**Baseline**

| Choice | Value | Rationale |
|---|---|---|
| Language | Swift 6, **strict concurrency** | Compiler-checked data-race safety across the audio/transcription actors. |
| UI | SwiftUI + targeted AppKit bridges | `MenuBarExtra` / `Window` scenes; `NSPanel` for the floating live panel (§9). |
| Min OS | macOS 26 | PRD §9 — guarantees SpeechAnalyzer streaming + Foundation Models + process taps. |
| App style | `LSUIElement` (agent app, no Dock icon) | Menu-bar-primary per PRD §9. Main window opened on demand. |
| Persistence | SQLite via **GRDB.swift** (MIT) + FTS5 | PRD §9 decision; GRDB gives migrations, FTS5, and a typed Swift API. Markdown files remain source of truth. |
| Distribution | Developer-ID signed + notarized, unsandboxed | PRD §9. Source free to build; signed build is the paid open-core artifact (PRD §5). |

---

## 2. System context

```mermaid
flowchart TB
  subgraph macOS["macOS 26 system frameworks"]
    CA[Core Audio<br/>process taps]
    AE[AVAudioEngine<br/>mic]
    SA[SpeechAnalyzer /<br/>SpeechTranscriber]
    FM[Foundation Models]
    KC[Keychain]
  end

  subgraph Calios["Calios app (unsandboxed, LSUIElement)"]
    DET[Detection]
    CAP[Capture Engine]
    LTS[Live Transcription<br/>Session]
    NG[Notes Pipeline]
    LIB[Library / Index<br/>GRDB+FTS5]
    UI[UI: MenuBar · Window · Live Panel]
  end

  EXT[(Opt-in egress:<br/>BYO-API notes /<br/>Phase-2 cloud ASR)]
  FS[(Local disk:<br/>Meetings/ · Notes/ · calios.sqlite)]

  CA --> CAP
  AE --> CAP
  DET -.watches.-> CA
  CAP --> LTS
  LTS --> SA
  SA --> LTS
  LTS --> UI
  LTS --> NG
  NG --> FM
  NG -. opt-in .-> EXT
  NG --> LIB
  LIB <--> FS
  CAP --> FS
  UI <--> LIB
  NG -.uses key from.-> KC
```

The dashed edges are the only ones that ever leave the machine, and only when the
user opts in. They are isolated in `CaliosNotes` (API adapter) and, later,
`CaliosTranscription` (cloud adapters) — nowhere else.

---

## 3. Module / package layout (SPM)

A workspace of Swift packages plus one app target. Dependencies point inward to
`CaliosCore`; nothing depends on the app.

```
Calios.xcworkspace
├─ Calios (app target)            // scenes, lifecycle, onboarding, settings, DI wiring
└─ Packages/
   ├─ CaliosCore                  // domain models, protocols, registries. NO platform/UI deps.
   ├─ CaliosCapture               // CaptureEngine (process tap + mic), Detection, SCK fallback
   ├─ CaliosTranscription         // Transcriber protocol + SpeechAnalyzer impl; seams for WhisperKit/cloud
   ├─ CaliosNotes                 // NotesGenerator protocol + FoundationModels & API impls; templates; pipeline
   ├─ CaliosStorage               // GRDB library index, repositories, filesystem layout, migrations
   └─ CaliosUI                    // SwiftUI views + @Observable view models; the live-panel host
```

```mermaid
flowchart LR
  App --> CaliosUI
  App --> CaliosCapture
  App --> CaliosTranscription
  App --> CaliosNotes
  App --> CaliosStorage
  CaliosUI --> CaliosCore
  CaliosCapture --> CaliosCore
  CaliosTranscription --> CaliosCore
  CaliosNotes --> CaliosCore
  CaliosStorage --> CaliosCore
```

**Why this split:** `CaliosCore` defines the protocols (`Transcriber`,
`NotesGenerator`, `Exporter`, `Diarizer`) and the shared value types; each engine
package implements them; the **app** registers concrete implementations into the
registries at launch. A contributor adding a new ASR backend touches one package
(`CaliosTranscription`) plus one registration line — the OSS contribution surface
PRD §7.7 calls for. Auditors verifying privacy read `CaliosCapture` (what's
captured) and the network adapters in `CaliosNotes`/`CaliosTranscription` (what
leaves).

**Dependency licenses** (MIT project, PRD §5/§13): GRDB.swift — MIT ✓.
WhisperKit (Phase 2) — MIT ✓. FluidAudio (v1.1) — Apache-2.0 ✓, pyannote weights
CC-BY-4.0 (attribution; verify before bundling, PRD §13 task 10′). System
frameworks: no dependency.

---

## 4. Core domain model (`CaliosCore`)

Plain value types, `Sendable`, `Codable`. Time is always **seconds from meeting
start** (`TimeInterval`) on one shared session clock (§7.3), so the two tracks and
the human notes align without ambiguity.

```swift
public struct MeetingID: Hashable, Codable, Sendable { public let raw: String } // ULID
public struct NoteID:    Hashable, Codable, Sendable { public let raw: String }
public struct FolderID:  Hashable, Codable, Sendable { public let raw: String }

public enum SpeakerSide: Hashable, Sendable, Codable {
    case you                 // mic track — always exactly one known speaker
    case others              // system track, undifferentiated (v1 default)
    case speaker(Int)        // per-speaker label (v1.1 diarization)
}

public struct TranscriptSegment: Identifiable, Sendable, Codable {
    public let id: UUID
    public let side: SpeakerSide
    public var text: String
    public let range: ClosedRange<TimeInterval>   // session-relative
    public var isFinal: Bool                      // false = volatile draft
    public var speakerLabel: String?              // user-renamed or v1.1 cluster name
}

public struct HumanNote: Identifiable, Sendable, Codable {
    public let id: UUID
    public var text: String
    public let timestamp: TimeInterval            // when the user typed it
}

// The Phase-3 seed — emitted by the notes pipeline, persisted as structured rows.
public struct StructuredFields: Sendable, Codable {
    public var decisions: [Decision]
    public var actionItems: [ActionItem]
    public var entities: [Entity]
    public var openQuestions: [String]
}
public struct Decision: Identifiable, Sendable, Codable {
    public let id: UUID; public var statement: String
    public var source: ClosedRange<TimeInterval>?
}
public struct ActionItem: Identifiable, Sendable, Codable {
    public let id: UUID; public var owner: String?; public var task: String
    public var due: Date?; public var source: ClosedRange<TimeInterval>?
}
public struct Entity: Identifiable, Sendable, Codable {
    public let id: UUID; public var name: String
    public enum Kind: String, Codable, Sendable { case person, project, company, topic }
    public var kind: Kind
}

public struct Meeting: Identifiable, Sendable, Codable {
    public let id: MeetingID
    public var title: String
    public let startedAt: Date
    public var duration: TimeInterval
    public var keepAudio: Bool
    public var detectedAppBundleID: String?       // responsible process, if detected
    public var locale: Locale
    public var templateID: String
}
```

---

## 5. Capture subsystem (`CaliosCapture`)

The scariest part of the build (PRD §13 task 6′), so it gets the most concrete
design and an explicit fallback.

### 5.1 Two sources, one clock

```mermaid
flowchart LR
  subgraph CaptureEngine [actor CaptureEngine]
    ST[SystemTapSource<br/>process tap + private<br/>aggregate device]
    MS[MicSource<br/>AVAudioEngine inputNode]
    CK[SessionClock]
  end
  ST -- TimedAudioBuffer(side:.others) --> SY[(system.caf)]
  ST -- TimedAudioBuffer(side:.others) --> SOUT([AsyncStream others])
  MS -- TimedAudioBuffer(side:.you) --> MY[(mic.caf)]
  MS -- TimedAudioBuffer(side:.you) --> MOUT([AsyncStream you])
  CK -. stamps .-> ST
  CK -. stamps .-> MS
```

- **System track:** `CATapDescription` (mono/stereo mixdown, **excluding Calios's
  own PID** so we never record our own playback) → `AudioHardwareCreateProcessTap`
  → a **private aggregate device** (`kAudioAggregateDeviceIsPrivateKey`) containing
  the tap → a HAL `AudioDeviceIOProc` that delivers PCM. Captures any app's output
  with **no Screen Recording permission** (target; verified in M0).
- **Mic track:** `AVAudioEngine.inputNode.installTap(onBus:bufferSize:format:)`.
- **One clock:** both sources stamp each buffer with a session-relative time
  derived from the device's `AudioTimeStamp` (host time → seconds since session
  start). This shared clock is what makes the You/Others merge (§7.4) and human-note
  alignment exact.

```swift
public struct TimedAudioBuffer: Sendable {
    public let side: SpeakerSide          // .you or .others
    public let pcm: AVAudioPCMBuffer
    public let start: TimeInterval        // session-relative
}

public actor CaptureEngine {
    public func start(keepAudio: Bool) async throws -> Tracks
    public func stop() async -> CapturedFiles   // paths to system.caf / mic.caf (deleted later per retention)
}
public struct Tracks: Sendable {
    public let you:    AsyncStream<TimedAudioBuffer>
    public let others: AsyncStream<TimedAudioBuffer>
}
```

### 5.2 Realtime-thread discipline (non-negotiable)

The HAL IOProc and the AVAudioEngine tap block run on **realtime audio threads**.
They must never allocate, lock, log, `await`, or touch Swift actors. Each callback
does only: copy the samples into a **pre-allocated lock-free SPSC ring buffer**,
and signal. A consumer `Task` drains the ring buffer and yields `TimedAudioBuffer`s
into the `AsyncStream` continuations (bounded, drop-oldest under impossible
backpressure). This is the single most important rule for "no jank" and stability.

### 5.3 The fork: file + recognizer

Each track is forked once, at the `AsyncStream` level: the live transcription
session (§7) consumes the stream for recognition, while a `TrackWriter` writes the
same buffers to `system.caf` / `mic.caf`. The files exist **only** to enable the
opt-in batch re-pass / v1.1 diarization and are deleted per retention (§11) — in
the default `keepAudio == false` case they're deleted immediately after the
transcript is finalized.

### 5.4 Fallback seam (pre-accepted, PRD §9/§13 #3)

`SystemTapSource` conforms to an internal `SystemAudioSource` protocol. If M0 shows
the process-tap path is unreliable or demands a permission on macOS 26, swap in
`SCKSystemAudioSource` (ScreenCaptureKit audio-only capture) — same
`AsyncStream<TimedAudioBuffer>` output, costing only the Screen Recording
permission. **No** virtual-device (BlackHole) path: it kills zero-setup.

---

## 6. Detection subsystem (`CaliosCapture`)

App-agnostic, **bidirectional** signal (PRD §6). Detection never starts capture on
its own; it raises a candidate that the start-behavior policy turns into a prompt /
auto-start / nothing.

```mermaid
stateDiagram-v2
  [*] --> Idle
  Idle --> MicHeld: another process holds input
  MicHeld --> Idle: input released
  MicHeld --> Candidate: concurrent far-end (system-output) audio detected\nAND responsible app not on suppression list
  Candidate --> Prompted: policy = detect-then-ask (default)
  Candidate --> Recording: policy = auto-start
  Prompted --> Recording: user accepts
  Prompted --> Dismissed: user declines
  Recording --> Idle: user stops / call ends
```

- **Mic-held signal:** observe per-process input via Core Audio
  (`kAudioProcessPropertyIsRunningInput` on the process objects;
  `kAudioHardwarePropertyProcessObjectList` for enumeration + change listeners).
- **Far-end signal:** the system tap is briefly sampled (or its level metered) to
  confirm output audio is actually flowing — this is what distinguishes a *meeting*
  from solo mic use.
- **Suppression list:** bundled set of solo-mic apps (Voice Memos, Dictation, Siri,
  QuickTime, system voice typing) keyed by bundle ID; user-extendable in settings.
- **Confidence signal (not a gate):** the responsible process's bundle ID. Known
  meeting apps (Zoom/Teams/Meet/Slack) → high confidence; unknown → still allowed
  if the bidirectional + suppression conditions hold.
- **In-person meetings** have no far-end track → never auto-detected → covered by
  manual start.

```swift
public protocol MeetingDetector: Sendable {
    var candidates: AsyncStream<MeetingCandidate> { get }   // emitted when conditions hold
}
public struct MeetingCandidate: Sendable {
    public let responsibleApp: String?     // bundle id
    public let confidence: Confidence      // .high (known app) / .normal
}
public enum StartPolicy: String, Codable { case ask, auto, manual }  // PRD §6 "Start behavior"
```

---

## 7. Transcription subsystem (`CaliosTranscription`)

### 7.1 The protocol (per-track, streaming)

A `Transcriber` transcribes **one** audio stream into volatile→finalized segments.
You/Others comes from running two of them and merging (§7.4) — the protocol itself
stays single-stream so engines are simple to contribute.

```swift
public protocol Transcriber: Sendable {
    static var id: String { get }                 // "apple.speechanalyzer", "whisperkit", "deepgram"
    var capabilities: TranscriberCapabilities { get }
    func transcribe(
        _ audio: AsyncStream<TimedAudioBuffer>,
        locale: Locale,
        contextualStrings: [String]               // light biasing (names, jargon)
    ) -> AsyncThrowingStream<TranscriptionEvent, Error>
}
public enum TranscriptionEvent: Sendable {
    case volatile(SegmentDraft)                   // provisional, will be replaced
    case finalized(SegmentDraft)                  // committed
}
public struct SegmentDraft: Sendable {
    public let text: String
    public let range: ClosedRange<TimeInterval>   // session-relative
}
public struct TranscriberCapabilities: Sendable {
    public let streaming: Bool
    public let onDevice: Bool
    public let languages: [Locale]
}
```

### 7.2 v1 implementation — `SpeechAnalyzerTranscriber`

Wraps macOS 26's `SpeechAnalyzer` + `SpeechTranscriber`:
- Build a `SpeechTranscriber(locale:transcriptionOptions:reportingOptions:…)`
  configured to report **volatile + finalized** results with audio time ranges.
- Add it to a `SpeechAnalyzer(modules:)`; feed our `AsyncStream<TimedAudioBuffer>`
  mapped to `AnalyzerInput(buffer:)`.
- Map each result to `.volatile`/`.finalized` on `result.isFinal`, converting the
  result's audio time range into session time via the buffer timestamps fed in.
- Ensure the locale's model is installed via `AssetInventory` (download-on-first-run
  if needed; surfaced in onboarding).
- Pass `contextualStrings` for light biasing (the only custom-vocabulary lever the
  new API offers — PRD §7.3).

### 7.3 Session clock & timestamping

The `CaptureEngine` session clock is the single source of truth. SpeechAnalyzer
reports timing relative to the audio it consumed; because we stamp every input
buffer with session time, mapping back is a constant offset per track. Both tracks
therefore land on the same axis.

### 7.4 You/Others merge — `LiveTranscriptionSession`

```swift
public actor LiveTranscriptionSession {
    // Drives two Transcribers (mic→.you, system→.others), merges into the store.
    public init(you: Transcriber, others: Transcriber, store: TranscriptStore)
    public func run(_ tracks: Tracks, locale: Locale, biasing: [String]) async throws
    public func finish() async -> [TranscriptSegment]   // finalized, time-ordered
}
```

Merge rules:
- Each side maintains at most **one trailing volatile draft**; a `.volatile` event
  replaces it; a `.finalized` event commits it as an immutable `TranscriptSegment`
  and clears the draft.
- Committed segments are inserted into a time-ordered list by `range.lowerBound`.
- The `TranscriptStore` (an `@Observable @MainActor` model) exposes
  `segments: [TranscriptSegment]` + the two live drafts, so the UI binds directly
  and only the tail re-renders (§9.3, §10).

### 7.5 Seams (deferred, no v1 code)

- **Batch re-pass** (opt-in, keep-audio): a `BatchTranscriber` variant
  (`WhisperKitTranscriber`) consumes the retained `.caf` files post-Stop and
  replaces the live transcript. Gated behind `keepAudio`. (PRD §7.2)
- **Cloud streaming** (Phase 2, opt-in): `DeepgramTranscriber` /
  `AssemblyAITranscriber` implement the same `Transcriber` protocol over WebSocket;
  they're the only other code that opens a socket, and only when explicitly chosen.
- **Cleanup pass** (opt-in): a post-finalization `TranscriptCleaner` (light-touch,
  per-segment, grounded) that writes `notes`-adjacent cleaned text while
  `transcript-raw.md` is always preserved (PRD §7.6).

---

## 8. Notes subsystem (`CaliosNotes`)

### 8.1 The protocol

```swift
public protocol NotesGenerator: Sendable {
    static var id: String { get }                 // "apple.foundationmodels", "api.anthropic", "api.openai"
    var leavesDevice: Bool { get }                 // true for API impls — surfaced in UI
    func generate(_ input: NotesInput) async throws -> NotesResult
}
public struct NotesInput: Sendable {
    public let transcript: [TranscriptSegment]     // with You/Others labels
    public let humanNotes: [HumanNote]             // first-class, always reflected
    public let template: Template
    public let locale: Locale
}
public struct NotesResult: Sendable {
    public let markdown: String                    // rendered notes
    public let structured: StructuredFields        // persisted for Phase 3
}
public struct Template: Sendable, Codable {        // PRD §8.2 — just schema + prompt
    public let id: String
    public let title: String
    public let sections: [String]
    public let promptFragment: String
}
```

### 8.2 Pipeline

```mermaid
flowchart TB
  IN[transcript + human notes + template] --> CHK{within model<br/>context?}
  CHK -- yes --> ONE[single pass]
  CHK -- no --> MR[map-reduce:<br/>chunk on speaker/time → summarize → synthesize]
  ONE --> GEN[NotesGenerator]
  MR --> GEN
  GEN --> STRUCT[structured fields<br/>guided generation]
  GEN --> MD[markdown render]
  STRUCT --> PERSIST[(SQLite rows)]
  MD --> FILE[(notes.md)]
```

- **Enrichment vs. summarize** (PRD §8.1): if `humanNotes` is non-empty, the prompt
  treats them as ground truth and steering ("what mattered / how to structure");
  otherwise it falls back to pure summarization.
- **Long meetings** (PRD §8.5): if the assembled prompt exceeds the model's context
  (especially the small on-device one), map-reduce — chunk on speaker/time
  boundaries, summarize each, synthesize against the template; action-item/decision
  extraction runs over the *full* set of chunk outputs so nothing late is dropped.

### 8.3 v1 implementations

- **`FoundationModelsNotesGenerator` (default, on-device).** Uses
  `LanguageModelSession`; structured fields via **guided generation** — `@Generable`
  Swift types mirroring `StructuredFields`, so the model returns typed
  decisions/actions/entities directly (no brittle JSON parsing). Small context →
  the map-reduce path runs with tighter chunks. `leavesDevice = false`.
- **`APINotesGenerator` (opt-in, BYO key).** `URLSession` to Anthropic/OpenAI; key
  from **Keychain** (§11). Larger context → fewer/no chunks, materially better
  synthesis (PRD §8.6). `leavesDevice = true` — the UI labels this and uses it for
  the regenerate nudge. This file + the cloud ASR adapters are the *only* network
  egress in the app.

### 8.4 Grounding, editing, regeneration (PRD §8.8)

- Prompts instruct "use only what the transcript supports; invent nothing." Tested
  explicitly (validation 8′).
- Generated `notes.md` is fully editable; edits persist.
- **Regeneration** is a first-class operation: re-run with a different template or
  after editing human notes, **without re-transcribing**. This is the exact vehicle
  for the BYO-API nudge (PRD §8.9): the notes view offers "regenerate with your
  key" once the on-device result is shown.

### 8.5 Templates in v1

Ship **Generic meeting** + **1:1** only (PRD §8.2/§8.9). Templates are data
(`Template` above), loaded from bundled JSON + a user templates directory — the
gallery is post-launch with no code change.

---

## 9. UI architecture (`CaliosUI` + app)

### 9.1 Three surfaces (PRD §9)

```swift
@main struct CaliosApp: App {
    var body: some Scene {
        MenuBarExtra("Calios", systemImage: "waveform") { MenuBarView() }   // status, start/stop, recents
        Window("Calios", id: "library") { LibraryView() }                   // opened on demand
        // Live panel is an NSPanel, not a Scene — see 9.2
    }
}
```
`Info.plist`: `LSUIElement = YES` (no Dock icon; window opens transiently).

### 9.2 The floating live panel

SwiftUI has no native non-activating floating utility panel, so it's an AppKit
bridge: an `NSPanel` subclass (`styleMask: [.nonactivatingPanel, .titled, .resizable, .utilityWindow]`,
`level = .floating`, `collectionBehavior` to follow across spaces), hosting
`NSHostingView(rootView: LivePanelView())`. A `LivePanelController` (owned by the
app) shows/hides it on recording start/stop. Closing the panel does **not** stop
recording (PRD §8.1).

### 9.3 Live panel content & the no-jank constraint

```
┌─ Live panel ───────────────┐
│ [ human notes editor ]     │  ← TextEditor; each edit timestamped into HumanNote
│····························│
│        You ▸  ┌─────────┐  │  ← two-sided chat: You right, Others left
│  ┌─────────┐  └─────────┘  │
│  │ Others  │     ┌──────┐  │
│  └─────────┘     │ …live │  │  ← trailing volatile bubble (italic/dimmed) until finalized
└────────────────────────────┘
```

The transcript can stream many updates/second. To keep it smooth: the committed
segments render in a `LazyVStack` keyed by stable `id` (no churn), and the **two
volatile drafts are isolated in their own small views** bound only to the draft
state — so a volatile update repaints one bubble, not the list. This is the
concrete mechanism behind PRD §14.3's "no jank in the live transcript."

### 9.4 Library / main window

Left sidebar (Home / All notes / Search + the folder tree) → note list → detail
with the **Notes ⇄ Transcript** toggle (PRD §8.7). The Transcript view reuses the
same two-sided chat component as the live panel (timestamped, selectable bubbles;
segment playback only if audio was kept). Search is an FTS5 query (§10.4 below /
§ schema). Drag-and-drop moves a note between folders = one index update, no file
move.

### 9.5 View models

`@Observable @MainActor` models (`TranscriptStore`, `LibraryModel`,
`RecordingModel`, `SettingsModel`). They depend on `CaliosCore` protocols, not
concrete engines, so previews and tests inject fakes.

---

## 10. Concurrency & data-flow model

```mermaid
flowchart LR
  RT["RT audio threads<br/>(IOProc / tap block)"] -->|copy to ring buffer| DR[drain Task]
  DR -->|yield| AS[AsyncStreams you/others]
  AS --> LTS[actor LiveTranscriptionSession]
  LTS --> TS["@MainActor TranscriptStore"]
  TS --> UIV[SwiftUI views]
  AS --> TW[TrackWriter Tasks → .caf]
  LTS -->|on Stop| NP[Notes pipeline Task]
  NP --> REPO[actor LibraryRepository → SQLite]
  REPO --> LM["@MainActor LibraryModel"]
```

Rules of the road:
- **`@MainActor`:** all SwiftUI views and view models.
- **`actor CaptureEngine`, `actor LiveTranscriptionSession`, `actor LibraryRepository`:**
  own their mutable state; cross-actor calls are `async`.
- **Realtime threads** never touch actors (see §5.2) — they only fill a lock-free
  ring buffer.
- **Backpressure:** `AsyncStream` continuations are bounded; the audio path prefers
  dropping the oldest buffer over blocking (it must never stall the RT thread).
- **Cancellation:** Stop cancels the capture/transcription Tasks cooperatively,
  then `finish()` flushes finalized segments before the notes Task runs.
- Strict concurrency (Swift 6) makes all of the above compiler-checked: every type
  crossing an actor boundary is `Sendable`.

---

## 11. Storage, retention & security (`CaliosStorage`)

### 11.1 Filesystem layout

```
~/Library/Application Support/Calios/
├─ calios.sqlite                 # library index (folders, notes, structured fields, FTS5)
├─ Meetings/<meetingID>/
│   ├─ meeting.json              # Meeting metadata (mirrors row; human-readable)
│   ├─ transcript.md             # finalized transcript (source of truth)
│   ├─ transcript-raw.md         # only when cleanup is on (PRD §7.6)
│   ├─ notes.md                  # generated/edited notes (source of truth)
│   ├─ humannotes.md             # in-meeting notes
│   ├─ system.caf / mic.caf      # ONLY if keepAudio; else deleted post-finalize
└─ Notes/<noteID>/               # standalone (non-meeting) notes
    └─ note.md
```

Markdown/JSON files are the **human-readable source of truth**; SQLite is the
index/metadata/structured/search layer over them. A rebuild-index routine can
reconstruct `calios.sqlite` from the folders (resilience + auditability).

### 11.2 SQLite schema (GRDB migrations)

```sql
CREATE TABLE folder (
  id          TEXT PRIMARY KEY,
  name        TEXT NOT NULL,
  parent_id   TEXT REFERENCES folder(id) ON DELETE CASCADE,   -- single-parent (v1)
  sort_index  INTEGER NOT NULL DEFAULT 0,
  created_at  REAL NOT NULL
);

CREATE TABLE note (
  id           TEXT PRIMARY KEY,
  kind         TEXT NOT NULL CHECK (kind IN ('meeting','standalone')),
  title        TEXT NOT NULL,
  folder_id    TEXT REFERENCES folder(id) ON DELETE SET NULL,  -- null = Home/unfiled
  storage_path TEXT NOT NULL,                                  -- Meetings/<id>/ or Notes/<id>/
  template_id  TEXT,
  created_at   REAL NOT NULL,
  updated_at   REAL NOT NULL,
  sort_index   INTEGER NOT NULL DEFAULT 0
);

CREATE TABLE meeting (
  note_id      TEXT PRIMARY KEY REFERENCES note(id) ON DELETE CASCADE,
  started_at   REAL NOT NULL,
  duration     REAL NOT NULL,
  kept_audio   INTEGER NOT NULL DEFAULT 0,
  detected_app TEXT,
  locale       TEXT
);

-- Structured fields = the Phase-3 seed (PRD §8.4)
CREATE TABLE decision (
  id TEXT PRIMARY KEY, note_id TEXT NOT NULL REFERENCES note(id) ON DELETE CASCADE,
  statement TEXT NOT NULL, src_start REAL, src_end REAL );
CREATE TABLE action_item (
  id TEXT PRIMARY KEY, note_id TEXT NOT NULL REFERENCES note(id) ON DELETE CASCADE,
  owner TEXT, task TEXT NOT NULL, due_at REAL, src_start REAL, src_end REAL );
CREATE TABLE entity (
  id TEXT PRIMARY KEY, note_id TEXT NOT NULL REFERENCES note(id) ON DELETE CASCADE,
  name TEXT NOT NULL, kind TEXT NOT NULL CHECK (kind IN ('person','project','company','topic')),
  UNIQUE(note_id, name, kind) );
CREATE TABLE open_question (
  id TEXT PRIMARY KEY, note_id TEXT NOT NULL REFERENCES note(id) ON DELETE CASCADE,
  question TEXT NOT NULL );

-- Instant search (PRD §14.3). Contentless FTS; we index note text on save.
CREATE VIRTUAL TABLE note_fts USING fts5(
  title, notes_md, transcript_md,
  content='', tokenize='unicode61 remove_diacritics 2'
);
```

Repository layer:

```swift
public actor LibraryRepository {
    public func upsert(_ note: NoteRecord) async throws
    public func move(_ note: NoteID, to folder: FolderID?) async throws   // index-only; no file move
    public func reindexSearch(for note: NoteID, title: String, notesMD: String, transcriptMD: String) async throws
    public func search(_ query: String) async throws -> [SearchHit]       // FTS5 MATCH
    public func save(_ fields: StructuredFields, for note: NoteID) async throws
}
```

### 11.3 Retention state machine (PRD §6/§11)

```mermaid
stateDiagram-v2
  [*] --> Recording
  Recording --> Transcribing: Stop
  Transcribing --> Finalized: transcript committed
  Finalized --> DeleteAudio: keepAudio == false (default)
  Finalized --> KeepAudio: keepAudio == true
  DeleteAudio --> [*]: system.caf/mic.caf removed
  KeepAudio --> [*]: files retained; batch re-pass enabled
  note right of DeleteAudio
    v1.1: if diarization is on, delete
    AFTER diarization completes (PRD §7.5)
  end note
```

Default-delete is the headline; the only thing that holds audio past finalization
is an explicit `keepAudio` (or, in v1.1, an in-flight diarization pass).

### 11.4 Security & privacy invariants

- **API keys** in **Keychain** (`kSecClassGenericPassword`), never on disk in plain
  text, never logged.
- **No telemetry, no analytics, no account** — there is no networking code outside
  the opt-in adapters (§7.5, §8.3); this is enforceable by inspection.
- **Logging** is local `os.Logger` only, and never logs transcript/notes content.
- Consent: visible recording indicator while active; default detect-then-ask
  (PRD §12). (Docs-only consent stance per PRD §12; the optional "insert consent
  line" affordance is a future hook, not v1 code.)

---

## 12. Build sequence (milestones mapped to modules)

Walking-skeleton-first (PRD §10), each milestone end-to-end runnable.

| M | Goal | Touches | Validates (PRD §13) |
|---|---|---|---|
| **M0** | **Capture spike.** Dual-track to `.caf`; confirm reliability + exact permission prompts on macOS 26; wire SCK fallback path. | CaliosCapture | 6′ |
| **M1** | **Walking skeleton.** Manual start → capture → `SpeechAnalyzerTranscriber` ×2 → merge → plain transcript window → `FoundationModelsNotesGenerator` (Generic) → save to `Meetings/<id>/` + note row. | Capture, Transcription, Notes, Storage, minimal UI | 7′, 8′, 9′ |
| **M2** | **Detection + start behavior + menu bar.** Bidirectional detector, suppression list, StartPolicy, `MenuBarExtra`. | Capture, app/UI | — |
| **M3** | **Live enrichment panel.** `NSPanel` host, human-notes editor (timestamped), two-sided chat, volatile-isolation rendering, enrichment in the notes pipeline. | UI, Notes | — |
| **M4** | **BYO-API notes.** `APINotesGenerator`, Keychain, soft onboarding mention + contextual regenerate nudge. | Notes, app/UI | — |
| **M5** | **Library.** GRDB index, folder tree + drag-drop, FTS5 search, Notes⇄Transcript views, exporters (Mail/clipboard/Markdown). | Storage, UI | — |
| **M6** | **Ship polish.** Retention edge cases, settings, permissions onboarding, signing/notarization, craft pass (Catch-me-up, Moment-flags). | all | — |
| **post** | **v1.1 diarization** (FluidAudio) · **Phase 2** WhisperKit + cloud ASR plug-ins · batch re-pass · cleanup pass. | seams below | 10′, 11′, 12′ |

---

## 13. Extension seams (deferred work, no v1 code)

- **Per-speaker diarization (v1.1).** A `Diarizer` protocol consumes the retained
  system-track `.caf` post-Stop → `[SpeakerSegment]`; a `SpeakerAligner` maps those
  to `TranscriptSegment`s by time-overlap and rewrites `.others` → `.speaker(n)`.
  `SpeakerSide.speaker(Int)` and `speakerLabel` already exist (§4); the chat view
  already renders per-side, so it extends to per-speaker labels/colors. Retention SM
  already has the "delete after diarization" branch (§11.3). FluidAudio embeddings
  later enable "speakers that learn."
  ```swift
  public protocol Diarizer: Sendable {
      func diarize(systemTrack url: URL) async throws -> [SpeakerSegment]
  }
  public struct SpeakerSegment: Sendable { public let cluster: Int; public let range: ClosedRange<TimeInterval> }
  ```
- **Cloud ASR (Phase 2).** New `Transcriber` impls (Deepgram/AssemblyAI) registered
  alongside Apple's; opt-in, clearly flagged as leaving the device.
- **WhisperKit (Phase 2 / sub-26 fallback).** Batch `Transcriber` for the keep-audio
  re-pass and 99-language coverage; also the planned sub-26 ASR if the macOS 26
  floor is lowered (PRD §9 revisit trigger).
- **Exporters.** `Exporter` protocol (Mail.app handoff, clipboard, Markdown) is a
  registry from day one; PDF and others slot in.
- **Phase-3 knowledge graph (own PRD).** The structured tables (§11.2) are already
  the seed. A future `GraphService` adds cross-note **entity resolution** (canonical
  entity + mentions tables), local **embeddings** (e.g. `NLEmbedding` or a small
  CoreML model) and RAG over a folder — keeping cross-note chat **on-device**, which
  Steno can't (PRD §10). No v1 commitment beyond persisting the fields cleanly.

---

## 14. Migrating from the SFSpeechRecognizer prototype

The prototype's recognition is replaced wholesale: `SFSpeechRecognizer` →
`SpeechAnalyzerTranscriber` behind the `Transcriber` protocol. This removes the
prototype's blocking limits (the ~30s timeout, dropped words on long sessions, no
custom vocabulary — PRD §7.3) and gives true streaming volatile→finalized output.
Any prototype capture or UI scaffolding is reused **only** where it fits the actor
model in §5/§10; the realtime-thread discipline (§5.2) is the main thing a quick
prototype usually gets wrong and must be redone.

---

## 15. Risks & things to verify early

1. **Process-tap permission reality (M0, highest).** The "no Screen Recording
   permission" claim is unverified on macOS 26; M0 either confirms it or triggers
   the pre-accepted SCK fallback (§5.4). Everything downstream assumes M0 passes.
2. **SpeechAnalyzer streaming latency/accuracy** on real meeting audio (accented,
   VoIP, jargon) — validation 7′/9′. Determines whether the batch re-pass should
   auto-run on kept audio.
3. **Foundation Models context window** is small; the map-reduce path (§8.2) is not
   optional for long meetings, and on-device notes quality is the product's biggest
   open quality risk (validation 8′; PRD §8.6).
4. **Realtime-thread safety (§5.2).** The most likely source of crashes/glitches;
   treat the ring-buffer hand-off as a hard contract.
5. **NSPanel + SwiftUI focus/spaces behavior** for a non-activating floating panel —
   fiddly; budget time in M3.
6. **GRDB contentless-FTS sync** — the FTS table must be updated on every note
   save/edit; a drift bug shows as stale search. Cover with a reindex routine.

---

*This document tracks PRD v0.2. When a §13 validation task resolves (e.g. M0 picks
process-tap vs. SCK), update the affected section here and the PRD decision log
together.*
