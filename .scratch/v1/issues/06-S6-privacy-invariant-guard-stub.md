# S6 · Privacy-invariant guard (stub)

**Status:** ready-for-agent
**Type:** AFK · **Plan task:** S6 (Phase 0)

## What to build
A CI/test check that fails if networking symbols (URLSession, Network, raw sockets) are referenced outside designated adapter files. Stubbed (passes trivially) until the first adapter lands, then enforces. Protects the "0 subprocessors in the default path" claim for the whole build.

## Acceptance criteria
- [ ] Scans for networking symbols outside an allow-list of adapter paths
- [ ] Wired into CI
- [ ] Documented how to register an allowed adapter file

## Blocked by
- #05 (S5)
