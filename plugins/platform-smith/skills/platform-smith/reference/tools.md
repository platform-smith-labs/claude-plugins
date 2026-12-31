# ps-mcp tool reference

<!-- GENERATED from internal/tools/*specs.go by GenerateSkillInventory — DO NOT EDIT BY HAND.
     Regenerate: go test ./internal/tools/ -run TestWriteSkillInventory -v (with PS_WRITE_SKILL=1)
     TestGeneratedSkillInventoryIsCurrent fails the build if this file drifts. -->

397 tools. **Effect** mirrors the MCP annotation the server sends: a read, a write, or destructive, which means that it can change, overwrite, stop or remove something that exists. A write only adds or starts something, but it can still have large effects (it can start an agent), so ask the person first unless they already asked for it.

⚠️ This inventory is a SNAPSHOT of one build, and it lists every tool ps-mcp CAN serve — not necessarily what the server you are connected to DOES serve. A deployment can hide whole feature areas (work items, workflows, artifacts) behind its feature curtain, and those tools are then absent from `tools/list` and refused if called. That is configuration, not an outage, and not a version mismatch: do not retry and do not report it as a bug. The live `tools/list` always outranks this file, and `get_workflow_task_catalog` outranks any workflow node list written down anywhere. If they disagree, believe the server.

## accounts

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_integration_account` | read | `account_uuid` | Get one integration account — a GitHub installation, Bitbucket workspace, Slack workspace, Jira or Linear site under an integration connection (read-only, never a credential). |
| `list_integration_account_people` | read | `account_uuid` | List who is linked on an integration account — each provider identity (external_user_ref) and the PlatformSmith user it maps to, with link status (read-only). |
| `list_integration_account_repos` | read | `account_uuid` | List the repositories a GitHub/Bitbucket integration account can see (read-only). |
| `update_workspace_connector_account` | **destructive** | `account_uuid`, `workspace_uuid` | Workspace admin only (403 otherwise; a missing or foreign object is 404). |

## admin-release

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `admin_release_environment` | **destructive** | `reservation_uuid`, `workspace_uuid` | ADMIN ACTION (workspace admin), DESTRUCTIVE: end someone else's reservation of an environment; the release then runs as usual (a kept environment is reset, one created for the holder is destroyed). |

## admin-take-over

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `take_over_environment` | **destructive** | `reservation_uuid`, `workspace_uuid` | ADMIN ACTION (company admin), DESTRUCTIVE: take over a reservation — you become its holder and the current holder loses it. |

## agent-definitions

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `apply_agent_definition_to_copies` | **destructive** | `agent_definition_uuid` | On a PARENT: apply its newest PUBLISHED version to every direct copy that is behind and UNEDITED. |
| `apply_agent_definition_update` | **destructive** | `agent_definition_uuid` | Apply the parent's update to this COPY. |
| `compare_agent_definition_versions` | read | `agent_definition_uuid`, `base`, `head` | Compare two versions of one agent definition, item by item. |
| `copy_agent_definition` | write | `agent_definition_uuid` | Make a copy of an agent definition in a workspace or project. |
| `create_agent_definition` | write | `project_uuid` | Create an agent definition in a project. |
| `create_agent_definition_file` | write | `agent_definition_uuid`, `project_uuid` | Create a file on a PROJECT-level agent definition. |
| `create_scoped_agent_definition` | write | `scope` | Create an agent definition at the given scope (scope=project\|workspace\|company, scope_id=that container's UUID; omit scope_id for scope=company — the company is taken from your identity). |
| `create_scoped_agent_definition_file` | write | `agent_definition_uuid` | Create a file body on an agent definition AT ANY SCOPE (company, workspace, or project — no scope/scope_id needed, unlike create_scoped_agent_definition: the target definition's scope is already fixed). |
| `delete_agent_definition` | **destructive** | `agent_definition_uuid` | Delete an agent definition. |
| `delete_agent_definition_file` | **destructive** | `agent_definition_uuid`, `file_uuid`, `project_uuid` | Delete an agent-definition file by file_uuid. |
| `delete_scoped_agent_definition_file` | **destructive** | `agent_definition_uuid`, `file_uuid` | Delete one file of an agent definition AT ANY SCOPE by file_uuid. |
| `detach_agent_definition` | **destructive** | `agent_definition_uuid` | Detach a COPY from its parent: it keeps its current content but stops recording a parent and is never offered updates again (detached_at is set, so reads can say why no update shows). |
| `get_agent_definition` | read | `agent_definition_uuid` | Get an agent definition by UUID. |
| `get_agent_definition_file` | read | `agent_definition_uuid`, `file_uuid`, `project_uuid` | Get one agent-definition file body by file_uuid. |
| `get_agent_definition_update` | read | `agent_definition_uuid` | Read the update a COPY can take from its parent: {base_version (the parent version this copy last took), theirs_version (the parent's newest PUBLISHED version), edited (whether this copy changed since), items:[{key, kind, status, base, t… |
| `get_agent_definition_version` | read | `agent_definition_uuid`, `version` | Get one version of a agent definition with its content: the version row plus items[] of {key, kind, path?, content?, link_target?, is_executable?, fields?}. |
| `get_detected_secrets` | read | `project_uuid` | List secrets detected in a project's agent definitions (references/metadata only — never decrypted values). |
| `get_scoped_agent_definition_file` | read | `agent_definition_uuid`, `file_uuid` | Get one file body of an agent definition AT ANY SCOPE (company, workspace or project) by file_uuid (from list_agent_definition_files). |
| `list_agent_definition_files` | read | `agent_definition_uuid` | List an agent definition's files. |
| `list_agent_definition_versions` | read | `agent_definition_uuid` | List a agent definition's saved versions, newest first: [{version, change (created \| saved \| restored \| applied \| copied \| imported \| duplicated \| flattened), content_hash, created_at, created_by_user_uuid, published_at, published_by_use… |
| `list_agent_definitions` | read | `project_uuid` | List agent definitions in a project. |
| `list_scoped_agent_definitions` | read | `scope` | List agent definitions at the given scope (scope=project\|workspace\|company). |
| `publish_agent_definition` | write | `agent_definition_uuid` | Publish a agent definition's CURRENT version: mark it as released to its copies. |
| `reset_agent_definition` | **destructive** | `agent_definition_uuid` | Reset an agent definition to default. |
| `restore_agent_definition_version` | **destructive** | `agent_definition_uuid`, `version` | Restore an earlier version of a agent definition: its content becomes the current content as a NEW version (change=restored). |
| `set_agent_definition_copies_read_only` | **destructive** | `agent_definition_uuid` | On a PARENT: set whether its copies are read-only. |
| `update_agent_definition` | **destructive** | `agent_definition_uuid` | Replace an agent definition (full PUT update, not a partial patch). |
| `update_agent_definition_file` | **destructive** | `agent_definition_uuid`, `file_uuid`, `project_uuid` | Replace an agent-definition file (full PUT). |
| `update_scoped_agent_definition_file` | **destructive** | `agent_definition_uuid`, `file_uuid` | Update one file of an agent definition AT ANY SCOPE. |

## agent-profiles

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_agent_profile` | read | `type` | Get an agent profile by type. |
| `list_agent_profiles` | read | — | List available agent profiles (distinct from agent definitions). |

## agent-tools

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `explain_tool_decision` | read | `audit_uuid` | Why one tool call (audit_uuid from list_tool_audit or get_session_tools) was decided the way it was, as {audit, grant_record, evaluation, rules}: the audit row, the session's grant record, this tool's evaluation at launch (granted or lef… |
| `get_session_tools` | read | `session_uuid` | What a session was granted at launch and why, as {session_uuid, grant_record, granted [{name, approval ask\|allow}], left_out [{name, reason_code}], recent_calls}: the grant record (definition_tools_hash, every evaluation with its rules a… |
| `list_tool_audit` | read | — | The tool-call audit, newest first, as {items:[…], next_before}: one row per agent tool call — session, workspace, environment, tool, connector_code, effect, the account and identity_mode it acted through, decision (e.g. |
| `preview_session_tools` | write | — | Preview — writing nothing — which tools a session would get if launched now in a workspace (optionally a project and environment) with a given tools file, and why. |

## apply-unedited

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `apply_agent_definition_unedited_updates` | **destructive** | `agent_definition_uuid` | Apply every pending update that touches nothing the person edited — the agent's own base and its components — as ONE new version. |

## artifact-versions

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_artifact_version` | read | `artifact_version_uuid` | Read ONE artifact version's content, by the artifact_version_uuid that list_artifact_versions returns. |

## artifacts

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_artifact` | read | `artifact_version_uuid`, `session_uuid` | Fetch ONE artifact by its artifact_version_uuid (from list_session_artifacts). |
| `get_scoped_artifact` | read | `artifact_version_uuid`, `scope`, `scope_id` | Fetch ONE project- or workspace-scoped artifact by its artifact_version_uuid (from list_scoped_artifacts). |
| `get_work_item_artifact` | read | `artifact_uuid`, `work_item_uuid`, `workspace_uuid` | Read the CONTENT of an artifact attached to a work item — including one an earlier session attached. |
| `list_artifact_versions` | read | `artifact_uuid` | List an artifact's version history, newest first, with the author and timestamp of each. |
| `list_scoped_artifacts` | read | `scope`, `scope_id` | List artifacts at project or workspace scope (scope=project\|workspace, scope_id=that container's UUID). |
| `list_session_artifacts` | read | `session_uuid` | List a session's artifacts. |
| `list_workspace_artifact_rollup` | read | `workspace_uuid` | List EVERY artifact under a workspace — its own, its projects' and their sessions' — in one call, with scope as a filter rather than a wall. |

## assignments

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `set_workspace_network_policies` | **destructive** | `workspace_uuid` | ADMIN ACTION (workspace admin of this workspace, or company admin), DESTRUCTIVE: choose the network policy each runner role (sandbox, deployment, build) in this workspace uses, over the organisation default. |

## attachments

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_session_attachment` | read | `attachment_uuid`, `name` | Fetch ONE file attached to this session, by the attachment_uuid list_session_attachments returns. |
| `list_session_attachments` | read | `name` | List the files attached to this session — what a person handed you, and what has been uploaded against the session so far. |

## audit

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_company_audit` | read | — | The whole organization's audit trail, newest first: company-level events (which belong to no workspace, so get_workspace_audit cannot show them) PLUS every workspace's events in one timeline. |
| `get_workspace_audit` | read | `workspace_uuid` | The workspace's audit trail — what happened here, and who did it. |

## automations

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `approve_automation_run` | write | `automation_run_uuid`, `automation_uuid`, `workspace_uuid` | APPROVE a HELD automation run (status held — the automation has policies.require_approval). |
| `create_automation` | write | `workspace_uuid` | Create an automation: a SOURCE bound to a TARGET in this workspace. |
| `decline_automation_run` | **destructive** | `automation_run_uuid`, `automation_uuid`, `workspace_uuid` | DECLINE a HELD automation run: it never starts (status declined; the delivery log records dropped/approval_declined). |
| `delete_automation` | **destructive** | `automation_uuid`, `workspace_uuid` | Delete an automation permanently, together with its run history; a Bitbucket automation's repository hook and a tracker automation's provider webhook are removed too. |
| `disable_automation` | **destructive** | `automation_uuid`, `workspace_uuid` | Switch an automation OFF. |
| `enable_automation` | **destructive** | `automation_uuid`, `workspace_uuid` | Switch an automation ON. |
| `get_automation` | read | `automation_uuid`, `workspace_uuid` | Get ONE automation by its uuid (from list_automations): name, enabled, origin, source (kind plus its config — events, filters and command_verb for a repository source, which also gets `source.repository` {full_name, provider_repo_id} f… |
| `get_automation_run` | read | `automation_run_uuid`, `automation_uuid`, `workspace_uuid` | Get ONE automation run. |
| `list_automation_deliveries` | read | `automation_uuid`, `workspace_uuid` | The automation's delivery log, newest first (latest 50) — the answer to "why didn't it fire?" and "why did it fire twice?". |
| `list_automation_runs` | read | `automation_uuid`, `workspace_uuid` | The runs an automation started or is holding, newest first, as {runs:[…]}: each with its run_uuid and status (live \| succeeded \| failed \| cancelled \| superseded \| unknown \| held \| declined \| expired), event_name, target_type and target… |
| `list_automation_suggestions` | read | `workspace_uuid` | Suggested automations for this workspace, as {suggestions:[{suggestion_key, project_uuid, project_name, repository, suggested}], dismissed_count} — projects whose linked repository has no automation yet, each with a suggested configura… |
| `list_automations` | read | `workspace_uuid` | List a workspace's automations — each a binding from a SOURCE to a TARGET — as {automations:[…]}. |
| `preview_cron` | read | `cron` | Preview a schedule — the next fire times the platform's own scheduler would use for a 5-field cron expression such as `0 9 * * 1-5` in an IANA `timezone` such as Europe/London, with daylight-saving changes applied — as {next:[RFC3339… |
| `resume_automation` | **destructive** | `automation_uuid`, `workspace_uuid` | Clear an automation's AUTO-PAUSE. |
| `run_automation_now` | write | `automation_uuid`, `workspace_uuid` | Fire an automation once, now, as if its schedule had come due. |
| `update_automation` | **destructive** | `automation_uuid`, `workspace_uuid` | Replace an automation's configuration (name, source config, target, input_defaults, prompt_template, work_item, policies, report_back). |

## available

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `list_available_agent_definition_components` | read | `agent_definition_uuid` | What this agent definition could ADD: your organization's components visible to it and PlatformSmith Library components, for its harness (unlike list_agent_definition_components, which lists what is already attached). |
| `list_available_sandbox_profiles` | read | `scope`, `scope_id` | List the sandbox profiles a launch can choose (scope=project\|workspace, scope_id=that container's UUID). |

## batch

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `write_agent_definition_files` | **destructive** | `agent_definition_uuid` | Write many files of one agent definition at once: body {upsert:[{file_path, content, concept?, link_target?, is_executable?, acknowledge?}], delete:[file_path], base_version?}. |

## blocked

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `list_environment_blocked_egress` | read | `environment_uuid`, `workspace_uuid` | ADMIN READ (workspace admin): the hosts one runner environment tried to reach and was refused — the evidence for deciding what to allow. |

## branch-usage

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `resolve_work_branch` | read | `branch`, `workspace_uuid` | Resolve a work-branch name back to the runtimes, conversation and playbook run carrying it — the supported way back from a branch you found on a remote. |

## branches

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `list_project_branches` | read | `project_uuid` | List the remote branches of the repository this project is linked to. |

## build-readiness

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_build_readiness` | read | `workspace_uuid` | Whether builds in a workspace can find a container registry and a builder; read it before run_workspace_builds. |

## builds

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `list_workspace_builds` | read | `workspace_uuid` | The workspace builds console: for every service of the workspace, how its last Dockerfile build went, and what is queued now. |

## bundle

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `export_agent_definition_bundle` | read | `agent_definition_uuid` | Export a agent definition as a portable bundle: {manifest, files:[{path, content, executable?}]}. |
| `export_playbook_bundle` | read | `playbook_uuid` | Export a playbook as a portable bundle: {manifest, files:[{path, content, executable?}]}. |
| `export_sandbox_profile_bundle` | read | `sandbox_profile_uuid` | Export a sandbox profile as a portable bundle: {manifest, files:[{path, content, executable?}]}. |

## cancel

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `cancel_dockerfile_generation` | **destructive** | `generation_uuid`, `project_uuid` | Cancel a RUNNING Dockerfile generation: it stops, its verdict becomes `cancelled` naming the stage it was in, and the updated generation is returned. |
| `cancel_playbook_run` | **destructive** | `playbook_run_uuid` | Cancel a playbook run. |
| `cancel_session_turn` | **destructive** | `name`, `turn_id` | Cancel ONE in-flight turn of a session, leaving the session alive and able to take the next prompt. |
| `cancel_workspace_builds` | **destructive** | `workspace_uuid` | ADMIN ACTION (workspace admin): stop the workspace's builds: every service still waiting is removed from the queue and the build running now is cancelled. |

## catalog

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `list_runner_environments` | read | `workspace_uuid` | List every live environment of a workspace, builders included — the catalog to pick from before reserve_environment. |

## channels

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `list_slack_channels` | read | `workspace_uuid` | The Slack channels the bot can see, to pick the conversation of a Slack automation. |

## command-prefix

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_company_command_prefix` | read | — | Read the organisation's COMMAND PREFIX, as {prefix, effective}: the first word people type to give an automation a command in a pull-request, issue or ticket comment — `<prefix> <verb> [args]`, such as `/ps review security` (the defaul… |
| `get_workspace_command_prefix` | read | `workspace_uuid` | Read a workspace's COMMAND PREFIX, as {prefix, effective}: `effective` is what people type in this workspace to give an automation a command (`<prefix> <verb> [args]` in a pull-request, issue or ticket comment — the verb is an automati… |
| `set_workspace_command_prefix` | **destructive** | `workspace_uuid` | Workspace admin only (403 otherwise; a missing or foreign object is 404). |

## components

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `apply_agent_definition_component_update` | **destructive** | `agent_definition_uuid`, `component_uuid` | Update one attached component to a newer Library version, as ONE new version of the agent. |
| `attach_agent_definition_component` | **destructive** | `agent_definition_uuid` | Attach a Library component to an agent definition as ONE new version of the agent. |
| `compare_agent_definition_component_update` | read | `agent_definition_uuid`, `component_uuid` | Show one item of a component update side by side. |
| `detach_agent_definition_component` | **destructive** | `agent_definition_uuid`, `component_uuid` | Stop tracking a component: it stops getting update checks for good (there is no re-attach) but EVERYTHING stays — its files, entries and secret refs. |
| `get_agent_definition_component_update` | read | `agent_definition_uuid`, `component_uuid` | What would change if this component were updated to the newest Library version. |
| `list_agent_definition_components` | read | `agent_definition_uuid` | List the components attached to an agent definition (skills, MCP servers, hooks, subagents, rules, scripts, connectors). |
| `remove_agent_definition_component` | **destructive** | `agent_definition_uuid`, `component_uuid` | Remove a component and DELETE its files, its entries and the secret refs only it added; one new version, restorable with restore_agent_definition_version. |

## connections

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_integration_connection` | read | `connection_uuid` | Get one integration connection's metadata and status (read-only, never a decrypted value) — is it enabled, what auth_type does it carry, which accounts sit under it (each with receives_events, suspended and its workspace assignment), a… |
| `list_integration_connections` | read | — | List the company's integration connections — every provider (GitHub, Bitbucket, Slack, Jira, Linear, the model-provider credentials a coding agent needs: Anthropic, OpenAI, Amazon Bedrock, Google Vertex AI, Groq), each with its account… |

## connectors

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `clear_environment_connector_override` | **destructive** | `connector`, `environment_uuid` | ADMIN ACTION: remove an environment's account override for a connector; sessions there fall back to the workspace's default account, or the only account assigned to it. |
| `disable_connector` | **destructive** | `connector` | ADMIN ACTION (organisation admins; others get 403): switch a connector off for this organisation. |
| `discover_connector_tools` | **destructive** | `connector` | ADMIN ACTION (organisation admins): read a connector's tools from its server — a CUSTOM connector, or a catalog connector that discovers its tools (an aggregator such as Composio; a curated catalog connector answers 409 not_discoverabl… |
| `enable_connector` | **destructive** | `connector` | ADMIN ACTION (organisation admins; others get 403): enable a catalog connector for this organisation by creating its organisation copy. |
| `get_connector_tool` | read | `connector`, `tool` | One tool's current descriptor (tool = its exposed_as name): everything list_connector_tools shows plus the full content, binds_external_ref_provider, result cap, timeout_secs, upstream_tool, upstream_schema_hash, origin (catalog \| custom… |
| `list_connector_accounts` | read | `connector` | List one connector's connected accounts (connector = its code, e.g. |
| `list_connector_tools` | read | `connector` | List one connector's tools (connector = its code; `platform` for the platform's own agent tools), as {tools:[…]}: exposed_as (the name an agent calls), description, effect (read \| write \| destructive; catalog_effect is the catalog's ow… |
| `list_connectors` | read | — | List the connectors this organisation can use, as {connectors:[…]}: every catalog entry (code, name, summary, category, preview, verified_on, catalog_version) with this organisation's copy of it — enabled, update_available (a newer c… |
| `list_custom_connectors` | read | — | List the organisation's CUSTOM connectors (Org Owner or Admin only). |
| `review_connector_tool` | **destructive** | `connector`, `tool` | ADMIN ACTION (organisation admins): review one connector tool (tool = its exposed_as name) — the organisation-wide on/off switch and its effect class. |
| `set_environment_connector_override` | **destructive** | `connector`, `environment_uuid` | ADMIN ACTION (workspace admins of the environment's workspace, or organisation admins): make every session in this environment act through this account for the connector, ahead of the workspace's default — e.g. |
| `update_connector_tool` | **destructive** | `connector`, `tool` | ADMIN ACTION (organisation admins): the DESCRIPTOR EDITOR's save — body {base_version, description?, effect?, params?, binds_external_ref_provider?, result?, timeout_secs?}. |

## containers

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `list_tracker_containers` | read | `provider` | What a connected tracker can bind, to pick the conversation_ref of a tracker automation. |

## controller

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `restart_controller` | **destructive** | `environment_uuid`, `workspace_uuid` | ADMIN ACTION (workspace admin): restart the environment's controller (recycle its pod) when it is down, stuck or stale. |

## controllers

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_controller` | read | `name` | Get one controller by name, Org Owner or Admin only — check it is connected before blaming a launch failure on the runtime. |
| `get_workspace_controllers_summary` | read | `workspace_uuid` | Summary of controller health for a workspace. |
| `list_controllers` | read | — | List the controllers (container hosts) registered for the caller's company, Org Owner or Admin only. |

## conversations

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `create_conversation` | write | `workspace_uuid` | Start an agent-to-agent conversation in a workspace. |
| `get_conversation` | read | `conversation_uuid`, `workspace_uuid` | Get one A2A conversation by UUID. |
| `list_conversation_delivery_receipts` | read | `conversation_uuid`, `workspace_uuid` | Delivery receipts for an A2A conversation — did the peer actually RECEIVE the message, as distinct from whether it was posted? The difference between "my message is in the log" and "my message arrived", which is the difference between… |
| `list_conversation_messages` | read | `conversation_uuid`, `workspace_uuid` | Read an A2A conversation's append-only message log — what the agents actually said. |
| `list_conversation_participants` | read | `conversation_uuid`, `workspace_uuid` | List who is taking part in an A2A conversation. |
| `list_conversations` | read | `workspace_uuid` | List the A2A conversations in a workspace. |
| `list_recent_conversations` | read | `workspace_uuid` | The workspace's most recent A2A conversations — the orientation view when you know something was discussed but not which conversation. |
| `send_conversation_message` | write | `conversation_uuid`, `workspace_uuid` | Post a message into an A2A conversation. |

## copies

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `list_agent_definition_copies` | read | `agent_definition_uuid` | List the linked copies of an agent definition. |
| `list_playbook_copies` | read | `playbook_uuid` | List the linked copies of a playbook. |
| `list_sandbox_profile_copies` | read | `sandbox_profile_uuid` | List the linked copies of a sandbox profile. |
| `list_workflow_definition_copies` | read | `workflow_definition_uuid` | List the direct copies of a workflow definition in your organization: [{uuid, name, scope_type, workspace_uuid, project_uuid, parent_revision, published_version, edited, copy_mode (use_as_is \| fork), detached_at, read_only}]. |

## default

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `set_sandbox_profile_default` | **destructive** | `sandbox_profile_uuid` | Mark or unmark a sandbox profile as its scope's default. |

## default-runner

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `set_workspace_default_runner` | **destructive** | `workspace_uuid` | ADMIN ACTION (workspace admin): choose which of the workspace's runners is its default (read the current one as is_default in list_workspace_runners). |

## deploys

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `deploy_to_environment` | **destructive** | `environment_uuid`, `workspace_uuid` | Deploy into a deployment environment you hold as a person (reserve_environment first). |
| `get_environment_deploy` | read | `environment_uuid`, `operation_id`, `workspace_uuid` | Read how a deploy started with deploy_to_environment is going (operation_id from its answer). |

## dockerfile-generations

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_dockerfile_generation` | read | `generation_uuid`, `project_uuid` | Get ONE Dockerfile generation by its generation_uuid (from list_dockerfile_generations) — the answer to "was the Dockerfile validated, and where is the PR?". |
| `list_dockerfile_generations` | read | `project_uuid` | List a project's Dockerfile generations, newest first, each with its verdict (running \| succeeded \| partial \| failed \| cancelled) and a one-line summary — start here when asked whether a project's PlatformSmith Dockerfile was created a… |

## draft

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `draft_org_component_from_agent_definition` | write | `agent_definition_uuid` | Turn a selection of an agent definition's files, config entries and secret refs into a DRAFT component body — writes nothing. |

## drain

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `drain_runner` | **destructive** | `runner_uuid` | ADMIN ACTION (company admin): drain a runner before upgrading or uninstalling it. |

## duplicate

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `duplicate_agent_definition` | write | `agent_definition_uuid` | Duplicate an agent definition as a STANDALONE agent: body {company:true \| workspace_uuid \| project_uuid, name?}. |

## egress

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_environment_egress` | read | `environment_uuid`, `workspace_uuid` | ADMIN READ (company admin, or workspace admin read-only): the hosts one runner environment may reach right now and the network policy they come from. |

## entries

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `add_network_policy_entry` | write | `policy_uuid` | ADMIN ACTION (company admin): allow one host in a network policy, for every environment using it. |
| `add_workspace_network_policy_entry` | write | `policy_uuid`, `workspace_uuid` | ADMIN ACTION (workspace admin of this workspace, or company admin): add one public host to one of this workspace's own policies (editable true), for every environment using it. |
| `remove_network_policy_entry` | **destructive** | `entry_uuid`, `policy_uuid` | ADMIN ACTION (company admin), DESTRUCTIVE: remove one host (entry_uuid from get_network_policy) from a network policy; environments using it can no longer reach it. |
| `remove_workspace_network_policy_entry` | **destructive** | `entry_uuid`, `policy_uuid`, `workspace_uuid` | ADMIN ACTION (workspace admin of this workspace, or company admin), DESTRUCTIVE: remove one addition (entry_uuid from the additions of get_workspace_network_policy) from one of this workspace's own policies; environments using it can no… |

## environment-holders

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `list_environment_holders` | read | `workspace_uuid` | ADMIN READ (workspace admin): who holds and who waits for the workspace's deployment environments. |

## environment-leftovers

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `list_environment_leftovers` | read | `workspace_uuid` | ADMIN READ (workspace admin): what destroyed on-demand environments may have left behind in the last 30 days. |

## environment-operations

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_environment_operation` | read | `operation_uuid`, `workspace_uuid` | ADMIN READ (workspace admin): read one environment administration operation — the progress of a create, recreate, repair, restart, reinstall, reset, remove or credential change. |

## environment-reservations

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `reserve_environment` | write | `workspace_uuid` | Reserve a deployment environment for yourself, as a person (or for a work item you name), so you can work in it until you release it. |

## environment_source

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `set_workspace_environment_source` | **destructive** | `workspace_uuid` | ADMIN ACTION (organization admin): choose where this workspace's agents get their deployment environments. |

## environments

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_environment` | read | `environment_uuid` | Get a single environment by UUID (read-only). |
| `list_environments` | read | `workspace_uuid` | List environments in a workspace (read-only). |
| `list_environments_on_runner` | read | `runner_uuid` | ADMIN READ (company admin): list every runner environment on one runner, across your organization's workspaces that hold a grant on it. |
| `set_workspace_environment_network_policy` | **destructive** | `environment_uuid`, `workspace_uuid` | ADMIN ACTION (workspace admin of this workspace, or company admin), DESTRUCTIVE: choose the network policy one runner environment (sandbox, deployment or build) of this workspace uses, over the workspace's assignment for its role and the… |

## event-deliveries

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `list_event_deliveries` | read | `endpoint_uuid`, `workspace_uuid` | List the EVENT deliveries of one event endpoint (an endpoint with event_types), newest first: one row per event, with attempt counting the sends. |

## extend

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `extend_environment_reservation` | **destructive** | `reservation_uuid`, `workspace_uuid` | Extend an environment hold you have as a person by 8 hours (reservation_uuid is the reservation_id from reserve_environment). |

## factory-setup

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_factory_setup` | read | `workspace_uuid` | The workspace's setup guide: which steps are done. |

## fork

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `fork_workflow_definition` | **destructive** | `workflow_definition_uuid` | Turn a use-as-is workflow COPY into a fork, so its graph can be edited. |

## git-checkpoint

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `set_workspace_git_checkpoint` | **destructive** | `workspace_uuid` | Workspace admin only (403 otherwise; a missing or foreign object is 404). |

## git-link

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_project_git_link` | read | `project_uuid` | Get a project's git link — which repo and branch it is bound to, and which integration account authorizes it (integration_account_uuid, account_login, provider_code), or none for a public repo (read-only). |
| `remove_project_git_link` | **destructive** | `project_uuid` | Workspace admin only (403 otherwise; a missing or foreign object is 404). |
| `set_project_git_link` | **destructive** | `project_uuid` | Workspace admin only (403 otherwise; a missing or foreign object is 404). |

## grants

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `grant_runner` | write | `runner_uuid` | ADMIN ACTION (company admin): grant a runner to one workspace so its environments can run there. |

## guardrails

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `create_guardrail` | write | — | ADMIN ACTION: add a guardrail — a rule that BLOCKS a tool or makes each call wait for a person's APPROVAL — for one tool, a platform family, a whole connector or an effect, at company, workspace, project or environment level. |
| `delete_guardrail` | **destructive** | `guardrail_uuid` | ADMIN ACTION: delete a guardrail (written as a tombstone revision; its history stays readable). |
| `list_guardrail_revisions` | read | `guardrail_uuid` | A guardrail's history, as {revisions:[…]}: every version with its what / action / where, who set it (set_by_user_uuid) and when; tombstone true is the deletion. |
| `list_guardrails` | read | — | List guardrails, as {guardrails:[…]}: organisation-wide rules, plus — with workspace_uuid (and optionally project_uuid / environment_uuid) — the rules reaching that place; connector narrows to rules about one connector. |
| `update_guardrail` | **destructive** | `guardrail_uuid` | ADMIN ACTION: replace a guardrail's what / action / where — send the whole rule. |

## harness-catalog

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_harness_catalog` | read | — | List the coding-agent harnesses this deployment serves, with each one's identifier, label, models, autonomy levels and the model providers it consumes (the credentials it can use), plus the provider list itself. |

## history

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_service_build_history` | read | `project_uuid`, `workspace_uuid` | One service's build history, newest first (project_uuid is the service's uuid in list_workspace_builds). |

## hook-reset

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `retry_environment_reset` | **destructive** | `environment_uuid`, `workspace_uuid` | ADMIN ACTION (workspace admin): send your team's environment.reset webhook for a free pool environment again, for example one whose state is needs_devops after a failed or late reset. |

## import

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `apply_agent_definition_import` | **destructive** | `agent_definition_uuid` | Apply a planned import into an existing agent definition. |
| `apply_playbook_import` | **destructive** | `playbook_uuid` | Apply a planned import into an existing playbook. |
| `apply_sandbox_profile_import` | **destructive** | `sandbox_profile_uuid` | Apply a planned import into an existing sandbox profile. |
| `import_agent_definition_as_new` | write | — | Create a new agent definition from a planned bundle. |
| `import_playbook_as_new` | write | — | Create a new playbook from a planned bundle. |
| `import_sandbox_profile_as_new` | write | — | Create a new sandbox profile from a planned bundle. |

## infrastructure

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_environment_infrastructure` | read | `environment_uuid`, `workspace_uuid` | ADMIN READ (workspace admin): one environment's infrastructure — its controllers {name, version, version_state (current \| update_available \| unsupported \| unknown), latest_version, minimum_version, connected, last_seen} (the platform d… |

## install

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `install_library_item` | write | `code` | Install a Library item as ordinary copies, in ONE transaction (all or nothing; a workflow differs — see below). |

## install-codes

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `reissue_runner_install_code` | **destructive** | `runner_uuid` | ADMIN ACTION (company admin): issue a new install code for a runner that has not connected yet (a pending runner). |

## integrations

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `list_workspace_integrations` | read | `workspace_uuid` | List what a workspace can use: the integration connections AND the accounts assigned to it ({connections, accounts}, read-only). |

## items

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_library_item` | read | `code` | One Library item in full: everything list_library_items returns plus its description, the agent's file list (path, size, link target, executable), a preview of its instructions (AGENTS.md / CLAUDE.md, truncated), the secret refs it decla… |
| `list_library_items` | read | — | Browse the Library: the PlatformSmith agents, playbooks and workflows you can install. |

## launch

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `launch` | write | — | Launch a runtime for a project/environment (modern launch path). |

## launches

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_launch` | read | `instance_uuid` | Get a launch (runtime instance) by instance UUID. |
| `list_launch_attempts` | read | `instance_uuid` | List the attempts for a launch (runtime instance). |
| `list_launches` | read | — | List launches (runtime instances) for the caller's company. |

## mark-clean

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `mark_environment_clean` | **destructive** | `environment_uuid`, `workspace_uuid` | ADMIN ACTION (workspace admin): mark an environment clean after you have checked it yourself. |

## members

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `list_workspace_members` | read | `workspace_uuid` | List the members of a workspace (the actors you can assign work to); Workspace Admin or Org Owner or Admin only. |

## network-entries

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `add_runner_network_entry` | write | `runner_uuid` | ADMIN ACTION (company admin): allow one internal host or IP range on a runner, for every environment on it. |
| `list_runner_network_entries` | read | `runner_uuid` | ADMIN READ (company admin): the internal hosts and IP ranges allowed on one runner for every environment it runs. |
| `remove_runner_network_entry` | **destructive** | `entry_uuid`, `runner_uuid` | ADMIN ACTION (company admin), DESTRUCTIVE: remove one internal host or IP range (entry_uuid from list_runner_network_entries, from either list) from a runner; every environment on that runner can no longer reach it, unless its network po… |

## network-policies

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `create_network_policy` | write | — | ADMIN ACTION (company admin): create an organisation network policy. |
| `create_workspace_network_policy` | write | `workspace_uuid` | ADMIN ACTION (workspace admin of this workspace, or company admin): create a workspace network policy that builds on one organisation policy offered to workspaces, for instance to allow a host the organisation policy does not list. |
| `delete_network_policy` | **destructive** | `policy_uuid` | ADMIN ACTION (company admin), DESTRUCTIVE: delete a network policy and its entries. |
| `delete_workspace_network_policy` | **destructive** | `policy_uuid`, `workspace_uuid` | ADMIN ACTION (workspace admin of this workspace, or company admin), DESTRUCTIVE: delete one of this workspace's own policies with its additions and removals. |
| `get_network_policy` | read | `policy_uuid` | ADMIN READ (company admin): one network policy, the organisation's own or one of your workspaces', with its hosts and where it is used. |
| `get_workspace_network_policy` | read | `policy_uuid`, `workspace_uuid` | ADMIN READ (workspace admin of this workspace, or company admin): one network policy this workspace can use, its own (editable true) or an organisation policy offered to workspaces (editable false: read-only here), with its hosts and whe… |
| `list_network_policies` | read | — | ADMIN READ (company admin): your organisation's network policies — the named lists of hosts runner environments may reach — both the organisation's own and those your workspaces own. |
| `list_workspace_network_policies` | read | `workspace_uuid` | ADMIN READ (workspace admin of this workspace, or company admin): the network policies one workspace can use, and which one each runner role in the workspace uses. |
| `update_network_policy` | **destructive** | `policy_uuid` | ADMIN ACTION (company admin), DESTRUCTIVE: replace an organisation network policy. |
| `update_workspace_network_policy` | **destructive** | `policy_uuid`, `workspace_uuid` | ADMIN ACTION (workspace admin of this workspace, or company admin), DESTRUCTIVE: replace one of this workspace's own policies (editable true). |

## network-policy

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `set_environment_network_policy` | **destructive** | `environment_uuid`, `workspace_uuid` | ADMIN ACTION (company admin, full control, even though the environment is in a workspace), DESTRUCTIVE: choose the network policy one runner environment (sandbox, deployment or build) uses, over its workspace's assignment and the organis… |

## notifications

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_notification` | read | `notification_uuid` | Get one notification by UUID: its question, options, state, and — once settled — who answered, how, and whether the answer reached the agent (delivery). |
| `list_notifications` | read | `workspace_uuid` | List a workspace's notifications — what agents, playbook runs and workflow runs are asking or telling people: questions, approval gates (response_spec=approval), escalations, updates. |

## org-components

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `create_org_component` | write | — | Publish a NEW component for your organization (version 1). |
| `get_org_component` | read | `org_component_uuid` | One of your organization's components in full: the listing (uuid, code, component_kind, name, title, summary, scope_type, scope_name, workspace_uuid, project_uuid, harnesses, latest_version, publisher {kind, name (null = a former member)… |
| `get_org_component_version` | read | `org_component_uuid`, `version` | One published version of an organization component: its body (files with content, links, entries, secret_refs (names only), executes, connects, notes) plus version and publisher. |
| `publish_org_component_version` | **destructive** | `org_component_uuid` | Publish the next version of one of your organization's components. |

## org-items

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_org_library_item` | read | `kind`, `uuid` | One of your organization's own published items in full: everything list_org_library_items returns plus its files (paths only) and its published versions. |
| `list_org_library_items` | read | — | List your organization's OWN published items — agent definitions, playbooks, sandbox profiles and workflows an organization admin has published for the rest of the organization to copy (NOT the PlatformSmith Library; that is list_libra… |

## outbound-endpoints

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `create_outbound_endpoint` | write | `workspace_uuid` | ADMIN ACTION (workspace admin): register the outbound hook endpoint of this workspace. |
| `delete_outbound_endpoint` | **destructive** | `endpoint_uuid`, `workspace_uuid` | ADMIN ACTION (workspace admin), DESTRUCTIVE: delete an outbound hook endpoint. |
| `list_outbound_deliveries` | read | `endpoint_uuid`, `workspace_uuid` | List the delivery attempts of one outbound hook endpoint, newest first (the ledger: one row per attempt, including retries). |
| `list_outbound_endpoints` | read | `workspace_uuid` | List the workspace's outbound hook endpoints: the https addresses of your team's own systems that PlatformSmith calls, signed. |
| `update_outbound_endpoint` | **destructive** | `endpoint_uuid`, `workspace_uuid` | ADMIN ACTION (workspace admin): change an outbound hook endpoint (endpoint_uuid from list_outbound_endpoints). |

## permissions

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_my_permissions` | read | — | List the permissions the calling identity actually holds. |

## pipeline-snippet

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_environment_pipeline_snippet` | read | `environment_uuid`, `workspace_uuid` | ADMIN READ (workspace admin or company admin): the pod settings your own pipeline adds to what it deploys into a deployment environment deployed by your pipeline, so its services join the environment and its network policy. |

## plan

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `plan_agent_definition_import` | write | `agent_definition_uuid` | Plan importing a bundle INTO an existing agent definition (a dry run). |
| `plan_agent_definition_import_as_new` | write | — | Plan importing a bundle as a NEW agent definition (a dry run). |
| `plan_attach_agent_definition_component` | write | `agent_definition_uuid` | Plan adding a Library component (kind=component in list_library_items) to an agent definition — a dry run that writes nothing. |
| `plan_library_install` | write | `code` | Plan installing a Library item (a dry run — writes nothing). |
| `plan_playbook_import` | write | `playbook_uuid` | Plan importing a bundle INTO an existing playbook (a dry run). |
| `plan_playbook_import_as_new` | write | — | Plan importing a bundle as a NEW playbook (a dry run). |
| `plan_sandbox_profile_import` | write | `sandbox_profile_uuid` | Plan importing a bundle INTO an existing sandbox profile (a dry run). |
| `plan_sandbox_profile_import_as_new` | write | — | Plan importing a bundle as a NEW sandbox profile (a dry run). |

## platformsmith-attempts

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_attempt_files` | read | `attempt_uuid`, `project_uuid` | Get the files produced by ONE specific attempt (attempt_uuid from list_platformsmith_attempts). |
| `get_latest_attempt_files` | read | `project_uuid` | Get the files produced by the MOST RECENT attempt on a project — the shortcut when you just want 'what did the last run change?'. |
| `list_platformsmith_attempts` | read | `project_uuid` | List the PlatformSmith attempts recorded against a project — the history of automated coding attempts, with their status and PR links. |

## playbook-runs

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_playbook_run` | read | `playbook_run_uuid` | Get one playbook run — its status and verdict. |
| `get_playbook_run_events` | read | `playbook_run_uuid` | Cursor-poll a playbook run's progress events: phase completions, status changes, artifacts produced (with their paths) and run notes, in ingest order, with the acting project resolved to its name. |
| `list_workspace_playbook_runs` | read | `workspace_uuid` | List every playbook run in a workspace, newest-first. |
| `start_playbook_run` | write | — | Start a playbook run. |

## playbooks

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `apply_playbook_to_copies` | **destructive** | `playbook_uuid` | On a PARENT: apply its newest PUBLISHED version to every direct copy that is behind and UNEDITED. |
| `apply_playbook_update` | **destructive** | `playbook_uuid` | Apply the parent's update to this COPY. |
| `compare_playbook_versions` | read | `base`, `head`, `playbook_uuid` | Compare two versions of one playbook, item by item. |
| `copy_playbook` | write | `playbook_uuid` | Copy an organization-level playbook into a workspace (playbooks have no project scope). |
| `create_playbook` | write | — | Create a playbook definition. |
| `delete_playbook` | **destructive** | `playbook_uuid` | Archive (delete) a playbook; answers 204. |
| `detach_playbook` | **destructive** | `playbook_uuid` | Detach a COPY from its parent: it keeps its current content but stops recording a parent and is never offered updates again (detached_at is set, so reads can say why no update shows). |
| `get_playbook` | read | `playbook_uuid` | Get one playbook by UUID, with its version and the copy fields: parent ({kind:"entity", uuid, name, scope_type, is_archived} (the item it was copied from) or {kind:"library", code, name, version, is_archived} (a PlatformSmith Library ite… |
| `get_playbook_update` | read | `playbook_uuid` | Read the update a COPY can take from its parent: {base_version (the parent version this copy last took), theirs_version (the parent's newest PUBLISHED version), edited (whether this copy changed since), items:[{key, kind, status, base, t… |
| `get_playbook_version` | read | `playbook_uuid`, `version` | Get one version of a playbook with its content: the version row plus items[] of {key, kind, path?, content?, link_target?, is_executable?, fields?}. |
| `list_company_playbooks` | read | — | List the organization-level playbooks only (workspace_uuid null) — the ones that run in every workspace. |
| `list_playbook_runs` | read | `playbook_uuid` | List the runs of one playbook — the history for that playbook. |
| `list_playbook_versions` | read | `playbook_uuid` | List a playbook's saved versions, newest first: [{version, change (created \| saved \| restored \| applied \| copied \| imported \| duplicated \| flattened), content_hash, created_at, created_by_user_uuid, published_at, published_by_user_uuid}]. |
| `list_workspace_playbooks` | read | `workspace_uuid` | List the playbooks available in a workspace: its own plus the organization's (a row with workspace_uuid null is organization-level). |
| `publish_playbook` | write | `playbook_uuid` | Publish a playbook's CURRENT version: mark it as released to its copies. |
| `restore_playbook_version` | **destructive** | `playbook_uuid`, `version` | Restore an earlier version of a playbook: its content becomes the current content as a NEW version (change=restored). |
| `set_playbook_copies_read_only` | **destructive** | `playbook_uuid` | On a PARENT: set whether its copies are read-only. |
| `update_playbook` | **destructive** | `playbook_uuid` | Update a playbook definition. |

## port-bindings

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `create_project_port_binding` | write | `project_uuid` | Workspace admin only (403 otherwise; a missing or foreign object is 404). |
| `delete_project_port_binding` | **destructive** | `binding_uuid`, `project_uuid` | Workspace admin only (403 otherwise; a missing or foreign object is 404). |
| `update_project_port_binding` | **destructive** | `binding_uuid`, `project_uuid` | Workspace admin only (403 otherwise; a missing or foreign object is 404). |

## pr-url

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `set_platformsmith_attempt_pr_url` | **destructive** | `attempt_uuid`, `project_uuid` | Record the PR URL an attempt produced. |

## preflight

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_runner_preflight` | read | `runner_uuid` | ADMIN READ (company admin): a runner's prerequisite checks — what it found when it was installed, started or asked to check again. |
| `rerun_runner_preflight` | write | `runner_uuid` | ADMIN ACTION (company admin): ask a runner to run its prerequisite checks again, for example after fixing a failed check. |

## projects

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `create_project` | write | `workspace_uuid` | Workspace admin only (403 otherwise; a missing or foreign object is 404). |
| `get_project` | read | `project_uuid` | Get a single project by UUID. |
| `list_projects` | read | `workspace_uuid` | List projects in a workspace. |
| `restore_project` | **destructive** | `project_uuid` | Restore an archived project, making it and its environments reachable again. |
| `update_project` | **destructive** | `project_uuid` | Workspace admin only (403 otherwise; a missing or foreign object is 404). |

## readiness

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_readiness` | read | — | Check whether a target is READY to launch before launching into a failure. |

## recreate

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `recreate_environment` | **destructive** | `environment_uuid`, `workspace_uuid` | ADMIN ACTION (workspace admin), DESTRUCTIVE: rebuild a standing or build environment that is lost (its cluster was deleted outside the platform) or failed, keeping the same environment_uuid. |

## redeliver

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `redeliver_event_delivery` | write | `delivery_uuid`, `endpoint_uuid`, `workspace_uuid` | ADMIN ACTION (workspace admin, signed in as a person): send one event to your team's event endpoint again (delivery_uuid from list_event_deliveries), for example after you fixed the receiver. |
| `redeliver_outbound_delivery` | write | `delivery_uuid`, `endpoint_uuid`, `workspace_uuid` | ADMIN ACTION (workspace admin): send one delivery to your team's endpoint again (delivery_uuid from list_outbound_deliveries), for example after you fixed the receiver. |

## register-webhook

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `register_automation_webhook` | write | `automation_uuid`, `workspace_uuid` | Retry registering a TRACKER automation's provider webhook (jira, linear, github issues) when get_automation shows webhook_registered false. |

## registration-token

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `issue_environment_registration_token` | **destructive** | `environment_uuid`, `workspace_uuid` | ADMIN ACTION (workspace admin), DESTRUCTIVE: issue or rotate the environment's registration token (what its services use to register); the previous token stops working. |

## registry-pull-credentials

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `issue_registry_pull_credential` | write | `workspace_uuid` | ADMIN ACTION (workspace admin): issue a read-only pull credential for the workspace's runner-deployed registry. |
| `list_registry_pull_credentials` | read | `workspace_uuid` | ADMIN READ (workspace admin): list the workspace's read-only registry pull credentials — metadata only: credential_uuid, name, username, registry_host, path_prefix, state, expires_at, created_at, runner_offline. |

## reinstall

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `reinstall_controller` | **destructive** | `environment_uuid`, `workspace_uuid` | ADMIN ACTION (workspace admin), DESTRUCTIVE: reinstall the environment's controller with a NEW controller token; the old one is refused from then on, so a controller still running with it stops working. |

## release

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `release_environment` | **destructive** | `reservation_uuid`, `workspace_uuid` | Release an environment you reserved with reserve_environment (reservation_uuid is its reservation_id), so someone else can use it. |

## repair

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `repair_environment` | **destructive** | `environment_uuid`, `workspace_uuid` | ADMIN ACTION (any Workspace Member): retry a degraded environment's setup from the step that failed. |

## rerun-failed

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `rerun_failed_workspace_builds` | write | `workspace_uuid` | ADMIN ACTION (workspace admin): queue again only the services whose last build failed; services that succeeded, are cancelled or are already waiting are left alone. |

## reservable

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `set_environment_reservable` | **destructive** | `environment_uuid`, `workspace_uuid` | ADMIN ACTION (workspace admin): set whether an environment may be reserved by name. |

## reset

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `reset_environment` | **destructive** | `environment_uuid`, `workspace_uuid` | ADMIN ACTION (workspace admin), DESTRUCTIVE: send your team's environment.reset webhook for a free environment, which may remove its data. |
| `reset_project_port_binding` | **destructive** | `binding_uuid`, `project_uuid` | Workspace admin only (403 otherwise; a missing or foreign object is 404). |

## revoke

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `revoke_environment_registration_token` | **destructive** | `environment_uuid`, `workspace_uuid` | ADMIN ACTION (workspace admin), DESTRUCTIVE: revoke the environment's registration token; its services can no longer register until a new one is issued (or reinstall_controller, which issues one). |
| `revoke_registry_pull_credential` | **destructive** | `credential_uuid`, `workspace_uuid` | ADMIN ACTION (workspace admin), DESTRUCTIVE: revoke a pull credential; pulls with it fail from now on. |
| `revoke_runner` | **destructive** | `runner_uuid` | ADMIN ACTION (company admin), DESTRUCTIVE: revoke a runner. |
| `revoke_runner_grant` | **destructive** | `grant_uuid`, `runner_uuid` | ADMIN ACTION (company admin), DESTRUCTIVE: revoke a workspace's grant on a runner; the workspace can no longer create environments there, and its environments on that runner are removed (held ones are released); a grant that covers all w… |

## rotate

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `rotate_registry_pull_credential` | **destructive** | `credential_uuid`, `workspace_uuid` | ADMIN ACTION (workspace admin), DESTRUCTIVE: rotate a pull credential's password; the old one stops working. |

## rotate-token

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `rotate_runner_token` | **destructive** | `runner_uuid` | ADMIN ACTION (company admin), DESTRUCTIVE: rotate a connected runner's credential; the new one is handed to the runner directly and the old one stops working. |

## run

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `run_workspace_builds` | write | `workspace_uuid` | ADMIN ACTION (workspace admin): queue Dockerfile builds. |

## runner-environments

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `create_runner_environment` | write | `workspace_uuid` | ADMIN ACTION (workspace admin): create a standing runner environment of any role on a runner granted to the workspace. |
| `remove_environment` | **destructive** | `environment_uuid`, `workspace_uuid` | ADMIN ACTION (workspace admin), DESTRUCTIVE: destroy the environment; it no longer counts toward its runner's environment limit. |
| `update_runner_environment` | **destructive** | `environment_uuid`, `workspace_uuid` | ADMIN ACTION (workspace admin): edit a runner environment's name, sandbox limits and idle policy. |

## runners

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `create_runner` | write | — | ADMIN ACTION (company admin): add a runner. |
| `get_runner` | read | `runner_uuid` | ADMIN READ (company admin): one runner's kind (machine \| cluster), health, version, environment limit (max_environments), environments in use (environments_in_use), held clusters, last seen and network_entries_count (how many internal ho… |
| `list_runners` | read | — | ADMIN READ (company admin): list your organization's runners — the machines and clusters that run environments — with kind (machine \| cluster), health, version, environment limit (max_environments), environments in use (environments_… |
| `list_workspace_runners` | read | `workspace_uuid` | ADMIN READ (workspace admin): list the runners granted to this workspace — where create_runner_environment can put a new environment. |

## runtimes

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `delete_runtime` | **destructive** | `runtime_uuid` | Stop a runtime's sandbox; same effect as stop_runtime. |
| `get_runtime` | read | `runtime_uuid` | Get a single runtime by its runtime_uuid. |
| `list_runtimes` | read | — | List the caller company's runtimes. |
| `list_workspace_runtimes` | read | `workspace_uuid` | List runtimes scoped to one workspace — the narrower view when the unscoped list_runtimes is too noisy. |
| `restart_runtime` | **destructive** | `runtime_uuid` | Restart a runtime. |
| `stop_runtime` | **destructive** | `runtime_instance_uuid` | Stop a sandbox and every session running on it. |

## sandbox-profiles

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `apply_sandbox_profile_to_copies` | **destructive** | `sandbox_profile_uuid` | On a PARENT: apply its newest PUBLISHED version to every direct copy that is behind and UNEDITED. |
| `apply_sandbox_profile_update` | **destructive** | `sandbox_profile_uuid` | Apply the parent's update to this COPY. |
| `archive_sandbox_profile` | **destructive** | `sandbox_profile_uuid` | Archive a sandbox profile (nothing is deleted; restore_sandbox_profile brings it back). |
| `clone_sandbox_profile` | write | `sandbox_profile_uuid` | Copy a sandbox profile, with its secret refs, into the same scope or a narrower one. |
| `compare_sandbox_profile_versions` | read | `base`, `head`, `sandbox_profile_uuid` | Compare two versions of one sandbox profile, item by item. |
| `create_sandbox_profile` | write | `scope` | Create a sandbox profile at a scope (scope=project\|workspace\|company; omit scope_id for company). |
| `detach_sandbox_profile` | **destructive** | `sandbox_profile_uuid` | Detach a COPY from its parent: it keeps its current content but stops recording a parent and is never offered updates again (detached_at is set, so reads can say why no update shows). |
| `get_sandbox_profile` | read | `sandbox_profile_uuid` | Get one sandbox profile, including its script and its secret_refs (names and env var names only — never values), its version, and the copy fields: parent ({uuid, name, scope_type, is_archived} or null — the profile it was cloned from… |
| `get_sandbox_profile_update` | read | `sandbox_profile_uuid` | Read the update a COPY can take from its parent: {base_version (the parent version this copy last took), theirs_version (the parent's newest PUBLISHED version), edited (whether this copy changed since), items:[{key, kind, status, base, t… |
| `get_sandbox_profile_version` | read | `sandbox_profile_uuid`, `version` | Get one version of a sandbox profile with its content: the version row plus items[] of {key, kind, path?, content?, link_target?, is_executable?, fields?}. |
| `list_sandbox_profile_versions` | read | `sandbox_profile_uuid` | List a sandbox profile's saved versions, newest first: [{version, change (created \| saved \| restored \| applied \| copied \| imported \| duplicated \| flattened), content_hash, created_at, created_by_user_uuid, published_at, published_by_user… |
| `list_sandbox_profiles` | read | `scope` | List the sandbox profiles OWNED by one scope (scope=project\|workspace\|company; omit scope_id for company). |
| `publish_sandbox_profile` | write | `sandbox_profile_uuid` | Publish a sandbox profile's CURRENT version: mark it as released to its copies. |
| `restore_sandbox_profile` | **destructive** | `sandbox_profile_uuid` | Restore an archived sandbox profile. |
| `restore_sandbox_profile_version` | **destructive** | `sandbox_profile_uuid`, `version` | Restore an earlier version of a sandbox profile: its content becomes the current content as a NEW version (change=restored). |
| `set_sandbox_profile_copies_read_only` | **destructive** | `sandbox_profile_uuid` | On a PARENT: set whether its copies are read-only. |
| `update_sandbox_profile` | **destructive** | `sandbox_profile_uuid` | Update a sandbox profile. |

## secret-refs

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `add_agent_definition_secret_ref` | write | `agent_definition_uuid` | Attach a secret ref to an agent definition (ref only, never a value). |
| `add_sandbox_profile_secret_ref` | write | `sandbox_profile_uuid` | Attach a secret, by name, to a sandbox profile (a reference, never a value). |
| `add_workflow_definition_secret_ref` | write | `workflow_definition_uuid` | Attach a secret ref to a workflow definition (ref only, never a value) — the exact counterpart of add_agent_definition_secret_ref, which has shipped since v1. |
| `get_agent_definition_secret_refs_status` | read | `agent_definition_uuid` | Check whether an agent definition's secret refs actually RESOLVE (present / missing / forbidden). |
| `get_sandbox_profile_secret_refs_status` | read | `sandbox_profile_uuid` | Check whether a sandbox profile's secret refs RESOLVE for a launch context (pass the project_uuid you will launch, and workspace_uuid / environment_uuid when known). |
| `get_workflow_definition_secret_refs_status` | read | `workflow_definition_uuid` | Check whether a workflow definition's secret refs actually RESOLVE (present / missing / forbidden). |
| `list_agent_definition_secret_refs` | read | `agent_definition_uuid` | List an agent definition's secret refs (references only — never values). |
| `list_sandbox_profile_secret_refs` | read | `sandbox_profile_uuid` | List a sandbox profile's secret refs: {sandbox_profile_secret_ref_uuid, secret_name, inject_as, env_name}. |
| `list_workflow_definition_secret_refs` | read | `workflow_definition_uuid` | List a workflow definition's secret refs (references only — never values). |
| `remove_agent_definition_secret_ref` | **destructive** | `agent_definition_uuid`, `secret_ref_uuid` | Detach a secret ref from an agent definition (secret_ref_uuid from list_agent_definition_secret_refs). |
| `remove_sandbox_profile_secret_ref` | **destructive** | `sandbox_profile_uuid`, `secret_ref_uuid` | Detach a secret ref from a sandbox profile. |
| `remove_workflow_definition_secret_ref` | **destructive** | `secret_ref_uuid`, `workflow_definition_uuid` | Detach a secret ref from a workflow definition (secret_ref_uuid from list_workflow_definition_secret_refs) — the counterpart of remove_agent_definition_secret_ref. |

## secret-schemas

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_secret_schema` | read | `secret_type` | Get a secret schema by type. |
| `list_secret_schemas` | read | — | List secret schemas (the shapes secrets/definitions expect). |

## secrets

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `create_secret` | write | `scope` | Create a secret at the given scope (scope=project\|workspace\|company, scope_id=that container's UUID; omit scope_id for scope=company — the company is taken from your identity). |
| `get_secret_descendants` | read | `secret_store_uuid` | List the secrets that INHERIT from this one down the scope chain (company → workspace → project); for a company secret this is org Owner or Admin only. |
| `get_secret_metadata` | read | `secret_store_uuid` | Get a secret's metadata (name/ref/status/schema). |
| `get_secret_usage` | read | `secret_store_uuid` | Show where a secret is used; for a company secret this is org Owner or Admin only (everyone active sees its name and type). |
| `list_project_secrets` | read | `project_uuid` | List a project's secrets (metadata only — no decrypted values). |
| `request_secret_value` | read | `secret_store_uuid` | Get the link where a person types the value of an EXISTING secret, to fill a placeholder or to rotate a stored value. |
| `update_secret` | **destructive** | `secret_store_uuid` | Change a secret's settings: name, description, placeholder_hint, fulfillment_scope, secret_policy or visibility, or revoke it with provision_status="revoked", which deletes the stored value for good (ask the person first). |

## sessions

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `compare_session_snapshots` | read | `other_session_uuid`, `other_snapshot_uuid`, `session_uuid`, `snapshot_uuid` | Compare two session snapshots: base = (session_uuid, snapshot_uuid), head = (other_session_uuid, other_snapshot_uuid). |
| `create_session` | write | — | Create a runtime session directly (the non-workflow path to a working session). |
| `get_session` | read | `session_uuid` | Get a session by session_uuid (on list_sessions, list_workspace_sessions, launch and create_session). |
| `get_session_events` | read | `name` | Cursor-poll a session's events. |
| `get_session_snapshot` | read | `session_uuid` | Read what a session's agent ACTUALLY received when it was spawned — the evidence for "what was it running?", rather than what its definition says today. |
| `get_session_snapshot_file` | read | `path`, `session_uuid` | Read one file from a session's snapshot: {path, content, sha256, source}. |
| `list_conversation_sessions` | read | `conversation_uuid`, `workspace_uuid` | List the runtime sessions backing an A2A conversation's participants — the bridge from 'what was said' to 'which session said it', then on to that session's events and artifacts. |
| `list_secret_sessions` | read | `secret_store_uuid` | Which sessions recorded this secret, for example before the person changes it. |
| `list_sessions` | read | — | List runtime sessions the caller can access. |
| `list_workspace_sessions` | read | `workspace_uuid` | List sessions scoped to one workspace. |
| `send_session_input` | write | `session_uuid` | Send input to a running session, addressed by session_uuid: text in body.content, files in body.attachment_uuids, at least one of them. |
| `stop_session` | **destructive** | `name` | Stop a session's coding agent. |

## settings

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `update_network_policy_settings` | **destructive** | — | ADMIN ACTION (company admin), DESTRUCTIVE: set your organisation's default network policy per role. |

## settle

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `answer_notification` | **destructive** | `notification_uuid` | Answer, dismiss or decline a notification AS THE CALLER. |

## signal-decisions

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `create_workflow_approval` | **destructive** | — | DECIDE a human approval gate — an await-signal(shape=approval) node that has parked and surfaced in list_notifications. |

## skip

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `skip_factory_setup_step` | **destructive** | `step`, `workspace_uuid` | Workspace admin only (403 otherwise; a missing or foreign object is 404). |
| `unskip_factory_setup_step` | **destructive** | `step`, `workspace_uuid` | Workspace admin only (403 otherwise; a missing or foreign object is 404). |

## smith

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_lead_agent_settings` | read | — | Get your organisation's settings for Smith, the built-in agent of PlatformSmith. |
| `list_lead_agent_activity` | read | — | List what Smith, the built-in agent of PlatformSmith, did across your organisation, newest first. |
| `update_lead_agent_settings` | **destructive** | — | Turn Smith, the built-in agent of PlatformSmith, on or off for your whole organisation, or choose whether it may read transcripts. |

## task-completions

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `create_task_completion` | **destructive** | — | Record a task completion (mark a workflow task done). |

## tasks

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_task` | read | `task_uuid` | Get one task by UUID, Org Owner or Admin only (the task_uuid returned by launch; anyone else follows a launch with get_launch or get_session). |
| `get_task_responses` | read | `task_uuid` | Get the response payload of a completed task, Org Owner or Admin only. |
| `list_tasks` | read | — | List the caller company's tasks, Org Owner or Admin only (the async job records behind launch). |

## terminate

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `terminate_workflow_execution` | **destructive** | `execution_id` | Stop a running workflow execution (issue 0042 finding 0006 — a stuck fork/join previously had no way to be ended short of the platform UI). |

## tickets

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `create_tracker_ticket` | write | `provider`, `workspace_uuid` | Create a NEW ticket in the organisation's connected issue tracker (provider jira \| linear \| github), in a container (Jira project / Linear team / GitHub repo) that is ALREADY BOUND to this workspace. |

## tracker-comment

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `add_tracker_comment` | write | `name` | Post YOUR OWN words as a comment on the tracker ticket linked to this session's work item — the channel for asking a human a question, or recording what you found, where the people watching the ticket will see it. |

## trackers

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_tracker_attachment` | read | `attachment_id`, `provider`, `ticket_ref`, `workspace_uuid` | Fetch ONE file attached to (or pasted into) a tracker ticket, LIVE and read-only — THIS IS THE CUSTOMER'S OWN TRACKER CONTENT, downloaded through the tracker account the organisation connected. |
| `get_tracker_ticket` | read | `provider`, `ticket_ref`, `workspace_uuid` | Read a ticket from the organisation's connected issue tracker (provider: linear, github or jira), LIVE and read-only — THIS IS THE CUSTOMER'S OWN TRACKER CONTENT, fetched through the tracker account the organisation connected. |

## undrain

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `undrain_runner` | **destructive** | `runner_uuid` | ADMIN ACTION (company admin): stop draining a runner so it takes new holds again. |

## unpublish

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `unpublish_org_component` | **destructive** | `org_component_uuid` | Unpublish one of your organization's components. |

## work-branch-prefix

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `set_workspace_work_branch_prefix` | **destructive** | `workspace_uuid` | Workspace admin only (403 otherwise; a missing or foreign object is 404). |

## work-item-links

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `attribute_session_to_work_item` | **destructive** | `session_uuid`, `workspace_uuid` | Link a session to an existing work item of the same workspace, so the session shows up in the item's history and counts in the item's usage. |

## work-items

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `add_work_item_comment` | write | `work_item_uuid`, `workspace_uuid` | Add a comment to a work item — the place to record why a decision was made, or what an attempt found, so the next reader is not guessing. |
| `get_work_item` | read | `work_item_uuid`, `workspace_uuid` | One work item in depth: its key, title and description, its tracker link and the status its ticket currently has in the tracker, every attempt (session) against it, its artifacts, and its comments and activity. |
| `get_workspace_work_item_rollup` | read | `workspace_uuid` | The workspace's work-item board: work items grouped by the status each ticket currently has in its tracker (per provider and account), with a count and the items behind each column, across every project. |

## workflow-definitions

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `apply_workflow_definition_to_copies` | **destructive** | `workflow_definition_uuid` | On a PARENT: apply its newest PUBLISHED version to every direct copy that is behind and UNEDITED. |
| `apply_workflow_definition_update` | **destructive** | `workflow_definition_uuid` | Apply the parent's update to this workflow COPY. |
| `clone_workflow_definition` | write | `workflow_definition_uuid` | Copy a workflow definition into a workspace or project — the copy step for your organization's workflows (list_org_library_items kind=workflow) and for clone-to-override. |
| `compare_workflow_definition_versions` | read | `base`, `head`, `workflow_definition_uuid` | Compare two versions of one workflow definition, item by item. |
| `create_scoped_workflow_definition` | write | `scope` | Create a workflow definition at the given scope (scope=project\|workspace\|company, scope_id=that container's UUID; omit scope_id for scope=company — the company is taken from your identity). |
| `create_workflow_definition` | write | `project_uuid` | Create a workflow definition in a project. |
| `delete_workflow_definition` | **destructive** | `workflow_definition_uuid` | Delete a workflow definition. |
| `detach_workflow_definition` | **destructive** | `workflow_definition_uuid` | Detach a COPY from its parent: it keeps its current content but stops recording a parent and is never offered updates again (detached_at is set, so reads can say why no update shows). |
| `get_workflow_definition` | read | `workflow_definition_uuid` | Get a workflow definition by UUID. |
| `get_workflow_definition_update` | read | `workflow_definition_uuid` | Read the update a COPY can take from its parent: {base_version (the parent version this copy last took), theirs_version (the parent's newest PUBLISHED version), edited (whether this copy changed since), items:[{key, kind, status, base, t… |
| `get_workflow_definition_version` | read | `version`, `workflow_definition_uuid` | Get one version of a workflow definition with its content: the version row plus items[] of {key, kind, path?, content?, link_target?, is_executable?, fields?}. |
| `list_scoped_workflow_definitions` | read | `scope` | List workflow definitions at the given scope (scope=project\|workspace\|company). |
| `list_workflow_definition_versions` | read | `workflow_definition_uuid` | List a workflow definition's saved versions, newest first: [{version, change (created \| saved \| restored \| applied \| copied \| forked \| migrated), content_hash, created_at, created_by_user_uuid, published_at, published_by_user_uuid}]. |
| `list_workflow_definitions` | read | `project_uuid` | List workflow definitions in a project. |
| `publish_workflow_definition` | write | `workflow_definition_uuid` | Publish a workflow definition (draft → live). |
| `restore_workflow_definition_version` | **destructive** | `version`, `workflow_definition_uuid` | Restore an earlier version of a workflow definition: its content becomes the current content as a NEW version (change=restored). |
| `set_workflow_definition_copies_read_only` | **destructive** | `workflow_definition_uuid` | On a PARENT: set whether its copies are read-only. |
| `update_workflow_definition` | **destructive** | `workflow_definition_uuid` | Replace a workflow definition (full PUT update). |
| `validate_workflow_definition` | write | — | Validate a DRAFT conductor_json BEFORE create/publish (no persistence); open to any active user. |

## workflow-executions

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_workflow_execution` | read | `execution_id` | Get a workflow execution (run) by id. |
| `list_workflow_executions` | read | — | List workflow executions (runs). |
| `run_workflow` | write | — | Start a workflow run (create a workflow execution). |
| `run_workflow_in_workspace` | write | `workspace_uuid` | Start a workflow run attributed to a specific workspace. |

## workflow-task-catalog

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_workflow_task_catalog` | read | — | List the workflow task catalog (the task types available to compose into workflows). |

## workspaces

| Tool | Effect | Required args | Purpose |
|---|---|---|---|
| `get_workspace` | read | `workspace_uuid` | Get a single workspace by UUID. |
| `get_workspace_agents_summary` | read | `workspace_uuid` | Summary of agent activity across a workspace — the fastest orientation on what is running before you drill into individual sessions. |
| `list_workspaces` | read | — | List the workspaces the caller's company can access. |
| `update_workspace` | **destructive** | `workspace_uuid` | Workspace admin only (403 otherwise; a missing or foreign object is 404). |
