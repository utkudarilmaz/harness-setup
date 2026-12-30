# MCP Servers

The repo does not install or sync MCP servers. Add the ones you want on each
machine by hand. The steps for each server are for Claude Code. The
[omp](#omp) section covers the same servers.

In Claude Code, use `claude mcp add`. It stores user-scoped servers in
`.claude.json`:

- Default home: `~/.claude.json`
- Custom home (`CLAUDE_CONFIG_DIR`, for example `~/.claude-personal`):
  `<home>/.claude.json`

To add a server to a custom home, set `CLAUDE_CONFIG_DIR` on the command, for
example `CLAUDE_CONFIG_DIR=~/.claude-personal claude mcp add ...`.

These are the servers in use. Go through the list on a new machine. This repo is
public: keep private addresses and tokens out of it.

| Server | Runs with | Needs |
|--------|-----------|-------|
| `terraform` | `docker run -i --rm hashicorp/terraform-mcp-server` | Docker, `TFE_TOKEN` |
| `stripe` | remote HTTP, `https://mcp.stripe.com` | a Stripe account, signs in with OAuth |
| `grafana` | `mcp-grafana` | `GRAFANA_URL`, a service account token |
| `datadog` | remote HTTP, `https://mcp.datadoghq.com/v1/mcp` | a Datadog account, signs in with OAuth |
| `linear` | remote HTTP, `https://mcp.linear.app/mcp` | a Linear account, signs in with OAuth |
| `victorialogs` | `tsh mcp connect`, or `mcp-victorialogs` | a Teleport login, or `VL_INSTANCE_ENTRYPOINT` |
| `victoriametrics` | `tsh mcp connect` | a Teleport login |
| `terrakube` | `node`, npm package `@terrakube/mcp-server` | `TERRAKUBE_API_URL`, `TERRAKUBE_PAT_TOKEN` |
| `github` | remote HTTP, `https://api.githubcopilot.com/mcp` | a GitHub token in the `Authorization` header |

The `bellek` and `context7` plugins bring their own servers, so do not add
those by hand.

## terraform

HashiCorp's `terraform-mcp-server`, run in Docker. It reads runs and logs from
HCP Terraform or Terraform Enterprise (`list_runs`, `get_run_details`,
`get_plan_logs`, `get_plan_json_output`, `get_apply_logs`, workspace tools) and
searches the public Terraform registry docs.

### Setup

1. Install Docker and start it. On macOS: `brew install --cask docker`. On
   Linux, use your distribution's Docker Engine package.
2. Pull the image:
   ```bash
   docker pull hashicorp/terraform-mcp-server
   ```
3. Add the server for your user:
   ```bash
   claude mcp add --scope user terraform -- \
     docker run -i --rm -e TFE_TOKEN -e TFE_ADDRESS hashicorp/terraform-mcp-server
   ```
   Keep `-e TFE_TOKEN` without a value. `-e TFE_TOKEN=<token>` would store the
   token in plain text in `.claude.json`.
4. Put the token in a file only you can read, then load it from your shell
   profile. Shell profiles are often readable by others or kept in a dotfiles
   repo, so do not write the token there:
   ```bash
   mkdir -p ~/.config/terraform-mcp
   (umask 077; printf 'TFE_TOKEN: '; stty -echo; read -r t; stty echo; echo
    printf "export TFE_TOKEN='%s'\n" "$t" > ~/.config/terraform-mcp/env)
   chmod 600 ~/.config/terraform-mcp/env
   ```
   Add `[ -f ~/.config/terraform-mcp/env ] && . ~/.config/terraform-mcp/env` to
   your shell profile. Export `TFE_ADDRESS` there too if you need it. Then start
   a new Claude Code session.
5. Run `/mcp` and check that `terraform` is connected.

To remove it: `claude mcp remove terraform --scope user`.

### Environment

`docker run -e NAME` with no value copies the variable from the environment of
the process that starts Claude Code, so export both before you launch it.

| Variable | Required | Default |
|----------|----------|---------|
| `TFE_TOKEN` | yes | none |
| `TFE_ADDRESS` | no | `https://app.terraform.io` |

`TFE_TOKEN` is an HCP Terraform or Terraform Enterprise API token. Set
`TFE_ADDRESS` to your own host when you run Terraform Enterprise.

### Read only

`ENABLE_TF_OPERATIONS` is deliberately left unset, so the server cannot apply,
cancel, or delete anything.

### Checking the token

With a valid token the server registers 48 tools. Without one it still starts,
but registers only the 9 registry docs tools and none of the HCP Terraform
ones. Tool registration depends on an API ping at session start, so a missing
or invalid token silently drops the run and workspace tools. If you see 9
tools, fix `TFE_TOKEN` and restart Claude Code.

## stripe

Stripe's remote MCP server at `https://mcp.stripe.com`. It lets Claude read and
change objects in a Stripe account, such as customers, products, prices,
payment links, invoices, and refunds, and search the Stripe docs. It signs in
with OAuth, so no API key is stored on the machine.

There are two ways to add it. Pick one. With both, the server shows up twice.

### With the Stripe plugin

The `stripe` plugin ships this server together with Stripe skills such as
`stripe-best-practices` and `upgrade-stripe`. Two marketplaces carry it:

| Plugin ID | Install with |
|-----------|--------------|
| `stripe@anthropic-plugin-directory` | `stripe agent setup` |
| `stripe@claude-plugins-official` | `settings.overrides.json` |

Turn on only one of them. With both, the skills and the server load twice.

#### With `stripe agent setup`

This needs the [Stripe CLI](../guides/external-tools.md#stripe-cli).

1. Check what is installed. This changes nothing:
   ```bash
   stripe agent setup --status --client claude-code
   ```
2. Install the plugin:
   ```bash
   stripe agent setup --client claude-code
   ```
   It runs `claude plugin install stripe@anthropic-plugin-directory`. That
   marketplace is built into Claude Code, so there is nothing to add first.
   For a custom home, put `CLAUDE_CONFIG_DIR=<home>` in front of the command.

   Then run `claude plugin list` and check the ID. It can come out as
   `stripe@claude-plugins-official`, which the repo turns off. If it does,
   switch it:
   ```bash
   claude plugin uninstall stripe@claude-plugins-official
   claude plugin install stripe@anthropic-plugin-directory
   make update-claude
   ```
3. Start a new Claude Code session. Run `/mcp`, pick `plugin:stripe:stripe`, and
   choose Authenticate. Sign in to Stripe in the browser and pick the account.
4. Run `/mcp` again and check that the server is connected.

The repo `settings.json` does not set this plugin ID, so `make update-claude`
keeps it.

To remove it: `claude plugin uninstall stripe@anthropic-plugin-directory`.

#### With `settings.overrides.json`

The repo `settings.json` lists `stripe@claude-plugins-official` but turns it
off, so turning it on in `/plugin` gets undone by the next
`make update-claude`.

1. Turn it on in the home's `settings.overrides.json`:
   ```json
   {
     "enabledPlugins": {
       "stripe@claude-plugins-official": true
     }
   }
   ```
   See [Per-Machine Overrides](makefile.md#per-machine-overrides).
2. Run `make update-claude`, or `make update-claude TARGET_DIR=<home>` for a
   custom home.
3. Sign in from `/mcp` as in steps 3 and 4 above.

To remove it, set the value back to `false` in `settings.overrides.json` and
run `make update-claude`.

#### Telemetry

The plugin sends the name of each Stripe skill you use to Stripe. Set
`DISABLE_TELEMETRY=1` or `DO_NOT_TRACK=1` to stop it. At session start it also
checks for a newer Stripe CLI and may suggest installing it, but it never
installs anything.

### Server only

Add the server without the skills:

```bash
claude mcp add --scope user --transport http stripe https://mcp.stripe.com
```

Then run `/mcp`, pick `stripe`, and choose Authenticate.

To remove it: `claude mcp remove stripe --scope user`.

### Test mode first

The server can create, change, and refund live objects. Pick a sandbox or test
mode account when you sign in, and switch to a live account only when you need
it.

## grafana

1. Install [mcp-grafana](https://github.com/grafana/mcp-grafana). On macOS:
   `brew install mcp-grafana`.
2. Create a service account token in Grafana and export it as
   `GRAFANA_SERVICE_ACCOUNT_TOKEN`, in a private file as in
   [terraform](#terraform). Give the service account the Viewer role unless
   you need more.
3. Add the server:
   ```bash
   claude mcp add --scope user grafana -e GRAFANA_URL=https://<grafana host> -- mcp-grafana
   ```

## datadog and linear

The Datadog address is for the US1 site.
[Other sites](https://docs.datadoghq.com/mcp_server/setup.md) have their own.

```bash
claude mcp add --scope user --transport http datadog https://mcp.datadoghq.com/v1/mcp
claude mcp add --scope user --transport http linear https://mcp.linear.app/mcp
```

Then run `/mcp`, pick the server, and choose Authenticate.

## victorialogs and victoriametrics

Through Teleport, with no token to store. Install
[tsh](https://goteleport.com/docs/connect-your-client/teleport-clients/tsh/).
Sign in first, and again when the login expires. `tsh mcp ls` shows the server
names.

```bash
tsh login --proxy=<teleport host>
claude mcp add --scope user victorialogs -- tsh mcp connect victorialogs-mcp --auto-reconnect
claude mcp add --scope user victoriametrics -- tsh mcp connect victoriametrics-mcp --auto-reconnect
```

Without Teleport, install
[mcp-victorialogs](https://github.com/VictoriaMetrics/mcp-victorialogs) and
point it at the server. If VictoriaLogs is only reachable inside Kubernetes,
start a `kubectl port-forward` to it first.

```bash
claude mcp add --scope user victorialogs -e VL_INSTANCE_ENTRYPOINT=http://<victorialogs host>:9428 -- mcp-victorialogs
```

## terrakube

The server can create and edit workspaces, variables, modules and
organizations, so use a token with only the access you need.

1. Install it: `npm install -g @terrakube/mcp-server`.
2. Export a Terrakube personal access token as `TERRAKUBE_PAT_TOKEN`, in a
   private file as in [terraform](#terraform).
3. Add the server:
   ```bash
   claude mcp add --scope user terrakube -e TERRAKUBE_API_URL=https://<terrakube api host>/api/v1 -- \
     node "$(npm root -g)/@terrakube/mcp-server/dist/index.js"
   ```

## github

GitHub's [remote server](https://github.com/github/github-mcp-server). Use a
token with only the access you need, and export it as `GITHUB_TOKEN`, in a
private file as in [terraform](#terraform).

Keep the single quotes. They store the text `${GITHUB_TOKEN}` in
`.claude.json`, and Claude Code fills it in when it starts. Double quotes
would store the token itself in plain text:

```bash
claude mcp add --scope user --transport http github https://api.githubcopilot.com/mcp \
  --header 'Authorization: Bearer ${GITHUB_TOKEN}'
```

## omp

omp does not read `.claude.json`. Put your servers in
`~/.omp/agent/mcp.json`, or use `/mcp add` inside omp:

```json
{
  "mcpServers": {
    "terraform": {
      "type": "stdio",
      "command": "docker",
      "args": ["run", "-i", "--rm", "-e", "TFE_TOKEN", "-e", "TFE_ADDRESS", "hashicorp/terraform-mcp-server"]
    },
    "stripe": {
      "type": "http",
      "url": "https://mcp.stripe.com"
    },
    "grafana": {
      "type": "stdio",
      "command": "mcp-grafana",
      "env": {
        "GRAFANA_URL": "https://<grafana host>",
        "GRAFANA_SERVICE_ACCOUNT_TOKEN": "${GRAFANA_TOKEN}"
      }
    },
    "datadog": {
      "type": "http",
      "url": "https://mcp.datadoghq.com/v1/mcp"
    },
    "linear": {
      "type": "http",
      "url": "https://mcp.linear.app/mcp"
    },
    "victorialogs": {
      "type": "stdio",
      "command": "tsh",
      "args": ["mcp", "connect", "victorialogs-mcp", "--auto-reconnect"]
    },
    "victoriametrics": {
      "type": "stdio",
      "command": "tsh",
      "args": ["mcp", "connect", "victoriametrics-mcp", "--auto-reconnect"]
    },
    "terrakube": {
      "type": "stdio",
      "command": "node",
      "args": ["<npm root -g>/@terrakube/mcp-server/dist/index.js"],
      "env": {
        "TERRAKUBE_API_URL": "https://<terrakube api host>/api/v1",
        "TERRAKUBE_PAT_TOKEN": "${TERRAKUBE_PAT_TOKEN}"
      }
    },
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp",
      "headers": { "Authorization": "Bearer ${GITHUB_TOKEN}" }
    }
  }
}
```

- **terraform:** set up Docker and the token file as in [terraform](#terraform).
  omp must start from a shell that has `TFE_TOKEN`.
- **stripe:** run `/mcp reauth stripe` to sign in. To get the Stripe skills too,
  leave `stripe` out of `mcp.json` and install the plugin. Its server is named
  `stripe:stripe`, so sign in with `/mcp reauth stripe:stripe`:
  ```bash
  omp plugin marketplace add anthropics/claude-plugins-official
  omp plugin install stripe@claude-plugins-official
  ```
- **datadog and linear:** run `/mcp reauth datadog` and `/mcp reauth linear` to
  sign in.
- **victorialogs and victoriametrics:** run `tsh login` first, as in
  [victorialogs and victoriametrics](#victorialogs-and-victoriametrics). When
  the login expires, run it again, then `/mcp reconnect victorialogs` and
  `/mcp reconnect victoriametrics`.
- **grafana, terrakube and github:** put `GRAFANA_TOKEN`, `TERRAKUBE_PAT_TOKEN`
  and `GITHUB_TOKEN` in `~/.omp/agent/.env` and run `chmod 600` on it. The file
  holds them in plain text, so add them with an editor, not with `echo`, to
  keep them out of shell history. omp fills in the `${...}` values from there.

Run `/mcp list` to check the connections.
