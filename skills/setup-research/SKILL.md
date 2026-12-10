---
name: setup-research
description: Configure a research repo's issue tracker (GitHub or local markdown), launch commands, layout, and doc pointers into CLAUDE.md or AGENTS.md. Run once per repo.
argument-hint: "(none)"
disable-model-invocation: true
---

# Setup Research

Scaffold the per-repo conventions that `to-spec`, `grill-me`, and `design` assume. Explore first, confirm with the user, then write.

## 1. Explore first

Inspect the repo before asking anything:

- `git remote -v` and `.git/config`: is this a GitHub repo? Which one?
- `CLAUDE.md` and `AGENTS.md` at the repo root: which exists? Is there already a `<!-- research-conventions:start -->` block?
- `docs/agents/` and `.scratch/`: does prior setup or local spec state exist?
- `Design.md`, `docs/adr/`, `PITFALLS.md`: which research docs exist?
- `README*`, `pyproject.toml` / `requirements.txt` / `environment.yml`, `Makefile` / `justfile` / `scripts/`, `configs/`, `.gitignore`, `git log --oneline -30`: deps reveal the stack, and `scripts/` usually holds the real launch commands.

## 2. Present findings and ask

Summarise what exists and what is missing. Walk through the two sections in order, one question at a time, leading with your recommended answer. Skip anything exploration already settled.

### Section A: Issue tracker

Specs, verification evidence, experiment run rows, and conclusions live in the issue tracker.

- **GitHub** (default when `git remote` points at GitHub): issues live in GitHub Issues via the `gh` CLI.
  - Verify `gh repo view` succeeds from this directory. If no `git remote` points at GitHub yet, get the repo URL and wire it up (`git init` if needed, `git remote add origin <url>`) before continuing; if `gh repo view` still fails, stop and report what is missing.
  - Ask whether to create lightweight labels (`exp`, `eng`, `running`) via `gh label create` (recommended: **yes**).
- **Local markdown** (default when no GitHub remote exists; ideal for offline/cluster repos): specs live at `.scratch/<slug>/spec.md`.
  - Ask whether `.scratch/` should be committed as research history or added to `.gitignore` (recommended: **commit** so specs and run records travel with git).
- **Other**: ask for the workflow in one short paragraph and record it as prose in `docs/agents/issue-tracker.md`.

### Section B: Environment, commands & layout

Ask only what exploration could not confirm. Confirm every script or entry point exists before recording it; tag anything unverifiable `unverified` rather than guessing. Drop any subsection with no real answer.

## 3. Confirm before writing

Show drafts of:

- The `<!-- research-conventions:start -->` block for `CLAUDE.md` or `AGENTS.md`
- `docs/agents/issue-tracker.md`
- `docs/agents/research-docs.md`

Let the user edit before writing.

## 4. Write

**Pick the steering file:**

- Edit `CLAUDE.md` if it exists; else edit `AGENTS.md` if it exists; if neither exists, ask the user which one to create (keep only one).
- Update an existing `<!-- research-conventions:start -->` / `<!-- research-conventions:end -->` block in place without disturbing surrounding edits.

Keep the steering block tight so it adds minimal context load:

```markdown
<!-- research-conventions:start -->
## Research project conventions

### Issue tracker
[One-line summary of where specs and experiments are tracked]. See `docs/agents/issue-tracker.md`.

### Research docs
- `Design.md` — current pipeline design and tensor contracts. Read when work touches the method or interfaces.
- `docs/adr/` — hard-to-reverse decisions. Read before changing a design decision.
- `PITFALLS.md` — hard-won pitfalls. Read before debugging, or changing the environment, data pipeline, or launch setup.
See `docs/agents/research-docs.md`.

### Environment
- Activate: <conda / venv / uv>
- GPUs: <count, launcher and flags>

### Commands
- Train / Eval / Quick debug run — full verified command lines

### Layout
- Configs / checkpoints / logs / datasets
<!-- research-conventions:end -->
```

Then write:

- `docs/agents/issue-tracker.md` from [issue-tracker-github.md](./issue-tracker-github.md), [issue-tracker-local.md](./issue-tracker-local.md), or the user's prose for Other.
- `docs/agents/research-docs.md` from [research-docs.md](./research-docs.md).
- On GitHub (when approved), create any missing labels (`exp`, `eng`, `running`) via `gh label create`.
- Update `.gitignore` only if the user chose to ignore `.scratch/`.

## 5. Done

Report the files written and flag any `unverified` commands. Note that `docs/agents/*.md` can be edited directly later without re-running `/setup-research`.
