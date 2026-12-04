# Consoledot Integrations HyperShell migration draft

This migrates the integrations agent to the OpenCode runtime with OpenAI models
and prepares its dispatcher profile. It does not enable the dispatcher or
replace the existing deployment. Do not enable this repository in the dispatcher
until the gates below are complete.

## What changes here

- Profile `instance/integrations-config` selects the OpenCode coordinator
  runtime (`runtime: opencode`, `BOT_EXECUTION_ENGINE: coordinator`) and the
  `rehor-openai` provider with `gpt-6.1-sol` as the root/coordinator model.
  Role tiers use `gpt-6.1-sol` for the coordinator and `rds-upgrade`,
  `gpt-6.1-terra` for `backend`, `frontend`, `app-interface`, and `tooling`,
  and `gpt-6-luna` for `cve`.
- Native OpenCode configuration is added alongside the legacy Claude layout:
  `AGENTS.md` carries the OpenCode-native instance instructions, subagents
  live in `.opencode/agents/`, and the provider is declared in
  `opencode-deployment.json` (no secrets; URL and token come from deployment
  environment). The legacy `CLAUDE.md` and its `claude_md: append` strategy
  are retained, not deleted: the currently deployed image syncs this
  repository dynamically and re-assembles `CLAUDE.md` every cycle, so
  removing it would silently drop instance guidance before cutover and
  weaken rollback.
- The legacy Slack webhook is empty and that no-op is preserved. Optional
  notifications would require a separately provisioned team-managed tier-2
  secret (with ESO/RBAC and sandbox env delivery); this PR references no
  placeholder for it until it is provisioned.
- The instance `mcp.json` starts the PatternFly data-view server through
  `sh`, resolving `hcc-pf-mcp` relative to the Node executable
  (`node -p process.execPath`) because the global bin directory is not on
  PATH. A read-only live check confirmed this lookup locates the executable
  on the running legacy image; it has not been checked in the future
  promoted image. The built-in protected Jira server remains
  deployment-owned and is not redeclared here. Enabling dispatch is gated
  on verifying the lookup in the promoted runner and the MCP handshake in
  staging; no operational claim is made here.
- Preflights are declared in `instance.yaml` and executed by the dispatcher's
  TypeScript engine (`@rehor/preflights`) instead of the workflow default
  Python set: `gh-pr-status`, `gl-mr-status`, `jira-sprint`.
- Top-level `env` carries the non-secret profile settings for dispatcher wiring
  and the sandbox runner.
- The legacy `deploy/template.yaml` Deployment is left untouched; this
  repository moves to dispatcher-managed sandboxes and does not maintain the
  classic template further.

## Before rollout

1. Deploy a dispatcher image built from the pinned `dev-bot` revision
   (`f23332e`, strictly containing rehor
   [#679](https://github.com/OpenShift-Fleet/rehor/pull/679)) or newer. Rehor
   #667 (TypeScript preflights) and #668 (top-level `env`) are merged and
   contained in the pin, along with #674 (schedule evaluation), #678 (Jira
   intake and screenshot uploads), #679 (instance env passed to preflights as
   one unit), #680 (additional registered TypeScript preflights), #681
   (tier-2 sandbox secret rendering), #682 (runner identity header encoding
   fix), #683 (Grype Brotli fix), and #688 (sandbox env delivery). Older
   dispatchers do not read top-level `env` and cannot run the declared
   preflights.
2. No new mandatory per-instance secret is introduced here. The model proxy
   URL and the proxy's upstream credential are already configured
   platform-side, and the dispatcher delivers the model credential to each
   sandbox as a per-sandbox supervisor credential — a deployment cannot
   inject the real token into a sandbox, so the profile only references it
   by name. This PR contains no secret. Registering this repository in the
   dispatcher's `AGENT_DISPATCHER_CONFIG_REPOS` is an intentional later
   cutover step, not part of this PR: register it only after the runner
   image is promoted (gate 3) and the legacy scaler is paused and the
   runner is drained (gate 5) — an approved pause/drain plan alone is not
   sufficient. Model routing is
   currently unresolved, not enabled: the stage proxy allowlist already
   contains `gpt-6.1-sol,gpt-6-luna,gpt-6.1-terra`, but this repository is
   absent from `AGENT_DISPATCHER_CONFIG_REPOS`, and its app-interface target
   still runs the legacy template without the model proxy environment.
   Treat the first successful staging model call as the routing gate.
   `gpt-6.1-terra` is deployment-declared and proxy-allowlisted but is
   absent from the pinned OpenCode 2.1.2 baked catalog (catalog fetching is
   disabled), so it has no native catalog metadata and relies on the
   checked-in fallback pricing entry.
3. Verify the `dev-bot` submodule pin builds a compatible runner image and
   promote it. Verify the configured `latest` tag resolves to that image before
   enabling dispatch; the tag can change. The dispatcher checks out the config
   repository and its pinned submodule separately from the baked runner image;
   their runtime, profile, and workflow contents must be compatible.
4. Instance identity is confirmed against the current deployment by a
   read-only live check: `BOT_INSTANCE_ID: consoledot-integrations-bot`,
   `BOT_LABEL: hcc-ai-integrations`, and `include_backlog: true` match the
   live app-interface values, preserving existing task identity and
   backlog selection; retrieval and live placement are still verified on
   the gate 6 cycles. The live deployment also has `BOT_BOARD_NAME` and
   `BOT_SPRINT_PREFIX` empty and no `BOT_BOARD_ID`, and the pinned
   `jira-sprint` workflow skips adding backlog work to a sprint without
   board identity, so this preserves current behavior rather than fixing
   it. The instance owner must confirm the intended board/sprint placement
   before cutover. The `jira-sprint` preflight declares no `with.email`:
   in the pinned dispatcher revision (`f23332e`) it falls back to the
   deployment `BOT_JIRA_EMAIL` automatically, and only an explicit
   non-blank `with.email` overrides it; verify assigned-ticket behavior
   on the gate 6 cycles.
5. Plan an exclusive cutover so the legacy runner and dispatcher never
   process the same instance simultaneously. The dispatcher profile
   reproduces the legacy KEDA windows trigger-for-trigger — weekdays
   08:00–17:00 in America/Chicago, America/New_York, and UTC, ORed — so
   the profile provides schedule parity, not always-on coverage. The legacy
   template has no KEDA pause mechanism (`KEDA_PAUSED` is absent), and
   `BOT_REPLICAS: 0` only edits the Deployment: the cron `ScaledObject`
   scales it back to one inside any window. Cutover therefore needs an
   approved pause mechanism (for example, pausing the `ScaledObject` via an
   approved change) before dispatch is enabled.
6. Run no-work and representative work cycles after review/merge. Verify
   Jira feedback wake on an active task, one GitHub PR and one GitLab MR
   cycle, task identity, and cleanup. These are live checks against the
   real staging deployment, not dry runs.

## Rollback

The old pinned Python `InstanceConfig` ignores the new profile keys
(`runtime`, `provider`, `model`, `schedule`, `preflights`), so the currently
deployed image keeps its runtime behavior with this config merged — but that
alone does not prove instructions are unchanged. The old image syncs this
repository dynamically and re-assembles `CLAUDE.md` from the `claude_md`
strategy on every cycle; instance guidance survives the merge only because
the legacy `CLAUDE.md` and its `claude_md: append` strategy are retained in
this repository. Keep that compatibility until the legacy deployment is
retired.

Full rollback sequence:

1. Remove this repository from the dispatcher configuration
   (`AGENT_DISPATCHER_CONFIG_REPOS`) and verify the dispatcher has stopped
   launching this profile and drained in-flight runs. The dispatcher does
   not read `BOT_EXECUTION_ENGINE` for disabling — removal from dispatcher
   configuration is the disable path.
2. Restore the known-good legacy image and configuration revision via
   GitOps. Setting `BOT_EXECUTION_ENGINE: python` alone does not restart or
   re-enable the legacy deployment.
3. Release the approved pause from the cutover and resume KEDA on the
   legacy Deployment; the cron `ScaledObject` then scales it back up
   inside its windows.
