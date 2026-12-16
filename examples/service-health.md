# Example: 5-service health check

Task: "Are all my services up?"

Sequential agent: check hub → wait → check scanner → wait → check router →
... total **2,170 ms**, and the answer is stale for the first services by
the time the last one returns.

JumpSuit roles:

- **Planner**: list the 5 endpoints, define "up" (HTTP 200 + expected field),
  set a 3 s timeout per call.
- **Observer**: fires all 5 checks in parallel, summarizes status + latency
  per service, flags stale cache timestamps even when status says "ok".
- **Safety monitor**: read-only GETs only — no restarts, no writes without
  asking.
- **Narrator**: "4/5 up. Scanner health says ok but its premium cache is
  56 minutes old (TTL 60 s) — want me to flag it to the operator?"

Total: **691 ms**, bottlenecked by one 45 KB payload. Parallelism hides
everything except the slowest single call.
