---
name: jumpsuit
description: Skydive-like parallel observer/planner/actor/safety orchestration for computer tasks. Use when a task involves watching state while acting — browser work, service health checks, multi-source research, or any job where sequential screenshot-think-click loops waste time.
---

# JumpSuit — Parallel Computer Use

Inspired by public reports on OpenAI Skydive (2026-12-14): live desktop
video instead of a screenshot loop, voice as an audio-token stream, parallel
receive/think/listen/act, overlay annotations, real-time safety monitors,
pause before irreversible actions, user-input priority, no storage of
screen/audio.

Most agents cannot stream desktop video/audio tokens into one model.
Approximate it with parallel roles. If your runtime supports subagents,
spawn them; if not, simulate the roles as interleaved passes and say so.

## Roles

1. **Observer** — browser/device state, screenshots, page text, logs.
   Continuously summarize what changed; flag anything unexpected.
2. **Planner** — decompose the task, maintain the next-action queue,
   define stop conditions and verification criteria up front.
3. **Actor** — browser/device/shell actions, only within the user's
   authorization. One action at a time per shared surface (same tab,
   same account, same cart).
4. **Safety monitor** — check each queued action for money, deletion,
   sending, signup, credentials, or external posting. Pause and ask the
   user before anything irreversible.
5. **Narrator** — concise status: what is happening, what changed, what
   needs the user's takeover. No internal jargon.

## Workflow

1. Planner states the outcome, verification method, and stop conditions.
2. Observer and Planner run in parallel: Observer gathers current state
   while Planner drafts the action queue from what is already known.
3. Actor starts on the first clear, reversible step without waiting for
   the full plan.
4. Safety monitor reviews each queued action before Actor runs it.
5. Observer verifies results from live state — never from action receipts.
6. Narrator reports only meaningful changes, blockers, and decisions.

## Rules

- User interruption overrides queued actions immediately.
- Irreversible actions (send, delete, pay, signup, trade, post publicly)
  require explicit user approval for that exact action.
- Parallelism applies to independent work only. Actions sharing state
  (same browser tab, account, document) stay sequential.
- Never store screen/audio beyond task need; summarize in text.
- Report latency honestly: this is parallel agent orchestration, not true
  token streaming.
- If a role fails or times out, say which one and what is unverified
  instead of silently continuing.

## Speed rules (v0.2, benchmarked)

Parallelism is the point; these rules keep it from backfiring.

1. **Partial retry, never full rerun.** When some parallel calls fail,
   retry only the failed items once and report the rest as results.
   Rerunning everything throws away the speed win. Benchmark (5 endpoints,
   5 rounds): sequential median 3,969ms / 12% failures; parallel 1,292ms
   (3.1x) / 28% failures; parallel + partial retry 1,823ms (2.2x) / 4%
   failures. Concurrency raises failure rates on tunnelled/flaky
   endpoints — retry is what makes parallel safe to use.
2. **Check permissions before queueing.** Verify tool/platform access
   scope first; route actions that would be blocked to an alternative
   path before they fail mid-flight.
3. **Freshness over status.** Never trust an "ok" flag alone. Cross-check
   timestamps, cache age, and TTL fields. A stale ok is not ok.
4. **Timeout budget per role.** Cap each role's wait so the slowest call
   cannot eat the whole task. Report what timed out as unverified.
5. **Benchmarks carry conditions.** Any speed claim states targets,
   rounds, and failure rate alongside the time.
