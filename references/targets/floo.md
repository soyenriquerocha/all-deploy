# Target: Floo

Best for agent-built internal tools and full-stack web apps that need more than
static hosting: managed Postgres, sign-in for people and agents, scheduled
jobs, file storage, secrets, and logs in one place. Floo is managed through
its remote MCP server, so the agent running this skill is also the deploy
client. There is no target CLI to install or wrap (Hard Rules 4 and 5 still
apply: the user approves the sign-in, and every step below is a named MCP
tool the user can read before it runs).

> **Preview means dev here.** A Floo deploy lands on the app's dev
> environment first; production only changes when a release is promoted.
> That maps directly onto this skill's preview, health-check, prod gate:
> never call `promote_app` before the dev URL returns 2xx/3xx.

## Phase 3.5 - prerequisites

Connect the remote MCP server (Streamable HTTP) in the agent's MCP config:

```json
{
  "mcpServers": {
    "floo": {
      "url": "https://api.getfloo.com/mcp"
    }
  }
}
```

Then have the user approve the OAuth sign-in when the client prompts
(`/mcp` in Claude Code, pick `floo`). Do not authenticate on their behalf.

For CI or a headless agent, use an API key instead of OAuth: create one
under **API keys** at `https://app.getfloo.com/settings`, keep it in the
environment as `FLOO_KEY`, and send it as a bearer header:

```json
{
  "mcpServers": {
    "floo": {
      "url": "https://api.getfloo.com/mcp",
      "headers": { "Authorization": "Bearer ${FLOO_KEY}" }
    }
  }
}
```

Verify the connection with a read-only call before deploying anything:
`list_orgs`, then `list_apps` for the chosen org. If either fails with an
auth error, stop and hand the sign-in back to the user.

Floo offers a 7-day free trial. Check current terms at
`https://getfloo.com/pricing` before quoting cost in Phase 5.

## Link to existing app vs create new

Reuse before creating: `list_apps` shows what already exists in the org, and
`get_app_status` says whether a commit is live on dev and, if not, why.
Creating a second app for a project that already has one splits its env
vars, database, and domain, so require an explicit "start fresh" first.

Every deploy starts the same way, new app or existing:

1. Call `plan_deploy`. It decides where the app's code lives (the user's
   GitHub repository, or hosted by Floo) and names the next tool to call in
   `next[0].mcp`. It creates nothing, so it is safe to run while presenting
   the plan.
2. Follow that next call: `create_app` for a new app (a Floo-hosted app's
   first deploy starts at once), or a push to the linked branch for an app
   that deploys from GitHub (`set_app_source` points an existing app at a
   repository; `begin_github_setup` / `poll_github_setup` install Floo's
   GitHub App on the account that owns it).

For Floo-hosted code, `list_files` / `read_file` / `write_files` read and
change the app with no git; each `write_files` call is one commit that
deploys to dev. On a GitHub-sourced app those tools return
`409 SOURCE_IS_GITHUB` with the repository and branch to push to instead.

## Add a database (if needed)

The audit flags DB deps in Phase 1. Floo apps get managed Postgres, plus
auth, scheduled jobs, and storage, through the same MCP server: use
`search_api` to find the `/v1` operation, `read_api` for reads, and
`write_api` for the provisioning call. Provision before the preview deploy
so the health check exercises the real data path, and confirm the app can
reach it (the connection string arrives as an env var, never in code).

## Phase 4 - env delivery

Source of truth is the user's local `.env` (never committed). Push each
required key with `set_env_var`, then `restart_app` to apply:

```text
set_env_var   one call per key, value taken from the local .env
restart_app   applies the new values to the running app
```

Never print values back in the summary; confirm keys only. Secrets belong
here, not in the repository and not in a `write_files` payload.

## Phase 4 - preview deploy

The preview is the dev environment. Trigger it the way `plan_deploy`
directed (a push, a `write_files` commit, or `create_deploy`), then wait on
it with `get_deploy`: pass `wait` and call again until the deploy is `live`
or `failed` (each call waits up to 25 seconds). `list_deploys` shows the
history if a deploy seems stuck, and `get_app_status` explains a commit
that is not live on dev.

### Extract the preview URL

`get_app_status` and the completed `get_deploy` result carry the app's dev
URL. Capture it as `PREVIEW_URL` for Phase 4.5; do not guess a hostname
pattern.

If the app has no HTTP surface (a scheduled job only), skip Phase 4.5 and
check `get_logs` for a clean start instead.

## Phase 4.5 - health check (HTTP services)

```bash
curl -sSL -o /dev/null -w "%{http_code}" "$PREVIEW_URL"
```

2xx/3xx means promote. Failure means `get_logs` for the runtime output, fix,
redeploy to dev, and probe again. Production stays untouched throughout.

## Phase 5 - prod promotion

Promotion is a separate, explicit step, which is what makes the preview
gate real on this target:

```text
list_releases   confirm which release the green dev deploy produced
promote_app     promote that release to production (marked destructive)
```

Present the one-screen summary first (dev URL, release, cost implication),
get the user's confirmation, then promote. Dev deploys do not change
production; only this call does.

## Phase 6 - post-deploy

```bash
curl -sSL -o /dev/null -w "%{http_code}" "$PROD_URL"
```

Confirm env keys landed (keys only, never values) and hand over:

- **Rollback:** `rollback_deploy` returns production to a prior deploy
  (marked destructive, so confirm with the user first). `list_releases`
  shows what there is to roll back to.
- **Logs:** `get_logs` for runtime output.
- **Spend:** `get_spend_cap` and `get_paygo_balance` for the cap and
  remaining credit.

## Common pitfalls

- **Promoting an unprobed dev deploy.** `promote_app` is one call; the
  health check is the only thing standing between a broken build and
  production. Keep the gate.
- **Editing GitHub-sourced code with the file tools.** They return
  `409 SOURCE_IS_GITHUB`; push to the named repository and branch instead.
- **Env vars set but not applied.** `set_env_var` needs `restart_app`
  before the running app sees the new values.
- **Duplicate apps.** Always `list_apps` first; a fresh app does not
  inherit the old one's database, secrets, or domain.
- **Leaking the API key.** `FLOO_KEY` lives in the environment or the MCP
  config's header interpolation, never committed. OAuth is preferred
  interactively because there is no key to copy; revoke a client's key
  under **API keys** in settings to disconnect it.
- **Assuming a CLI exists.** This target is MCP-first by design; if the
  agent has no MCP client, pick another target rather than scripting
  around the API.

Full tool reference: `https://getfloo.com/docs/guides/mcp`.
