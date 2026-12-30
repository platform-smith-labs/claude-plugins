# Set up a dev environment: which tool does which step

Read `dev-environment.md` first. It says what to do, what to ask and when a step is done. This file only says
which tool does it here. Every call acts with the rights of the person whose token you use. Steps 2, 4 and 6
need a workspace admin.

**Setting up an app in a sandbox instead?** That is `sandbox-setup.md`, with these tools:

| Step there | Tool |
|---|---|
| The project and its repository | `create_project`, `set_project_git_link` |
| A test key: make the secret, the person types the value at the link | `create_secret`, `request_secret_value` |
| The sandbox profile (scope `project`, `timeout_seconds` 900, `on_failure` `continue`) | `create_sandbox_profile`, `add_sandbox_profile_secret_ref`, `set_sandbox_profile_default` |
| A new sandbox on the pushed branch: `kind` `sandbox`, `project_uuid`, `sandbox_profile_uuid`, `branch`, `work_directly_on_branch` true, and the check of step 6 as `initial_prompt` | `launch`, then `get_launch` until it is ready |
| The answer of the agent in that sandbox: this is the proof, `ready` alone is not | `get_session_events` |
| Stop it afterwards | `stop_runtime` |

## Never touch the signing secret

**The person types the webhook's signing secret in the app. No tool takes its value.** `create_secret` makes the
secret without a value and returns a link (`entry_url`): give the person the link, and they type the value there.
`request_secret_value` returns the link for a secret that exists. The person can also create it in the app
(workspace **Settings**, **Secrets**, **Create secret**). You only ever handle its **name**. Don't ask for the
value, don't generate it, don't read it from the receiver. Never ask for registration tokens, passwords or pull
credentials either.

## Before you start, and to continue later

| Do | Tool |
|---|---|
| Find the workspace and its projects | `list_workspaces`, `list_projects` |
| See which setup steps are done (the step is `dev_environment`) | `get_factory_setup` |
| Is a runner online, is one the default | `list_workspace_runners` |
| Make the runner where environments must run the default | `set_workspace_default_runner` |
| Git accounts and model connections of the workspace | `list_workspace_integrations` |
| Can builds find a registry and a builder | `get_build_readiness` |

Skip or restore a setup step only when the person asks: `skip_factory_setup_step`, `unskip_factory_setup_step`.

## Step 1: Services

- Repositories of a connected account: `list_integration_account_repos`.
- One project per service: `create_project`, then `set_project_git_link`. `get_project_git_link` shows the link.
- Several services in one repository: set each project's `service_path` with `update_project`. Leave
  `build_context_path` out: builds then start at the root of the repository.

Connecting a Git account and assigning it to the workspace are done in the app.

## Step 2: Build files

First read `get_build_readiness`. If `builder` is `can_create`, the workspace has no build environment yet and every
build would fail at once: create one with `create_runner_environment` (role `build`, the workspace's default runner),
and wait until `list_runner_environments` shows it ready. `admin_needed`: a workspace admin has to do it.

1. `run_workspace_builds` with the chosen projects. This replaces **Run selected** on the Builds page.
2. Follow them with `list_workspace_builds`; one service's past runs: `get_service_build_history`.
3. A failure's stage and message: `get_dockerfile_generation`. Stage logs are read in the app.
4. Give the person the pull request links. They review and merge. After a fix, queue again with
   `rerun_failed_workspace_builds`.

## Step 3: Charts or manifests

No tool: change them in the deploy repo and open a pull request. The person merges it. A private address the
services call is added by a company admin (`get_environment_egress` shows what an environment may reach).

## Step 4: The webhook

1. The person makes the signing secret, stores it for the receiver, types it in the app, and starts the receiver.
   See above. Wait until they say that the value is in the app.
2. `list_outbound_endpoints`: is there an enabled webhook already?
3. `create_outbound_endpoint` with the receiver's address, the secret's **name**, the three actions and the
   deadline in minutes. A name that does not exist is refused. This checks the name only: a secret without a
   value has a name too.
4. Change it with `update_outbound_endpoint`. What happened to each request: `list_outbound_deliveries`, and
   `redeliver_outbound_delivery` to send one again.

## Step 5: Test commands

No tool: run the commands and write them in the setup file.

## Step 6: The first deploy

| Do | Tool |
|---|---|
| Kept environment: create it (role `deployment`) | `create_runner_environment` |
| Kept environment: let agents and people reserve it | `set_environment_reservable` |
| See environments, their state and services | `list_runner_environments` |
| Reserve one (by its id, or by role `deployment`) | `reserve_environment` |
| Ask for the deploy, without refs | `deploy_to_environment` |
| Read the status, and each service's `connected` and version | `get_environment_deploy` |
| Release, then watch it reset or disappear | `release_environment`, `list_runner_environments` |

Reserving, deploying and releasing work only with a person's token. Where agents get environments (the
**Environment source**): with an organization admin's token, set it with `set_workspace_environment_source`;
otherwise the person does it in the app.

## When something does not connect or finish

| Need | Tool |
|---|---|
| An environment's setup failed | `repair_environment`; the person reads why in the app (it holds log text) |
| Who holds or waits for an environment | `list_environment_holders` |
| Missing registration Secret or old token | `reinstall_controller` (ask first: the old token stops working) |
| Reset failed (**Needs DevOps**) | `retry_environment_reset`, `mark_environment_clean` |
| Left behind by a destroyed environment | `list_environment_leftovers` |

The cluster itself (pods, events, the chart's values) is outside these tools: ask the person to look.

## Only a person can

Merge pull requests. Make the signing secret and type it in the app. Start and host the receiver. Connect accounts and
registries. Decide which services are shared, what agents may touch and how data is reset.
