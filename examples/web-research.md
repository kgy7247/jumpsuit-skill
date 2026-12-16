# Example: parallel web research

Task: "Is this X post about free AI skills legit, and should we use it?"

- **Observer**: reads the post, extracts claims and links.
- **Planner**: splits verification into independent checks — does the repo
  exist, who owns it, last push date, license, does it match the claim?
- **Actor**: runs the checks in parallel (GitHub API, search, repo tree).
- **Safety monitor**: no downloads executed, no install scripts run;
  external code is read-only until reviewed.
- **Narrator**: "Real OpenAI repos, no wallet/download bait — but the post
  says 'for Muse' while the catalog says 'for Codex'. Adapt, don't
  install blindly."

Sequential browsing would have taken minutes of tab-hopping; the checks
overlap and the verdict cites evidence, not vibes.
