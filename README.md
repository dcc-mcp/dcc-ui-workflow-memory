# DCC-MCP UI Workflow Memory

<p align="center">
  <img src="docs/assets/dcc-ui-workflow-memory.svg" alt="DCC-MCP · UI-WORKFLOW-MEMORY" width="600">
</p>

![Workflow showcase](docs/images/dcc-ui-workflow-memory-showcase.webp)

Structured workflow memory for DCC-MCP CUA and UI Control automation.

Use this skill to remember selector chains, workflow recipes, and verified
failures for core 0.20 `ui_control__*` tools backed by dcc-cua 0.4. It stores
local JSON by default and is meant to make repeated UI automation less
exploratory over time.

## Install and enable

The official `dccmcp` CLI (also available as the `dcc-mcp` compatibility name)
is the standard installation and enablement path. Obtain user consent before
downloading or installing a new binary. Install the public `dcc-mcp` Skill, or
download the official installer to a local file, inspect it, and then run it,
as described in the [official installation guide](https://github.com/dcc-mcp/dcc-mcp-core/blob/main/docs/guide/getting-started.md#installation):

```sh
npx --yes clawhub@0.23.1 install @loonghao/dcc-mcp
```

```sh
curl -fL https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-cli/main/scripts/install-cli.sh -o install-cli.sh
cat install-cli.sh
sh ./install-cli.sh
dccmcp --version
```

```powershell
Invoke-WebRequest https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-cli/main/scripts/install-cli.ps1 -OutFile .\install-cli.ps1
Get-Content -Raw .\install-cli.ps1
& .\install-cli.ps1
dccmcp --version
```

Windows users can use `winget install --id DccMcp.DccMcpCli --exact`; macOS
users can use `brew tap dcc-mcp/tap && brew install dccmcp`. See the
[CLI distribution](https://github.com/dcc-mcp/dcc-mcp-cli) for release assets
and platform details. Older installations may expose `dcc-mcp-cli` as a
backward-compatible alias; use the same arguments with whichever name is
available. Manual Python dependency installation is a development fallback,
not the primary onboarding route.

Install and enable this skill through the official CLI, then discover the
exact host instance and load the skill before invoking its tools:

```sh
dccmcp dcc-types
dccmcp list
dccmcp search --query "remember ui workflow" --dcc-type <host>
dccmcp marketplace add dcc-mcp/dcc-ui-workflow-memory
dccmcp marketplace install dcc-ui-workflow-memory --reload
dccmcp load-skill ui-workflow-memory --dcc-type <host>
dccmcp describe <tool-slug>
dccmcp call <tool-slug> --json '{"dcc":"<host>"}'
dccmcp mcp initialize --url http://127.0.0.1:9765/mcp
```

Use the endpoint reported by `dccmcp list` for the exact host instance. Do not
construct a tool slug from this document; use the slug returned by search or
the loaded skill manifest. Keep an official build current with
`dccmcp update check` and `dccmcp update apply`. Updating the CLI does not
update a running `dcc-mcp-server`; update that server in its own environment.

## Agent workflow

AI agents should use installed package skills through the shared gateway. IDE
users may continue to use the MCP endpoint. Record current
`ui_control__snapshot`, `ui_control__find`, and single-step `ui_control__act`
outcomes produced by dcc-cua 0.4; do not store or replay removed `app_ui__*`
calls. Memory is advisory: verify the final UI result after every replay.
After a task, query `dccmcp stats --range 24h --session-id <task-id>` and pass
only bounded evidence to the `review_skill_improvement` prompt from
`dcc-mcp-skills-creator`.

## Tools

- `remember_ui_workflow`
- `find_ui_workflows`
- `record_ui_workflow_failure`

Set `DCC_MCP_UI_WORKFLOW_MEMORY` to override the default store path.
