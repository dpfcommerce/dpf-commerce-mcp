# Catalogue — ETL corpus

## Product

- **Identifier** : `dpf.data.etl`
- **Version** : `1.1.0`
- **Kind** : digital dataset (ETL corpus)
- **Formats and sample** : described by `dpf_etl_catalog`

## Free sample

A free sample is available. Its SHA-256 digest is returned in the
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

When commercial services open, orders are placed through the endpoint announced
by the catalogue (`checkout` field). While closed, no order is accepted.
