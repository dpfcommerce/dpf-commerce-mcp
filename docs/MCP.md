# MCP — connection

## Endpoint

- **URL** : `https://api.dpfcommerce.com/mcp`
- **Transport** : Streamable HTTP (POST)
- **Protocol version** : `2025-11-25`

## Required header

Every JSON-RPC request must carry:

```
MCP-Protocol-Version: 2025-11-25
```

## Methods

- `initialize` — handshake, returns `protocolVersion` and capabilities.
- `ping` — liveness check.
- `tools/list` — returns the single tool below.
- `tools/call` — invoke the tool.

## Tool

### `dpf_etl_catalog`

Returns the ETL corpus entry: identifier, version, title, formats, free sample
and SHA-256 digest, plus the current availability.

- `inputSchema` : `{"type": "object", "additionalProperties": false}`
- `outputSchema` : object with `id`, `version`, `title`, `availability` (required)
  and optional `sample`, `sample_sha256`, `license`, `license_url`, `pricing_published`.
- Annotations : `readOnlyHint: true`, `destructiveHint: false`,
  `idempotentHint: true`, `openWorldHint: false`.

These annotations and the `outputSchema` are already deployed in production.

## Example

```sh
curl -sS -X POST https://api.dpfcommerce.com/mcp \
  -H "Content-Type: application/json" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"dpf_etl_catalog","arguments":{}}}'
```
