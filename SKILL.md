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
