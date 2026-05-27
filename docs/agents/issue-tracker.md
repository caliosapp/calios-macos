# Issue tracker: Local Markdown

Issues and PRDs for this repo live as markdown files in `.scratch/`.

## Conventions

- One feature per directory: `.scratch/<feature-slug>/`
- The PRD is `.scratch/<feature-slug>/PRD.md`
- Implementation issues are `.scratch/<feature-slug>/issues/<NN>-<slug>.md`, numbered from `01`
- Triage state is recorded as a `Status:` line near the top of each issue file (see `triage-labels.md` for the role strings)
- Comments and conversation history append to the bottom of the file under a `## Comments` heading

## When a skill says "publish to the issue tracker"

Create a new file under `.scratch/<feature-slug>/` (creating the directory if needed).

## When a skill says "fetch the relevant ticket"

Read the file at the referenced path. The user will normally pass the path or the issue number directly.

## Calios note

The v1 build's issues are already staged in [docs/Calios-Issues-Backlog.md](../Calios-Issues-Backlog.md)
(Phase 0 → M3 + the commit/kill checkpoint). When publishing them, the feature slug
is `v1`: write each as `.scratch/v1/issues/<NN>-<id>-<slug>.md`, preserving the plan
task IDs (`S1`, `M0.4`, `NQ.3`, `M3b.1`, …) in the body and the AFK/HITL tag →
`Status:` mapping. M4–M6 issues are created only after the checkpoint commits.
