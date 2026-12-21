# wclf-mcp Wiki

Complete documentation for the Warcraft Logs Forever MCP server (`wclf-mcp`, binary `wclf`).

## Curriculum Map

1. [Getting Started](01-getting-started) — create an API client, configure `WCL_CLIENT_ID` / `WCL_CLIENT_SECRET`, and launch `wclf-mcp` in your MCP client.
2. [Guides and Workflows](02-guides-and-workflows) — full 14-tool reference, Forever ruleset servers, optional user tokens for private logs, and hourly quota best practices.
3. [Architecture and Internals](03-architecture-and-internals) — request pipeline, volatility-tiered memory cache, concurrency governor, read-only GraphQL guard, and error model.
4. [Mastery and Extension](04-mastery-and-extension) — local development commands, six-slot gate, live verification, failure matrix, and release flow.

## Architecture Decision Records

- [ADR 0001: Hybrid 14-Tool Surface](adr-0001-hybrid-tool-surface)
- [ADR 0002: Memory-Only Tiered Cache and Optional User Token](adr-0002-memory-only-tiered-cache-and-optional-user-token)
