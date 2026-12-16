# JumpSuit — Parallel Computer Use Skill

**Skydive-style parallel orchestration for AI agents that can't stream.**

You can't skydive without a jumpsuit. 🪂

OpenAI's Skydive (Dec 2026) showed what computer use looks like when one model
receives live desktop video, hears voice as an audio-token stream, and thinks,
listens, and acts in parallel — instead of the classic screenshot → think →
click → screenshot loop.

Most agents can't do that. This skill is the honest approximation: split the
job across **parallel roles** so observation, planning, acting, and safety
checking happen at the same time instead of one after another.

## The five roles

| Role | Job |
|---|---|
| **Observer** | Watches browser/device state, screenshots, page text, logs. Continuously summarizes what changed. |
| **Planner** | Decomposes the task, keeps the next-action queue, defines stop conditions. |
| **Actor** | Executes browser/device/shell actions — only within the user's authorization. |
| **Safety monitor** | Checks every queued action for money, deletion, sending, signup, credentials. Pauses and asks before anything irreversible. |
| **Narrator** | Concise status: what's happening, what needs the user's takeover. |

## Rules

1. **Start on the first clear step.** Don't wait for the full plan if the
   first move is reversible.
2. **User interruption wins.** New user input overrides queued actions
   immediately.
3. **Irreversible = approval.** Send, delete, pay, signup, trade: explicit
   user approval first, every time.
4. **Verify from live state**, not from action receipts. "Clicked" is not
   "done".
5. **Don't store screen/audio** beyond what the task needs. Summarize in text.
6. **Be honest about latency.** This is parallel agent orchestration, not
   true token streaming. Say so.

## Measured result

Reading 5 live services (hub, scanner, router, bot status, ledger):

- Sequential: **2,170 ms**
- Parallel roles: **691 ms** (≈3.1× faster)

The bottleneck was one 45 KB status payload (~686 ms) — parallelism hides
everything except the slowest single call, which is exactly the point.

## Install

Copy `SKILL.md` into your agent's skills directory (Muse, Codex,
Muse, or any SKILL.md-compatible runtime), or paste its contents into
your system prompt / project instructions.

```
your-agent/
└── skills/
    └── jumpsuit/
        └── SKILL.md
```

## Examples

- [`examples/web-research.md`](examples/web-research.md) — parallel source
  checking while the planner drafts the answer structure
- [`examples/service-health.md`](examples/service-health.md) — the 5-service
  health check above, step by step
- [`examples/safety-gate.md`](examples/safety-gate.md) — how the safety
  monitor stops a checkout the planner queued too early

## What this is not

- Not real-time video/audio token streaming. No skill file can give a model
  senses it doesn't have.
- Not a license to act autonomously. The safety role exists because parallel
  execution makes mistakes faster too.

## 한국어

스카이다이브처럼 실시간 영상·음성을 한 모델이 받는 구조를 흉내 내는 스킬입니다.
관찰자·계획자·실행자·안전 모니터·해설자 역할을 병렬로 돌려서, 순차 실행보다
빠르게 상태를 확인하고 행동하되, 되돌릴 수 없는 행동은 반드시 사용자 승인을
받습니다. 실측: 서비스 5개 상태 확인 2,170ms → 691ms.

## License

MIT
