# Running work: launch → session → events → artifacts

## 0. The credential pre-flight (do this first, every time)

A human using the web launcher sees unusable options greyed out. **You have no such affordance, and
this check is your equivalent of a disabled row.**

Agent definitions may carry **`harness_credentials`**, a map of harness to boolean (for example `{"claude_code": true, "codex_cli": false, "opencode": false, "grok_build": false, "pi": false, "muse_code": false, "copilot_cli": false}`), one entry per harness in the definition's `harnesses`. Pi runs on an Anthropic or OpenAI API key you connect under Integrations; subscription sign-ins are not supported. Muse Code runs on a Meta API key you connect under Integrations → Meta. Copilot CLI runs on a GitHub fine-grained token you connect under Integrations → GitHub Copilot; the token needs the Copilot Requests permission, and subscription sign-ins are not supported. Contributor models appear only after an organisation admin enables them. The first Muse session in a new sandbox downloads Muse Code (about 400 MB) before it starts:

| Value | Meaning |
|---|---|
| `true` | Startable with that harness. |
| `false` | That coding agent has **no usable credential**. The start is **not refused** — it succeeds, and the agent fails at its **first turn** (there is no fallback key). Do not offer or pick that harness. |
| **absent** (map or key) | **UNKNOWN — not available.** Never read absence as "fine". |

Absence is legitimate in exactly two cases, because availability is per-caller **and** per-workspace
and these calls cannot answer honestly:

- `get_agent_definition` **without `workspace_uuid`** — pass one and the field appears.
- `list_scoped_agent_definitions` at `scope=company` without `workspace_uuid`.

Resolve an UNKNOWN with **`get_readiness`** for the target — one call, an unambiguous chain
(`NEEDS_CODING_AGENT_CREDENTIAL` plus the other prerequisite steps), and it answers this question
correctly. (`get_agent_definition_secret_refs_status` looks like the natural escape hatch but is
**not**: coding-agent credentials are not modeled as definition-level secret refs at all, so it
returns `[]` for a genuinely credentialed definition. Don't rely on it here.)

### If a start is refused
That refusal is **correct behaviour, not a transient fault**. Branch on the machine-readable code — the
last path segment of the error's `type`: `coding_agent_credential_unresolved` (no usable credential for the harness) or
`credential_unusable`. **Do not branch on `status`** — it is only the HTTP status and discriminates
nothing. **Do not retry.** Fix the credential or pick another definition or harness.

A start on an environment that a playbook run holds is refused **409 `environment_reserved`**, and the detail names the run. Read `reservation` on `get_environment` first. Do not retry unchanged: wait for the run to finish, use another environment, or ask a workspace admin to release it.

### Choosing the coding agent

`launch`, `create_session` and `spawn_runtime` take an optional `coding_agent_type`. Omit it and the platform chooses: the definition's `default_harness`, then the company default, then the first harness in the definition's `harnesses` whose credential works. `start_playbook_run` takes it too, as a per-run override: run override, then the playbook's own pin, then its agent's `default_harness`. Conversation participants and automation routing rules can pin a harness the same way.

A harness you pass, or a pin, is **never substituted** — it is refused `422`, and the code says why:

| Code | Meaning |
|---|---|
| `harness_resume_mismatch` | You are resuming a session that ran a different harness. |
| `harness_not_in_set` | The harness is not one of the definition's `harnesses`. |
| `harness_not_in_mandatory_definition` | The organization's mandatory definition does not offer it. |
| `coding_agent_credential_unresolved` | No usable model-provider credential for that harness; the detail names it. |
| `harness_not_installed` | The sandbox image does not include that harness. |
| `harness_not_registered` | Unknown harness id. |
| `skills_hidden_for_harness` | The chosen harness cannot see a templated skill the run needs; the detail names it. Add a folder link for that harness or pick another. |

Do not retry unchanged: pick a harness from the definition's `harnesses` whose `harness_credentials` entry is `true`.

## 1. Start

- **`launch`** — the modern path, for a project/environment.
- **`spawn_runtime`** — the raw path. Needs a `controller_name`; get a valid one from
  `list_controllers`. Prefer `launch`.
- **`create_session`** — a session directly, without a workflow.

`launch` and `spawn_runtime` return a **`task_uuid`**, not a finished runtime.

A sandbox `launch` runs the project's default sandbox profile (its setup script) unless the body
sets `sandbox_profile_uuid` — a profile id from `list_available_sandbox_profiles`, or `"none"`. The
launch reads `setting_up` while the script runs. See `authoring.md` for writing a profile.

**Workspace session — one agent, several repos.** When a change spans repos (a contract change in a
producer and its consumers), launch with `scope: "workspace"`, `kind: "sandbox"` and `workspace_uuid`
instead of `project_uuid`. `repos: [{project_uuid}]` narrows which git projects are cloned (omit it for
all); a repo entry may set `base_branch` (the branch its work branch is created from — default: the
repo's default branch). Each repo is cloned to `/workspace/<project-slug>` on **one shared work branch**,
and the agent starts in `/workspace`. **The clone runs after the instance is ready**: expect roughly 5 s
per repo, during which the session stays `pending` — keep polling `get_session`, do not resend the
prompt. If any repo cannot be cloned, the launch fails and the session never starts. Only a sandbox-role environment is accepted, and only workspace-level sandbox
profiles and secrets apply (no project's own secrets are merged in). The response's `project_uuid`
is the workspace's platform-owned host project: use it to resume the session or address it over A2A.
When the work is independent per repo, prefer one `launch` per project instead.

### Who a run acts as

A run **you** start through these tools — `launch`, `create_session`, `run_workflow`,
`start_playbook_run` — acts as **you**, the owner of the access token: your permissions, and the
coding-agent credential that resolves for you.

A run an **automation** starts is different, and nobody is watching it start:

- It acts as the **person who caused it** — whoever typed a comment command, @mentioned the app in
  Slack or used `/smith`, or the pull request's author — when that person's provider account is
  linked to a PlatformSmith user allowed to start the target.
- Otherwise it acts as the **workspace's service principal**, which needs a **shared**
  coding-agent credential. Schedules, webhooks, Slack alerts, pushes and `run_automation_now`
  always act as the service principal.

So the credential pre-flight above answers for *you*; it does not tell you whether an
automation's run will have a credential. `list_automation_runs` shows who each automation run
acted as (`identity`, `acted_as`) and, when it fell back to the service principal, why
(`identity_note`). See `automations.md`.

### A run that fails at once

`start_playbook_run` answers 201 with `status: "failed"` and a `failure_reason` when the playbook's agent is
unbound, archived or missing — no session starts. `failed` is terminal and `failure_reason` is returned on
every read of the run. Report the reason and the fix (bind an agent to the playbook, or reinstall it from
the Library); do not poll it.

A playbook that has been removed (see below) cannot be started: `start_playbook_run` is refused with
**409 `playbook_archived`**, or answers **404** — treat both as "this playbook is gone" and reinstall it or
pick another.

### Removing a playbook

`delete_playbook` removes (archives) a playbook — ask the person first. It is refused with **409 `active_runs`** while any of its
runs is still active, and `details.runs` names them. Show the person those runs, then either wait for
them or end them with `cancel_playbook_run` (below) and delete again. Runs already started from a copy of
the playbook are separate and keep going; a copy whose original was removed shows `source_archived`, and
copies of a removed original can be edited again.

### Cancelling a run

`cancel_playbook_run` stops one run (ask first). The answer says what happened to the sandbox:

- `runtime_stopped: true` — the run had the sandbox to itself (`runtime_exclusive: true`), so it was stopped
  too.
- `runtime_stopped: false` — the sandbox is **shared** with other work and was left running on purpose.
  Cancelling does not free it. If the person wants it released, ask, then call `stop_runtime` (every
  session on that sandbox stops).
- `runtime_stopped: false` with `runtime_stop_error` set — the run had the sandbox to itself but stopping it
  failed (`forbidden`, `not_found` or `upstream_error`). Report the code; do not retry blindly.
- A run that had already finished answers `transitioned: false` and nothing is stopped.

## 2. Follow the async part

```
launch → task_uuid → get_task (poll) → get_task_responses (what it produced)
```

**There is no blocking wait tool.** `GET /tasks/{id}/wait` exists in ps-api but has no working
implementation downstream, so it is deliberately not exposed. Poll.

⚠️ A runtime is ready on the **instance**, not the parent runtime record — use `get_launch` /
`list_launch_attempts` and `list_launches`.

## 3. Drive the session

- `send_session_input` — feed it a prompt or command.
- `get_session` — its state. **This is also the completion probe.**
  A session row can carry `harness_status: "unregistered"` (its coding agent is no longer in the catalog;
  `null` on shell sessions). It still lists and reads, with no cancel; events, input and stop stay refused
  `422 harness_not_registered`, so name the harness and do not retry.
- `stop_session` — ends the session's **agent**; graceful by default, pass `force=true` only after a
  graceful stop has failed. ⚠️ It **does NOT release the sandbox**: the session stays `state=started`
  and the sandbox keeps running.
- `stop_runtime` — releases the sandbox. Pass the session's `runtime_instance_uuid` (from
  `get_session`), **not** a `runtime_uuid`. Every session on that sandbox stops and reaches
  `state=closed`.

## 4. Follow events — the poll loop

`get_session_events` is a **cursor poll**, and its response shape surprises people:

1. Call it with **no cursor**. You get back a **RAW JSON ARRAY**, oldest → newest.
2. Take the **last element's `event_uuid`** and call again with `after=<that uuid>`.
3. Repeat until you get a short or empty page.

**There is NO `next_cursor` and NO done flag in the payload.** Because it is a raw array (not an
object), it also arrives as text only — there is no structured content for this one call, by design:
wrapping it in an envelope would contradict the documented contract.

**Detect completion out of band**: poll `get_session` until `state=closed` (then `closed_at` and
`exit_code` are populated). `state=closed` arrives only when the session's sandbox stops — never
after a graceful `stop_session` alone.

Cursor errors: a malformed uuid → **400**; an unknown or aged-out uuid → **410 Gone**, meaning start
the poll again from the beginning.

## 5. Read the results

- `list_session_artifacts` (optionally `kind=`), then `get_artifact` with the
  `artifact_version_uuid`. Content is **inline UTF-8 text** — not a download link, not binary.
- **`{"artifacts":[]}` is a normal state**, meaning nothing has been collected yet. It is not an
  error and not a reason to retry the run.
- Durable results that outlive a session live at project/workspace scope:
  `list_scoped_artifacts` / `get_scoped_artifact`.
- Artifacts are also addressable as **MCP resources**, if your harness prefers to attach content
  rather than inline it:

  | Resource URI | Ids from |
  |---|---|
  | `psmcp://sessions/{session_uuid}/artifacts/{artifact_version_uuid}` | `list_session_artifacts` |
  | `psmcp://projects/{project_uuid}/artifacts/{artifact_version_uuid}` | `list_scoped_artifacts` (scope=project) |
  | `psmcp://workspaces/{workspace_uuid}/artifacts/{artifact_version_uuid}` | `list_scoped_artifacts` (scope=workspace) |

  ⚠️ **Your client's resource LISTING will be empty**, and that is not a fault. These are published
  as URI *templates* (`resources/templates/list`), not as an enumerable set (`resources/list`) —
  the readable set is per-tenant and per-caller, so there is nothing tenant-independent to list.
  Reading a concrete URI works normally. If your client only reads `resources/list` it will tell you
  there are no resources; construct the URI from the table above instead.
- An agent's own coding attempts on a project: `list_platformsmith_attempts`, then
  `get_attempt_files` or `get_latest_attempt_files` for "what did the last run change?". Once
  you've opened a PR from an attempt, record it with `set_platformsmith_attempt_pr_url` — the
  write side of the "PR links" `list_platformsmith_attempts` already reads back, and the way to
  close the loop on your own output without a human doing it for you.

### Deliver context at launch

Give the agent published artifacts as files before it starts. `launch` and `create_session` accept
an optional `context_artifacts` list (up to 50 entries). Each entry names one scope and either a
name prefix or one exact artifact version:

```json
{"context_artifacts": [
  {"scope": "workspace", "name_prefix": "playbook-"},
  {"scope": "project", "artifact_version_uuid": "<artifact_version_uuid>"}
]}
```

- **Where the files land**: under `.platform-smith/context/` in the sandbox, with an `INDEX.md` that
  lists each file, its size in bytes and an `origin` of `launch`, `definition` or `stage` (a launch made by a workflow stage).
- **When it applies**: sandbox sessions only (for `launch`, `kind=sandbox`; `create_session` has no
  `kind`), and not on a resume or restart or a `kind=service` launch.
- **Limits**: at most 200 files and 4 MiB in total, counting defaults too.
- **Only published versions** are delivered. `INDEX.md` notes any that were skipped.
- **The agent definition's default context arrives as well.** Set it with `create_agent_definition`
  or `update_agent_definition` (the field is `context_artifacts`, same entry shape; `get_agent_definition`
  reads it back; `update_agent_definition` is a full replace, so include it in the body to keep it). Organization-level
  definitions accept `name_prefix` entries only; `artifact_version_uuid` pins are accepted only on
  workspace- or project-level definitions you own (system-provided and Library-copy definitions refuse pins with `context_artifact_invalid`). Pass `skip_definition_context: true` on the launch
  to turn the defaults off for that launch; this is also the way out when a stale default makes the launch
  fail with `context_artifact_not_found`. When a launch entry and a default name the same file, the
  launch entry wins. Copying a definition into another workspace keeps prefixes and drops pins that
  do not resolve there (`context_pins_dropped` in the response).
- **Refusals are HTTP 422.** Branch on the machine-readable code (the last path segment of the
  response's `type`), not on the status: `context_artifact_invalid`, `context_artifact_not_found`
  (one answer for missing or not visible) and `context_budget_exceeded`.

To find what exists first, use `list_workspace_artifact_rollup` or `list_scoped_artifacts`; both take
`archived` (`false` by default, `true` for archived only, `include` for both).

## 6. The in-pod tool surface (a SPAWNED session's own MCP tools, not yours)

Everything above is what **you** call from outside. A session you spawn (`session-prompt`,
`create_session`, `launch-playbook`'s workers) is itself granted a **separate** MCP tool surface
inside its own pod, used by the agent running there:

| In-pod tool | Purpose |
|---|---|
| `ps_artifact_save` | Persist an artifact (`name`, `content`, `kind`, `scope`, optional `content_type`). `scope` is `session`, `project` or `workspace`; `kind` is `result` for a session's own output, `dockerfile` being reserved for the platform-written PlatformSmith Dockerfile. Saving the same (`scope`, `name`) again appends a new version. |
| `ps_artifact_list` | List artifacts the pod can read, at one `scope` (`session` \| `project` \| `workspace`), optionally narrowed by `kind`. Metadata only — pass an `artifact_version_uuid` to `ps_artifact_get` for a body. |
| `ps_artifact_list` / `ps_artifact_get` **scope rule** | `scope` names a **tier, not a target**. There is no `project_uuid` or `workspace_uuid` argument: the platform resolves the scope from the runtime the pod is in, so a session cannot read a sibling project's artifacts. |
| `ps_artifact_get` | Read one artifact's content by `artifact_version_uuid` at the same `scope` you listed it from. Over **1 MiB it is REFUSED, not truncated** — the error names the size, and you never receive a partial body you might mistake for the whole. Unknown, another tenant's, and out-of-scope all return the same not-found. |
| `ps_work_item_attach_artifact` | Attach an already-saved artifact to a work item (`artifact_uuid`, `role`). |
| `ps_work_item_get_artifact` | Read back the content of an artifact attached to **your session's own work item** — including one an EARLIER session attached. Returns the current version's body. Read-only. Over the in-pod size limit it is refused with the size, not truncated. |
| `ps_work_item_refresh` | Re-read the attributed work item's current status mid-session. Read-only. |
| `ps_work_item_comment` | Annotate the item's activity rail. |
| `ps_tracker_get_ticket` / `ps_tracker_get_attachment` | Read the connected tracker ticket (and one attachment) the item was captured from. Read-only. |
| `ps_tracker_comment_ticket` | Post a comment on that ticket. Only `body`; the target is resolved from the session's work item. |
| `ps_tracker_set_status` | PROPOSE moving that ticket to another status. Gateway-governed and ask-first by default: a person approves the move before the tracker changes. The target is resolved from the session's work item. |
| `ps_workflow_signal` | Signal a parked `await-signal` correlation (e.g. a playbook run's completion). |
| `ps_a2a_send` | Send an A2A message from inside the pod. |

**In-pod names all start with `ps_`, and none of them collide with a tool in your own list.** Every
in-pod tool follows `ps_<area>_<verb>[_<object>]`, which is what lets you tell the two registries
apart by name alone. So when you want to read an artifact, the name tells you which side you are on:
from **outside** a pod it is this server's `get_artifact` (§ the session-artifact tools above), which
takes a `session_uuid` you name; the pod's own read is `ps_artifact_get`, which takes no session and
resolves its scope from the runtime it is running in.

**Starting work when no ticket exists.** PlatformSmith does not mint work items itself: the tracker owns the ticket and the work item follows it. From outside a pod, `create_tracker_ticket` creates a NEW ticket (`provider` jira | linear | github, a `container_ref` that is already bound to the workspace, a `title`, optional `description`, and `issue_type` for Jira only) and answers 201 `{ref, url, work_item_uuid}`; `work_item_uuid` may be null until the tracker event is captured. The title and description are the customer's own text and are posted to a third-party tracker, so create a ticket only when the person asked for one, never to publish your findings (use `add_tracker_comment` for that). An unbound or paused container answers 409 `tracker_container_not_bound`; there is a limit of 30 creates an hour per workspace (429). To work on the new item, pass its `work_item_uuid` to `launch-playbook` or `session-prompt`, or repair an already-running session with `attribute_session_to_work_item`. To propose a status move from inside the pod use `ps_tracker_set_status`, which a person approves by default.

The orchestrator no longer grants in-pod tools that create, decompose, claim, re-state or link work
items, so a session cannot reshape the work it runs under; those moves are made in the tracker or the
UI. The remaining `ps_work_item_*` tools need session attribution to work at all: a session has no
work item to act against unless one was wired in (`session-prompt` accepts an optional
`work_item_uuid`, mirroring `launch-playbook`'s field of the same name), and otherwise they refuse with
"this session is not attributed to a work item." A session can act only on its own work item: where an in-pod tool accepts an item id, any id other than the session's own item returns not-found.

**If a session is already running unattributed, fix it from outside with
`attribute_session_to_work_item`** — the control-plane tool that records an existing session as an
attempt on an item. That is the supported repair for the common case where the work turned out to
matter only after it started, and it is idempotent for the same item. It is a *control-plane* call
(you name the session), so it is not available to the pod itself: the in-pod tools still read
attribution rather than setting it, which is what keeps a pod unable to reassign its own work.

**Prefer the runtime-less `save-artifact` workflow node over an in-pod `ps_artifact_save` call** when
the only reason for the session is to publish text (e.g. summarizing several upstream nodes'
output) — it needs no coding-agent session at all, and in a fan-out the node that produces the
deliverable runs last, on whatever harness quota the parallel branches left behind. A session that
exists only to call `ps_artifact_save` is exactly the one most exposed to that risk.

## 7. Dockerfile generations — the deliverable is a pull request

A Dockerfile generation turns a project's repository into a validated PlatformSmith Dockerfile: it writes
`.platform-smith/Dockerfile.platformsmith`, builds it, checks that the image starts with the
PlatformSmith runtime, and raises a **pull request** carrying the Dockerfile. **Nothing is pushed to
a container registry** — the image exists only to prove the Dockerfile, and the pull request is what
you hand back to a person. Building, pushing and deploying the real image is the customer's own CI.

- `list_dockerfile_generations` — a project's generations, newest first, each with its verdict. Pass `limit` to
  cap the page and the response's `next_before` back as `before` for older generations; no `next_before`
  means there are none.
- `get_dockerfile_generation` — one generation: the **verdict** (`state`, `summary`, and the `stage` it concerns),
  the **stages** in order (builder → source → dockerfile → image → container_start → pr) with status,
  timing, severity and error, the **image** that was built (tag, digest, size, base images), and the
  pull-request link on the `pr` stage.
- `cancel_dockerfile_generation` — stops a running Dockerfile generation; the verdict becomes `cancelled`. It
  answers **409** once the generation has a verdict, and while its pull request is being raised (the
  Dockerfile is already validated by then — let it finish).

Reading the verdict:

| `state` | Means |
|---|---|
| `succeeded` | The Dockerfile built, the container started with the PlatformSmith runtime, **and** the pull request was raised. |
| `partial` | Validated, but the pull request was not raised or failed — the summary says why. The Dockerfile is good; the hand-off is what is missing. |
| `failed` | A stage failed; `stage` names it and that stage's `error` says how. |
| `cancelled` | Stopped with `cancel_dockerfile_generation`. Start a new generation to try again. |
| `running` | Still in progress — poll `get_dockerfile_generation` again. |

A passed container start proves the image **starts with the PlatformSmith runtime**. It does not
prove the application inside it works. Stage logs (the clone and build output) are the customer's
content and are not available over MCP; read them in the web UI.

## 8. The build console — every service of a workspace

A **build** is a Dockerfile generation (§7) of one service. The build console reads and queues them
for the whole workspace. Builds run **one at a time per workspace, in the order queued**.

- `list_workspace_builds` — every service with its `latest` build (verdict `state`, `summary`, the
  `stage` a failure stopped at), its pull request, whether it is out of date, and its place in the
  queue; plus the current `batch` (`running` | `queued` | `settled` | `cancelled`). A waiting service's
  `queue` is `{state, position, place}`; the build running now is `{running, 0, 0}`. Tell a person
  "3rd in line" from `place`.
- `get_service_build_history` — one service's builds, newest first. `limit` 1–25 (default 10); pass the
  answer's `next_before` back as `before` for older ones.
- `run_workspace_builds` (workspace admin) — queue builds. The body is **exactly one** of
  `{"project_ids": [...]}` (1–200 services) or `{"all": true}`; both, neither or anything else is 400.
  If any listed service is not in this workspace, the whole request is 404 and nothing is queued. A
  service already waiting or building comes back under `already_queued` and is not queued twice.
- `rerun_failed_workspace_builds` (workspace admin) — queue again only the services whose latest build failed.
- `cancel_workspace_builds` (workspace admin) — removes the waiting builds and stops the running one.
  Finished builds are not changed.

Read the verdict exactly as in §7. Build output (clone and build logs) is your content and is read in
the web UI, not over MCP.

## 9. Ops repo setup — one pull request with the deployment files

The **ops repo** is one private repository per workspace where PlatformSmith puts the deployment
files it generates (`profile.yaml`, `chart/`, `deploy.sh`, `smoke.sh`, each marked
`GENERATED by PlatformSmith`). The platform recognises it by the marker file `.platformsmith/ops.yaml`
naming the workspace.

1. **Start** — `start_ops_repo_setup` (workspace admin) with `{"dockerfile_location": "app"}` (each
   service's Dockerfile stays in its own repository) or `"ops"` (Dockerfiles live in the ops repo under
   `services/<service>/`). Before setup was ever started, `get_ops_repo_setup` answers 404 `not_found`.
2. **Follow** — `get_ops_repo_setup` (read-only; any workspace member may read it, and it never
   creates, writes or queues anything). Show `message` to the person as it is. The `state` moves:
   `checking` → `ready` (or `waiting_for_repo`, or `name_taken`) → `running_builds` → `rendering` → `pr_open`.
   - `waiting_for_repo`: the PlatformSmith GitHub App may not create repositories in your GitHub
     organization, so **a person** creates an **empty private** repository with the exact name in
     `message` and adds it to the GitHub App. You cannot do this step; tell them and wait. Then a
     workspace admin checks again with `recheck_ops_repo_setup` (it looks at most every 10 seconds). The
     empty repository is adopted: the platform commits the marker as its first file.
   - `name_taken`: a repository with that name holds other files and no marker for this workspace. The
     person renames it, or adds the marker if it really is this workspace's ops repo, then checks again.
3. **Builds and render happen on their own.** From `ready` the platform queues a build of every service
   (`running_builds`, watch it in the build console, §8); when that batch settles it generates the files
   (`rendering`) and opens **one** pull request (`pr_open`, `render_pr`). A person reviews and merges it.
4. **Re-render** — `render_ops_repo` (workspace admin) generates the files again and updates the same
   pull request. It runs from `ready`, `pr_open` or a `failed` setup with reason `render_failed`; while
   builds or rendering run (or before `ready`) it is 409 `ops_repo_not_ready` — wait, then try again.
5. **Next** — at `pr_open`, `next` names the `environment_source` setting and `link` is the app page
   where a person chooses it. Setup **never switches it**; the team chooses when it is ready.

A `failed` setup carries a `reason`:

- `scm_unavailable`: GitHub could not be reached. A person checks the GitHub connection.
- `create_failed`: the repository could not be created. Wait a moment.
- `permission_denied`: the GitHub App cannot use the repository. A person grants it access, or creates
  the repository.
- `repo_not_private`: the repository is public, a fork or archived, so PlatformSmith never uses it as
  the ops repo. A person makes it a private repository that is not a fork and not archived.
- `render_failed`: the files could not be generated or the pull request could not be opened.

Check again (`recheck_ops_repo_setup`) retries every failed reason except `render_failed`, whose retry
is `render_ops_repo`. Checking again is a workspace admin's act: it can create the repository, write
the marker and queue every build, so a member who is not an admin gets 403. A member reads
`get_ops_repo_setup` and asks an admin to check again.
