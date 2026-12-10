# Research Docs

Conventions for reading and updating the repo's static research docs (`Design.md`, `docs/adr/`, `PITFALLS.md`). If any file or directory does not exist yet, proceed silently — they are created lazily when needed.

## `Design.md`

- Read before proposing or implementing changes to the model, data pipeline, loss, or tensor interfaces.
- Follow its naming and tensor shape/axis/dtype/range conventions across specs, code, and issue titles.
- When `Design.md` and the code disagree, the code is the source of truth — flag the contradiction explicitly and patch `Design.md` when settled.

## `docs/adr/`

- Sequential files `NNNN-<slug>.md`. Write one only when all three hold: hard to reverse, surprising without context, and the result of a real trade-off.
- Read relevant ADRs before changing a design decision or proposing an alternative.
- Never silently override an accepted ADR; cite it explicitly (`Contradicts ADR-NNNN (<title>), reopening because...`). When superseded, mark the old ADR `superseded by NNNN` rather than deleting it so rebuttal/history stays traceable.

```markdown
# NNNN: <decision>

**Status:** accepted
<1-3 sentences: context, what was decided, and why. Cite the issue or paper that backs it.>
**Would overturn it:** the evidence that would reopen this.
```

Add **Alternatives** only when a rejected option is non-obvious enough that someone would suggest it again.

## `PITFALLS.md`

- A flat list of hard-won pitfalls and non-obvious workflow gotchas.
- Read before debugging or changing the environment, data pipeline, or launch setup.
- Append an entry only when something cost real effort to uncover (method conventions belong in `Design.md`):

```markdown
- **<symptom>** (YYYY-MM-DD): cause, and the fix or how to avoid it.
```
