# Demo

```bash
node bin/s3-bucket-policy-doctor.js examples/good.json --profile strict
```

Expected result: grade A.

```bash
node bin/s3-bucket-policy-doctor.js examples/bad.json --format markdown
```

Expected result: public write/read findings plus missing TLS and encryption guardrails.
