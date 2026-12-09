# openclaw-agent-pipeline

**A reviewer-gated build pipeline for [OpenClaw](https://docs.openclaw.ai) agents — as ready-to-use identity templates.**

Wire up a small fleet that ships real, reviewed changes:

```
RESEARCHER → BUILDER → REVIEWER → you (review + merge)
```

- **Researcher** turns a goal into a structured spec.
- **Builder** implements it on a branch, runs tests, and opens a PR — but **never merges**.
- **Reviewer** is **read-only** and returns one of three verdicts before anything reaches you.
- **Orchestrator** (optional) coordinates and delegates.

You stay the final gate: you review and merge the PR.

## What's here

```
templates/
  orchestrator.IDENTITY.md   # coordinates + delegates
  researcher.IDENTITY.md     # produces specs
  builder.IDENTITY.md        # implements, opens PRs, never merges
  reviewer.IDENTITY.md       # read-only review, 3 outcomes
PROTOCOL.md                  # the handoff format + required OpenClaw settings + caveats
examples/
  config.json5               # the tools settings the pipeline needs
  USER.md                    # placeholder "about the human" context file
```

## Setup

1. **Create the agents** (one per role you want):

   ```bash
   openclaw agents add builder  --workspace ~/.openclaw/workspace-builder  --non-interactive
   openclaw agents add reviewer --workspace ~/.openclaw/workspace-reviewer --non-interactive
   # ...researcher / orchestrator as needed
   ```

2. **Drop in the identities.** Copy each `templates/<role>.IDENTITY.md` to the
   matching agent's workspace as `IDENTITY.md`, replace the `<...>` placeholders
   (names, emoji, and the real gateway ids), then register:

   ```bash
   openclaw agents set-identity --agent builder --workspace ~/.openclaw/workspace-builder --from-identity
   ```

3. **Enable inter-agent messaging** (see `examples/config.json5`) and **restart the
   gateway** — these settings bake at init:

   ```json5
   { tools: { agentToAgent: { enabled: true }, sessions: { visibility: "all" } } }
   ```

4. (Optional) add cheap-by-default / strong-on-demand model tiering with
   [openclaw-model-switch](https://github.com/N-Graves/openclaw-model-switch).

## How it runs

Read [PROTOCOL.md](PROTOCOL.md) — it has the exact handoff formats, the review
outcomes, the messaging settings, and two honest caveats worth knowing up front:

- **It's event-driven.** Each message fires one turn; there's no heartbeat, so a
  stalled hand-off pauses the pipeline until nudged. Add a watchdog cron for full
  autonomy.
- **"Read-only" is by instruction, not a sandbox.** Harden the reviewer with
  OpenClaw's sandbox/tool-policy controls if you need it enforced.

## Requirements

OpenClaw with the gateway running (developed against `2026.6.6`), `gh` for the PR
step, and a git remote for the builder to push to.

## Contributing and security

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to report a problem or send a change, and [SECURITY.md](SECURITY.md) for reporting a vulnerability privately. Changes are listed in [CHANGELOG.md](CHANGELOG.md).

## License

MIT — see [LICENSE](LICENSE). PRs and ideas welcome.
