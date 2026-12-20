# Security

Report concerns through the [DPF Commerce contact page](https://dpfcommerce.com/contact/). Share a short description and a redacted reproduction. Keep credentials, payment authorizations, customer data and recovery identifiers out of public issues.

This repository contains documentation and discovery metadata. It does not host the remote server or process payments.

## Tool safety

The current server marks dpf_etl_catalog, dpf_sample_demo and dpf_estimate as read-only. The other two tools omit these annotations. dpf_product_catalog lists approved releases. dpf_quote_custom creates a firm quote and can consume quote capacity. Call it only when a quote is intended. None of these five tools submits a payment.

Use only synthetic inputs. Do not send recovery secrets to a model or directory. Keep them in the buyer's private vault and send them only to the intended DPF API through trusted client code. A timeout after payment requires a [status check](docs/X402.md) before any further action.
