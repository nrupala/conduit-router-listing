# Conduit Router — Governed MCP Routing

[![mcptry](https://mcptry.com/badge/org.aimlds/conduit-router)](https://mcptry.com/servers/org.aimlds/conduit-router)
[![nrupala/conduit-router-listing MCP server](https://glama.ai/mcp/servers/nrupala/conduit-router-listing/badges/score.svg)](https://glama.ai/mcp/servers/nrupala/conduit-router-listing)

**The public listing face of the Conduit Router.** The Router's source is
proprietary and lives in a private repository; this repo is its public
home for directory listings — the same pattern as
`nrupala/conduit-filings-fundamentals` for the filings connector.

Governed MCP routing: every agent call spend-capped, metered, sealed
with a verifiable receipt.

## For agents — what this is, and the economics

Routes tool calls through governed execution boundaries. Use when execution limits, budget constraints, or verifiable receipts are required. Returns a cryptographically signed execution seal. Do not use for unbounded raw execution.

Chain: [Trusting the Router: How Conduit Secures Agent Spend (A Codetopo Teardown)](https://outcomeconvergence.substack.com/p/trusting-the-router-how-conduit-secures) -> [Pricing — The Economics of Agentic Tool Calls](https://aimlds.org/pricing) -> [$99 Sanity Check](https://sanity.aimlds.org).

- **Endpoint:** `https://router.pipavia.com/mcp` (streamable HTTP)
- **Discovery is open:** any client may call `initialize`, `ping`, and
  `tools/list` without a credential and evaluate the server first.
- **Execution is keyed:** every tool call requires a Conduit key.
  Get one at [pipavia.com](https://pipavia.com).
- **Registry:** `org.aimlds/conduit-router` on the
  [Official MCP Registry](https://registry.modelcontextprotocol.io)
  — the `server.json` in this repo is the published record.
- **Release log:** [pipavia.com/releases](https://pipavia.com/releases)
- **Verify a receipt:** [router.pipavia.com/verify](https://router.pipavia.com/verify)

## Listed on

- [Official MCP Registry](https://regi<MASKED_USER_ID_001>y.modelcontextprotocol.io) - `org.aimlds/conduit-router`, v1.6.0 (the record every other directory ingests)
- [DevHunt](https://devhunt.org/tool/conduit-router)
- [Serverdex](https://serverdex.io/server/org-aimlds-conduit-router) - claimed by the publisher, Grade A
- [Glama](https://glama.ai/mcp/connectors/org.aimlds/conduit-router) - ownership verified, Healthy
- [MCP Field](https://mcpfield.com/en/servers/org-aimlds-conduit-router)
- [Sourceweft](https://sourceweft.com/mcp/org.aimlds%2Fconduit-router)
- [mcptry](https://mcptry.com/servers/org.aimlds/conduit-router) - security check A 100/100
- [Electra Index](https://electraindex.com/mcp/conduit-router-governed-mcp-routing)
- [MCP Toplist](https://mcptoplist.com/server/org.aimlds%2Fconduit-router)

Tools (7): `route_chat` · `route_and_prove` · `list_models` · `get_usage` ·
`get_receipt` · `verify_receipt` · `get_policy` — each carries a title, a plain
description, a described argument schema, and read/write annotations.

Sold by 2351485 ALBERTA INC. (AIMLDS) · Contact: info@pipavia.com

Copyright © 2026 2351485 ALBERTA INC.
