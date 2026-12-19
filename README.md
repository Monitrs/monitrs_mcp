# monit.rs MCP server

[![monit.rs MCP connector](https://glama.ai/mcp/connectors/rs.monit/monit-rs/badges/score.svg)](https://glama.ai/mcp/connectors/rs.monit/monit-rs)

A hosted [Model Context Protocol](https://modelcontextprotocol.io) server for [monit.rs](https://monit.rs), schema-aware API monitoring. Ask an AI assistant whether an OpenAPI change will break clients, or manage your monitored endpoints, incidents and status pages from the chat.

There is nothing to install or run: the server is remote.

| | |
|---|---|
| URL | `https://monit.rs/integrations/mcp` |
| Transport | Streamable HTTP |
| Registry name | `rs.monit/monit-rs` ([official MCP registry](https://registry.modelcontextprotocol.io/v0/servers?search=rs.monit)) |
| Listed on | [Glama](https://glama.ai/mcp/connectors/rs.monit/monit-rs) |
| Auth | None for the public tools; a monit.rs API key for account tools |

This repository holds documentation only. The server runs at monit.rs.

## Public tools (no account, no key)

| Tool | What it does |
|---|---|
| `openapi_diff(old_spec, new_spec)` | Compares two OpenAPI 3.x documents (JSON or YAML strings, up to 2 MB each) and classifies every change as breaking, non-breaking or info. Covers paths, operations, parameters, request bodies, responses and response schema fields. |
| `monit_rs_stats()` | Approximate platform-wide counts: regressions caught, AI analyses and probes run. |
| `monit_rs_describe()` | A short description of what monit.rs does. |

`openapi_diff` uses the same diff engine as the [free web tool](https://monit.rs/tools/openapi-diff) and the [GitHub Action](https://github.com/Monitrs/openapi-diff-action).

## Account tools (API key)

With a monit.rs API key, the same server exposes 19 more tools for your own account. Create a key under **Settings → API Keys** (free accounts can create keys) and give it only the scopes you need.

| Scope | Tools |
|---|---|
| `read:endpoints` | `list_my_endpoints`, `describe_endpoint` |
| `read:uptime` | `get_endpoint_uptime` |
| `read:incidents` | `list_my_incidents`, `describe_incident` |
| `read:regressions` | `list_my_regressions` |
| `read:alerts` | `list_alert_channels` |
| `read:status-pages` | `list_status_pages` |
| `read:security-findings` | `list_security_findings` |
| `write:endpoints` | `create_endpoint`, `pause_endpoint`, `resume_endpoint`, `update_endpoint_interval`, `set_endpoint_assertions`, `delete_endpoint` |
| `write:incidents` | `acknowledge_incident`, `resolve_incident` |
| `write:alerts` | `create_alert_channel` |
| `write:status-pages` | `create_status_page` |

`delete_endpoint` only proceeds if the assistant types the endpoint's exact name back as confirmation, and it is capped at 5 deletions per account per day. Larger clean-ups go through the dashboard or HTTP API.

## Connect a client

**Claude Code**, public tools only:

```bash
claude mcp add --transport http monit-rs https://monit.rs/integrations/mcp
```

With an API key, for account tools:

```bash
claude mcp add --transport http monit-rs https://monit.rs/integrations/mcp \
  --header "Authorization: Bearer mrs_live_YOUR_KEY"
```

**Cursor, VS Code and other clients** that take a JSON config:

```json
{
  "mcpServers": {
    "monit-rs": {
      "url": "https://monit.rs/integrations/mcp",
      "headers": {
        "Authorization": "Bearer mrs_live_YOUR_KEY"
      }
    }
  }
}
```

Leave out `headers` to use only the public tools. Keep the key out of anything you commit.

## Example prompts

- "Here are the old and new versions of our OpenAPI spec. Is this change safe to ship?"
- "Which of my endpoints had regressions this week?"
- "Pause the staging endpoint until Monday."
- "Create a status page called api-status with my production endpoints."

## Links

- MCP page on monit.rs: https://monit.rs/tools/mcp
- Documentation: https://monit.rs/docs
- Public API changelog (50 APIs, CC BY 4.0 data): https://monit.rs/changelog
- Support: support@monit.rs

## License

This documentation is MIT-licensed. The monit.rs service has its own [terms](https://monit.rs/terms).
