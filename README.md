<h1 align="center">✨ Radiance Skills</h1>

<p align="center">
  Agent skills for <b>research projects</b> — keeping a method, its specs, its experiments, and its dead ends legible across sessions.
</p>

<p align="center">
  <a href="https://skills.sh/CUTEPKQ/radiance-skills"><img alt="skills.sh" src="https://skills.sh/b/CUTEPKQ/radiance-skills"></a>
  <img alt="MIT" src="https://img.shields.io/badge/license-MIT-blue.svg">
</p>

<p align="center">
  <b>English</b> · <a href="./docs/README.zh-CN.md">简体中文</a>
</p>

---

## 🔬 The problem

Research code moves by experiment, not just by ticket. You try something, it half-works, you change three things, and two weeks later nobody — you included — can say why the pipeline looks like this or which variant already failed.

Agents make it worse: every session starts cold, re-derives your launch command, silently tweaks a baseline hyperparameter during an ablation, and cheerfully suggests the thing you ruled out last Tuesday.

## 🗂 The idea

Each artifact has **one lifetime and one job**. The split is the whole design — collapse them into one file and it rots.

| Artifact | Lifetime | Answers |
| --- | --- | --- |
| 🎯 **Issue tracker** (`gh` or `.scratch/<slug>/spec.md`) | one issue per spec/experiment, **comments appended**, closed with conclusion | *What are we testing, what ran, and what won or died?* |
| 🧭 `Design.md` | current design, **patched in place** | *How does this pipeline actually work?* |
| 🕳 `PITFALLS.md` | hard-won pitfalls, **appended** | *What will bite me again?* |
| ⚖️ `docs/adr/` | decisions, **never rewritten**, superseded in place | *Why is it built this way, and what did it replace?* |

Specs, verification evidence, and experiment run logs live in the **issue tracker** (GitHub Issues via `gh`, or local `.scratch/<slug>/spec.md` for offline/cluster repos) instead of cluttering git diffs. A failed run stays in its closed issue as permanent memory; a superseded design never lingers in `Design.md`, while its reasoning survives in `docs/adr/`.

## 📦 Install

```bash
npx skills@latest add CUTEPKQ/radiance-skills
```

Pick the skills you want and which agents to install them on. Update later with `npx skills update`.

## ⚙️ Use

```bash
/setup-research          # once per project — configure issue tracker, commands, layout, and doc pointers
/grill-me                # stress-test a plan or design until every branch is settled
/to-spec                 # skip if implementing directly — publish a spec issue to delegate or save for later
/design                  # write or update Design.md directly
/pipeline-figure-style   # draw or critique a method figure
/academic-page           # turn a report or memo into a single-page HTML
```

## 🧰 The skills

### 🔧 [setup-research](./skills/setup-research/SKILL.md)

Run once per project. Digs through `git remote`, `pyproject.toml`, `Makefile`, `scripts/`, `configs/`, and the git log, then asks only what it couldn't confirm — one question at a time. Configures the issue tracker (**GitHub Issues** via `gh`, **Local markdown** under `.scratch/`, or custom prose) and issue-working rules into `docs/agents/issue-tracker.md`, writes static-doc rules to `docs/agents/research-docs.md`, and records a concise pointer block + verified commands in `CLAUDE.md` or `AGENTS.md`. **Never records a command it hasn't confirmed exists**; unverifiable ones are tagged `unverified`.

### 🔥 [grill-me](./skills/grill-me/SKILL.md)

A relentless interview, worked in rounds: each round asks every question whose prerequisites are already settled, numbered, each with the agent's recommended answer, until every branch of the decision tree is resolved. Facts it can look up, a sub-agent looks up in the background; the decisions are yours. It won't act until you confirm you've reached a shared understanding.

Run it before an experiment, not after: it forces the questions that are expensive to answer late — what's the control, does the metric measure what you think, and **what result would kill this idea**.

### 📋 [to-spec](./skills/to-spec/SKILL.md)

Skip `/to-spec` when implementing directly in this session; reach for it when you want to track a formal experiment, save work for later, or delegate cleanly. Synthesizes what you agreed into `Problem Statement`, `Solution`, `Implementation Decisions` (modules, tensor/mask contracts, checkpoint compatibility, runtime constraints), `Testing Decisions`, and `Out of Scope`, publishes the issue (tagged `exp` or `eng`), then asks whether to **delegate** to a fresh subagent or another agent (e.g. T3 Code `delegate_task`, briefed via context pointers) or **leave it open** for later. Any delegated agent follows the execution and run-logging conventions in `docs/agents/issue-tracker.md`.

### 🧭 [design](./skills/design/SKILL.md)

Maintains `Design.md` in two parts. **Motivation**: the problem, where existing methods fall short, the core idea, and what counts as success. **Pipeline**: the end-to-end input → output and a flow diagram, then each stage with its in/out **with tensor shapes**, its flow step by step, where it lives in code, and why it's built that way.

### ✍️ [writing-for-agents](./skills/writing-for-agents/SKILL.md)

The reference for writing anything an agent reads: a skill, a `CLAUDE.md`, a doc behind a pointer. Context pointers, the two loads, the information hierarchy, completion criteria, leading words, and pruning down to no-ops. The agent reaches for it on its own when you create or edit a skill or touch `CLAUDE.md` / `AGENTS.md`.

### 🎨 [pipeline-figure-style](./skills/pipeline-figure-style/SKILL.md)

A house style for pipeline / method / architecture figures: layout, palette with hex values and area budgets, shapes, arrow routing, typography. Pastel panels on white, **one hue per module**, saturation reserved for what's novel. Works for drawing a new figure (HTML/SVG, or a spec for draw.io / Figma / PPT) and for critiquing an existing one with concrete fixes.

### 📄 [academic-page](./skills/academic-page/SKILL.md)

Builds or restyles a single-page research HTML (report, survey memo, experiment write-up) from the bundled [`template.html`](./skills/academic-page/template.html). Fixed palette, one accent per screen, **motion only where it carries information**; numbers are checked against their source or tagged unverified. The skill is written in Chinese.

## 🙏 Acknowledgements

This repo stands on [**mattpocock/skills**](https://github.com/mattpocock/skills) — Matt Pocock's *Skills For Real Engineers*.

- **`setup-research`** is adapted from his `setup-matt-pocock-skills`, pairing GitHub Issues / local markdown tracker scaffolding and issue-working rules with research environment discovery and static doc pointers.
- **`to-spec`** is adapted from his `to-spec`, dropping `User Stories`, tailoring `Implementation Decisions` and `Testing Decisions` for ML/research contracts, and adding a post-publish choice to delegate or leave open.
- **`grill-me`** is his `grilling` interview loop verbatim.
- **`writing-for-agents`** is his work, copied verbatim.

`design`, `pipeline-figure-style`, and `academic-page` are original, shaped around the same small, hackable, composable skill pattern. Go read [his repo](https://github.com/mattpocock/skills) in full; it is better than this one.

## 📄 License

MIT. Portions derive from mattpocock/skills, also MIT — see [LICENSE](./LICENSE).
