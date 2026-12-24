# MCP discovery

This example lists tools. It does not initiate a quote or order.

```sh
curl -qfsS --max-time 15 https://api.dpfcommerce.com/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2026-07-28' \
  -H 'Mcp-Method: tools/list' \
  --data-binary '{"jsonrpc":"2.0","id":5,"method":"tools/list","params":{"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientCapabilities":{}}}}'
```

Keep the HTTP and JSON-RPC methods identical. Include both metadata fields even when capabilities are empty. For discovery, replace both occurrences of tools/list with server/discover. Use the current inputSchema returned by tools/list before calling any tool. Follow the [server guide](https://dpfcommerce.com/mcp/) for other profiles. Do not assume support for batch requests or an SSE session.

## Available tools

| Name | Purpose |
|---|---|
| dpf_etl_catalog | Check the ETL version, sample and SHA-256 |
| dpf_sample_demo | Inspect expected sample results |
| dpf_product_catalog | List other approved fixed releases |
| dpf_estimate | Estimate the workload of a synthetic data request |
| dpf_quote_custom | Create a firm quote only when intended |

The server explicitly marks these tools as read-only — dpf_etl_catalog, dpf_sample_demo and dpf_estimate. See the [safety notes](../SECURITY.md) and [buyer guide](QUICKSTART.md). Checkout uses HTTPS outside MCP.

## Clients using 2025-11-25

The server also advertises this profile. Configure Streamable HTTP at the same endpoint. Let the client initialize and send the negotiated MCP-Protocol-Version header. The following read-only request body retrieves the ETL entry after initialization.

```json
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"dpf_etl_catalog","arguments":{}}}
```

Use the returned availability, sample URL and sample SHA-256 to follow the [catalogue guide](CATALOG.md).
