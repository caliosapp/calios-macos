# Calios — Issue Backlog (ready to publish)

**Status:** Drafted from [Implementation Plan v0.2](Calios-Implementation-Plan.md), **not yet published.**
**Scope:** Phase 0 → M3 + the commit/kill checkpoint (#1–35). M4–M6 are deferred
until the checkpoint decision (per the plan's go/no-go logic).
**Granularity:** one issue per plan task, keeping the task ID for traceability.

When a tracker is chosen (or `/setup-matt-pocock-skills` is run), publish these in
order so "Blocked by" can reference real issue identifiers; replace the `[ID]`
blockers below with the created issue numbers. `Type` = AFK (agent can implement +
merge unattended) / HITL (needs you: a decision, on-device/real-audio verification,
or quality judgment).

---

## Phase 0 — Setup

### S1 · Repo, workspace & menu-bar app target — `AFK`
**What to build:** Initialize the Calios repository and an Xcode workspace with the
main app target configured as a menu-bar agent (no Dock icon). Launching it shows a
placeholder menu-bar item.
**Acceptance criteria:**
- [ ] Git repo initialized with an MIT `LICENSE`
- [ ] Workspace + app target builds and runs
- [ ] Runs as a menu-bar agent (`LSUIElement=YES`); no Dock icon
- [ ] Placeholder menu-bar item visible
**Blocked by:** None — can start immediately.

### S2 · SPM package skeleton — `AFK`
**What to build:** Create the six packages (`CaliosCore`, `CaliosCapture`,
`CaliosTranscription`, `CaliosNotes`, `CaliosStorage`, `CaliosUI`) with the
inward dependency graph (everything depends on `CaliosCore`), Swift 6 strict
concurrency on, each building empty.
**Acceptance criteria:**
- [ ] Six packages with the correct dependency edges (Architecture §3)
- [ ] Swift 6 language mode + strict concurrency enabled
- [ ] Each package builds; the app links them
**Blocked by:** S1

### S3 · CaliosCore domain types & protocols — `AFK`
**What to build:** Define the domain value types (`MeetingID`/`NoteID`/`FolderID`,
`SpeakerSide`, `TranscriptSegment`, `HumanNote`, `StructuredFields` +
`Decision`/`ActionItem`/`Entity`, `Meeting`) and the protocol stubs (`Transcriber`,
`NotesGenerator`, `Exporter`, `Diarizer`) plus their registries.
**Acceptance criteria:**
- [ ] Types compile; all `Sendable`/`Codable` (Architecture §4)
- [ ] Protocols + registries defined
- [ ] Placeholder unit test passes
**Blocked by:** S2

### S4 · Signing & notarization scaffold — `HITL` (Apple Developer account)
**What to build:** Configure Developer ID signing and a script that signs +
notarizes the app, producing an artifact that opens with no Gatekeeper warning.
**Acceptance criteria:**
- [ ] Developer ID certificate configured
- [ ] Sign + notarize script produces a notarized `.app`
- [ ] Artifact opens cleanly on a machine that has never seen it
**Blocked by:** S1

### S5 · CI + lint — `AFK`
**What to build:** GitHub Actions that build + test all packages and the app on a
macOS 26 runner, with SwiftFormat/SwiftLint.
**Acceptance criteria:**
- [ ] CI builds packages + app on macOS 26
- [ ] Lint/format step runs
- [ ] Green on a push
**Blocked by:** S2

### S6 · Privacy-invariant guard (stub) — `AFK`
**What to build:** A CI/test check that fails if networking symbols (URLSession,
Network, raw sockets) are referenced outside designated adapter files. Stubbed
(passes trivially) until the first adapter lands, then enforces. Protects the
"0 subprocessors in the default path" claim for the whole build.
**Acceptance criteria:**
- [ ] Scans for networking symbols outside an allow-list of adapter paths
- [ ] Wired into CI
- [ ] Documented how to register an allowed adapter file
**Blocked by:** S5

---

## M0 — Capture spike  *(decision-gate milestone; component-level tasks expected)*

### M0.1 · SystemTapSource (process-tap system audio) — `HITL` (device)
**What to build:** Capture system output audio via a Core Audio process tap
(excluding Calios's own PID) + a private aggregate device, delivering PCM through a
lock-free ring buffer into an `AsyncStream` and a playable `system.caf`.
**Acceptance criteria:**
- [ ] Captures another app's output to a playable `system.caf`
- [ ] Excludes Calios's own audio
- [ ] Permission behavior recorded (target: no Screen Recording prompt)
- [ ] CPU within budget during capture
**Blocked by:** S3

### M0.2 · MicSource — `HITL` (device)
**What to build:** Capture the microphone via `AVAudioEngine` input tap into the
same ring-buffer → `AsyncStream` shape and a playable `mic.caf`.
**Acceptance criteria:**
- [ ] Captures mic to a playable `mic.caf`
- [ ] Emits `TimedAudioBuffer`s on the shared stream shape
**Blocked by:** S3

### M0.3 · SessionClock + cross-track timestamping — `HITL` (device)
**What to build:** A single session clock stamping every buffer on both sources so
the two tracks share one time axis.
**Acceptance criteria:**
- [ ] Both sources stamp buffers on one session-relative clock
- [ ] Cross-track drift < ~20 ms over a 10-minute capture (verified with a marker)
**Blocked by:** M0.1, M0.2

### M0.4 · Permission probe — DECISION GATE — `HITL`
**What to build:** Determine and document the exact TCC prompts the process-tap path
triggers on macOS 26, and record the go/no-go against the pass bar.
**Acceptance criteria:**
- [ ] Exact permission prompts documented
- [ ] Pass bar evaluated: 60-min soak with zero drops AND prompts ≤ {mic only, or mic + one capture prompt}
- [ ] Go/no-go recorded: process-tap stays primary, or SCK fallback (M0.5) is triggered
**Blocked by:** M0.1

### M0.5 · SCK fallback (conditional) — `AFK`
**What to build:** *Only if M0.4 fails* — a ScreenCaptureKit audio-only system source
exposing the same `AsyncStream<TimedAudioBuffer>` as SystemTapSource.
**Acceptance criteria:**
- [ ] Same stream output achieved via ScreenCaptureKit
- [ ] Screen Recording permission flow handled in onboarding
- [ ] (Skipped entirely if M0.4 passes)
**Blocked by:** M0.4

### M0.6 · Realtime-safety audit + soak test — `HITL`
**What to build:** Verify the audio callbacks do no allocation/locks/awaits and the
ring-buffer hand-off holds under a long run.
**Acceptance criteria:**
- [ ] No allocation/locks/awaits in IOProc / tap callbacks (Architecture §5.2)
- [ ] 60-minute continuous dual-track capture with no drops or crash
**Blocked by:** M0.1, M0.2, M0.3

---

## NQ — Notes-quality spike  *(decision-gate; validates the on-device default)*

### NQ.1 · Transcript corpus — `HITL` (gather)
**What to build:** Assemble ~10 real meeting transcripts (your own past meetings
and/or public ones), varied in length including a ~2-hour one.
**Acceptance criteria:**
- [ ] ~10 transcripts collected, length-varied
- [ ] At least one ~2-hour transcript included
- [ ] Stored in a fixed format the harness can read
**Blocked by:** None — can start immediately.

### NQ.2 · Spike harness: both generators + enrichment — `AFK`
**What to build:** A throwaway harness running `FoundationModelsNotesGenerator` and a
pulled-forward `APINotesGenerator` over the corpus, toggling enrichment on/off and
single-pass vs map-reduce. (First networking egress → activates the S6 guard.)
**Acceptance criteria:**
- [ ] Produces notes for each config combination over the corpus
- [ ] Enrichment on/off and single-pass/map-reduce are switchable
- [ ] S6 privacy guard flips to enforcing with the adapter registered
**Blocked by:** NQ.1, S3

### NQ.3 · Blind pairwise preference — DECISION GATE — `HITL`
**What to build:** Strip labels and rank on-device-enriched vs API-enriched vs a
competitor's output per transcript on a fixed rubric; record the verdict and the
pre-committed consequence.
**Acceptance criteria:**
- [ ] Blind ranking on a fixed rubric (decisions / action-item correctness / hallucinations / structure)
- [ ] Verdict recorded with the pre-committed consequence chosen (on-device default / local+API-nudge / rethink)
- [ ] Validated enrichment prompt + chunking strategy captured for M1.5 / M1.8
**Blocked by:** NQ.2

---

## M1 — Walking skeleton

### M1.1 · SpeechAnalyzerTranscriber — `HITL` (device/quality)
**What to build:** A `Transcriber` over macOS 26 `SpeechAnalyzer`/`SpeechTranscriber`
emitting volatile + finalized segments with session-relative time ranges; handles
locale-model install and `contextualStrings` biasing.
**Acceptance criteria:**
- [ ] A mic stream yields live partial + finalized text in a test
- [ ] Segments carry session-relative time ranges
- [ ] Locale model install handled (download-on-first-run)
**Blocked by:** M0, S3

### M1.2 · LiveTranscriptionSession (You/Others merge) — `AFK`
**What to build:** Run two transcribers (mic→You, system→Others) and merge their
events into a `TranscriptStore` (one volatile draft per side + a time-ordered
committed list).
**Acceptance criteria:**
- [ ] Produces a time-ordered You/Others transcript
- [ ] Volatile drafts replace correctly; finalized segments commit immutably
- [ ] Merge logic covered by unit tests (TDD)
**Blocked by:** M1.1

### M1.3 · Minimal transcript window + Start/Stop — `AFK`
**What to build:** A plain SwiftUI list bound to `TranscriptStore` with manual
record control.
**Acceptance criteria:**
- [ ] Speaking + playing audio shows a live two-track transcript
- [ ] Manual Start/Stop works
**Blocked by:** M1.2

### M1.4 · TrackWriter fork — `AFK`
**What to build:** Fork each track's buffers to `.caf` files alongside recognition.
**Acceptance criteria:**
- [ ] `system.caf`/`mic.caf` written during recording
- [ ] Files match the recognized audio
**Blocked by:** M0, M1.2

### M1.5 · FoundationModelsNotesGenerator (single-pass) — `HITL` (on-device model)
**What to build:** On-device notes via `LanguageModelSession` + `@Generable`
structured fields, Generic template, single pass, using the prompt validated in NQ.
**Acceptance criteria:**
- [ ] On Stop, `notes.md` generated within seconds
- [ ] Structured fields (decisions/actions/entities) emitted as typed values
- [ ] Uses the NQ-validated prompt
**Blocked by:** M1.2, S3, NQ

### M1.6 · Filesystem persistence (no SQLite yet) — `AFK`
**What to build:** Write `Meetings/<id>/` (`transcript.md`, `notes.md`,
`meeting.json`); reloadable on relaunch.
**Acceptance criteria:**
- [ ] Artifacts written to the meeting folder
- [ ] Reloadable after app restart
**Blocked by:** M1.3, M1.5

### M1.7 · Integration validation on real meetings — `HITL`
**What to build:** Run 3–5 real meetings and record ASR quality (accented/VoIP/jargon),
streaming-vs-batch lag, and end-to-end reliability; decide the batch-re-pass policy.
**Acceptance criteria:**
- [ ] Findings written for ASR quality (7′) and streaming lag (9′)
- [ ] End-to-end reliability assessed across 3–5 real meetings
- [ ] Decision recorded: does the batch re-pass auto-run on kept audio?
**Blocked by:** M1.3, M1.5

### M1.8 · Map-reduce for long meetings — `AFK`
**What to build:** Chunk on speaker/time → summarize → synthesize against the
template, with decision/action extraction over the full chunk set; uses the
NQ-validated chunking strategy. (Relocated from M3 — notes-pipeline work.)
**Acceptance criteria:**
- [ ] A ~2-hour transcript yields coherent on-device notes
- [ ] Extraction runs over all chunks (nothing late dropped)
**Blocked by:** M1.5, NQ

---

## M2 — Detection + start behavior + menu bar

### M2.1 · Per-process input monitoring — `HITL` (device)
**What to build:** Observe per-process mic input via Core Audio; fire when a
non-Calios process holds the input.
**Acceptance criteria:**
- [ ] Detects when another process holds the mic
- [ ] Emits on change via listeners (no polling hot loop)
**Blocked by:** M0

### M2.2 · Far-end audio confirmation — `HITL` (device)
**What to build:** Confirm concurrent system-output audio via the tap, to distinguish
a meeting from solo mic use.
**Acceptance criteria:**
- [ ] Fires only when far-end audio is also present
- [ ] Solo mic use (no far-end) does not fire
**Blocked by:** M0, M2.1

### M2.3 · Suppression list + responsible-app + confidence — `AFK`
**What to build:** A bundled, user-extendable suppression list of solo-mic apps;
identify the responsible bundle ID; mark known-meeting apps as high confidence.
**Acceptance criteria:**
- [ ] Dictation/Voice Memos/Siri/QuickTime don't trigger
- [ ] Zoom/Meet/Teams trigger (high confidence)
- [ ] List editable in settings
**Blocked by:** M2.1, M2.2

### M2.4 · MeetingDetector + StartPolicy + prompt — `AFK`
**What to build:** Emit candidates and apply the ask/auto/manual policy; the
detect-then-ask "Record this meeting?" prompt.
**Acceptance criteria:**
- [ ] Detect-then-ask flow works end-to-end
- [ ] auto and manual policies behave correctly
**Blocked by:** M2.3

### M2.5 · MenuBarExtra — `AFK`
**What to build:** Menu-bar UI for status, start/stop, recent meetings, and opening
the library.
**Acceptance criteria:**
- [ ] Recording controllable from the menu bar
- [ ] Recent meetings + open-library actions present
**Blocked by:** M1.3, M2.4

### M2.6 · Recording indicator — `AFK`
**What to build:** A visible indicator while recording is active.
**Acceptance criteria:**
- [ ] Indicator visible whenever recording
**Blocked by:** M2.5

### M2.7 · Begin daily dogfooding (gate) — `HITL`
**What to build:** Adopt Calios for your own real meetings every day from here on;
treat an unreliable week as a defect signal to fix before new features.
**Acceptance criteria:**
- [ ] Used on your own real meetings daily
- [ ] Reliability issues logged and prioritized over features
**Blocked by:** M2.5

---

## M3 — Live enrichment panel

### M3b.1 · Two-sided chat component (no-jank) — `AFK`
**What to build:** A You-right/Others-left chat view where the trailing volatile
draft is isolated in its own view so high-rate updates repaint one bubble, not the
list. Reused by the library (M5.6) — build it well once.
**Acceptance criteria:**
- [ ] Smooth under high-rate streaming updates (no list-wide repaints)
- [ ] Bubbles timestamped + selectable
- [ ] Reusable as a standalone component
**Blocked by:** M1.2

### M3a.1 · NSPanel floating-panel host — `AFK`
**What to build:** A non-activating, floating utility `NSPanel` (via `NSHostingView`)
that follows spaces; shows on record-start, hides on stop; closing it does not stop
recording.
**Acceptance criteria:**
- [ ] Floating panel appears on recording start, hides on stop
- [ ] Non-activating; follows across spaces
- [ ] Closing the panel does not stop recording
**Blocked by:** M1.3, M2.5

### M3a.2 · Human-notes editor — `AFK`
**What to build:** A notes editor in the panel that timestamps each `HumanNote` as
the user types; persisted to `humannotes.md`.
**Acceptance criteria:**
- [ ] Typed notes captured with timestamps
- [ ] Persisted to `humannotes.md`
**Blocked by:** M3a.1

### M3a.3 · Enrichment wiring — `AFK`
**What to build:** Feed human notes into the notes pipeline as first-class steering
input (ground truth); fall back to pure summarization when absent; use the
NQ-validated enrichment prompt.
**Acceptance criteria:**
- [ ] Notes visibly reflect the user's jotted bullets
- [ ] Falls back to summarization when no human notes exist
**Blocked by:** M1.5, M3a.2

---

## Checkpoint

### CK · External alpha & commit/kill — DECISION GATE — `HITL`
**What to build:** Put the app in front of 3–5 privacy-conscious users and make the
pre-committed go/no-go decision on whether to build the M4–M6 back half.
**Acceptance criteria:**
- [ ] 3–5 external users have used the core flow; reactions collected
- [ ] Commit/kill decision recorded against the pre-committed criteria (capture reliable + notes pass + daily dogfooding + alpha wants it)
- [ ] If committed: create the M4–M6 issues; if not: stop or pivot documented
**Blocked by:** M3 (M3b.1, M3a.1–3)

---

## Deferred until the checkpoint (not drafted as issues yet)

**M4** BYO-API notes · **M5** Library (GRDB/FTS5, folders, search, views, export) ·
**M6** Ship polish (retention, settings, onboarding, craft audit, signature
features, docs, release, wider beta). Create these once `CK` commits — drafting them
now would churn against the M0/NQ spike findings.
