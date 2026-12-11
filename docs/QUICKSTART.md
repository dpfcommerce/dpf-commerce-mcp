# Quickstart — DPF Commerce MCP

Connect an MCP client to the DPF Commerce catalogue in three steps.

## 1. Add the server

Streamable HTTP endpoint:

```
https://api.dpfcommerce.com/mcp
```

Protocol version: `2025-11-25`. The client must send the header
`MCP-Protocol-Version: 2025-11-25`.

## 2. Discover the tool

Call `tools/list` to discover `dpf_etl_catalog` (the single tool).

## 3. Read the catalogue

Call `dpf_etl_catalog` with empty arguments:

```json
{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"dpf_etl_catalog","arguments":{}}}
```

The result returns the product identifier, version, title, free sample URL and
SHA-256 digest, and the current availability.

## Notes

- The tool is read-only and safe to call.
- Commercial services (ordering and payment) are not open until announced.
- The catalogue is authoritative; availability is stated in each response.
