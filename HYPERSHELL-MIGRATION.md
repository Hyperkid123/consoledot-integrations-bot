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
- The legacy Slack webhook is empty, and this PR preserves that no-op. Optional
  notifications would require a separately provisioned team-managed tier-2
  secret (with ESO/RBAC and sandbox env delivery); this PR references no
  placeholder for it until it is provisioned.
- The instance `mcp.json` starts the PatternFly data-view server through
  `sh`, resolving `hcc-pf-mcp` relative to the Node executable
  (`node -p process.execPath`) because the global bin directory is not on
  PATH. A read-only live check confirmed this lookup locates the executable
  on the running legacy image; it has not been checked in the future
  promoted image. The built-in protected Jira server remains
  deployment-owned and is not redeclared here. Before enabling dispatch,
  verify that `sh` is available, the lookup finds the executable beside
  Node in the promoted runner, no persona MCP configuration overrides
  this server with a bare command, and the MCP handshake succeeds in
  staging; no operational claim is made here.
- Preflights are declared in `instance.yaml` and executed by the dispatcher's
  TypeScript engine (`@rehor/preflights`) instead of the workflow default
  Python set: `gh-pr-status`, `gl-mr-status`, `jira-sprint`.
- Top-level `env` carries the non-secret profile settings for dispatcher wiring
  and the sandbox runner.
- The legacy `deploy/template.yaml` stays a frozen pre-migration artifact —
  this repository moves to dispatcher-managed sandboxes and does not
  maintain the classic template further — with one deliberate exception
  decided after this PR was opened: template PR
  [#43](https://github.com/RedHatInsights/consoledot-integrations-bot/pull/43)
  adds an optional `KEDA_ANNOTATIONS` parameter (default `{}`) whose value
  is rendered as annotations on the cron `ScaledObject`, so the cutover can
  declare a durable, GitOps-managed KEDA pause. This PR itself still does
  not touch the template, and nothing else in it changes.
- The `dev-bot` submodule pin advances `f23332e` → `ba2e129`, the same
  gitlink targeted by the open MintMaker digest PR
  [#38](https://github.com/RedHatInsights/consoledot-integrations-bot/pull/38).
  Both PRs change only the `dev-bot` gitlink, so whichever merges first makes
  the other's gitlink hunk redundant; there is no content conflict.

## Before rollout

1. Deploy a dispatcher image built from the pinned `dev-bot` revision
   (`ba2e129`, strictly containing rehor
   [#679](https://github.com/OpenShift-Fleet/rehor/pull/679)) or newer. Rehor
   #667 (TypeScript preflights) and #668 (top-level `env`) are merged and
   contained in the pin, along with #674 (schedule evaluation), #678 (Jira
   intake and screenshot uploads), #679 (instance env passed to preflights as
   one unit), #680 (additional registered TypeScript preflights), #681
   (tier-2 sandbox secret rendering), #682 (runner identity header encoding
   fix), #683 (Grype Brotli fix), and #688 (sandbox env delivery). Older
   dispatchers do not read top-level `env` and cannot run the declared
   preflights.
   The pin advance `f23332e` → `ba2e129` was audited over
   `463ec7c`..`ba2e129`, continuing the earlier `f23332e`..`463ec7c`
   review: `jira-sprint` and `gl-mr-status` are untouched, `gh-pr-status`
   gains only the opt-in `blocked_retry_stable_identity` input (default
   off, production parity), and the populated registry, agent-profiles
   schema, schedule semantics, and secret rendering are unchanged. The
   remainder is dispatcher robustness (#719 bounded settlement retry, #721
   gateway session failure classification), an additive `pickup_label:`
   line in `jira-sprint` candidate prompts (#717), an optional
   dispatcher-verified Jira identity consumed only by
   `fabric-project-state` (#718), and coordinator/dashboard audit
   dependency bumps (#716).
2. No new mandatory per-instance secret is introduced here. The model proxy
   URL and the proxy's upstream credential are already configured
   platform-side, and the dispatcher delivers the model credential to each
   sandbox as a per-sandbox supervisor credential — a deployment cannot
   inject the real token into a sandbox, so the profile only references it
   by name. This PR contains no secret. Registering this repository in the
   dispatcher's `AGENT_DISPATCHER_CONFIG_REPOS` is an intentional later
   cutover step, not part of this PR: enrollment is held in draft MR
   [!222037](https://gitlab.cee.redhat.com/service/app-interface/-/merge_requests/222037),
   which must merge only after the runner image is promoted (gate 3) and
   the legacy scaler is paused and verified on the cluster (gate 5).
   Model routing is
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
   `BOT_SPRINT_PREFIX` empty and no `BOT_BOARD_ID`. In the sandbox this
   profile avoids the claim-ticket helper regardless of board
   configuration: the helper fail-fasts on board resolution after
   assign/transition and before task tracking, and its `task_add` posts
   directly to `${BOT_MEMORY_URL}/tasks` without authentication, while
   the sandbox uses authenticated MCP. The profile's instructions claim
   manually and track through the authenticated `task_add` immediately;
   when no board identity is configured, sprint placement is skipped.
   The instance owner must confirm the intended board/sprint placement.
   Staged verification must confirm task tracking and that placement
   before cutover — model compliance with these instructions is not assumed
   proven. If a sprint prefix is required, the pinned OpenCode sandbox
   environment does not automatically forward `BOT_SPRINT_PREFIX`;
   configure and verify its delivery separately.
   The `jira-sprint` preflight declares no `with.email`:
   in the pinned dispatcher revision (`ba2e129`) it falls back to the
   deployment `BOT_JIRA_EMAIL` automatically, and only an explicit
   non-blank `with.email` overrides it; verify assigned-ticket behavior
   on the gate 6 cycles.
5. Plan an exclusive cutover so the legacy runner and dispatcher never
   process the same instance simultaneously. The dispatcher profile
   reproduces the legacy KEDA windows trigger-for-trigger — weekdays
   08:00–17:00 in America/Chicago, America/New_York, and UTC, ORed — so
   the profile provides schedule parity, not always-on coverage.
   `BOT_REPLICAS: 0` is not a pause: it only edits the Deployment, and the
   cron `ScaledObject` (`devbot-consoledot-integrations-cron-scaler`) HPA
   scales it back to one inside any window. The durable pause mechanism is
   decided — the template-param fabric pattern: template PR
   [#43](https://github.com/RedHatInsights/consoledot-integrations-bot/pull/43)
   adds an optional `KEDA_ANNOTATIONS` parameter (default `{}`, a no-op
   render) applied as annotations on the cron `ScaledObject`, and
   app-interface pause MR
   [!222299](https://gitlab.cee.redhat.com/service/app-interface/-/merge_requests/222299)
   sets `KEDA_ANNOTATIONS: '{"autoscaling.keda.sh/paused-replicas":"0"}'`
   on the integrations stage target. The pause is GitOps-declared, and the
   parameter is a silent no-op until #43 merges, so #43 must merge first.
   Before enrollment, verify the pause on the cluster: ScaledObject
   `devbot-consoledot-integrations-cron-scaler` reports `Paused=True`, the
   KEDA HPA is removed, and Deployment `devbot-consoledot-integrations`
   stays at zero pods. Cutover ordering across artifacts: #43 (template
   support) → this PR (#41) → runner image promotion
   (`quay.io/redhat-services-prod/hcc-integrations-tenant/consoledot-integrations-bot`,
   recording what the `latest` tag resolves to) → !222299 (pause) → pause
   and zero-pod verification → !222037 (enrollment).
6. Run no-work and representative work cycles after review/merge. Verify
   Jira feedback wake on an active task, one GitHub PR and one GitLab MR
   cycle, task identity, and cleanup. These are live checks against the
   real staging deployment, not dry runs.

## Rollback

The old pinned Python `InstanceConfig` ignores the new profile keys
(`runtime`, `provider`, `model`, `schedule`, `preflights`), so the currently
deployed image keeps its Python runtime with this config merged — but that
alone does not prove instructions or MCP configuration are unchanged. The
old image syncs this repository dynamically and re-assembles `CLAUDE.md` from
the `claude_md` strategy on every cycle; instance guidance survives the
merge only because the legacy `CLAUDE.md` and its `claude_md: append`
strategy are retained in this repository. Keep that compatibility until
the legacy deployment is retired.

Full rollback sequence:

1. Remove this repository from the dispatcher configuration
   (`AGENT_DISPATCHER_CONFIG_REPOS`; revert enrollment MR
   [!222037](https://gitlab.cee.redhat.com/service/app-interface/-/merge_requests/222037))
   and verify the dispatcher has stopped launching this profile and
   drained in-flight runs. The dispatcher does not read
   `BOT_EXECUTION_ENGINE` for disabling — removal from dispatcher
   configuration is the disable path.
2. Restore the verified pre-migration image and configuration revision
   via GitOps. The live legacy deployment ran image tag `7d30065` at the
   time of the read-only check; confirm the actual tag at rollback time
   rather than assuming it is permanent. Do not bump the legacy deployment
   to the new runner image before cutover: the `ba2e129` Python runner
   rejects `runtime: opencode`. Setting `BOT_EXECUTION_ENGINE: python`
   alone does not restart or re-enable the legacy deployment.
3. Release the pause: remove the `KEDA_ANNOTATIONS` override from the
   integrations stage target (revert pause MR
   [!222299](https://gitlab.cee.redhat.com/service/app-interface/-/merge_requests/222299)
   or drop the parameter line). Verify the `ScaledObject`'s `Paused`
   condition clears and the cron scaler resumes the legacy Deployment
   inside its union window — Mon–Fri 08:00–23:00 UTC (08:00–22:00 UTC
   during summer DST).
