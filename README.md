# Calios

**Local-first, open-source meeting notes for macOS.** Calios detects when you join
any meeting, records it without joining as a bot, transcribes it live on-device, and
turns it into clean, editable notes — then deletes the audio by default.

> **Status: pre-release, in active development.** Not yet usable end-to-end; the v1
> build is in progress. See the planning docs below.

## Why

Mainstream meeting-notes tools send your audio and full transcript to multiple
third-party clouds. Calios is the opposite: native, real-time, and private by
default, with **zero third-party subprocessors on the default path** — and open
source so that claim is verifiable rather than promised.

## Principles

- **Local-first.** On-device transcription (Apple SpeechAnalyzer) and notes
  (Foundation Models) by default; bring-your-own API key is an opt-in upgrade. Audio
  is deleted by default once notes exist.
- **App-agnostic.** Detects meetings from microphone + far-end audio — no per-app
  integrations, no calendar, no account.
- **Native & small.** Swift / SwiftUI, macOS 26+. No Electron, no bundled runtimes.
- **Pluggable.** Transcription, notes, and export are swappable protocols — a
  contribution surface for the community.

## Documentation

- [Product Requirements (PRD)](docs/Calios-PRD.md)
- [Architecture](docs/Calios-Architecture.md)
- [Implementation Plan](docs/Calios-Implementation-Plan.md)
- [Issue Backlog](docs/Calios-Issues-Backlog.md) — local issue tracker under [`.scratch/v1/`](.scratch/v1/)

## Consent & legal

Recording conversations carries legal weight; many jurisdictions require all-party
consent. Calios shows a recording indicator and defaults to detect-then-ask, but
**it is your responsibility to obtain consent and check local law.** Calios is for
meetings you have the right to record. This is guidance, not legal advice.

## License

[MIT](LICENSE) © 2026 caliosapp
