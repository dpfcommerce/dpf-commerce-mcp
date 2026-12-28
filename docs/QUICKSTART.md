# Quickstart — DPF Commerce MCP

**Buying a fixed product?** Follow the [R7 direct checkout guide](X402.md) to generate a private Bearer locally, pay once and recover the ZIP. Delivery can take more than 20 minutes. Custom DQ uses the classic quote flow.

## Connect and discover

Configure a Streamable HTTP client with https://api.dpfcommerce.com/mcp and follow the [connection examples](MCP.md). Clients using 2025-11-25 should send the negotiated protocol version after initialization. Run `tools/list` to check the current schemas.

## Try a free sample

Call `dpf_etl_catalog` with empty arguments. Compare the SHA-256 of the [free sample](https://api.dpfcommerce.com/v2/sample) with the returned sample_sha256 before extraction. Stop on mismatch. Use `dpf_sample_demo` to inspect expected results. No wallet or payment is needed for this step.

## Compare offers

- Use `dpf_product_catalog` to compare fixed releases. See the [ETL catalogue](CATALOG.md) and [offer metadata](../offers.json).
- For custom synthetic data, start with `dpf_estimate`. Use `dpf_quote_custom` only when you intend to request a firm quote. Never send customer records.

## Check availability before checkout

Read the [live catalogue](https://api.dpfcommerce.com/v2/catalog). Check ordering, sales scope and the selected release. Stop if unavailable or unclear. Professional buyers only. Agents need explicit authorization covering the product, version, price, network and terms. Follow the [HTTPS checkout and recovery guide](X402.md). Keep recovery secrets out of chats, logs and issues.
