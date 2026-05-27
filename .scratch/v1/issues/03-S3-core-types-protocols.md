# S3 · CaliosCore domain types & protocols

**Status:** ready-for-agent
**Type:** AFK · **Plan task:** S3 (Phase 0)

## What to build
Define the domain value types (`MeetingID`/`NoteID`/`FolderID`, `SpeakerSide`, `TranscriptSegment`, `HumanNote`, `StructuredFields` + `Decision`/`ActionItem`/`Entity`, `Meeting`) and the protocol stubs (`Transcriber`, `NotesGenerator`, `Exporter`, `Diarizer`) plus their registries.

## Acceptance criteria
- [ ] Types compile; all `Sendable`/`Codable` (Architecture §4)
- [ ] Protocols + registries defined
- [ ] Placeholder unit test passes

## Blocked by
- #02 (S2)
