# Issue Tracker: Local Markdown

Specs, verification records, experiment run rows, and final conclusions live as markdown files under `.scratch/`.

## Conventions

- One spec per directory: `.scratch/<slug>/spec.md`.
- Record `Type: exp | eng` and `Status: open | running | closed` at the top of `spec.md`, right below the `# <Title>` heading.
- Append verification records, launch commands, experiment run rows, and conclusions under `## Comments` at the bottom of `spec.md`, dated via `date +%F`.

## Working an issue

- Fetch body and comments first. If comments already show a `running` job, inspect actual status (GPU/process, log tails, checkpoints, `git status`) and report the delta before acting; leave running jobs untouched unless asked.
- Implement `## Implementation Decisions` within `## Out of Scope`, verify via `## Testing Decisions` (or existing tests / quick debug command; add a new test only when requested or locking down a real bug, skipping speculative defensive tests), and commit cleanly (referencing the spec slug) before launching any long run.
- Comment the commit SHA and observed verification output (or copy-pasteable launch command for async `exp` runs) back to the spec; mark `eng` specs `Status: closed` when verified green, and append hard-won pitfalls to `PITFALLS.md`.

## Experiment run logging & closing

When a real eval run produces a metric (skip smoke tests and debug runs), append a row under `## Comments` (numbers from logs or tracking runs, never memory):

```markdown
### YYYY-MM-DD — Run log
| Run | Commit | Change vs baseline | Result | Log |
|---|---|---|---|---|
| r1 | `abc1234` | + cosine schedule | val=0.412 | `logs/r1/eval.log` |
```

- `Commit`: `git rev-parse --short HEAD` (append `dirty` if the working tree has uncommitted changes).
- Once settled, append `**Conclusion:** works / doesn't work / inconclusive — <why>` and update `Status: closed`. Failed runs stay in closed files as the permanent record.

## Skill verb mapping

- **"Publish to the issue tracker"** → write `.scratch/<slug>/spec.md` (creating the directory if needed).
- **"Fetch the relevant spec/issue"** → read `.scratch/<slug>/spec.md`.
