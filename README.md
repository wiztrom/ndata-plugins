# nData plugins

Use a connected nData account to preview credit costs, extract structured data from individual public social posts and retrieve results. Try the [offline example](skills/ndata/assets/example.json) without an account.

Installing a skill teaches the agent the workflow. Connect the MCP tools separately, once per client. The plugins contain no credentials, install scripts or background services.

## Sign in with nData

[Hosted setup](https://ndata.io/agents) · [Supported versions](https://api.ndata.io/v1/capabilities) · [Manage connections](https://ndata.io/console/connections)

### Codex CLI

Merge this into `~/.codex/config.toml`. Set the top-level port once before any sections. It affects every OAuth MCP server in that profile. Use a separate profile if the port conflicts.

```toml
mcp_oauth_callback_port = 38422

[mcp_servers.ndata-hosted]
url = "https://api.ndata.io/mcp"
oauth = { client_id = "ndata-codex-cli" }
```

```sh
codex mcp login ndata-hosted --scopes extractions:read,extractions:write,usage:read
```

Check for `127.0.0.1:38422` in the browser. To add the workflow skill, clone this repository and run these commands in its root.

```sh
codex plugin marketplace add "$PWD"
codex plugin add ndata@ndata-plugins
```

### Claude Code

Run once in a trusted project. If the server is already configured, run only the login command.

```sh
claude mcp add-json ndata-hosted '{"type":"http","url":"https://api.ndata.io/mcp","oauth":{"clientId":"ndata-claude-code","callbackPort":38421,"scopes":"extractions:read extractions:write usage:read"}}'
claude mcp login ndata-hosted
```

Check for `localhost:38421` in the browser. To add the workflow skill, run these commands.

```sh
claude plugin marketplace add wiztrom/ndata-plugins
claude plugin install ndata@ndata-plugins
```

### Control spending

Sign in as the workspace owner and check the client, workspace, expiry and permissions. Expect extraction read/write and usage read. Start with a lifetime limit of **0 credits**. Keep callback URLs private. Start a new session and try this prompt.

> Check nData capabilities. Preview https://www.youtube.com/watch?v=NDataSample using ndata_preview. Report the initial credit hold and stop. Never submit the sample.

A preview does not fetch media or reserve credits. For real work, edit the lifetime limit in [Connections](https://ndata.io/console/connections) and specify a total ceiling for the job. Charges use your nData balance. Media measurement can increase the final cost above the initial estimate. Reconnecting an allowance preserves its history. Revoke it in Connections to disconnect.

## Other clients

These integrations use a separately configured MCP server or the [HTTP workflow](https://ndata.io/skills/ndata/SKILL.md). Native browser sign-in is currently qualified for the two CLIs above. Do not reuse their OAuth IDs in other applications.

| Client | Install or configure |
| --- | --- |
| Gemini CLI | Run `gemini extensions install https://github.com/wiztrom/ndata-plugins` and try `/ndata:check` with MCP configured. |
| Cursor and Grok Build | The repository includes a Cursor plugin manifest and a portable skill. Use the local MCP setup below. |
| OpenClaw and Hermes Agent | Install the [ndata skill folder](skills/ndata) in your agent's skills directory and connect your own scoped tools. |
| VS Code with GitHub Copilot, OpenCode, Claude Desktop and Cline | Use the local MCP command below in the client's MCP settings. VS Code uses the top-level key `servers`. |
| ChatGPT and Claude on the web | Require separate remote connector registrations. The local plugin instructions do not enable web access. |

### Local MCP setup

Use Node.js 22.6+ in a trusted directory. Install the pinned [nData MCP package](https://www.npmjs.com/package/@ndataio/mcp-server/v/0.1.1) before providing secrets.

```sh
npm install --save-exact @ndataio/mcp-server@0.1.1
node -p "require('node:fs').realpathSync('node_modules/@ndataio/mcp-server/dist/cli.js')"
```

Create a separate bounded extraction connection for the agent in [Connections](https://ndata.io/console/connections). Have a secret manager inject its one-time key as `NDATA_API_KEY` into the MCP process. Never paste the key into chat, source files, arguments or logs. If your host cannot forward a secret securely, stop here.

Replace the path below with the command output. Adapt the server entry to your client's schema. The zero limit keeps submissions disabled. Change it to an approved positive per-request maximum and restart only when ready.

```json
{
  "mcpServers": {
    "ndata": {
      "command": "node",
      "args": ["/absolute/path/to/node_modules/@ndataio/mcp-server/dist/cli.js", "--profile", "agent"],
      "env": {"NDATA_BASE_URL": "https://api.ndata.io", "NDATA_MAX_CREDITS": "0"}
    }
  }
}
```

For connection problems check the active server, allowed scopes, expiry and remaining allowance. [Contact nData](https://ndata.io/support) without including credentials, private sources or login links.
