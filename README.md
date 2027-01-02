# SimplyOut MCP server

Publish and host a website or small app from your AI chat, and choose who can open it.

[SimplyOut](https://simplyout.app) is a hosting service with a remote MCP server. Your assistant connects to it, sends the page or app you made together, and gives you a preview link. It goes live when you ask for it.

- **Endpoint:** `https://simplyout.app/mcp/v1` (Streamable HTTP)
- **Sign-in:** OAuth in your browser, no API key
- **Official MCP Registry:** `app.simplyout/simplyout`

## Connect

**Claude (web, desktop, mobile):** open [SimplyOut in the connector directory](https://claude.ai/directory/connectors/simplyout) and connect it.

**Claude Code:**

```sh
claude mcp add --transport http simplyout https://simplyout.app/mcp/v1
```

Then type `/mcp` in Claude Code and sign in.

**Codex:**

```sh
codex mcp add simplyout --url https://simplyout.app/mcp/v1
codex mcp login simplyout
```

**Kiro:**

[![Add to Kiro](https://kiro.dev/images/add-to-kiro.svg)](https://kiro.dev/launch/mcp/add?name=simplyout&config=%7B%22url%22%3A%22https%3A%2F%2Fsimplyout.app%2Fmcp%2Fv1%22%7D)

Or in Kiro CLI:

```sh
kiro-cli mcp add --name simplyout --url https://simplyout.app/mcp/v1 --scope global
```

Sign in at [simplyout.app](https://simplyout.app) first, because Kiro waits only one minute for the sign-in. Then type `/mcp auth simplyout` in Kiro CLI and allow the connection.

**Other clients:** see the [connection guide](https://simplyout.app/docs/connect).

## Try it

> Make a one-page site about pottery and publish it with SimplyOut.

You get a preview link that only you can open. When it looks right, tell the assistant to go live and send people the link.

## What the assistant can do

| You ask | Tools |
|---|---|
| Publish a chat artifact, files or a small Node.js app | `publish_chat_artifact`, `publish_artifact`, `publish_repo` |
| Change a published app | `update_artifact`, `upgrade_artifact` |
| Open the preview, go live, undo | `open_preview`, `go_live_artifact`, `undo_last_change` |
| Choose who can open the page | `get_gate_status`, `change_access` |
| See versions and logs | `list_app_revisions`, `get_logs` |

When an Owner or Admin asks to go live, the page goes live. SimplyOut first asks for a confirmation when it finds personal data or when a protected page would open to more people. Opening access and rolling back the live page always need one. An Owner or Admin can also turn on a confirmation before every go-live, under Team, Organization.

## This repository

The connection details, the registry record (`server.json`) and a plugin for Claude Code. The SimplyOut service itself is not open source.

Install the plugin in Claude Code:

```text
/plugin marketplace add simplyout/simplyout-mcp
/plugin install simplyout@simplyout
```

## Links

[Documentation](https://simplyout.app/docs) · [Pricing](https://simplyout.app/pricing) · [Security](https://simplyout.app/security) · [Privacy](https://simplyout.app/legal/privacy) · support@simplyout.app

The files in this repository are under the [MIT license](LICENSE).
