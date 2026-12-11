# Security

## Scope

This repository is **documentation only**. It contains no secrets, no credentials,
no source code, and no payment logic.

## Reporting

To report a security concern, contact DPF Commerce through the public contact
channel at <https://dpfcommerce.com/contact/>. Do not include sensitive
information in a public issue.

## Tool safety

The MCP tools exposed by DPF Commerce are **read-only** (`readOnlyHint: true`),
**non-destructive** (`destructiveHint: false`), **idempotent**
(`idempotentHint: true`), and **closed-world** (`openWorldHint: false`).
