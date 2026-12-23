# Troubleshooting

Work down the list. Each step names the tool that answers it. **Do not retry a failed launch until
one of them explains the failure** — a retried credential refusal fails identically.

## How to read an error

Every failed call returns one error object (RFC 9457 problem details), the same shape whether
the failure came from the platform or from the MCP server itself:

```json
{"type": "https://docs.platformsmith.com/errors/active_runs", "title": "Active runs", "status": 409,
 "detail": "…", "trace_id": "4bf92f3577b34da6a3ce929d0e0e4736", "runs": […]}
```

- **Branch on the code** — the last path segment of `type` (`active_runs` above). The tables
  below are keyed by it. `type` is also a link to that code's documentation.
- `status` is the HTTP status; it says nothing a code does not. `detail` is written for people:
  show it, never match on its wording. A server error (5xx) has no `detail`.
- `errors` (when present) lists field problems, each with a `detail` and, for the request body,
  a `pointer` such as `#/name`.
- Members a code documents (`runs`, `needs_install`, `keys` …) sit beside these.
- **`trace_id` identifies this one failure.** When something fails that the tables below do not
  explain, give the person the `trace_id` to quote to PlatformSmith support — it is how support
  finds exactly what happened, without either of you sharing the content of the request.

## Launch never starts / stays queued

1. **`get_readiness`** — pass whichever of `workspace_uuid` / `project_uuid` you
   have (leave out one you do not have; an empty one is refused with 422 and nothing is sent, never dropped: dropping it would widen the answer). Its `setup` block says which of the
   workspace's environments are set up and why one is waiting. This is the pre-flight; call it first when a launch fails for no obvious reason.
2. **`get_workspace_controllers_summary`** — **a disconnected controller looks exactly like a stuck
   launch.** If nothing is connected, there is nothing wrong with your request. If `list_environments` is empty,
   the workspace has no runner yet (`list_workspace_runners`): a company admin installs one in the app and grants
   it. If the environment exists but is offline, its runner or that machine must be started again.
3. A launch or session that starts a sandbox refused 409 `environment_not_ready` means that sandbox is not active yet (still being set up, or its isolation is not proven): wait for setup, check `get_readiness`, try again.
4. **`get_task`** on the `task_uuid` the launch returned; **`get_task_responses`** for what it
   produced.

## Start was refused for a missing coding-agent credential

Correct behaviour, not a fault. Branch on the code
(`coding_agent_credential_unresolved` / `credential_unusable`), **never** on `status`. Fix the
credential or pick another definition — see the pre-flight in `running-work.md`.

## Runtime starts, but the coding agent cannot authenticate

1. **`list_integration_connections`** — does a credential exist for a **model provider** the coding
   agent can use, and is it enabled? Credentials belong to providers (Anthropic, OpenAI, Amazon Bedrock,
   Google Vertex AI, Groq, xAI, Meta, GitHub Copilot), not to a coding agent; `get_harness_catalog` says which providers each
   coding agent consumes: Claude Code takes Anthropic (API key or Claude subscription); Codex takes OpenAI
   (API key or ChatGPT subscription); OpenCode takes an Anthropic or OpenAI **API key** (no subscription); Grok Build takes an xAI API key; Pi takes an Anthropic or OpenAI **API key** (no subscription); Muse Code takes a Meta **API key** (no subscription); Copilot CLI takes a GitHub **fine-grained token** (no API key, no subscription sign-in).
   `Authentication required` on a Grok session means the xAI key is missing or invalid; replace it under
   Integrations → xAI.
   `could not be validated` / `Bad credentials` on a Copilot session means the GitHub token is invalid, expired or lacks Copilot Requests; replace it under
   Integrations → GitHub Copilot.
   `401 authentication_error` on a Pi session means the Anthropic key is invalid; replace it under
   Integrations → Anthropic.
   `your API key from META_API_KEY was rejected` means the Meta key is invalid; replace it under
   Integrations → Meta.
   `Muse Code could not be installed` means the sandbox could not reach `lookaside.facebook.com`, or the download
   failed its integrity check; retry, then contact support.
   Bedrock and Vertex appear in the catalog but cannot launch a model yet. A personal key is tried before
   a shared one. `get_integration_connection` for one in detail.
2. **`list_workspace_integrations`** — returns the `connections` and `accounts` **assigned to this
   workspace**. A credential that exists company-wide but is not assigned here will not resolve for
   its runtimes.
3. **`get_agent_definition_secret_refs_status`** — do the refs actually resolve?
4. ⚠️ **Each session resolves its own credential when it starts, and a running session keeps what it
   resolved.** A key fixed or rotated afterwards does not reach a session already running; start a
   **new session** to pick it up (a session's region or endpoint stays as it was at its start).

## "This runtime holds another person's personal key"

A `409` (generic `conflict`, `reason: credential_scope_conflict`) with the detail *This runtime holds
another person's personal key. Launch a new runtime to continue.* Correct behaviour, not a fault: a
runtime that holds one person's personal key refuses attach, turns, shell and agent spawns from anyone
else. Do not retry; launch a new runtime (it resolves for the caller). A shared company key does not
cause this.

## Working tree is empty or not what you expected

1. **`get_project_git_link`** — is the project bound to a repo and branch at all? This is the single
   most useful check here. It also names the **integration account** that authorizes the clone
   (`integration_account_uuid`, `account_login`, `provider_code`) — or none, for a public repo.
2. **`get_integration_account`** on that account — is it `suspended`, and is it **assigned to this
   workspace** (`assignment`)? A link whose account is suspended or not assigned here will not mint
   a clone token.
3. **`list_integration_account_repos`** — can the account **see** that repo? Search with `q` before
   concluding it is absent. If it is missing, that installation does not cover it, and no amount of
   project config will fix that. A `409 git_connection_reauth_required` means a person must renew
   the account's authorization in the app.

GitHub and Bitbucket are **integrations** now: each installation or workspace is an **account**
under an integration connection (`list_integration_connections` lists them with their accounts).

## Why didn't my automation fire?

1. **`list_automation_deliveries`** for that automation — one envelope-only row per event, with
   the outcome and the reason. Most answers are here: `disabled`, `paused`, `filtered`,
   `unknown_command` (a verb nothing answers — check it, and the prefix with
   `get_workspace_command_prefix`), `author_not_linked`, `built_in_off` (Slack @mentions and
   `/smith` switched off in this workspace), `no_credential`. Tracker labels and assignments no longer
   start anything (they only capture the ticket, with no delivery logged): use a command. The full table is in
   `automations.md`.
2. **`get_automation`** — is it `enabled`? Is it auto-paused (`pause`)? Does `source` say what you
   think (events, `command_verb`, the tracker container), and is the target still there?
3. **The event never appears in the log at all?** Then it never reached this automation:
   - **`get_integration_account`** — is **Receives events** on (`receives_events`)? New GitHub and
     Bitbucket accounts start with it **off**, and nothing fires from an account until a person
     turns it on in the app. Is the account `suspended`, or not assigned to the automation's
     workspace?
   - For a repository source: is the project still linked to that repository
     (`get_project_git_link`), and is the platform's App installed on it?
   - A webhook delivery with a bad signature or an unknown address is rejected before it is logged.
4. **A command did nothing?** The person must type the workspace's **effective** prefix
   (`get_workspace_command_prefix`) and then the verb, at the start of the comment — the prefix is
   case-sensitive.

## Who did my automation run as?

1. **`list_automation_runs`** — each run carries `identity` (`person` or `service_principal`),
   `acted_as`, and an `identity_note` when a person asked but the run fell back to the service
   principal:
   - `person_not_linked` — their provider account is not linked to a PlatformSmith user.
     **`list_integration_account_people`** shows who is linked (an org admin sees every link;
     anyone else only their own). Linking happens in the app.
   - `person_not_member` — linked, but not allowed to start that target in this workspace.
   - `person_unchecked` — the permission could not be checked at that moment; usually transient.
   - `person_target_unsupported` — that target does not act as a person for that kind of event.
2. **`get_automation`** → `identity` says what to expect: `service_principal` (always — schedules,
   webhooks, Slack alerts, pushes) or `invoker_when_linked` with the `invoker` (`pr_author`,
   `commenter`, `mentioner`). `run_automation_now` always runs as the service principal.
3. A Slack @mention or `/smith` never falls back to the service principal: if the sender could
   not act as themselves, nothing started and the delivery log says why.

A provider account can belong to only **one** organization: if a connect in the app reports the
account is claimed elsewhere, another organization holds it, and nothing on this side changes that.

## The runtime does not behave like its definition says

**`get_session_snapshot`** — what that session's agent **actually received**: the agent definition and
the version it ran, how it was chosen (a mandatory definition overrides an explicit pick), the sandbox
profile and its version, and the file list; **`get_session_snapshot_file`** reads one file. Nothing is
merged at launch, so if the snapshot differs from the definition today, the definition **changed since
the session started** — `compare_agent_definition_versions` shows what. Files are stored before secret
substitution: a file marked `has_secret_placeholders` shows the placeholder, never the value. A session
may have no snapshot (recording is best effort, and older sessions predate it).

A session can have **several snapshots** (for example a resume or a restart). Both tools take an optional
`snapshot` (a snapshot id from `snapshots[]`); leave it out for the latest. Each entry in `snapshots[]`
carries a `spawn_reason`. The snapshot also records the `inputs` the session received and a `runtime`
summary of what the sandbox reported; if `runtime_reported_at` is null the sandbox did not report. A
`snapshot_failed` marker means recording failed for that spawn. Read `inputs/...` and `runtime/...` files
with `get_session_snapshot_file` (its `source` is `definition`, `platform`, `endpoint`, `input` or
`runtime`). Secret refs show `delivered`, `delivery` and `value_version`, never a value. A 404 means there
is no such snapshot or recording failed. To see what changed between two snapshots (of one session or
two), use `compare_session_snapshots` with both session and snapshot ids.

A copy that "should have" picked up an organization change has not, unless someone applied it:
`get_agent_definition_update` on the copy shows what is waiting. Only **published** versions count.

## A published workflow runs but a node fails on credentials

**`get_workflow_definition_secret_refs_status`** (and `list_workflow_definition_secret_refs`) — the
workflow twin of the agent-definition check.

For an **`llm`** node, the model credential is not a secret ref. The node (and Forgemate) can run on
Anthropic, OpenAI or Groq (Bedrock and Vertex not yet), and only on a **company-shared** connection an
admin switched on with **Also use for Forgemate and workflows**. A personal key, a subscription, or a
coding-agent-only connection is never used: the node fails with `no_credential_for_provider` until an
admin opts a connection in.

## A component would not attach, update or remove

Branch on the code (and read the members it names):

| Code | Meaning and next step |
|---|---|
| `harness_not_supported` (422) | Library **install** only: the item does not support the requested coding agent. Final: do not retry. Name the harness and offer another listing. Attach never refuses on this: it succeeds with a `component_not_read` warning. |
| `entry_owned` | Another component owns that entry. Detach or remove the other component; do not take its key. |
| `unsupported_layout` | The agent's files do not have the shape the component expects. Tell the person; do not force it. |
| `decisions_required` / `acknowledgement_required` | The person must decide each clash and acknowledge what it executes or connects to. Ask; never fill these in. |
| `plan_stale` / `stale_base_version` | The agent or component changed after the plan. Plan again and show it again. |
| `component_not_read` (a **warning**, not an error) | The write succeeded, but a component's listing does not support the named `harness`, so that coding agent will not read it. Tell the person; detach the component or keep it. |
| `skills_hidden_for_harness` (a **warning** on a save, a 422 at launch) | A playbook's skill is not visible to the harness; `path` is the skill folder. Add a folder link at that harness's skill root, or launch with a harness that sees it. |
| `home_path_not_allowed` (400) | A `~/` file path outside `~/.claude/` and exactly `~/.codex/config.toml`. Final: use a workspace-relative path. |
| `not_installable` | A component is attached, not installed: use `plan_attach_agent_definition_component`. |
| `source_ambiguous` / `source_required` | Attach and plan take exactly one of `library_code` or `org_component_uuid`. Send one (`source_required` = neither sent, `source_ambiguous` = both sent). |
| `item_not_found` | The component does not exist or this agent cannot see it (outside its scope). Check `list_available_agent_definition_components`. |
| `unpublished` (409) | Attach or plan found a component your organization has since unpublished. Final: pick another. |
| `org_component_unpublished` | Your organization unpublished it. Final: it cannot be added or published to again. |
| `invalid_component` (400) | Publishing checks failed. `problems` lists each one with a `message` and the `path` or `entry_key`; show them all, fix, and repeat with `dry_run: true`. Unknown rules are still problems. |
| `code_reserved` / `code_exists` (409) | The code belongs to PlatformSmith, or your organization already used it (even unpublished). Choose another code. |
| `stale_base_version` (409) | Someone published, or the agent changed, since you read it. Re-read, show the person again, then repeat. |
| `scope_ambiguous` / `scope_excludes_source` (400) | Send at most one of `workspace_uuid` / `project_uuid`; to keep tracking, publish where the source agent can see it. |
| `empty_selection` (400) | A draft needs at least one file or entry. |
| `confirm_required` (400) | `unpublish_org_component` needs `confirm: true` after the person agrees. |

## A workflow copy or Library workflow install was refused

Branch on the code, never on `status`; lists a code names are members of the same error.

| Code | Meaning and next step |
|---|---|
| `read_only_copy` (409) | A use-as-is or parent-locked copy: its graph can't be edited or restored. Workflows can't be customised in place. Fork to edit (`fork_workflow_definition`, after asking) — unless `read_only_reason` is `parent_locked`, which only the parent's owner can lift. |
| `not_published` (409) | The workflow you are copying has no published version. Ask its owner to publish first. |
| `dependency_missing` (409) | The update needs agents not installed here (`needs_install`). Install them from the Library, then apply again. |
| `task_type_unavailable` (422) | The workflow uses a step type that isn't available here (`tokens` lists them). It can't be installed; do not retry. |
| `already_installed` (409) | A copy of this Library workflow is already at the target. Use that copy. |
| `workflow_service_unavailable` (503) | The workflow service did not answer. After an install, any agents already installed were kept: plan again and install again. |
| `kind_mismatch` (400) | `kind` was missing or did not match the item. Send the item's `kind` exactly as the list shows it. |
| `library_catalogue_unavailable` (502) | The Library could not be reached for an update. Try again later; the copy keeps working. |
| `invalid_mode` (400) | `mode` must be `use_as_is` or `fork`. |

## A runner environment cannot reach a host

What a runner environment may reach comes from one **network policy**: its own, else the policy
its workspace assigned for its role, else your organization's default for that role. Read
`get_environment_egress`: `policy` names the policy, its `owner` (`org` or `workspace`) and where it came
from (`source`), and each entry's `origin` says why the host is allowed: `required` (PlatformSmith needs it),
`runner` (an internal host a company admin allowed on the runner for all its environments), `policy:<name>`
(an entry of that policy; an extension's own additions name the extension) or `platform_default`.
`list_environment_blocked_egress` lists what was refused.

**To allow a host:**
- Policy `owner` is `org`: a company admin uses `add_network_policy_entry`.
- Policy `owner` is `workspace`: an admin of that workspace uses `add_workspace_network_policy_entry` (`add_network_policy_entry` answers `not_found` for it).
- The environment uses an organization policy offered to workspaces (see `list_workspace_network_policies`): a workspace admin builds a workspace policy that extends it with the host as an addition (`create_workspace_network_policy`), then assigns it. Use `set_workspace_network_policies` for the role when `source` is not `environment`, or `set_workspace_environment_network_policy` for one environment when `source` is `environment` (a role assignment never changes an environment's own policy).
- An organization policy not offered to workspaces is changed only by a company admin.
- A host on your own network cannot be a workspace addition: a company admin allows it in an organization policy (`internal: true`) or, for every environment on the runner, as a runner entry (`list_runner_network_entries`, `add_runner_network_entry`, `remove_runner_network_entry`). A runner entry survives strict mode.

**Modes.** An environment is `strict` when its resolved policy is strict; strict also removes the public package
registries. It is `unrestricted` when the policy is: the environment may then reach any
public host on ports 80 and 443, and the list shows only required, runner and internal hosts. A workspace policy
extends its base and is never looser than it: a looser `mode` on it is accepted and has no effect (`effective_mode`
shows the mode environments get), so an environment is unrestricted only through an unrestricted organization policy,
which only a company admin sets, or a workspace policy built on one. Setting `unrestricted` needs the person's explicit yes, because code and data in the environment
can then be sent to any public website.

**Rollout.** `get_environment_egress` also answers `rollout`: whether the latest policy has reached the environment. It is
`pending` (not applied yet), `applied` (the runner acknowledged it; on a cluster runner the replicas enforce it within
about 90 seconds, so it is not yet shown to work), `verified` (a check passed after the apply) or `failed` (`failure`
names a `class`, a fixed `reason` and a time, never a host). Call it verified only when `status` is `verified`.
`rollout` is `null` for an environment with no recorded state. On `failed`, read `failure.class` and give the person the class and reason; do not guess at a
host to add.

| Code | Meaning and next step |
|---|---|
| `company_not_provisioned` (409) | Your organization's default network policies are missing. Tell the person to contact support; do not retry. |
| `network_policy_in_use` (409) | The policy is still an organization default, assigned by a workspace, chosen for an environment, or the base of a workspace's policy (also returned when you stop offering it to workspaces while a workspace assigns it or builds on it, or any environment uses it as its own policy). `used_by` lists where: move those to another policy (`update_network_policy_settings`, `set_environment_network_policy`, or, in the workspace, `set_workspace_network_policies` and `set_workspace_environment_network_policy`), then try again. |
| `not_found` (404) on a workspace network-policy tool | One answer for a workspace you are not a member of, a workspace that does not exist, and a policy, addition or environment the workspace does not own or is not offered. The error never says which. Check the ids with `list_workspace_network_policies`; do not probe. |
| `network_policy_name_taken` (409) | A policy in your organization, an organization policy or a workspace's, already has that name. The error does not say which. Choose another. |
| `not_found` (404) on a runner network-entry tool | The runner or entry is not in your organization or does not exist; the error never says which. Check the ids with `list_runners` and `list_runner_network_entries`. |
| `egress_host_invalid` (422) | The host is not a valid name, or the policy already has 200 entries. In a workspace policy, an addition must be a public host on port 80 or 443 that the base policy does not already list (the error's `host` names it), and a policy holds at most 50 additions. A runner entry must be a single host with no wildcard, and a runner holds at most 50 ("at most 50 hosts per runner"): remove one with `remove_runner_network_entry` first. Fix the host; do not retry unchanged. |
| `environment_state_conflict` (409) | Adopted and platform environments cannot take their own policy; only runner environments can. Through `set_workspace_environment_network_policy` it also means a company admin chose an organization policy not offered to workspaces for this environment: only a company admin changes or clears that (`set_environment_network_policy`). From `add_runner_network_entry` or `remove_runner_network_entry` it means the runner is revoked: its entries can still be listed but not changed. |

## Reserving an environment, or adding or removing a runner, was refused (409)

Only a **deployment** environment can be reserved (`reserve_environment`); a sandbox or a builder never
can. A queued reservation can end as `cancelled` while the run that asked for it is still going: read it
again instead of waiting on it.

| Code | Meaning and next step |
|---|---|
| `environment_not_reservable` | You named a sandbox, a builder, a deployment an admin made unreservable, or one deployed by your own pipeline that an admin has not made reservable. Reserve a deployment by role instead, or ask a workspace admin to make it reservable. |
| `environment_deployed_by_pipeline` | The environment is deployed by your own pipeline, so PlatformSmith deploys to it only for a caller that holds a reservation of it. Reserve it first (a workspace admin can make it reservable), deploy through your pipeline, or have a workspace or company admin set `deployed_by` back to `platform` with `update_runner_environment`. Setting `deployed_by` on an environment that is not a deployment, or `pipeline` on an idle one, is 409 `environment_state_conflict`. `remove_environment` on a pipeline environment detaches it and needs `acknowledge_detach=true` after the person agreed; without it the answer is this same code. |
| `registry_unresolved` (reason `registry_unreachable_from_target`) | The image was built on a different runner than the one you are deploying to, and the target runner cannot pull it from where it was built. Show the message to the person as written. Rebuild the image on the target runner, or configure a registry that both runners can reach. Do not retry unchanged. |
| `environment_pool_full` | The workspace takes its environments from a pool and every one is held or being reset. A person (or a work item) is refused at once: the answer lists each held environment, who holds it and until when (`held`); show that and try again later, it is retryable. Only an agent run waits in line (its answer is `queued` with `place`, `pool`, `wait_deadline`; say "waiting for an environment, Nth in line" from `place`, never `position`). A run read shows the same wait as `environment_reservation`; if the wait ends unserved the status says `timed_out` with the same `held` list. |
| `environment_needs_devops` (reason `restore_failed`, `reset_failed`, `reset_timed_out`, `destroy_failed`, `destroy_timed_out`, `hook_undeliverable`) | A pool environment named by uuid needs your team's attention: its code restore or data reset failed. A workspace admin runs `retry_environment_reset`, or `mark_environment_clean` once they have checked it. `retry_environment_reset` is refused (409) when the code restore failed: check the environment, then mark it clean; do not retry in a loop. `list_runner_environments` shows `needs_devops` and, on a `resetting` environment, `reset` with its deadline; `runtime_version_problems` names a runtime the platform refused and the sandbox image to rebuild from. |
| `hook_endpoint_missing` | `retry_environment_reset` found no outbound endpoint of the workspace that subscribes to `reset`. Set one up first with `create_outbound_endpoint`. |
| `outbound_url_refused` (`errors[0].reason`) | PlatformSmith will not call that address: hook URLs must be https and resolve only to public addresses, and are checked again at every delivery. The reason names the rule that failed (for example `scheme_not_https`, `private_address`, `resolve_failed`); fix the address and save again. |
| `signing_secret_not_found` | `signing_secret_name` must be the name of an existing workspace secret (listed on the workspace's Secrets page). Create the secret first; never put its value in the endpoint. |
| `hook_action_not_supported` | Only `reset` and `destroy` can be subscribed to now; `create` and `deploy` are in review and not supported yet. `errors[0].value` names the word. |
| `validation_failed` on `#/event_types` | An outbound endpoint serves either `actions` (reset, destroy) or `event_types` (`environment.reserved`, `.released`, `.reset_done`, `.reset_failed`), never both and never neither, and an update cannot switch its kind. Create a second endpoint for the other kind. |
| `rate_limited` on `redeliver_event_delivery` | At most 10 redeliveries a minute per endpoint. Wait `retry_after_seconds` from the answer; do not loop. |
| No events arrived | `list_event_deliveries` for the event endpoint: `retrying` or `failed` rows give `http_status` and `error_class` (fix the receiver, then `redeliver_event_delivery`); no rows means the endpoint is disabled, subscribes to other event types, or nothing happened in the environment. Receivers dedupe on `X-PS-Event-Id`; the same id is sent on every retry. |
| `warnings: ["runner_not_connected"]` on `issue_registry_pull_credential` or `rotate_registry_pull_credential`, or `runner_offline: true` on a credential | The credential is accepted but stays `pending` until the runner connects. Start the runner; do not issue another. |
| `hook_action_taken` | The workspace already has an enabled outbound ACTION endpoint (one is allowed; event endpoints do not count). Update or disable that one with `update_outbound_endpoint`. |
| `hook_operation_settled` | `redeliver_outbound_delivery` came too late: the reset or destroy it belongs to has finished. Use `retry_environment_reset` to run a reset again. |
| `runner_not_connected` | The runner that would create the environment is offline. Try again when it is back; `list_workspace_runners` shows its status. |
| `runner_unavailable` | No usable runner: the workspace's default is missing, offline, revoked or not granted. A workspace admin picks another with `set_workspace_default_runner`. With `reason: runner_draining`, a company admin is draining the runner and it takes no new holds: use another runner, or ask an admin whether to `undrain_runner` it. |
| `runner_full` | The runner is at its environment limit. Release or remove an environment, or ask a company admin to raise the limit. |
| `runner_limit_below_in_use` | The limit cannot go below the environments in use (the answer says how many, builders included). Remove some first. This is set in the app. |
| `runner_removal_unconfirmed` | Revoking the runner or a grant would end live environments. The answer lists them (name, role, workspace, whether held). **Show that list to the person and ask.** Only if they agree, call again with `confirm_environments` set to exactly those uuids. Never confirm for them, and never reuse a list they did not see: if it changed, you get a new 409 with the current list. |

## A runner or controller is out of date, or a runner must be taken out of use

`get_runner` and `list_runners` (runners) and `get_environment_infrastructure` (controllers) give a
`version_state`: `current`, `update_available`, `unsupported` or `unknown` (say unknown; do not guess).
`unsupported` is a warning: nothing is refused because of it.

- **Controller:** it does not update on its own. If the person agrees, `reinstall_controller` updates it.
- **Runner:** `get_runner` gives `upgrade` and `uninstall` commands, or null when none is offered. Show them to
  the person, joined with ` && `, to run on the runner's host or cluster. Neither you nor PlatformSmith upgrades
  or uninstalls a runner. If they started the runner under another name, they must
  substitute both the container name and the state volume name in every command: with only the container name
  changed, the new runner starts on an empty state volume and has lost its registration. Flags an
  admin added by hand are not in the command.
- **Draining first:** ask the person, then `drain_runner`. New work is refused and current work continues;
  sandboxes in environments a workspace already has can still start. Read `get_runner` until `drain.state` is
  `drained` (no active hold, running sandbox, running build or
  running operation such as a reset). Environments can remain. `undrain_runner` lets
  the runner take new holds again.

## The environment's controller is down or stale

Both tools are admin actions; the sandbox and runtime keep running. `restart_controller` needs an **active or
degraded** environment; `reinstall_controller` also works on an **idle** one.
Try `restart_controller` first (recycles the controller pod). If the controller still does not come back, or
its registration token is lost or stale, use `reinstall_controller`: it issues a new token and the old one is
refused, so confirm with the person first. Both answer 202 with an operation; poll `get_environment_operation`.

| Code | Meaning and next step |
|---|---|
| `environment_state_conflict` (409) | The environment is not in a state the tool accepts (restart: active or degraded; reinstall: active, degraded or idle). The answer names its `state` and `allowed`; use one of those (`reinstall_controller`; `recreate` and `repair` are `recreate_environment` and `repair_environment`). |
| `environment_op_in_progress` (409) | Another operation is running on the environment. Wait for it to settle, then try again. |
| `runner_not_connected` (409) | The runner that holds the environment is offline (`runner_uuid` names it). Start the runner, then try again. No operation was created. |
| `runner_not_capable` (409) | The runner's version cannot serve the request (`runner_uuid`, `capability`). Update the runner, then try again. |

## A build or the ops repo setup was refused or is stuck

| Code or state | Meaning and next step |
|---|---|
| 400 on `run_workspace_builds` | The body must be exactly one of `project_ids` (1–200 services) or `all: true`. Send one, never both. |
| 404 on `run_workspace_builds` | A listed service is not in this workspace; nothing was queued. Read `list_workspace_builds` for the right ids and send again. |
| `already_queued` (in a 202 answer) | Not an error: those services were already waiting or building and were not queued twice. |
| A build waits | Builds run one at a time per workspace. `queue.place` says how far back it is; the one running now is `{running, 0, 0}`. |
| 404 on `get_ops_repo_setup` | Setup was never started for this workspace. A workspace admin runs `start_ops_repo_setup`. |
| `ops_repo_name_taken` (409) / state `name_taken` | A repository with that name holds other files and no marker for this workspace. The person renames it, or adds `.platformsmith/ops.yaml` if it really is this workspace's ops repo, then check again. |
| state `waiting_for_repo` | The GitHub App may not create repositories. A person creates the empty private repository named in `message` and adds it to the GitHub App; then a workspace admin checks again with `recheck_ops_repo_setup`. Do not loop on it: it looks again at most every 10 seconds. |
| `ops_repo_not_ready` (409) | `render_ops_repo` runs only from `ready`, `pr_open` or `failed` with `render_failed`. While builds or rendering run, wait for `pr_open` (the platform opens the pull request itself), then render again if you need to. |
| `failed` (any reason) | Check again (`recheck_ops_repo_setup`) retries every failed reason except `render_failed`, whose retry is `render_ops_repo`. Checking again is admin-only. |
| `failed` (`scm_unavailable`, `create_failed`) | GitHub could not be reached, or the repository could not be created. A person checks the GitHub connection or waits a moment; then check again. |
| `failed` (`permission_denied`) | The GitHub App cannot use the repository. A person grants it access, or creates the repository; then check again. |
| `failed` (`repo_not_private`) | The repository is public, a fork or archived, so PlatformSmith will not use it. A person makes it a private repository that is not a fork and not archived; then check again. |
| `failed` (`render_failed`) | The files could not be generated. Call `render_ops_repo` to try again; if it fails again, read the failed builds in `list_workspace_builds`. |
| 403 on `recheck_ops_repo_setup` | Checking again is a workspace admin's act. Read `get_ops_repo_setup` instead and ask an admin to check again. |
| Environments still use the old files | Setup never switches `environment_source`. A person chooses it at the page `next.link` names, after the pull request is merged. |

## A tool returned 403

**`get_my_permissions`** — read your own limits, rather than discovering them by failing more calls.

## A tool returned 404

Two very different causes, deliberately indistinguishable:

- The thing does not exist, **or**
- it belongs to another company. The platform will not confirm which. This is the cross-tenant
  non-leak working as designed — not something to retry or route around.

## An A2A message may not have landed

**`list_conversation_delivery_receipts`** distinguishes "posted" from "received" — the difference
between waiting patiently and waiting forever. `list_conversation_messages` shows what was actually
said; `list_conversation_sessions` bridges from what was said to the session that said it.

## Reconstructing what happened

**`get_workspace_audit`** — the workspace's audit trail, when session events and run histories each
show only their own slice.

## Before rotating a secret

**`get_secret_descendants`** — what inherits from it down the scope chain, so you know what else
moves. Then `update_secret` (rotation) rather than creating a second secret with a new name. Remember
the freeze rule above: running runtimes keep the old value.
