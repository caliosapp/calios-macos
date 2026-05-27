# S4 · Signing & notarization scaffold

**Status:** ready-for-human
**Type:** HITL (Apple Developer account) · **Plan task:** S4 (Phase 0)

## What to build
Configure Developer ID signing and a script that signs + notarizes the app, producing an artifact that opens with no Gatekeeper warning.

## Acceptance criteria
- [ ] Developer ID certificate configured
- [ ] Sign + notarize script produces a notarized `.app`
- [ ] Artifact opens cleanly on a machine that has never seen it

## Blocked by
- #01 (S1)
