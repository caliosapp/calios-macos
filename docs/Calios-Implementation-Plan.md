# Calios — Implementation Plan

**Version:** 0.2 (grilled, 2026-05-27 — gates, sequencing, and risk-handling hardened)
**Status:** v1 build plan — solo, full-time
**Companion docs:** [PRD](Calios-PRD.md) · [Architecture](Calios-Architecture.md)

This plan expands the milestones in Architecture §12 into ordered, concrete tasks.
Each task has a deliverable + acceptance criteria so "done" is unambiguous. It is
sequenced for a single developer (little parallelism), front-loading the scariest
unknowns (capture, streaming ASR, on-device notes quality).

### How to read this

- **Sizing:** `S` ≈ ≤1 day · `M` ≈ 2–4 days · `L` ≈ 1–2 weeks. These are *rough
  planning approximations, not commitments* — M0 and M1 carry the most uncertainty
  and can expand. (Whole-of-v1 ballpark is in §"Critical path".)
- **Task IDs** are stable references (e.g. `M1.3`) usable as issue titles.
- **Exit criteria** are the demoable bar for the milestone; don't advance until met.
- **DoD = Definition of Done.** Assume every code task also: compiles under Swift 6
  strict concurrency, has unit/integration tests where noted in §Cross-cutting, and
  introduces no networking outside the opt-in adapters.

---

## Phase 0 — Setup (prerequisite to M0)

**Goal:** an empty, signed, menu-bar app and the package skeleton, so M0 has
somewhere to live.

| ID | Task | Deliverable / acceptance | Size | Deps |
|---|---|---|---|---|
| S1 | Repo + Xcode workspace + app target | Git repo; `Calios.xcworkspace`; app target with `LSUIElement=YES`; launches as a menu-bar agent (no Dock icon), shows a placeholder menu. | S | — |
| S2 | SPM package skeleton | 6 packages (`CaliosCore/Capture/Transcription/Notes/Storage/UI`) with the Arch §3 dependency graph; Swift 6 + strict concurrency on; each `swift build`s empty. | S | S1 |
| S3 | `CaliosCore` types & protocols | Domain types (Arch §4) + protocol stubs (`Transcriber`, `NotesGenerator`, `Exporter`, `Diarizer`) + registries; compiles; placeholder unit test. | M | S2 |
| S4 | Signing & notarization scaffold | Apple Developer ID cert installed; a script that signs + notarizes the empty `.app`; the artifact opens with no Gatekeeper warning. | M | S1 |
| S5 | CI + lint (recommended) | GitHub Actions: build + test on a macOS 26 runner; SwiftFormat/SwiftLint; green on push. | S | S2 |
| S6 | **Privacy-invariant guard (stub)** | CI/test check that no networking symbols are referenced outside the designated adapter files. Stubbed now (no adapters yet); flips to *enforcing* the moment the first API/cloud adapter lands (NQ spike / M4.1). Protects the "0 subprocessors in the default path" claim for the whole build. | S | S5 |

**Exit:** signed empty app launches as a menu-bar agent; all packages build; CI green; privacy-guard stub in place.

---

## M0 — Capture spike  *(validation 6′; highest-risk milestone)*

**Goal:** prove reliable dual-track capture on macOS 26 and nail down the exact
permission story. This is a go/no-go on the whole capture approach.

| ID | Task | Deliverable / acceptance | Size | Deps |
|---|---|---|---|---|
| M0.1 | `SystemTapSource` | `CATapDescription` excluding Calios's own PID → `AudioHardwareCreateProcessTap` → private aggregate device → HAL IOProc. Captures another app's output to a playable `system.caf`. | L | S3 |
| M0.2 | `MicSource` | `AVAudioEngine` input tap → playable `mic.caf`. | M | S3 |
| M0.3 | `SessionClock` + timestamping | Both sources stamp buffers on one session clock; play a known marker on each track and verify cross-track offset is stable (drift < ~20 ms over 10 min). | M | M0.1, M0.2 |
| M0.4 | **Permission probe (decision gate)** | Document the *exact* TCC prompts the process-tap path triggers on macOS 26 (mic? audio-capture? screen-recording?). **Pass bar (with M0.6):** reliable dual-track capture for the 60-min soak with zero drops AND permission prompts ≤ {mic only, or mic + one capture prompt}. Meets bar → process-tap stays primary; misses → trigger the SCK fallback (M0.5). | M | M0.1 |
| M0.5 | `SCKSystemAudioSource` fallback *(conditional)* | Only if M0.4 fails: ScreenCaptureKit audio-only source exposing the same `AsyncStream<TimedAudioBuffer>`. | L | M0.4 |
| M0.6 | Realtime-safety + soak | Audit IOProc/tap blocks for zero allocation/locks/awaits (Arch §5.2); lock-free SPSC ring buffer in place; 60-min continuous capture with no drops/crash; CPU acceptable. | M | M0.1–M0.3 |

**Exit:** dual-track `.caf` capture works on macOS 26; permission list documented;
process-tap-vs-SCK decision recorded; soak test passes.
**Risk note:** if M0.1/M0.4 prove intractable, M0.5 is the pre-accepted detour — do
not invent a virtual-device path.

---

## NQ — Notes-quality spike  *(validation 8′; parallel to / right after M0)*

**Goal:** answer the single biggest *product* risk — is the on-device notes default
viable? — **early and fairly**, decoupled from the live-capture pipeline. Throwaway
harness; the only keepers are the findings and the validated prompts.

| ID | Task | Deliverable / acceptance | Size | Deps |
|---|---|---|---|---|
| NQ.1 | Transcript corpus | ~10 real meeting transcripts (your own past meetings and/or public ones), varied length incl. a ~2-hour one. | S | — |
| NQ.2 | Harness: both generators + enrichment | Throwaway harness running `FoundationModelsNotesGenerator` and a pulled-forward `APINotesGenerator` over the corpus, with enrichment on/off and single-pass vs map-reduce. | M | NQ.1, S3 |
| NQ.3 | **Blind pairwise preference (decision gate)** | Strip labels; rank on-device-enriched vs API-enriched vs a competitor's output per transcript on a fixed rubric (decisions captured / action-item correctness / hallucinations / structure). **Pre-committed consequences:** on-device wins-or-ties → ship on-device default; on-device loses but API wins → local default + API nudge (§8.9); even API loses → rethink prompt/templates before building. | M | NQ.2 |

**Exit:** a recorded verdict on the on-device default with the consequence already
chosen; validated enrichment prompt + chunking strategy carried into M1.5 / M1.8.
**Note:** activates the privacy guard (S6) the moment `APINotesGenerator` lands here.

---

## M1 — Walking skeleton  *(validation 7′ / 9′)*

**Goal:** the thinnest end-to-end magic: manual record → live transcript →
on-device notes → saved. Validates ASR, notes quality, and streaming lag by using
the real pipeline.

| ID | Task | Deliverable / acceptance | Size | Deps |
|---|---|---|---|---|
| M1.1 | `SpeechAnalyzerTranscriber` | Implements `Transcriber` over `SpeechAnalyzer`/`SpeechTranscriber`; maps results to `.volatile`/`.finalized` with session-time ranges; handles locale model install. A mic stream yields live partial+final text in a test. | L | M0, S3 |
| M1.2 | `LiveTranscriptionSession` merge | Runs two transcribers (mic→You, system→Others), merges into `TranscriptStore` (one volatile draft/side + ordered committed list, Arch §7.4). Produces a time-ordered You/Others transcript. | M | M1.1 |
| M1.3 | Minimal transcript window + Start/Stop | Plain SwiftUI list bound to `TranscriptStore`; manual record control. Speaking + playing audio shows a live two-track transcript. | M | M1.2 |
| M1.4 | `TrackWriter` fork | Buffers forked to `.caf` alongside recognition; files match recognized audio. | S | M0, M1.2 |
| M1.5 | `FoundationModelsNotesGenerator` (single-pass) | `LanguageModelSession` + `@Generable` structured fields; Generic template; single pass; uses the prompt validated in the NQ spike. On Stop, `notes.md` generated within seconds. | L | M1.2, S3, NQ |
| M1.6 | Filesystem persistence (no SQLite yet) | Writes `Meetings/<id>/` (`transcript.md`, `notes.md`, `meeting.json`); reloadable on relaunch. | M | M1.3, M1.5 |
| M1.7 | **Integration validation on real meetings** | Run 3–5 real meetings; record findings: ASR quality on accented/VoIP/jargon (7′), streaming-vs-batch lag (9′), end-to-end reliability. (Notes quality 8′ was the NQ spike.) Decide: does the batch re-pass auto-run on kept audio? | M | M1.3, M1.5 |
| M1.8 | Map-reduce for long meetings | Chunk on speaker/time → summarize → synthesize against template; decision/action extraction over the *full* chunk set (Arch §8.2). Uses the chunking strategy validated in the NQ spike. **Relocated from M3** — notes-pipeline work, decoupled from UI. A ~2-hour transcript yields coherent on-device notes. | L | M1.5, NQ |

**Exit:** end-to-end manual recording → live transcript → on-device notes (incl.
map-reduce for long meetings) → saved; ASR + lag validated on real audio. Notes
quality already settled by the NQ spike.

---

## M2 — Detection + start behavior + menu bar

**Goal:** auto-detect real meetings with low false positives; control from the menu bar.

| ID | Task | Deliverable / acceptance | Size | Deps |
|---|---|---|---|---|
| M2.1 | Per-process input monitoring | Core Audio process-object enumeration + `IsRunningInput` listeners; fires when a non-Calios process holds the mic. | M | M0 |
| M2.2 | Far-end confirmation | Confirms concurrent system-output audio via the tap level/sample; distinguishes a meeting from solo mic use. | S | M0, M2.1 |
| M2.3 | Suppression list + responsible-app + confidence | Bundled JSON list (Voice Memos, Dictation, Siri, QuickTime…), user-extendable; identifies responsible bundle ID; confidence = known-meeting-app vs normal. Dictation/Voice Memos don't trigger; Zoom does. | M | M2.1, M2.2 |
| M2.4 | `MeetingDetector` + `StartPolicy` + prompt | Emits candidates; ask/auto/manual policy; "Record this meeting?" prompt for the default ask flow. | M | M2.3 |
| M2.5 | `MenuBarExtra` | Status, start/stop, recent meetings, open-library; `LSUIElement` finalized. | M | M1.3, M2.4 |
| M2.6 | Recording indicator | Visible indicator while recording (PRD §12). | S | M2.5 |
| M2.7 | **Begin daily dogfooding (gate)** | From here on, run Calios on your own real meetings every day. Treat a week you *couldn't* rely on it as a defect signal to fix before adding features. Your richest, cheapest, continuous feedback. | — | M2.5 |

**Exit:** meetings auto-detected with low false-positive rate (sanity-tested across
Zoom/Meet/Teams + dictation/Voice Memos); full menu-bar control; **you are
dogfooding it daily.**

---

## M3 — Live enrichment panel  *(the differentiator)*

**Goal:** the floating live panel — jot notes + watch the two-sided chat — and
enrichment-driven notes. Split into **M3a** (capture surface) and **M3b** (the
reusable chat); build M3b first since M5.6 reuses it. *(Map-reduce moved to M1.8 —
it's notes-pipeline work, not panel work.)*

### M3b — no-jank chat component (build first)
| ID | Task | Deliverable / acceptance | Size | Deps |
|---|---|---|---|---|
| M3b.1 | Two-sided chat component (no-jank) | You-right/Others-left bubbles; **volatile draft isolated in its own view** so high-rate updates repaint one bubble, not the list (Arch §9.3). Smooth under stress. Reused by M5.6 — get it right once. | L | M1.2 |

### M3a — panel + jotting
| ID | Task | Deliverable / acceptance | Size | Deps |
|---|---|---|---|---|
| M3a.1 | `NSPanel` floating-panel host | `LivePanelController` + `NSHostingView`; non-activating, floating, follows spaces; shows on record-start, hides on stop; closing it does **not** stop recording. | L | M1.3, M2.5 |
| M3a.2 | Human-notes editor | Timestamped `HumanNote` capture as the user types; persisted to `humannotes.md`. | M | M3a.1 |
| M3a.3 | Enrichment wiring | Human notes are first-class steering input (ground truth); falls back to pure summarize when absent (PRD §8.1); uses the enrichment prompt validated in the NQ spike. Notes visibly reflect the user's bullets. | M | M1.5, M3a.2 |

**Exit:** recording opens the live panel (hosting the M3b chat) with timestamped
jotting; notes are enriched from the user's notes. → proceed to the alpha + commit/kill checkpoint.

---

## Checkpoint — External alpha & commit/kill  *(after M3, ~month 4–5)*

By here you have every signal that matters: capture is solid (M0.4), the on-device
notes verdict is in (NQ.3), you've been dogfooding daily (M2.7), and the product is
pleasant enough to share. So:

1. **External alpha.** Put it in front of 3–5 privacy-conscious users; collect
   reactions on the core flow (detect → live panel → notes).
2. **Commit/kill decision (pre-committed).** If capture is reliable, notes clear the
   bar, you rely on it daily, and the alpha group genuinely wants it → **commit to
   building M4–M6.** If not → **stop or pivot here**, having spent ~4 months rather
   than ~9. This is the macro go/no-go that the local gates don't provide on their own.

---

## M4 — BYO-API notes

**Goal:** the opt-in frontier-quality notes path, framed to preserve the trust-first default.

| ID | Task | Deliverable / acceptance | Size | Deps |
|---|---|---|---|---|
| M4.1 | `APINotesGenerator` (Anthropic + OpenAI) | Productionize the throwaway adapter from the NQ spike into the real protocol impl over `URLSession`; `leavesDevice = true`. **Confirm the privacy guard (S6) now enforces** — this is the first shipping egress. | M | M1.5, NQ |
| M4.2 | Keychain key storage + settings | Add/remove keys + provider selection; key in Keychain, never on disk/logs. | M | M4.1 |
| M4.3 | Regenerate nudge + soft onboarding mention | One-tap "regenerate with your key" at the notes view (uses §8.4 regeneration); skippable onboarding mention framing local as default (PRD §8.9). Local stays the default path. | M | M4.1, M1.6 |
| M4.4 | "Leaves device" labeling | UI clearly states when a choice egresses transcript text. | S | M4.1 |

**Exit:** users can opt into frontier notes with their own key; default remains
fully local with an honest, contextual upgrade.

---

## M5 — Library

**Goal:** the full library — folders, search, views, export — backed by SQLite.

| ID | Task | Deliverable / acceptance | Size | Deps |
|---|---|---|---|---|
| M5.1 | GRDB + schema migrations | `calios.sqlite` created/migrated per Arch §11.2 (folder/note/meeting/structured/FTS5). | M | S3 |
| M5.2 | `LibraryRepository` + rebuild-index | upsert / move / save-fields / search; rebuild-index routine reconstructs the DB from folders. | M | M5.1 |
| M5.3 | Migrate persistence to index-backed | M1's filesystem-only meetings indexed; standalone `Notes/<id>/` supported; structured fields persisted on note save. | M | M5.2, M1.6 |
| M5.4 | Sidebar + folder tree + drag-drop | Home/All/Search + nestable single-parent folders; drag-drop = index-only move (no file moves). | L | M5.2 |
| M5.5 | FTS5 search UI | Instant results (<~100 ms on a few hundred notes); FTS updated on every save/edit. | M | M5.2 |
| M5.6 | Note detail + Notes⇄Transcript views | Reuses the M3.2 chat component for the transcript view; timestamped/selectable bubbles; segment playback when audio kept (PRD §8.7). | M | M3.2, M5.3 |
| M5.7 | Exporters (Mail / clipboard / Markdown) | `Exporter` registry; prefilled Mail.app handoff (no SMTP), clipboard, clean Markdown. | M | M5.6 |
| M5.8 | Editing + regeneration | `notes.md` edits persist; re-run with a different template without re-transcribing. | S | M5.6, M4.3 |

**Exit:** organize, search, read (notes & transcript), edit, and export notes; data
robust under multi-window use.

---

## M6 — Ship polish & release

**Goal:** turn the working app into a shippable, delightful, signed v1.

| ID | Task | Deliverable / acceptance | Size | Deps |
|---|---|---|---|---|
| M6.1 | Retention state machine | Delete-by-default after transcript finalized; `keepAudio` retains + enables batch re-pass; v1.1 "hold for diarization" branch stubbed (Arch §11.3). | M | M1.4, M5.3 |
| M6.2 | Settings | Start policy, engine selection, suppression list editor, retention default, templates dir, locale. | M | M2.4, M4.2 |
| M6.3 | Permissions onboarding | Clean first-run for mic + process-tap/SCK + model-asset download; Granola-spirit. | M | M0, M1.1 |
| M6.4 | Craft / no-jank audit | Profile the core flow; fix jank; cold-start/launch perf meets a defined bar (set target numbers). | M | M3.2 |
| M6.5 | Signature features | **Catch-me-up** (hotkey → summary-so-far) and **Moment-flags** (hotkey marks a timestamp, prioritized in notes). Both work live (PRD §14.3). | M | M3.4 |
| M6.6 | Consent + project docs | Visible indicator finalized; consent guidance; README, contribution docs, LICENSE (MIT) + attributions (e.g. pyannote when v1.1 lands). | S | — |
| M6.7 | Release pipeline | Signed + notarized DMG via GitHub Releases; optional Homebrew cask; download opens cleanly. | M | S4 |
| M6.8 | Wider beta + bug bash | Broaden past the post-M3 alpha group; stability across N real meetings; triage and fix. | L | all |

**Exit:** a polished, signed v1 anyone can download and run, stable across real meetings.

---

## Post-launch (lighter outline)

- **v1.1 — Per-speaker diarization.** `Diarizer` (FluidAudio) over the retained
  system track → `SpeakerAligner` rewrites `.others`→`.speaker(n)`; per-speaker
  labels/colors in the chat; retention "delete after diarization" branch activated;
  dependency license check (10′); the real-audio quality spike (12′) gates the
  feature. Then voice-profile naming ("speakers that learn").
- **Phase 2 — OSS launch + plug-ins.** Public repo, contribution docs, finalize the
  pluggable interfaces; **WhisperKit** (keep-audio batch re-pass + 99-language; also
  the sub-26 ASR if the macOS-26 floor is lowered per PRD §9); opt-in **cloud ASR**
  (Deepgram/AssemblyAI); optional **transcript cleanup pass** (11′, light-touch,
  raw always preserved).
- **Phase 3 — Knowledge graph.** Its own PRD (PRD §13 #11); the structured tables
  are already the seed (entity resolution + local embeddings + RAG over a folder).
- **Open-core monetization.** Paid signed convenience build and/or one-time Pro
  license gating the power tier (kept-audio, batch, advanced templates, later
  diarization) + GitHub Sponsors (PRD §5).

---

## Cross-cutting work (promoted to explicit tasks + a Definition-of-Done checklist)

These were "throughout" — which for a solo dev means "never". Each is now anchored
to a concrete task or gate so it can't silently slip:

- **Privacy-invariant guard → task S6** (Phase 0 stub; enforces at M4.1). The
  highest-leverage one — it protects the "0 subprocessors in the default path"
  claim across the whole build.
- **Tests → TDD where it's deterministic and bug-prone.** Write the You/Others merge
  (M1.2) and the notes pipeline / map-reduce (M1.8) tests *with* the code (the `tdd`
  skill fits). Plus: capture soak (M0.6), repository/FTS (M5.2), end-to-end
  record→notes, and UI smoke for the panel/library.
- **Localization (EN/ES) → M1 + M6.** String Catalogs from M1 (cheap discipline);
  Spanish translation + QA is a **named M6 task** (PRD §5 first-class).
- **Accessibility → per-milestone DoD + M6.4 audit.** Labels/focus/Dynamic Type as
  each surface is built; full audit in M6.4 (PRD §14.3 "accessibility done right").

**Definition of Done — applied to every milestone:** code compiles under Swift 6
strict concurrency · deterministic logic has tests · user-facing strings are in the
String Catalog · new UI has a11y labels + focus order · **the privacy guard is
green** · the milestone's Exit criteria are demonstrably met.

---

## Critical path & sequencing

```
Setup(+S6 guard) → M0 ─┐
                        ├→ M1 → M2(dogfood) → M3(M3b→M3a) → [ALPHA + commit/kill] → M4 → M5 → M6 → launch → v1.1 → Phase 2 → Phase 3
   NQ notes-quality spike ┘
```

NQ runs parallel to / right after M0 (it needs only transcripts + the two
generators, not the live pipeline). Otherwise mostly linear for one developer.
Reused-component note: build the two-sided chat (M3b.1) well once — M5.6 depends on
it. Safe parallelism: M6 docs (M6.6) and the release pipeline (M6.7) can be prepped
during quieter stretches.

**Decision points:** M0.4 (capture path) · NQ.3 (on-device notes viability) · the
post-M3 **alpha commit/kill** (build the M4–M6 back half at all?).

**Rough whole-of-v1 ballpark:** ~6–9 months of solo full-time work to a polished,
shippable v1 (M0–M6), assuming M0/M1 don't blow up — caveated, since the craft bar
and the process-tap / SpeechAnalyzer / on-device-notes unknowns are exactly what
stretches. The post-M3 commit/kill checkpoint is what caps the downside if they do.
v1.1 and Phase 2 extend beyond.

---

*This plan tracks PRD v0.2 / Architecture v0.1. As M0.4 (capture path), NQ.3 (notes
viability), the post-M3 commit/kill, and the macOS-26 revisit resolve, update this
plan, the Architecture doc, and the PRD decision log together.*
