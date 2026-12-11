# DPF Commerce — MCP Server

[![mcptry](https://mcptry.com/badge/com.dpfcommerce/commerce)](https://mcptry.com/servers/com.dpfcommerce/commerce)


Model Context Protocol (MCP) server exposing the **DPF Commerce** catalogue of
digital products for autonomous agents.

- **Endpoint** : `https://api.dpfcommerce.com/mcp` (Streamable HTTP)
- **Server name** : `com.dpfcommerce/commerce`
- **Protocol** : MCP `2025-11-25`
- **Website** : <https://dpfcommerce.com/>

This repository is **documentation only**. It contains no commercial source code,
no data generator, and no payment engine. It exists so that agents and integrators
can discover, understand, and trust the public DPF Commerce interface.

## Tool

| Tool | Purpose | Safety |
|---|---|---|
| `dpf_etl_catalog` | ETL corpus entry: version, formats, free sample and digest | read-only, idempotent |

The single tool is annotated `readOnlyHint: true`, `destructiveHint: false`,
`idempotentHint: true`, `openWorldHint: false`, and exposes an `outputSchema`
(already in production).

## Documentation

- [Quickstart](docs/QUICKSTART.md) — connect and call in minutes.
- [MCP](docs/MCP.md) — endpoint, transport, protocol version.
- [Catalogue](docs/CATALOG.md) — the ETL product, free sample, SHA-256 verification.
- [x402](docs/X402.md) — payment protocol overview.

## Commercial status

Catalogue and API documentation are available. **Commercial services are not
currently open** — this repository does not represent sales as open.
