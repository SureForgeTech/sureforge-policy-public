# CLI Examples

The product is proprietary and not available for public download. To ask about access or an evaluation, [contact SureForgeTech](https://sureforgetech.com/support/). The commands below need an installed Policy Forge server and an account on it.

`policy-forge` talks to that server. Set its address in `PF_API_URL` and your sign-in token in `PF_API_TOKEN`.

```bash
# Register a scan, then send the results of your own scanner
policy-forge scan create --account <account-id> --type aws
policy-forge scan ingest <scan-id> --file ./results.json --boundary <boundary-id>

# Look at findings and POA&M items
policy-forge findings list --boundary <boundary-id> --severity high
policy-forge findings show <finding-id>
policy-forge poam show <poam-id>

# Create an assessment and its authorization package
policy-forge assessments create --enrollment <enrollment-id> --type initial
policy-forge package create --assessment <assessment-id>
policy-forge package export <package-id> --output ./package.zip
```

Add `--dry-run` to `scan create`, `scan ingest`, `assessments create` or `package create` to see the request without sending it. Every command explains its options with `--help`.

A POA&M item has no command to create it. A signed-in reviewer opens it from a finding and records the reason.

The files under `examples/` in this repository illustrate the kind of records involved. They are not input files for these commands.

See the [sample session](sample-session.md) for the output. Commands were checked against the product on 2026-12-24.
