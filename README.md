# DPF Commerce MCP

[![mcptry](https://mcptry.com/badge/com.dpfcommerce/commerce)](https://mcptry.com/servers/com.dpfcommerce/commerce)

## Pricing · Tarifs

**EN · Two free ETL cases. Nine fixed-price products from 2.99 USDC each.**

**FR · Deux cas ETL gratuits. Neuf produits à prix fixe dès 2,99 USDC l’unité.**

[Free CSV/Parquet sample · Échantillon gratuit](https://api.dpfcommerce.com/v2/sample) · [Live prices · Tarifs en vigueur (JSON)](https://api.dpfcommerce.com/v2/catalog)

| USDC (EN / FR) | Product ID | English | Français |
|---:|---|---|---|
| 2.99 / 2,99 | `dpf.data.schema` | 2,048 JSON/XML records with expected counts | 2 048 enregistrements JSON/XML avec résultats de référence |
| 2.99 / 2,99 | `dpf.eval.encoding` | UTF-8 text and line breaks in CSV and Parquet | Texte UTF-8 et sauts de ligne en CSV et Parquet |
| 3.99 / 3,99 | `dpf.compute.pack` | Linear cutting problem with a five-bar solution | Problème de découpe linéaire avec solution à cinq barres |
| 4.99 / 4,99 | `dpf.data.etl` | Full CSV/Parquet ETL corpus, 16 scenarios | Corpus ETL CSV/Parquet complet, 16 scénarios |
| 4.99 / 4,99 | `dpf.eval.multiline` | Multiline CSV fields with Parquet test files | Champs CSV multilignes avec fichiers de test Parquet |
| 4.99 / 4,99 | `dpf.compute.cut` | Linear cutting problem with a six-bar solution | Problème de découpe linéaire avec solution à six barres |
| 9.99 / 9,99 | `dpf.data.stress` | High-volume CSV/Parquet load tests | Tests de charge CSV/Parquet à grand volume |
| 9.99 / 9,99 | `dpf.asset.dock` | 3D dock assets in GLB with JSON metadata | Quai 3D en GLB avec métadonnées JSON |
| 14.99 / 14,99 | `dpf.asset.warehouse` | 3D warehouse assets in GLB with JSON metadata | Entrepôt 3D en GLB avec métadonnées JSON |
| Quote / Devis | `dpf.dq.custom` | Custom synthetic CSV or JSON, dynamic price | CSV ou JSON synthétique sur mesure, tarif dynamique |

**EN** · For a first paid test, choose `dpf.eval.encoding` to check how your importer handles Unicode and line breaks. For JSON/XML, `dpf.data.schema` includes expected counts for Unicode code points, lines and double quotes. It includes no JSON Schema or XSD files.

**FR** · Pour un premier test payant, choisissez `dpf.eval.encoding` pour vérifier comment votre importateur traite les caractères Unicode et les sauts de ligne. Pour le JSON/XML, `dpf.data.schema` indique les nombres attendus de points de code Unicode, de lignes et de guillemets doubles. Il ne contient aucun fichier JSON Schema ou XSD.

The table reflects [offers.json](offers.json) and the catalogue snapshot from 29 December 2026. Confirm the version, availability and price in the live catalogue before ordering. For custom work, use `dpf_estimate` for workload and `dpf_quote_custom` for a firm quote. Neither tool makes a payment. Checkout uses x402 and USDC on Base.

Tarifs vérifiés le 29 décembre 2026 dans [offers.json](offers.json) et la copie du catalogue. Avant de commander, confirmez la version, la disponibilité et le prix dans le catalogue en ligne. Pour le sur-mesure, `dpf_estimate` estime la charge et `dpf_quote_custom` fournit un devis ferme. Ces deux outils ne déclenchent aucun paiement.

## Guide rapide en français

1. Téléchargez l’échantillon gratuit. Vérifiez qu’un saut de ligne entre guillemets reste dans le même champ et qu’un montant au format français conserve sa valeur. Comparez les lignes obtenues aux résultats de `expected.json` et vérifiez l’empreinte de l’échantillon dans le catalogue.
2. Connectez votre client MCP à `https://api.dpfcommerce.com/mcp` avec le transport Streamable HTTP et la configuration ci-dessous. Utilisez `dpf_sample_demo` pour consulter les résultats de référence, `dpf_etl_catalog` pour le corpus ETL et `dpf_product_catalog` pour les autres produits.
3. Consultez les [versions et licences](docs/CATALOG.md) puis le [guide d’achat](docs/QUICKSTART.md). Les achats sont réservés aux professionnels. Un agent doit obtenir une autorisation explicite avant de payer en USDC sur Base via x402. La livraison dépend de la confirmation du paiement.

## CSV edge cases for ETL regression testing

[Try two free CSV and Parquet regression cases](https://api.dpfcommerce.com/v2/sample). Check that a quoted line break stays inside one field and that a French-formatted amount keeps its value. Compare parsed rows with `expected.json` and verify the sample digest in the [live catalogue](https://api.dpfcommerce.com/v2/catalog).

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
