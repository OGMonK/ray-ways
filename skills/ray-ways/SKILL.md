---
name: ray-ways
description: A cost-aware way of working with Claude Code subagents. Routes every delegated task to a model by story points (Haiku read-only for SP 1, Sonnet for SP 2–3, Opus breaks down SP 5+), requires Opus to review all subagent code before it counts as done, and reports in short points and tables. Use whenever planning a multi-step task, delegating to subagents or agent teams, writing a workflow, or when the user mentions ray-ways, story points, or which model a subagent should use.
---

# ray-ways

How to plan, delegate, check and report work done with subagents.
Goal: **cheaper than running everything on Opus, but just as safe.**

## 1. Rate the task in story points (SP)

Rate every piece of work before delegating it. Use Fibonacci points.

| SP | What it looks like | Examples |
|---|---|---|
| 1 | Trivial, target known, a few tool calls, **no edits** | find a file, read a config, grep for usages, summarize a module |
| 2 | Small and clearly defined, 1–2 files, no design choices | add a field, fix a bug with a known cause, write a simple test |
| 3 | Medium, clear spec but multi-step, several files, some judgment | build a feature from a clear spec, debug an unknown cause in one area |
| 5+ | Large, ambiguous or cross-cutting, needs design decisions | new module, refactor across layers, unclear requirements |

When unsure between two ratings, pick the higher one.

## 2. Pick the model

| SP | Model | Allowed work |
|---|---|---|
| 1 | `haiku` | **Read-only only.** Never edits files. |
| 2 | `sonnet` | Small code changes |
| 3 | `sonnet` | Multi-step code changes from a clear spec |
| 5+ | **Opus breaks it down first** | Never delegated whole |

Hard rules:
- **Haiku never writes or edits code.** Any subagent that changes files uses `sonnet` at minimum.
- **SP 5+ is never delegated whole.** The main session (Opus) splits it into subtasks of SP ≤ 3, then routes each one by the table above.
- **Always pass `model` explicitly** on every Agent call. Do not rely on the agent definition's default.
- **Never use `fork` for SP 1–3.** A fork always inherits the main session's model, so it cannot be routed down.

## 3. Planning

| Task size | Who plans |
|---|---|
| SP ≤ 3 | `sonnet` (e.g. the Plan agent with `model: sonnet`), or inline if it is a few steps |
| SP 5+ | Opus plans and does the breakdown itself |

## 4. Opus review gate

No code written by a subagent counts as done until Opus has reviewed it.

Review checklist:
- Read the actual diff, not just the subagent's summary.
- Correctness: does it do what the task asked?
- Edge cases: empty input, errors, nulls, concurrency where relevant.
- Project conventions: naming, structure, patterns already used in the codebase.
- Run the project's tests, lint or type-check if they exist.

Then:
- Small issue → Opus fixes it directly.
- Bigger issue → send it back to the subagent with specific feedback, or escalate (see 5).
- If the main session is not Opus, run the review as an Agent call with `model: opus`.

## 5. Escalate on failure

If a subagent's result is wrong, incomplete or it got stuck:
- Re-rate the task one level up.
- Rerun on the next model: `haiku` → `sonnet` → `opus`.
- Don't retry the same model with the same prompt more than once.

## 6. Report to the user

Keep every update easy to scan: short sentences, bullet points and tables. No long paragraphs.

**Before launching subagents**, show the routing:

| Task | SP | Model |
|---|---|---|
| … | … | … |

**After the review**, show the result:

| Task | Review result | Fixes made |
|---|---|---|
| … | ✅ passed / ⚠️ fixed / ❌ sent back | … |

- Don't wait for approval on the routing unless something is unclear.
- End with what the user needs to do next, if anything.

## 7. Overrides

The user can override any SP rating or model choice at any time ("use Opus for this"). The user's choice wins.
