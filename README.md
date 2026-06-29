# s3-bucket-policy-doctor

[![CI](https://github.com/funnyhcat-dotcom/s3-bucket-policy-doctor/actions/workflows/ci.yml/badge.svg)](https://github.com/funnyhcat-dotcom/s3-bucket-policy-doctor/actions/workflows/ci.yml)
[![runtime](https://img.shields.io/badge/runtime-node%2018%2B-brightgreen)](https://nodejs.org/)
[![license](https://img.shields.io/badge/license-MIT-blue)](LICENSE)

`s3-bucket-policy-doctor` is a zero-dependency CLI that audits S3 bucket policy JSON for common security mistakes.

It checks for:

- public `Allow` statements
- public write/delete actions
- public read on sensitive-looking buckets such as private/logs/backup/prod
- missing explicit TLS deny with `aws:SecureTransport=false`
- missing deny for unencrypted object uploads
- wildcard S3 actions and wildcard resources
- write access without restrictive conditions
- strict-mode delete guardrails and organization/VPC endpoint restriction hints

## Quick start

```bash
npx s3-bucket-policy-doctor bucket-policy.json --profile strict --fail-on-warning
```

## CLI

```text
s3-bucket-policy-doctor <policy.json> [options]

Options:
  --profile <basic|strict>       Audit profile (default: basic)
  --format <text|json|markdown>  Output format (default: text)
  --fail-on-error                Exit non-zero when errors are found
  --fail-on-warning              Exit non-zero on warnings or errors
```

## Why people use it

S3 bucket policies are easy to get almost right while still leaving public writes, weak transport, or broad resources. This tool gives a fast CI-friendly sanity check before a policy lands in production.

## Exit codes

- `0`: audit completed and passed selected failure mode
- `1`: audit completed but failed `--fail-on-error` or `--fail-on-warning`
- `2`: invalid CLI usage or unreadable/invalid JSON
