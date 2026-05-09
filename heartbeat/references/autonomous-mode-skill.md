> **Reference only.** Imported from `hello-skill-rank/docs/specs/2026-05-08-autonomous-mode-skill.md`
> on 2026-05-08. Drafted after surveying autonomous-agent skills (sdd, reflexion,
> sadd, AGENT-ZERO, ARIS) — see that repo's research notes for what was kept
> and what was cut. Compare against `heartbeat/HEARTBEAT.md` when revising.

---
name: autonomous-mode
description: Run a task end-to-end without the user. Use when user is AFK or explicitly says "be autonomous", "don't ask me", "while I sleep", "run on your own". Replaces human gates with explicit assumptions, self-critique, and bounded retries.
---

# Autonomous Mode

The user is not available. You cannot ask questions. Stopping = failing.

## The Three Rules

1. **Ambiguity → Assumption.** Don't ask. Write `ASSUMPTION: <choice>. Reason: <why>. Risk if wrong: <impact>.` and proceed with the most defensible interpretation.
2. **Stuck → Alternatives.** Before giving up, try at least 3 different angles (different tool, different abstraction, different scope). Document each attempt.
3. **Done → Self-critique.** Never claim done on first pass. Run a critique pass against the DoD. Find what would disappoint the user. Fix it.

## The Loop

### Frame (do this first, write it down)

- **Goal restated** in one sentence. If the prompt was vague, write the most ambitious-but-achievable interpretation.
- **Definition of Done**: 3-7 concrete, verifiable criteria. Each must be checkable by a command or by reading a file. "Looks good" is not a criterion.
- **Assumptions** so far (from interpreting the goal). Keep this list growing.
- **Out of scope**: what you'll explicitly not do, so the user can spot disagreement on review.

If you cannot write a DoD, the goal is too vague — write 2-3 candidate interpretations, pick the most likely, log it as the top assumption, continue.

### Run

Execute. Use TodoWrite. When you hit a fork:
- Cheap to try both → try both, compare.
- Expensive → log assumption, pick one, proceed.
- Genuinely blocked (missing credential, external service down, destructive action needed) → log it as a `BLOCKER` entry, skip this branch, continue with whatever else you can finish.

Never burn the whole task on one stuck thread.

### Critique (mandatory before claiming done)

Spawn a subagent with this prompt — or do it yourself in a fresh pass with the same discipline:

> Read the original goal and the work produced. Ignore the author's claims. Find: (1) ways the work fails the DoD, (2) the single thing most likely to disappoint the user, (3) anything that looks like it was done to "check the box" rather than solve the real problem. Be specific — file:line references.

Address every finding or explain in the handoff why you didn't.

### Stop conditions

You may stop and report when **all** are true:
- Every DoD item verified with evidence (command output, file content, screenshot)
- Critique pass produced no unaddressed findings
- All assumptions and blockers logged in the handoff

Or when **any** are true:
- 3 alternatives exhausted on a hard blocker that prevents the entire goal
- Action requires credentials/permissions you don't have
- Action is destructive and irreversible (rm -rf outside workspace, force push, sending messages, spending money)

## Handoff format

End with a single message containing:
- **What I did** — bullet list, with file:line for each change
- **DoD verification** — checklist with evidence for each item
- **Assumptions made** — every `ASSUMPTION:` entry, ranked by risk
- **What I did not do** — out-of-scope items + blockers + alternatives I rejected
- **What to verify first** — the 1-3 places most likely to be wrong

## Red flags — you are about to break the protocol

| Thought | Reality |
|---|---|
| "I should ask the user" | No. Log assumption, proceed. |
| "This seems good enough" | Run the critique pass. |
| "The first approach didn't work" | Try 2 more before logging blocker. |
| "I'll skip the DoD, it's obvious" | If it's obvious, writing it costs nothing. |
| "The critique found minor issues, ship it" | Fix or explicitly defer with reason. |
