# Catalogue

## dpf.data.etl · ETL corpus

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

## dpf.data.schema 1.0.0 · 2.99 USDC on Base

### JSON/XML test data with challenging text and expected results

Test whether your ETL pipeline, integration or AI agent preserves line breaks, quotes, commas, tabs and Unicode. The 16 cases contain 128 synthetic records each. The same 2,048 records appear in JSON and XML. **No JSON Schema or XSD files are included.**

For each case, match each row to the entry at the same position in the `expected` array in `expected.json`. Count the decoded `message` before normalizing line endings or Unicode. The three numbers are, in order,

1. Unicode code points, including both CR and LF in a CRLF pair.
2. Logical lines, counting CRLF as one line break.
3. Literal double quotes (`"`), excluding quotes used to delimit fields.

For example, `Retour 184662\r\n\"ligne 2\"` in JSON notation gives `[24, 2, 2]`. Commercial use is permitted. Redistribution of the source dataset is prohibited. See `LICENSE.txt`.

### Données de test JSON/XML avec texte difficile et résultats attendus · 2,99 USDC

Vérifiez que votre pipeline ETL, votre intégration ou votre agent IA préserve les sauts de ligne, guillemets, virgules, tabulations et caractères Unicode. Les 16 cas contiennent chacun 128 enregistrements synthétiques. Les mêmes 2 048 enregistrements sont fournis en JSON et en XML. **Aucun fichier JSON Schema ou XSD n’est inclus.**

Pour chaque cas, associez chaque enregistrement à l’entrée de même position dans le tableau `expected` de `expected.json`. Comptez sur le champ `message` décodé, avant toute normalisation des fins de ligne ou d’Unicode. Les trois valeurs indiquent, dans l’ordre,

1. Le nombre de points de code Unicode. CR et LF comptent chacun pour un.
2. Le nombre de lignes logiques. La paire CRLF forme un seul saut de ligne.
3. Le nombre de guillemets doubles (`"`) dans le texte, hors délimiteurs de champ.

Par exemple, `Retour 184662\r\n\"ligne 2\"` en notation JSON donne `[24, 2, 2]`. Usage commercial autorisé. Redistribution du jeu de données source interdite. Consultez `LICENSE.txt`.

## dpf.eval.encoding

**English** · UTF-8 only. The CSV and Parquet cases test how your pipeline handles Unicode code points and line breaks.

**Français** · UTF-8 uniquement. Les cas CSV et Parquet permettent de vérifier le traitement des points de code Unicode et des sauts de ligne.

## dpf.compute.cut & dpf.compute.pack

| Product / Produit | English | Français |
| --- | --- | --- |
| `dpf.compute.cut` | 1 linear cutting-stock problem (1D) with a solution using 6 bars. | 1 problème de découpe linéaire (1D), solution fournie sur 6 barres. |
| `dpf.compute.pack` | 1 linear cutting-stock problem (1D) with a solution using 5 bars. | 1 problème de découpe linéaire (1D), solution fournie sur 5 barres. |
