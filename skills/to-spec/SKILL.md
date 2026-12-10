---
name: to-spec
description: Turn the current conversation into a research or engineering spec, publish it to the issue tracker, and choose how to proceed.
argument-hint: "(optional) short title or focus"
disable-model-invocation: true
---

# To Spec

Synthesize the current conversation and codebase understanding into a spec and publish it to the configured issue tracker (`docs/agents/issue-tracker.md`). Skip interviewing. If no tracker is configured, tell the user to run `/setup-research` first.

## Process

1. Explore the repo if needed, following `docs/agents/research-docs.md`. Verify cited metrics or baseline values against code or logs; tag anything unconfirmed `unverified`.
2. Write the spec using `<spec-template>` and publish it to the issue tracker with label/type `exp` or `eng`.
3. **Ask how to proceed** (show the issue link or path):
   - **Implement here**: continue implementing in this session (following `docs/agents/issue-tracker.md`) while full context is live.
   - **Delegate**: spin up a fresh subagent or another agent (e.g. T3 Code `delegate_task`, with requested model/provider or worktree), briefed sparsely via context pointers (issue link/path, `docs/agents/issue-tracker.md`, `docs/agents/research-docs.md`) rather than re-pasting the spec.
   - **Later**: leave the issue open for a future session.

<spec-template>

## Problem Statement

The problem that the user is facing, from the user's perspective.

## Solution

The solution to the problem, from the user's perspective.

## Implementation Decisions

A list of implementation decisions that were made. This can include:

- The modules and config/CLI interfaces that will be built or modified
- Data, tensor shape, and missingness/masking contracts (incl. train vs. val/test boundaries)
- Backward compatibility with existing checkpoints and default-off / control-arm invariance
- Architectural decisions and runtime constraints (e.g., mixed precision, distributed training)

Do NOT include specific file paths or code snippets. They may end up being outdated very quickly.

Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, schema, tensor/mask contract), inline it within the relevant decision and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.

## Testing Decisions

A list of testing decisions that were made. Include:

- External behaviors and invariants to test (e.g., disabled = baseline, missing inputs safe, gradients/distributed step valid)
- End-to-end smoke check on target runtime/data (e.g., training step, checkpoint load) and whether running an experiment is in scope
- Prior art for the tests (i.e. similar types of tests in the codebase)

## Out of Scope

A description of the things that are out of scope for this spec.

## Further Notes

Any further notes about the feature.

</spec-template>
