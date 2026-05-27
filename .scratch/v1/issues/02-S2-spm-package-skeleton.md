# S2 · SPM package skeleton

**Status:** ready-for-agent
**Type:** AFK · **Plan task:** S2 (Phase 0)

## What to build
Create the six packages (`CaliosCore`, `CaliosCapture`, `CaliosTranscription`, `CaliosNotes`, `CaliosStorage`, `CaliosUI`) with the inward dependency graph (everything depends on `CaliosCore`), Swift 6 strict concurrency on, each building empty.

## Acceptance criteria
- [ ] Six packages with the correct dependency edges (Architecture §3)
- [ ] Swift 6 language mode + strict concurrency enabled
- [ ] Each package builds; the app links them

## Blocked by
- #01 (S1)
