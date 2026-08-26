---
name: iterating-plans
description: Use when an implementation plan should be written in a ralph loop with adversarial advisor review — user says "ralph loop the plan", "iterate the plan with the advisor", or wants a plan hardened by review before execution.
---

# Iterating Plans (Ralph Loop)

## Overview

Write an implementation plan in a ralph loop: the default model writes and improves the plan; a fresh adversarial advisor reviews each round. The loop ends only when an advisor returns no findings. Writer and advisor are never the same context — self-review has the same blind spots that wrote the plan.

**Announce at start:** "I'm using the iterating-plans skill to write the plan in a ralph loop."

**Prerequisite:** a spec or requirements document. None exists → get one first (superpowers:brainstorming).

## Roles

- **Writer** — this session, on the default model. **REQUIRED SUB-SKILL:** superpowers:writing-plans governs plan format, task granularity, and the no-placeholders rule.
- **Advisor** — a *fresh* subagent per round with zero memory of prior rounds. Use the strongest reviewer available (a `reviewer`-type agent, or the harness's advisor-role model). Read-only.

## The Loop

1. **Draft.** Write the complete plan per superpowers:writing-plans. Save to `docs/superpowers/plans/YYYY-MM-DD-<feature>.md` (user preference overrides). Add a `## Review Decisions` section, initially empty.
2. **Review.** Dispatch a fresh advisor with the contract below. Give it only: spec path, plan path, repo root.
3. **Incorporate.** For every finding, either fix the plan, or reject it by appending to `## Review Decisions` (finding → rationale). Never silently drop a finding. Fold in any other feedback that arrived (user comments, harness advisor advice) before the next round.
4. **Repeat** 2–3 until an advisor replies exactly `NO FURTHER FEEDBACK`.

**Exit valve:** after 6 review rounds without approval, stop and present the unresolved findings to the user. Do not force the sentinel.

## Advisor Contract (paste verbatim into the dispatch)

> You are an adversarial reviewer of an implementation plan. Read the spec at `<spec>` and the plan at `<plan>`. Hunt for: spec requirements with no implementing task; placeholders ("TBD", "handle errors appropriately", tests described but not written); names, types, or signatures that differ between tasks; incorrect code or API claims — verify by running snippets when possible; file paths that don't exist in the repo; steps that aren't independently testable; missing failure-path test coverage. The plan's `## Review Decisions` section lists consciously rejected suggestions: do not re-raise one unless its rationale is factually wrong, and then say why. Reply with numbered findings, each with severity and a concrete fix — or exactly `NO FURTHER FEEDBACK` if nothing substantive remains. No praise, no plan summary.

## Rules

- A new advisor every round. Never reuse a reviewer, never review in your own head.
- The dispatch contains the contract and the three paths — nothing else. Do not tell the advisor what was already fixed or which issues to skip; `## Review Decisions` is the only cross-round channel.
- Only an advisor's verbatim `NO FURTHER FEEDBACK` ends the loop. Never write it yourself, never ask "any final concerns?" instead of the contract.
- Rejecting a wrong finding (with rationale) is correct; accepting everything just to end the loop is not.

## Common Mistakes

| Mistake | Fix |
|---|---|
| Briefing round N's advisor on rounds 1..N-1 | Fresh eyes; decisions live in the plan document |
| Accepting every finding to converge faster | Reject wrong findings in `## Review Decisions` |
| Unbounded loop when advisor keeps nitpicking | 6-round valve → escalate to user |
| Softening the contract when eager to finish | Contract is verbatim, every round |

*Claude Code with the ralph-loop plugin: the same protocol may run via `/ralph-loop` with `--completion-promise "NO FURTHER FEEDBACK"`. Elsewhere (omp/Pi), drive the loop in-session as above — plugin Stop hooks do not fire.*
