# Calios

Local-first, open-source **macOS meeting-notes app**. Detects any meeting from
mic + far-end audio, records dual-track without joining as a bot, transcribes live
on-device (Apple SpeechAnalyzer), and turns it into editable notes — deleting audio
by default. macOS 26+, Swift 6 / SwiftUI, fully native (no Electron). **Solo,
full-time build.**

Read these for context:
- [PRD](docs/Calios-PRD.md) — product requirements & decisions (§13 is the decision log)
- [Architecture](docs/Calios-Architecture.md) — implementation-ready v1 design
- [Implementation Plan](docs/Calios-Implementation-Plan.md) — milestones M0–M6, spikes, and gates
- [Issue Backlog](docs/Calios-Issues-Backlog.md) — staged issues (Phase 0 → M3 commit/kill checkpoint)

## Agent skills

### Issue tracker
Issues live as local markdown under `.scratch/<feature-slug>/`. See `docs/agents/issue-tracker.md`.

### Triage labels
Canonical defaults (needs-triage / needs-info / ready-for-agent / ready-for-human / wontfix), recorded as a `Status:` line per issue file. See `docs/agents/triage-labels.md`.

### Domain docs
Single-context (`CONTEXT.md` + `docs/adr/` at the repo root). See `docs/agents/domain.md`.
