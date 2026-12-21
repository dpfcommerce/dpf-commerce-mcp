# Catalogue — ETL corpus

## Product

- **Identifier** : `dpf.data.etl`
- **Version** : `1.1.1`
- **Kind** : digital dataset (ETL corpus)
- **Formats and sample** : described by `dpf_etl_catalog`
- **Scope** — 16 synthetic CSV and Parquet regression scenarios with expected results
- **Listed price** — 4.99 USDC on Base
- **Terms** — [ETL license](https://api.dpfcommerce.com/v2/license)

## Free sample

[Download two free cases](https://api.dpfcommerce.com/v2/sample) including quoted-multiline and thousands-space. Its SHA-256 digest is returned in the
`sample_sha256` field of `dpf_etl_catalog`, and the sample URL in the `sample`
field (an absolute HTTPS URL).

## SHA-256 verification

After downloading, verify the file integrity against the announced digest:

```sh
sha256sum downloaded-sample-file
# compare with the sample_sha256 field returned by dpf_etl_catalog
```

A mismatch means the file must not be trusted.

## Ordering

Check the [live catalogue](https://api.dpfcommerce.com/v2/catalog) for the current version, price, scope and checkout endpoint. Stop if ordering is closed or the offer is unavailable. The free sample requires no payment. A purchase always requires explicit approval.
