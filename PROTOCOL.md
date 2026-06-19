# Pipeline protocol

How the agents hand work to each other, and the OpenClaw settings that make it work.

## Flow

```
RESEARCHER ──spec──▶ BUILDER ──handoff──▶ REVIEWER ──outcome──▶ BUILDER ──PR──▶ HUMAN
                                                                    │
                                                  (CHANGES_REQUIRED loops back to BUILDER)
```

- **Researcher → Builder:** a structured spec (goal, context, files, constraints,
  approach, risks, acceptance criteria).
- **Builder → Reviewer:** an implementation handoff (summary, branch, changed
  files, intended behaviour, tests, risks, assumptions, areas needing review).
- **Reviewer → Builder:** exactly one outcome — `APPROVED_FOR_USER_REVIEW`,
  `CHANGES_REQUIRED`, or `BLOCKED_NEEDS_USER_DECISION`.
- **Builder → Human:** opens a PR (never merges) once approved and reports the link.

## Inter-agent messaging

Agents pass notes with the `sessions_send` tool, targeting another agent's session
key — usually `agent:<gatewayId>:main`. **Use the gateway id, not the display name.**

For cross-agent messaging to be allowed, set these once (they bake at init, so a
**gateway restart is required** after changing them):

```json5
{
  tools: {
    agentToAgent: { enabled: true },   // off by default
    sessions:     { visibility: "all" } // default "tree" = own + subagents only
  }
}
```

`agentToAgent.allow` can scope which targets are reachable; omit it to allow all.

## Important: the fleet is event-driven

Each inbound `sessions_send` triggers **exactly one** turn in the receiving agent.
There is **no built-in heartbeat** re-poking a stalled agent. So:

- The chain advances only as long as each hand-off message fires the next turn.
- If a turn fails (e.g. a rate-limit/usage wall) or a hand-back doesn't trigger a
  new turn, the pipeline simply **pauses** — it does **not** auto-resume later.
- For hands-off autonomy, add a watchdog (e.g. a cron) that detects an agent
  waiting on a hand-back and re-nudges it. Without that, expect to nudge manually
  when a step stalls.

## Model tiering (optional)

Run a cheap default model and let the builder escalate for complex work, then drop
back — see [openclaw-model-switch](https://github.com/N-Graves/openclaw-model-switch).
Note a model switch applies from the agent's **next** turn, not the current one.

## A note on "read-only" agents

OpenClaw has no hard per-agent tool lockdown in config, so the reviewer's
read-only status is enforced by **instruction**, not a sandbox. For real
enforcement, run that agent under OpenClaw's sandbox / tool-policy controls.
