# DPF Commerce MCP

[![mcptry](https://mcptry.com/badge/com.dpfcommerce/commerce)](https://mcptry.com/servers/com.dpfcommerce/commerce)

## CSV edge cases for ETL regression testing

[Try two free CSV and Parquet regression cases](https://api.dpfcommerce.com/v2/sample). Check that a quoted line break stays inside one field and that a French-formatted amount keeps its value. Compare parsed rows with `expected.json` and verify the sample digest in the [live catalogue](https://api.dpfcommerce.com/v2/catalog).

The full **DPF ETL** dataset includes 16 scenarios for **4.99 USDC on Base**. See the [product details](docs/CATALOG.md) for the current release, license and availability checks.

For ETL testing in CI, pin a release and its digest to reuse deterministic datasets across builds. For data validation, compare JSON and XML cases. For data quality tests requiring a specific schema, estimate a custom synthetic CSV or JSON workload. See the [ETL guide](docs/CATALOG.md) and the [live catalogue](https://api.dpfcommerce.com/v2/catalog) for available offers and prices.

An AI evaluation pipeline can use these test datasets to compare an agent's parsed output against the reference rows. The buyer supplies the evaluation and scoring code. DPF provides synthetic data and reference cases.

[Buyer guide](docs/QUICKSTART.md) · [Machine-readable offers](offers.json) · [Read-only agent skill](skills/dpf-commerce/SKILL.md) · [OpenAPI](https://api.dpfcommerce.com/openapi.json) · [Service status](https://dpfcommerce.com/status/) · [Security](SECURITY.md)

## Install / Connect

This documentation repository describes a remote MCP server. No local server installation is required. For a client accepting this HTTP configuration:

```json
{"mcpServers":{"dpf-commerce":{"type":"http","url":"https://api.dpfcommerce.com/mcp"}}}
```

Registry name: `com.dpfcommerce/commerce`. Transport: Streamable HTTP. Discovery on 2026-12-20 UTC returned four protocol versions (2026-07-28, 2025-11-25, 2025-06-18 and 2025-03-26). See [the wire example](docs/MCP.md) for the tested profile. Client support varies.

| Tool | When to use it |
|---|---|
| dpf_etl_catalog | Inspect ETL version, formats and sample digest |
| dpf_sample_demo | Review reference results for the sample |
| dpf_product_catalog | Compare releases and digests |
| dpf_estimate | Estimate custom synthetic work before requesting a price |
| dpf_quote_custom | Request a firm quote for custom generation |

## Buying

**R7 x402 (achat direct / direct checkout) - Bearer obligatoire / Bearer token required.**

[Download the R7 buyer script (ZIP, English and French instructions)](https://raw.githubusercontent.com/dpfcommerce/dpf-commerce-mcp/e1b984b41b5f80a8c232d7133217a2ac6118fe6b/dpf-r7-v2.zip). Use `list` and `prepare` to check a price without paying. After a payment attempt, use only `recover` with the same order folder.

**Buying a fixed product?** Follow the [R7 direct checkout guide](docs/X402.md) to generate a private Bearer locally, pay once and recover the ZIP. Delivery can take more than 20 minutes. Custom DQ uses the classic quote flow.

On 2026-12-20 UTC the public catalogue reported ordering open for nine fixed offers and dynamic custom generation. Availability may change. Always recheck the live offer. The five MCP tools cover discovery and quotation. Checkout and recovery use the HTTPS API. Professional buyers only. An agent needs explicit purchasing authority. Payment uses x402 v2, USDC on Base. Delivery depends on confirmation. [Live prices](https://api.dpfcommerce.com/v2/catalog) · [Recovery](docs/X402.md) · [Terms](https://dpfcommerce.com/commercial/terms/).

No API key, wallet or payment is needed to read the catalogue. No automatic payment is built into this repository.
