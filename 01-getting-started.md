# Getting Started

## Prerequisites

- **Bun** `>= 1.1.0`
- A **Warcraft Logs Forever API client** (`WCL_CLIENT_ID` and `WCL_CLIENT_SECRET`) created at https://forever.warcraftlogs.com/api/clients/

## Environment Variables

| Variable | Required | Description |
| --- | --- | --- |
| `WCL_CLIENT_ID` | Yes | OAuth client ID (`--client-id` overrides) |
| `WCL_CLIENT_SECRET` | Yes | OAuth client secret (`--client-secret` overrides) |
| `WCL_USER_TOKEN` | No | Pre-obtained OAuth user access token for private/unlisted logs and bonus User Points (`--user-token` overrides) |

Prefer environment variables over CLI flags so secrets never appear in process listings.

## MCP Client Configuration

```json
{
  "mcpServers": {
    "wclf": {
      "command": "bunx",
      "args": ["wclf-mcp"],
      "env": {
        "WCL_CLIENT_ID": "<your-client-id>",
        "WCL_CLIENT_SECRET": "<your-client-secret>"
      }
    }
  }
}
```

## Quick Verification

Ask your assistant to call `wclf_status` with `live: true`. You should see `host: "https://forever.warcraftlogs.com"`, your active endpoint (`/api/v2/client` or `/api/v2/user`), and live hourly point counters (`limitPerHour`, `databaseLimitPerHour`).
