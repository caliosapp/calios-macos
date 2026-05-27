# Calios — Product Requirements Document

**Version:** 0.2 (post-grilling consolidation, 2026-05-27)
**Status:** Draft for iteration — solo, full-time build
**Platform:** macOS (Apple Silicon)
**License:** MIT (see §5)
**Domain:** calios.app (owned)

---

## 1. Summary

Calios is a lightweight, **open-source**, **local-first** macOS app that detects when
you join *any* meeting (Zoom, Teams, Google Meet, Slack huddles, FaceTime, etc.),
records it without joining as a bot, transcribes it, and turns it into clean,
editable notes you can store or email — then deletes the audio by default.

It deliberately does **not** do what the incumbents do: no calendar access, no
account, no cloud dependency, no using your meetings to train models. It is a
single-purpose tool that respects the user, and it is open source precisely so
that claim is verifiable rather than promised.

The longer-term vision (§10) is to turn the accumulated notes into a personal /
team **knowledge graph** — a queryable memory of decisions, people, projects,
and commitments across every meeting.

---

## 2. Problem & motivation

Meeting-notes tools have converged on a heavy model. The market leader, Granola,
is an Electron app (React/Node/TypeScript) built for cross-platform reach, ~250 MB
installed. Across that category the recurring frictions are:

- **Calendar / account coupling.** Full functionality typically requires a
  Google Workspace or similar account and calendar access.
- **The entire pipeline is cloud.** Granola's own Trust Center lists 15
  subprocessors. Audio goes to **two** cloud transcription providers (Deepgram
  and AssemblyAI); the transcript→notes step runs through cloud frontier models
  (**Anthropic, OpenAI, and Google Cloud**); core infrastructure is AWS. So both
  your meeting *audio* and its *full transcript* leave your machine to multiple
  third parties — despite the "runs locally" framing.
- **Product-usage telemetry.** Amplitude is a listed subprocessor for usage
  analytics.
- **Data used for training by default.** Several tools, Granola included, use
  meeting data to improve models unless you opt out on an enterprise tier.
- **Weight & opacity.** Big installs, closed source, unclear retention.

For a manager recording colleagues, **trust is the product**. The strongest
trust signal available is an auditable, open-source, local-first implementation —
one whose own "subprocessor list" is, by default, **empty**.

---

## 3. Goals & non-goals

### Goals
- Detect meetings app-independently via microphone usage, not per-app integrations.
- Capture both sides of the conversation as **two separate tracks**.
- Real-time streaming transcript and near-instant notes on Stop.
- Produce high-quality notes with a **switchable** generation backend
  (on-device vs. bring-your-own-API-key).
- Default to **deleting audio** once notes exist; keeping audio is opt-in.
- Stay small, fast, and native. No Chromium, no background account sync.
- **Win on craft.** A noticeably better-designed, faster, more delightful native
  experience than both the cloud incumbents and the OSS peers — plus a few
  signature "wow" features (§14.3). Product quality is a primary differentiator,
  not a finishing touch.
- Be genuinely open source, with a pluggable architecture that invites
  contribution (new ASR backends, note templates, exporters).

### Non-goals (for now)
- No calendar, CRM, or task-tool integrations in v1.
- No accounts, login, or server component in v1.
- No Windows/Android. macOS-only is a deliberate choice (see §9).
- No automatic posting/sending on the user's behalf.

---

## 4. Target users

1. **Managers & ICs in back-to-back meetings** who want reliable notes without
   ceremony.
2. **Privacy-conscious professionals** (legal, healthcare-adjacent, finance) who
   cannot send meeting audio to third-party clouds.
3. **The developer / OSS community**, who are both early adopters and the
   distribution channel (see §5).

---

## 5. Strategy: open source as the go-to-market

OSS is not just a license choice here; it is the marketing and trust engine.

- **Auditability = trust.** A tool that silently records meetings earns adoption
  only if people can verify what it does with the audio. Open source makes the
  privacy claims checkable.
- **Developer-led distribution.** Launch via GitHub, Hacker News, and the macOS
  indie/dev community. Stars, forks, and "I read the code" carry more weight than
  ad spend for this audience.
- **Contribution surface.** A pluggable ASR/notes/exporter architecture lets the
  community add backends and templates, expanding capability without core team
  cost.
- **Revenue: open-core now, hosted graph later.** The core app is free and MIT,
  but a paid **signed/notarized convenience build** and/or a one-time **"Pro"
  license** for the power tier (kept-audio, batch re-pass, advanced templates,
  later diarization), plus GitHub Sponsors, monetize the *individual* launch
  audience from v1 — the same open-core model Meetily and StenoAI run. MIT makes
  the paywall deliberately soft (anyone can fork and rebuild), so what's sold is
  convenience, signing, and support, not code restriction. The optional remote
  knowledge graph (§10) remains the *eventual* expansion and a natural managed
  paid tier later — not the sole revenue plan — without ever compromising the
  local-only path.

Caveat: open source is the *trust* lever vs. the cloud incumbents, but it is **not**
a differentiator vs. the existing OSS peers (Meetily, StenoAI), which are also
MIT-licensed and local. The differentiation against them is technical and
experiential — native, real-time, minimal, and **better-crafted** (see §14.2–14.3),
not the license.

**Decision — license: MIT.** Maximizes adoption and downstream use with minimal
friction, which suits OSS-as-marketing. (Apache-2.0 would have added an explicit
patent grant; copyleft would protect against closed forks at the cost of commercial
adoption — both were considered and set aside.) One follow-on: confirm dependency
licenses are MIT-compatible — notably FluidAudio (Apache-2.0, fine) and its pyannote
model weights (CC-BY-4.0, attribution required); see §7.5.

**Decision — launch language focus: English & Spanish.** Marketing, the landing
page, the default app UI localization, and first-class QA target English and Spanish
to reach the two largest addressable audiences with one focused effort. This is a
*marketing and prioritization* choice, not a product limit — the transcription
engines still cover many more languages (Whisper ~99; SpeechAnalyzer many), so other
languages keep working; they're just not the headline. Conveniently, EN/ES are also
where the on-device stack is strong (English broadly; Spanish was among
SpeechAnalyzer's best results), so the marketing focus and the technical sweet spot
line up.

---

## 6. MVP scope

| Area | Requirement |
|---|---|
| **Detection** | App-agnostic, via a **bidirectional** signal: a process *other than Calios* holding an active mic input stream **and** concurrent system-output (far-end) audio. A built-in **suppression list** (Voice Memos, Dictation, Siri, QuickTime, etc.) filters solo-mic apps; the responsible process's identity is a *confidence* signal, not a hard dependency. In-person meetings (no far-end track) are **manual-start only**. |
| **Start behavior** | Default: detect → show a small "Record this meeting?" prompt. Alternatives in settings: auto-start, or fully manual. |
| **Capture** | Dual track: system output via Core Audio process tap (target: no Screen Recording permission); microphone via AVAudioEngine. **ScreenCaptureKit is the pre-accepted fallback** if the process-tap path proves unreliable or requires a permission on macOS 26 (accepting Screen Recording then); no virtual-audio-device path. See §9, §13. |
| **Transcription** | **Real-time streaming** (live transcript as people speak), pluggable engine, on-device default. Optional batch re-pass for higher fidelity when audio is kept. See §7. |
| **Diarization** | "You vs. Others" free from the two tracks (covers 1:1s and small calls); manual speaker rename in v1. Per-speaker auto-diarization (FluidAudio / AssemblyAI) is deferred to **v1.1**, spiked against real user audio post-launch. See §7.5. |
| **Notes** | Transcript → notes via **templates**, **enriching the user's own in-meeting notes** when present. Real-time transcript means notes are ready within seconds of Stop. Emits structured fields (decisions, action items, entities). Switchable engine: on-device or bring-your-own API key. See §8. |
| **Live notes** | When recording starts, a **notes panel** opens (floating, resizable): the user's free-text notes on top, the **live transcript as a two-sided chat view** (You vs Others) below. Notes are timestamped and merged into the final summary on Stop. See §8. |
| **Transcript view** | Every saved note can switch between the **Notes** summary and the **Transcript** rendered as the same chat view (timestamped, selectable bubbles; segment playback if audio kept). See §8.7. |
| **Retention** | **Audio deleted by default** once the transcript exists. "Keep full recording" is an explicit opt-in toggle (also enables the optional batch re-pass; post-hoc diarization arrives in v1.1, see §7.5). |
| **Storage** | Each meeting stored locally as a folder (`transcript.md`, `notes.md`, metadata) keyed by stable ID; standalone notes live under a parallel `Notes/<id>/`. A separate local **library index (SQLite + FTS5)** records the folder tree, note→folder assignments, and the structured fields that seed Phase 3 — and powers instant search. No cloud, no telemetry. See §9. |
| **Sharing** | Hand off to Mail.app prefilled (no SMTP, no credentials). Copy to clipboard. Markdown export. |
| **UI — two surfaces** | (1) **Menu bar** (no Dock icon) for status, start/stop, and the live notes panel. (2) **Main window** for the full library: left-side navigation, search, and the note view/editor. Clean permission onboarding in the spirit of Granola. |
| **Library & folders** | All notes organized in a **user-created, nestable folder hierarchy** (drag-and-drop to move/organize), single-parent in v1 (tags later). Standalone (non-meeting) notes supported. *Folder file attachments are deferred post-launch.* |
| **Consent** | Visible recording indicator; default detect-then-ask keeps recording a deliberate act. |

---

## 7. Transcription strategy (the critical component)

Transcription quality is the make-or-break of this product, and Calios targets
**real-time streaming transcription** rather than the batch, process-after-the-fact
model that tools like Steno use. The transcript should build live during the
meeting, not appear minutes after it ends. The right call is a **pluggable engine
with a strong on-device default**, because the engine choice trades off privacy,
accuracy, speed, language coverage, latency, and cost differently for different
users.

### 7.1 What actually matters for meetings

Clean-audio Word Error Rate (WER) — the number most benchmarks lead with — is
the *least* relevant metric here. Meeting audio is messy. What matters:

- **Disfluent / overlapping speech** (fillers, restarts, cross-talk).
- **Accents** and non-native speakers.
- **Domain jargon** and proper nouns (custom vocabulary).
- **Speaker attribution** (who said what) — a known weak point of Granola in
  group calls.

The dual-track design already solves the simplest diarization case (you vs.
everyone else). True per-participant diarization is a separate, harder problem
(§7.5).

### 7.2 Real-time streaming vs. batch — and why real-time wins here

Two processing models exist:

- **Batch (post-hoc):** record the whole meeting, then transcribe the file. Simple,
  and yields the *highest* accuracy because the model sees full context. But the
  user waits after every meeting, sees nothing live, and notes can't begin until
  the recording stops. This is the Steno-style model Calios is deliberately moving
  away from.
- **Real-time (streaming):** audio is fed to the recognizer continuously and text
  appears as people speak. Modern streaming APIs emit **volatile** results (fast,
  provisional guesses) that are then replaced by **finalized** results once more
  context arrives. Slightly lower peak accuracy than batch, but the UX is far
  better and downstream notes can be assembled progressively.

Calios chooses real-time as the primary mode for three reasons:

1. **Live transcript** gives the user confidence it's working and something to
   glance at and jot against during the call.
2. **Near-instant notes.** Because transcription happens *during* the meeting,
   notes can be generated within seconds of pressing Stop instead of after a long
   batch pass.
3. **It pairs with the enrichment mechanic (§8).** Live transcript + live
   note-jotting is the experience that makes these tools feel good.

**Reconciling streaming accuracy with the delete-audio default.** Streaming is
slightly less accurate than batch, and by default we delete the audio — so the
streaming transcript is the only transcript. That's an acceptable trade for most
meetings. For the cases that need maximum fidelity, the **"Keep full recording"**
toggle (§6) unlocks an optional **final high-accuracy batch re-pass** (e.g. Whisper
large-v3) over the retained audio once the meeting ends, replacing the live
transcript with a cleaner one. So: real-time always for the live experience;
optional batch refinement only when the user chose to keep audio.

### 7.3 On-device engines (privacy-preserving)

**Apple SpeechAnalyzer / SpeechTranscriber (macOS 26 Tahoe) — recommended MVP default.**
Apple's new transcription API, introduced at WWDC 2025, is a major step up from
the legacy framework and is **built for real-time streaming**: audio is fed via an
`AsyncStream`, and it emits volatile (live) results that are replaced by finalized
ones — exactly the live-transcript model Calios wants. The same on-device tech
powers macOS Tahoe's offline Live Captions. Independent testing (MacStories' "Yap"
tool) clocked it ~55% faster than Whisper Large-v3 Turbo on a long file with no
noticeable quality difference *in that test*. More rigorous accuracy testing is
nuanced: 9to5Mac found it middle-of-the-road — clearly ahead of NVIDIA Parakeet,
still behind Whisper for high-stakes English. A large 13,000-sample comparison
(Dictato) found it the *most accurate on-device engine* for clean read-aloud
French, Spanish, German, and Italian (Italian ~4.0% WER, the best on-device figure
they recorded), with WhisperKit still narrowly leading English. It runs natively,
needs no model download, and sends nothing off-device. It lacks the older API's
full custom-vocabulary feature, though it does support lighter **contextual
biasing** (`contextualStrings`) to nudge known terms.

**Legacy `SFSpeechRecognizer` (Apple Dictation class) — avoid for production.**
This is what a quick prototype reaches for, but it has an architectural ~30-second
timeout, drops words in long sessions, and has no custom vocabulary. Unsuitable
for meeting-length audio. *Note: the current code prototype uses this; migrating
to SpeechAnalyzer on macOS 26 is a required step — doubly so now that we want
streaming.*

**Whisper via whisper.cpp / WhisperKit — the high-accuracy batch option, not the live path.**
Widely regarded as the most accurate open-source ASR, supporting **99 languages**
(which would let Calios exceed Granola's 10 desktop languages), with model sizes
from tiny (~75 MB) to large-v3-turbo (~1.5 GB). Crucially, Whisper is **a batch
model** — it processes ~30-second windows and does not stream natively; "real-time
Whisper" wrappers chunk and re-run audio, adding latency and complexity. So in
Calios, Whisper is **not** the live engine. Instead it is the optional **final
high-accuracy re-pass** over retained audio (per §7.2) and the engine of choice for
multilingual coverage when the user keeps recordings. Fully on-device. WhisperKit
is optimized for Apple Silicon and offers some streaming, but for live use Apple's
native API is the better fit.

### 7.4 Cloud engines (opt-in only, off by default)

For users who explicitly accept the privacy tradeoff in exchange for top accuracy,
real diarization, and speech-intelligence features. Both offer **native real-time
streaming** (WebSocket), so they slot into the live-transcript model directly:

- **Deepgram (Nova-3):** fastest and cheapest (~$0.004/min batch), sub-300ms
  streaming latency, self-serve keyword boosting / custom vocabulary, ~8% WER on
  noisy real-world audio.
- **AssemblyAI (Universal-2):** very strong English (~2% WER on clean academic
  sets), the best **word-level speaker diarization** of the two, real-time
  streaming, and built-in speech-understanding (PII redaction, summarization).

**Important caveat on benchmarks:** every vendor publishes numbers showing itself
winning (Deepgram's blog claims ~30% lower WER than AssemblyAI; AssemblyAI's
claims the reverse on its workloads). These are not neutral. The only reliable
method is to test shortlisted engines on *your own representative meeting audio*.
This is a recommended pre-build evaluation task (§13).

### 7.5 Per-speaker diarization (feasibility)

**The dual-track design makes this problem much smaller than usual.** Normally
diarization is hard because you start from one mixed stream and must guess how many
speakers there are and who is who. Calios already has two physically separate tracks:
the **mic track is always exactly one known speaker (You)**, and the **system track
holds every remote participant mixed together**. So "You vs. Others" is solved
perfectly and for free, and the *only* remaining task is separating voices *within
the system track* — a narrower problem, and one where the model never has to cope
with the user's own voice bleeding in.

**Local is feasible today.** `FluidAudio` is a Swift-native, open-source
(Apache-2.0) SDK that runs pyannote-based diarization as CoreML models on the Apple
Neural Engine. It is fast enough to be effectively free in our pipeline (~50×
real-time, so a long meeting diarizes in seconds), is language-agnostic (acoustic,
not lexical), offers both offline and streaming pipelines, and runs entirely
on-device with no network calls. It also exposes **speaker embeddings**, which
opens a path to naming recurring people (below). It targets macOS 14+, so our
macOS 26 floor is no constraint.

Recommended local pipeline: stream the live transcript as You/Others during the
call; on Stop, run FluidAudio over the accumulated **system track** and align its
speaker segments to the transcript segments by timestamp overlap → *You /
Speaker 1 / Speaker 2 / …*. This runs in the same post-Stop window as note
generation, so it doesn't delay the live experience. It does require holding the
system-track audio until diarization completes, then deleting per the retention
setting (delete *after* diarization).

**Cloud is the higher-quality opt-in.** AssemblyAI has the strongest word-level
diarization of the providers we looked at; sending the system track there yields
better separation on hard cases, gated behind the same opt-in as cloud
transcription/notes.

**The honest hard part.** Diarizing a *single, already-mixed, compressed VoIP
stream* (which is what the system track is) is meaningfully harder than diarizing a
clean multi-mic recording. Overlapping speech and codec artifacts degrade
clustering. So local quality is likely "good but imperfect," and this is exactly
why it earns a measurement spike rather than an assumption.

**Naming.** Diarization yields "Speaker N," not names. Two paths: (1) manual rename
in the notes UI (simple, v1-able); (2) **voice-profile enrollment** using
FluidAudio's embeddings — label "Speaker 2 = Sam" once, then auto-match Sam in
future meetings. Genuinely differentiating, but a later phase, and the stored voice
embeddings are sensitive data that must stay local and opt-in.

**Real-time per-speaker** is technically possible (FluidAudio has a streaming
pipeline with tentative→finalized labels), but live labels can revise as clustering
stabilizes, so the live view stays at You/Others and per-speaker is finalized in the
post-Stop pass. Live per-speaker is a later enhancement.

**Plan (revised):** per-speaker auto-diarization is **deferred to v1.1**, not v1.
For a solo build it is the highest cost / least-certain-payoff item: its value
concentrates in 3+-participant calls, which is exactly where diarizing a single
mixed, codec-compressed VoIP stream is hardest, and it entangles the
delete-by-default flow (audio must be held until diarization completes). v1 ships
**You/Others + manual speaker rename**, which already nails 1:1s and small calls.
The FluidAudio quality spike then runs *post-launch against real user meeting
audio* — a far better test set than synthetic files — and ships in v1.1 if it
clears the bar, with AssemblyAI as the opt-in cloud path. Voice-profile naming and
live per-speaker remain later still.

> Licensing note for an MIT project: FluidAudio's SDK is Apache-2.0 (fine to depend
> on from MIT), but the underlying pyannote model weights are CC-BY-4.0 (attribution
> required). Confirm this is acceptable before bundling. (See §13.)

### 7.6 Transcript refinement: live self-correction vs. AI cleanup

The "transcript that keeps fixing itself while you record" effect is really two
different mechanisms, and only one of them is AI in the LLM sense:

1. **Streaming self-correction (inherent, always on).** Streaming recognizers emit
   *volatile* guesses that are replaced by *finalized* results as more audio
   arrives — so a half-heard word visibly corrects itself a moment later. This is
   the ASR model refining its own hypothesis with more context, not a separate AI
   pass, and we get it for free from SpeechAnalyzer (and from Deepgram/AssemblyAI).
   This likely accounts for much of what you saw live in Granola.

2. **LLM cleanup pass (optional, this is the "AI" part).** Separately, the
   finalized transcript can be run through an LLM for **spoken→written** cleanup:
   punctuation and casing, removing fillers and false starts, applying formatting
   (numbers, "Q2"), and repairing obvious context-based mis-hearings. This reuses
   the same switchable engine as notes (§8.6) — light cleanup runs fine on-device
   (Foundation Models); heavier rewriting benefits from a frontier model.

**The fidelity caveat (and our decision).** An LLM rewriting a transcript can
quietly *change meaning* — "correcting" a sentence to what it assumes was said,
or smoothing away a hedge that mattered. For a meeting record people may rely on,
that's a real risk, and it compounds the hallucination concern in §8.8. So:

- Streaming self-correction: **always on** (it's just better recognition).
- LLM cleanup: **optional and light-touch by default** (punctuation, casing,
  disfluency removal, formatting) rather than free rewriting; the **raw transcript
  is always preserved** alongside the cleaned one so nothing is lost; and cleanup
  runs per-segment with grounding so it can't invent content.
- It's also a privacy lever: on-device cleanup stays local; API cleanup sends
  transcript text out (already true if API notes are enabled).

### 7.7 Decision

- **Mode:** real-time streaming is the primary path; optional batch re-pass only
  when the user keeps audio and wants maximum fidelity.
- **v1 live default:** Apple SpeechAnalyzer (macOS 26+) streaming, on-device,
  zero-setup, free.
- **v1 batch / multilingual option:** WhisperKit/whisper.cpp with selectable model
  size, used for the high-accuracy final re-pass and for 99-language coverage.
- **v1 optional, opt-in:** cloud streaming plug-in (Deepgram or AssemblyAI),
  clearly flagged as leaving the device.
- **Architecture:** a single `Transcriber` protocol that exposes a streaming
  interface (live partial + finalized segments), so engines are swappable and
  community-contributable. "Bring your own ASR" is itself an OSS selling point.
- **Diarization:** You/Others always (free from dual tracks) + manual rename in v1;
  per-speaker auto-diarization on the system track (FluidAudio local / AssemblyAI
  cloud) is deferred to **v1.1**, spiked post-launch against real user audio (§7.5).
- **Refinement:** streaming self-correction always on; optional light-touch LLM
  cleanup with the raw transcript preserved (§7.6).

---

## 8. Notes generation (transcript → notes)

Transcription produces a raw, timestamped wall of text. Turning that into notes a
busy manager actually keeps is the real product. This is where Calios either earns
its place or becomes "yet another transcript dump." It is treated as a distinct
pipeline, separate from (and downstream of) the transcription engine in §7.

### 8.1 The core mechanic: enrich, don't just summarize

There are two ways to generate notes, and Calios supports both:

- **Pure summarization:** transcript in → notes out. The fallback when the user
  did nothing during the meeting.
- **Enrichment (default when available):** the user jots sparse bullets *during*
  the meeting; the model merges those with the transcript, using the user's notes
  as a steering signal for what mattered and how to structure the output. This is
  the mechanic that makes Granola feel good — you write "pricing — pushback from
  Sam, revisit Q3" and get back a properly fleshed-out, transcript-grounded
  section. The user's own emphasis beats any generic summary.

When in-meeting notes exist, enrichment is the default; otherwise Calios falls back
to summarization.

**The live notes panel.** This is the capture surface for enrichment, and it is
MVP, not post-hoc. When recording starts, a compact floating panel opens with the
user's own free-text notes at the top and the **live transcript rendered as a
two-sided chat view** below it: the user's own speech (the mic track) as bubbles on
one side, everyone else (the system track) on the other — exactly the You/Others
split the dual tracks give us, so the chat layout is free. New utterances stream in
live as volatile→finalized bubbles. The user's notes are timestamped as they type,
so the model can line them up against the corresponding part of the transcript. On
Stop, those human notes are fed into the notes pipeline (§8.3) as a first-class
input and are **always reflected in the final summary** — the user's own words and
emphasis are treated as ground truth, not optional context. The panel is resizable
and can sit beside the meeting window; closing it doesn't stop recording.

When per-speaker diarization (§7.5) is available, the Others side gains per-speaker
labels/colors (Speaker 1, Speaker 2, …) rather than a single "Others" voice.

### 8.2 Templates

Notes structure is **template-driven** rather than one-size-fits-all. A template is
a section schema plus a prompt fragment. Ships with a small built-in set:

- **Generic meeting** (Summary / Key points / Decisions / Action items / Open questions)
- **1:1**, **Standup**, **Interview**, **Sales / discovery call**

Users can add or edit templates. Because a template is just text + schema, this is
a natural **community contribution surface** for the OSS project (a template
gallery), and lets the output match the user's existing note conventions. **v1
ships a minimal set (Generic meeting + 1:1)**; the remaining templates and the
gallery are a post-launch, community-driven expansion.

### 8.3 The pipeline

```
inputs:  transcript (with You/Others labels)
       + user's in-meeting notes (optional)
       + selected template
   │
   ▼
[ assemble prompt ] → [ LLM ] → [ structured result ] → [ render to markdown ]
                                        │
                                        └──► structured fields persisted for Phase 3 (§10)
```

The speaker labels matter: knowing a line came from *You* vs *Others* lets the
model attribute commitments correctly ("you agreed to send the deck" vs "they will
review by Friday") rather than guessing.

### 8.4 Structured extraction — the bridge to the knowledge graph

The notes step does not only emit prose. It also extracts **structured fields**:

- decisions (statement)
- action items (`{ owner, task, due? }`)
- entities (people, projects, companies mentioned)
- open questions

These are rendered into the human-readable notes *and* persisted as structured
data. This is the deliberate hook for Phase 3 (§10): the knowledge graph is built
from this structured layer, so getting it right now means the graph is mostly a
matter of connecting records later rather than re-mining transcripts.

### 8.5 Handling long meetings (context limits)

A two-hour meeting overflows any model's context window, especially the smaller
on-device model. Strategy:

- **Map-reduce:** chunk the transcript on speaker/time boundaries, summarize each
  chunk into terse points, then synthesize the chunk summaries into final notes
  against the template.
- The on-device path uses smaller chunks (tighter context) than the API path.
- Action-item and decision extraction runs over the *full* set of chunk outputs so
  nothing late in the meeting is lost.

### 8.6 Engine & the quality/privacy tradeoff

Notes generation uses the same **switchable** backend as the rest of the app:

- **On-device** (Apple Foundation Models): private, free, no key — but the
  on-device model is small, so synthesis quality (especially structure and
  action-item precision) is noticeably weaker than a frontier model.
- **API key** (Claude / OpenAI): meaningfully better notes, at the cost of sending
  the *transcript text* (not audio) to the provider, using the user's own key.

This mirrors the transcription tradeoff in §7: privacy-maximal by default, with an
opt-in higher-quality path. Note quality is dominated by this choice far more than
by the transcription engine, so it is the more important quality lever of the two.
Tellingly, Granola routes this exact step through cloud frontier models (Anthropic,
OpenAI, Google) rather than anything on-device — strong evidence that frontier-model
quality is what users notice, and a fair expectation to set for the on-device path.

### 8.7 Views: notes and transcript-as-chat

A saved note has two views the user can switch between:

- **Notes** — the generated, editable summary (default).
- **Transcript** — the full conversation log rendered as the **same two-sided chat
  view** as the live panel (You vs Others, per-speaker labels when diarized). This
  is the "open the transcription log and read it as a chat" view; bubbles are
  timestamped and selectable, and tapping one can jump to that point. If audio was
  kept, a bubble can also play its segment.

### 8.8 Grounding, editing, regeneration

- **Grounding:** the prompt instructs the model to use only what the transcript
  supports and to invent nothing — LLMs are prone to fabricating plausible action
  items. This is a correctness risk to test explicitly.
- **Editing:** generated notes are fully editable; edits persist to `notes.md`.
- **Regeneration:** the user can re-run with a different template or after editing
  their in-meeting notes, without re-transcribing.

### 8.9 Decision

- In-meeting note jotting + enrichment is core MVP, not a later add-on.
- Template-driven, community-extensible output (v1 ships Generic + 1:1, §8.2).
- Emit structured fields (decisions/actions/entities) from day one to seed Phase 3.
- Map-reduce for long meetings; switchable on-device/API engine, with the honest
  framing that the API path produces materially better notes.
- **Default & nudge placement:** the on-device path is the default and the
  trust-first first impression; the BYO-API upgrade is surfaced two ways — a
  *skippable* soft mention in onboarding (framing local as the default) **and** a
  contextual one-tap **"regenerate with your key"** action at the notes view, once
  the user has seen a real on-device result on their own meeting. Framing
  throughout: "your key, your provider, never ours."

---

## 9. Technical architecture

- **Fully native Swift / SwiftUI.** Granola uses Electron *because* it ships Mac
  and Windows from one web codebase — a benefit Calios doesn't need as a Mac-only
  tool. Going native buys a far smaller install, lower memory, and first-class
  access to Core Audio process taps and Apple's on-device speech/LLM frameworks.
  Tradeoff: a future Windows port would be a separate codebase, not a recompile.
- **Minimum OS: macOS 26 (held as revisitable).** The real reason is
  *differentiation, not just simplicity*: the newest on-device stack — streaming
  SpeechAnalyzer + Foundation Models + Core Audio process taps — is what sets
  Calios apart from the Whisper/Ollama OSS peers, and supporting older macOS would
  mean maintaining a second, heavier, less-private stack (Whisper ASR + a bundled
  LLM or API-only notes) that contradicts the pitch. macOS 26 is the only
  configuration that delivers the entire promise — zero-setup, private, tiny,
  real-time — at once. **Revisit trigger:** if post-launch data shows the OS
  requirement is the #1 install blocker (likeliest casualty: the manager persona on
  MDM-managed work Macs held back from major upgrades), the planned fallback is to
  pull **WhisperKit forward from Phase 2** as the sub-26 ASR with API-key notes — a
  measured retreat, not a second product. (Note: web-analytics "old macOS" figures
  are inflated by Safari's frozen `10_15_7` user agent and can't actually measure
  macOS 26 adoption.)
- **Two UI surfaces, one app.**
  - *Menu bar* (`MenuBarExtra`, `LSUIElement`, no Dock icon): status, start/stop,
    recent meetings, and it spawns the live notes panel during a recording.
  - *Main window* (opened on demand): the full library — a left sidebar with
    Home / All notes / Search and the user's folder tree, a note list, and the
    note view/editor. This is a standard `Window` scene; opening it does not add a
    persistent Dock presence beyond while it's open.
  - *Live notes panel*: a floating `NSPanel`/utility window shown while recording,
    hosting the live transcript + the human-notes editor.
- **Capture:** `AudioHardwareCreateProcessTap` + private aggregate device for
  system audio; `AVAudioEngine` for mic. Two tracks. The process-tap path (and its
  exact permission prompts on macOS 26) is the **first thing spiked** (§13); if it
  is unreliable or demands a permission anyway, **ScreenCaptureKit is the
  pre-accepted fallback** for system audio (still fully native, at the cost of the
  no-Screen-Recording onboarding edge). A virtual-audio-device path (BlackHole) is
  ruled out — it kills zero-setup.
- **Live transcription:** each track's audio is forked — written to a track file
  *and* pushed into a streaming recognizer (SpeechAnalyzer via
  `AsyncStream<AnalyzerInput>`) that emits volatile + finalized segments. The two
  streams' segments are merged live by timestamp into the You/Others transcript.
  On Stop, if audio is kept, an optional batch re-pass replaces the transcript.
- **Detection:** Core Audio per-process `IsRunningInput` observation.
- **Notes:** `NotesGenerator` protocol → Foundation Models (on-device) or
  URLSession to Claude/OpenAI with a Keychain-stored key.
- **Storage & library model.** Each meeting is a self-contained folder keyed by a
  stable ID under `~/Library/Application Support/Calios/Meetings/<id>/`
  (`transcript.md` plus `transcript-raw.md` when cleanup is on, `notes.md`,
  `humannotes.md`, `meeting.json`); standalone (non-meeting) notes live under a
  parallel `Notes/<id>/`. The user-facing **folder hierarchy is kept separate**
  from this physical storage: a single local **library index — SQLite with FTS5**
  (decided; chosen over a JSON tree for transactional integrity, the instant
  full-text search promised in §14.3, and a relational home for the Phase-3
  structured fields) — stores folder nodes (id, name, parent), the note→folder
  assignments (single-parent in v1; tags later), and the structured
  decisions/actions/entities. The markdown files remain the human-readable source
  of truth on disk; the DB is the index/metadata/structured layer over them. The
  sidebar renders the tree from the index; moving a note between folders or
  reordering edits the index only — **no files are moved**, keeping references
  stable. (Folder file attachments are deferred post-launch.)
- **Distribution:** Developer-ID signed + notarized, **unsandboxed** (process taps
  have no clean sandbox entitlement). Not Mac App Store unless re-architected onto
  ScreenCaptureKit. Source is free to build; a signed/notarized convenience build
  is a paid open-core option (§5).

### Expected app size
Native changes the size class entirely. With SpeechAnalyzer (no bundled model)
the binary is on the order of ~15–20 MB. If a Whisper model is bundled instead,
the model dominates: tiny ~75 MB, base ~140 MB, small ~460 MB. Either way,
comfortably at or below the ~250 MB Electron baseline — and likely far below if
the Whisper model is downloaded on first run rather than shipped.

---

## 10. Roadmap

### Phase 1 — Local app (MVP)
Detection, dual-track capture, **real-time streaming** transcription, switchable
notes, delete-audio default, email/clipboard/markdown export, menu-bar UI with a
live transcript/note-jotting panel.

**Build sequence (solo): walking skeleton first.** Start with the thinnest
end-to-end slice — *manual* start/stop (no detection) → dual-track capture →
SpeechAnalyzer live transcript in a plain window → on-device notes (one template)
on Stop → save to a folder. That single slice retires the three scariest unknowns
at once (process-tap capture, streaming quality/latency, on-device notes quality),
so it *is* §13 validation tasks 6, 8, and 9 — done by building rather than as
separate spikes. Only then layer: detection → the live enrichment panel + human
note-jotting → BYO-API notes + regenerate nudge → the folder library/search.
Per-speaker diarization is **v1.1** (§7.5).

### Phase 2 — Open-source launch
Public repo, contribution docs, pluggable ASR/notes/exporter interfaces,
permissive license, GitHub/HN/community launch. Add WhisperKit and an opt-in
cloud ASR plug-in.

### Phase 3 — Knowledge graph over meeting notes
The differentiating vision. Every meeting's notes become structured data —
entities (people, projects, topics), decisions, action items, and the relations
between them — assembled into a graph that is a personal/team memory.

Capabilities this unlocks:
- **Cross-meeting recall:** "What did we decide about pricing across all Q2 calls?"
- **Commitment tracking:** "All open action items owned by Priya, oldest first."
- **Project threads:** a timeline of how a topic evolved across meetings.
- **Entity pages:** auto-built context on a person, project, or customer.

Two deployment modes, mirroring the app's philosophy:
- **Local graph:** on-device store + local embeddings, fully private, default.
- **Remote graph:** optional hosted/synced graph for teams — the natural place
  for a future managed paid tier, kept strictly separate from the local-only path.

Open technical questions: graph store (embedded vs. server), extraction pipeline
(LLM-based entity/relation extraction from notes), embeddings + retrieval for
semantic query, and the query/UI surface (chat over your meetings vs. structured
browse). To be specified in a follow-on PRD.

The **folder library** built in Phase 1 is the natural home for this — "chat across
notes / this folder" sits right where the user already organizes their meetings
(as both reference apps show). One design note taken from Steno's UI, which disables
cross-note chat without a cloud provider because it stuffs the whole corpus into a
prompt: a **retrieval-based** approach (local embeddings + RAG over the folder)
fits the context window and can stay **on-device**, which would let Calios offer
cross-note chat locally where Steno cannot.

---

## 11. Privacy & data model

- Audio, transcripts, notes, the user's human notes, the folder library/index, and
  any attachments live only on disk under Application Support.
- **Audio is deleted by default** after notes are generated; retention is opt-in.
- On-device transcription + on-device notes send nothing off the machine.
- The only network calls are the **opt-in** API-notes engine and the **opt-in**
  cloud ASR plug-in, each to the provider the user chose, with their own key.
- **No telemetry. No training on user data. No account.**
- Open source so all of the above is verifiable.

---

## 12. Consent & legal

Recording conversations carries real legal weight; many jurisdictions require
**all-party consent**. As a tool often used by managers recording reports, the
trust dimension is as important as the law. A tension to own honestly: because
Calios deliberately does **not** join as a visible bot, the *other* participants
get no in-meeting signal that they're being recorded — so the privacy promise is
about *the user's data vs. clouds*, not about hiding recording from the room.
Requirements:

- Visible recording indicator while active (on the user's machine).
- Default "detect-then-ask" so recording is always a deliberate act.
- Documentation that prompts users to obtain consent and check local law; position
  Calios as "for meetings you have the right to record."

**Decision — consent surface: documentation-only for v1.** No active/blocking
consent step (it would add per-session friction and penalize legitimate
one-party-consent users). Acknowledged as the lightest viable stance; a near-free
optional **"insert a consent line into the meeting chat"** affordance is held in
reserve as a cheap hedge if the covert-recording critique bites at launch.

This is guidance, not legal advice; jurisdiction-specific rules vary.

---

## 13. Decisions & remaining questions

*(Updated 2026-05-27 after a structured grilling pass; this is a solo, full-time
build — scope and sequencing reflect that.)*

**Resolved**

1. **OSS license — MIT.** (§5)
2. **Minimum OS — macOS 26, held as revisitable.** The newest on-device stack *is*
   the differentiation; a fallback stack would contradict the pitch. If post-launch
   data shows the OS floor is the #1 install blocker, pull WhisperKit forward from
   Phase 2 as the sub-26 ASR. (§9)
3. **Capture — process-tap first, ScreenCaptureKit as pre-accepted fallback.** No
   virtual-audio-device path. Verifying the process-tap path and its exact
   permission prompts on macOS 26 is build task #1. (§9, validation task 6′)
4. **Library store — SQLite + FTS5** (decided over a JSON tree): instant search,
   transactional integrity, and a relational home for the Phase-3 structured
   fields. Single-parent folders in v1; tags later. Markdown stays source of truth. (§9)
5. **Detection — bidirectional + suppression list.** Mic-held-by-another-process
   **and** concurrent far-end audio; process identity is a confidence signal;
   in-person is manual-start. (§6, §9)
6. **Notes engine — on-device default; BYO-API as a skippable soft onboarding
   mention + a contextual one-tap regenerate at the notes view.** "Your key, never
   ours." (§8.6, §8.9)
7. **Per-speaker diarization — deferred to v1.1.** v1 ships You/Others + manual
   rename; FluidAudio spiked post-launch on real user audio, AssemblyAI as the
   opt-in cloud path. (§7.5)
8. **v1 scope cuts.** Folder file attachments deferred; ship Generic + 1:1
   templates only; batch re-pass and LLM cleanup kept but strictly behind their
   opt-in toggles. (§6, §7, §8.2)
9. **Craft posture — narrow wedge.** Bar = zero jank in capture→transcript→notes +
   a few live-only "wow" moments (Notes-in-seconds, Catch-me-up, Moment-flags), not
   overall-craft parity with team-built apps. (§14.3)
10. **Consent surface — documentation-only for v1**, with an optional "insert
    consent line" affordance held in reserve. (§12)
11. **Knowledge-graph architecture — deferred.** Its own PRD when Phase 3
    approaches. (§10)
12. **Monetization — open-core now, hosted graph later.** Core MIT/free + a paid
    signed convenience build and/or one-time Pro license (power tier) + Sponsors;
    the hosted graph is the eventual expansion, not the sole revenue plan. (§5, §10)
13. **Build sequence — walking skeleton first** (§10), which doubles as validation
    tasks 6/8/9.

**Open precondition**

- **Personal runway.** ~12–18 months of solo full-time work with no revenue until
  the open-core tier converts must be funded from somewhere. Not a product
  decision, but the foundation the whole plan rests on; stated here so it isn't
  left implicit.

**Phase 1 validation tasks** (done *by building*, in walking-skeleton order)

6′. **Capture spike (first).** Process-tap dual capture end-to-end on macOS 26;
    confirm reliability and the exact permission prompts; fall back to
    ScreenCaptureKit if needed. (§9)
7′. **ASR bake-off.** SpeechAnalyzer (live default) vs. WhisperKit (batch/keep-audio
    path) on real meeting audio (accented, multi-speaker, jargon, VoIP); cloud
    (Deepgram/AssemblyAI) measured for the opt-in plug-in.
8′. **Notes quality bake-off.** On-device (Foundation Models) vs. API (Claude/OpenAI)
    on identical transcripts; quantify the gap; finalize the Generic/1:1 templates. (§8)
9′. **Real-time accuracy floor.** How far streaming (volatile→finalized) lags batch;
    decide whether the batch re-pass auto-runs when audio is kept or stays manual. (§7.2)
10′. **Dependency license check.** FluidAudio (Apache-2.0) and pyannote weights
     (CC-BY-4.0, attribution) — done before the v1.1 diarization work.
11′. **Cleanup fidelity.** Light-touch vs. rewrite; verify meaning is preserved and
     the raw transcript is always retained. (§7.6)
12′. **Diarization spike — post-launch**, on real user audio, gating the v1.1
     feature. (§7.5)

---

## 14. Competitive positioning

**Primary competitors are the commercial platforms** — Granola first, then Otter,
Fathom, Jamie, and similar. That is the market Calios is competing for: users of paid,
cloud meeting-notes tools who want an open, local, native alternative. Open source is
a **go-to-market and trust lever**, not a head-to-head fight with other OSS projects;
the OSS peers below are adjacent context, not the target.

### 14.1 vs. the incumbents (cloud, closed)

| | Calios | Granola | Otter / Fathom / Jamie |
|---|---|---|---|
| Source | Open | Closed | Closed |
| Calendar/account required | No | Effectively yes | Often yes |
| Transcription | On-device default, cloud opt-in | Cloud (Deepgram + AssemblyAI) | Cloud |
| Notes generation | On-device default, cloud opt-in | Cloud (Anthropic / OpenAI / Google) | Cloud |
| Third-party subprocessors | **0 in default local path** | 15 (per Trust Center) | Many |
| Trains on your data | No | By default (opt-out on enterprise) | Varies |
| Audio retention | Deleted by default | Not stored | Varies |
| Install footprint | Native, small | Electron, ~250 MB | Varies |
| Platforms | macOS only | macOS/Windows/iOS | Broader |

Vs. the incumbents the wedge is **verifiable privacy + simplicity**.

### 14.2 vs. open-source peers (local-first)

The local-first OSS niche is **not empty** — two MIT-licensed players already do much
of what Calios plans, which sharpens (rather than removes) the case for Calios.

| | Calios | Meetily | StenoAI |
|---|---|---|---|
| License | MIT | MIT (Community; Pro/Enterprise tiers) | MIT (open-core) |
| Platforms | macOS 26+ only | macOS, Windows (Linux roadmap) | macOS (Apple Silicon); Windows fork |
| Stack | **Fully native Swift/SwiftUI** | Tauri + Next.js + FastAPI (Rust/Python) | Electron + Python, bundled Ollama+ffmpeg |
| Transcription | **Real-time** via Apple SpeechAnalyzer; Whisper optional | whisper.cpp / Parakeet (real-time), local | whisper.cpp, **post-hoc** (batch) |
| Summarization | Apple Foundation Models (on-device) or BYO API | Ollama (local) or external APIs | Ollama (local) or cloud (not recommended) |
| Per-speaker diarization | FluidAudio (local) / AssemblyAI (opt-in) | Local diarization | Limited |
| Calendar | None (deliberate) | None | Google / Outlook integration |
| Footprint | Tiny native binary, no bundled runtimes | Heavier; separate backend server to run | Large (Electron + Python + Ollama bundled) |
| Cross-note query | Phase 3 (local RAG goal) | — | "Ask StenoAI" (cloud for full corpus) |
| Traction (approx.) | New | ~4.5k★, 180k+ downloads | ~380★, 1k+ downloads |

**How to read this.** These peers aren't the competitive target — they're useful in
two ways. First, they **validate the demand**: multiple MIT-licensed, local meeting
note-takers with real traction confirm there's a privacy-first audience to win away
from the commercial tools. Second, they set the bar for *standing out within* the
open-source field when marketing there. Calios's distinction from them is technical,
not the license: **truly native to one platform** (no Electron/Tauri/Python/Ollama
runtimes, so a far smaller, faster install), built on the **newest Apple on-device
stack** (SpeechAnalyzer streaming ASR + Foundation Models) the Whisper+Ollama
incumbents don't use, **real-time** (vs. StenoAI's post-hoc model), and deliberately
simpler. None of that is required to beat them — it's what makes Calios a credible,
distinctive entry when the OSS launch is used as the marketing channel.

> Worth validating early anyway (footprint, cold-start, live-transcription feel),
> since "native and minimal" is the substance behind the marketing claim.

### 14.3 Where Calios wins: craft & signature features

In a category this crowded, **product quality and delight are a primary
differentiator**, not polish applied at the end — the same way Things, Raycast, and
Linear won crowded markets. The cloud incumbents are feature-heavy but generic; the
OSS peers are functional but ship cross-platform web stacks that don't feel native.
A genuinely beautiful, fast, native-feeling Mac app with a few signature moments is
a real and defensible wedge.

**Quality bar (the non-negotiables).** Instant launch and cold-start; no jank in the
live transcript; keyboard-first throughout; native macOS 26 look and feel (Liquid
Glass, SF typography, tasteful motion); Spotlight-quality instant search;
accessibility done right. These are table stakes for "amazing quality," and they're
where native beats Electron/Tauri by default.

**Signature "wow" candidates** (a backlog to choose from, not committed scope).
The strongest ones exploit the real-time/native edge, so the post-hoc and
web-stack peers *structurally* can't easily copy them:

- **Notes in seconds.** Because transcription runs live, the summary appears within
  seconds of Stop — the magic moment a post-hoc tool can't match. *(MVP; leans on
  real-time.)*
- **"Catch me up."** A hotkey mid-meeting returns a quick summary of what's been
  said so far — for when you join late or zone out. Impossible without a live
  transcript. *(Fast-follow; real-time-only.)*
- **Moment flags.** Tap a hotkey when something matters; it's marked in the
  transcript and prioritized in the notes. Tiny, delightful, live-only. *(Fast-follow.)*
- **Ask this meeting.** Local chat over a single note (fits the on-device context
  window, unlike full-corpus cross-note chat) — a taste of Phase 3, fully local. *(Fast-follow.)*
- **Speakers that learn.** Name a voice once; auto-label that person in future
  meetings via FluidAudio embeddings. *(Later; practical + wow.)*
- **Command palette (⌘K).** Raycast/Linear-style keyboard navigation and actions. *(Craft.)*
- **Beautiful instant exports.** One-tap clean Markdown/PDF and a prefilled email. *(MVP-ish.)*
- **Pre-roll buffer (opt-in).** A rolling ~30s buffer so hitting Record also captures
  the moments just before — "I should've been recording." High wow, but it means
  briefly buffering audio continuously, so it's strictly opt-in and clearly
  surfaced for the privacy reasons in §11–§12. *(Later; flagship-but-sensitive.)*

The discipline: ship a small number of these *extremely well* rather than many
half-built. Each should be measurably delightful and, ideally, hard for a post-hoc
or web-stack competitor to replicate.

**Decision (solo build).** The craft bar is *not* overall parity with team-built
apps like Linear/Raycast — that's an unwinnable, launch-delaying target for one
person. It is **zero jank in the core capture→transcript→notes flow plus a small
live-only "wow" set: Notes-in-seconds (free from real-time), Catch-me-up, and
Moment-flags** — all of which the post-hoc/web-stack peers structurally can't copy.
Command palette, Ask-this-meeting, pre-roll buffer, and speakers-that-learn are
explicitly post-launch.

---

## 15. Success metrics (early)

- GitHub stars / forks / external contributors (OSS traction).
- Activation: % of installs that complete a first recording + notes.
- Transcription acceptance: % of notes used without major correction.
- Retention: weekly active note-takers.
- **Craft signals:** unsolicited praise for design/speed/feel, "switched from
  Granola" stories, low jank/crash rates, fast cold-start benchmarks.
- **EN/ES reach:** share of activations from English- and Spanish-speaking users.
- Qualitative: trust signals ("audited the code", privacy-community uptake).
