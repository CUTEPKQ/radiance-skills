# Issue Tracker: GitHub

Specs, verification records, experiment run rows, and final conclusions live in GitHub Issues via the `gh` CLI.

## Labels

- `exp` — method, training, loss, data, or eval experiment
- `eng` — engineering, tooling, infra, or refactor with no algorithm hypothesis
- `running` — async GPU job currently in flight (optional; remove when settled)

## Conventions

- **Create an issue**: `gh issue create --title "..." --label "exp" --body "..."` (use a heredoc for multi-line bodies).
- **Read an issue**: `gh issue view <number> --json number,title,body,labels,state,comments`.
- **List open issues**: `gh issue list --state open --json number,title,labels,updatedAt`.
- **Search past issues (open + closed)**: `gh issue list --state all --search "<query>" --json number,title,state,labels`.
- **Comment on an issue**: `gh issue comment <number> --body "..."`.
- **Apply / remove labels**: `gh issue edit <number> --add-label "..."` / `--remove-label "..."`.
- **Close an issue**: post the final comment first (`gh issue comment <number> --body "..."`), then `gh issue close <number>`.
- **Sub-issues & blocking (optional, when a spec spans sub-issues)**:
  - Sub-issue: `gh issue create --parent <parent> ...` or `gh issue edit <parent> --add-sub-issue <child>` (`gh` 2.94+; older `gh`: `gh api --method POST repos/<owner>/<repo>/issues/<parent>/sub_issues -F sub_issue_id=<child-db-id>`).
  - Blocking: `gh issue create --blocked-by <n>,<n> ...` or `gh issue edit <child> --add-blocked-by <blocker>`.

## Fork safety guard

Infer the repo from `git remote -v`. Before the first `gh issue create` of a session, check `gh repo view --json nameWithOwner`; if it points to an upstream repo the user does not own, confirm with the user before creating anything.

## Working an issue

- Fetch body and comments first. If comments already show a `running` job, inspect actual status (GPU/process, log tails, checkpoints, `git status`) and report the delta before acting; leave running jobs untouched unless asked.
- Implement `## Implementation Decisions` within `## Out of Scope`, verify via `## Testing Decisions` (or existing tests / quick debug command; add a new test only when requested or locking down a real bug, skipping speculative defensive tests), and commit cleanly (`ref #<n>`) before launching any long run.
- Comment the commit SHA and observed verification output (or copy-pasteable launch command for async `exp` runs) back to the issue; close `eng` issues when verified green, and append hard-won pitfalls to `PITFALLS.md`.

## Experiment run logging & closing

When a real eval run produces a metric (skip smoke tests and debug runs), post a comment on its issue with the run row (numbers from logs or tracking runs, never memory):

```markdown
| Run | Commit | Change vs baseline | Result | Log |
|---|---|---|---|---|
| r1 | `abc1234` | + cosine schedule | val=0.412 | `logs/r1/eval.log` |
```

- `Commit`: `git rev-parse --short HEAD` (append `dirty` if the working tree has uncommitted changes).
- Once the experiment settles, remove `running` (if set), post `**Conclusion:** works / doesn't work / inconclusive — <why>`, and close the issue. Failed runs stay in closed issues as the permanent record.

## Skill verb mapping

- **"Publish to the issue tracker"** → create a GitHub issue with `gh issue create`.
- **"Fetch the relevant spec/issue"** → read body and comments via `gh issue view`.
