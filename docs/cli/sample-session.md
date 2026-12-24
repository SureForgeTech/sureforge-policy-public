# Sample CLI Session

The product is proprietary and not available for public download. To ask about access or an evaluation, [contact SureForgeTech](https://sureforgetech.com/support/).

This is the output of a local test installation with made-up data, recorded on 2026-12-24. Long IDs are replaced by names in angle brackets, column spacing is adjusted, and `...` marks omitted lines. `results.json` holds two made-up results: one failed check and one passed check.

```text
$ policy-forge scan create --account <account-id> --type aws
Scan created: <scan-1> (status: running)

$ policy-forge scan ingest <scan-1> --file results.json --boundary <boundary-id>
Ingested: 2 evidence, 1 findings created, 0 updated, 0 resolved

$ policy-forge findings show <finding-id>
  title                      Demo admin user has no MFA
  ...
  primary_control_id         AC-2
  severity                   high  ◄
  status                     active  ◄
  disposition                open  ◄
  ...
```

After the fix, a second scan reports that the check passes. The finding is resolved and both scans stay on record as evidence:

```text
$ policy-forge scan create --account <account-id> --type aws
Scan created: <scan-2> (status: running)

$ policy-forge scan ingest <scan-2> --file results-after-fix.json --boundary <boundary-id>
Ingested: 2 evidence, 0 findings created, 0 updated, 1 resolved
```

An authorization package is created for an assessment and exported as a ZIP file:

```text
$ policy-forge assessments create --enrollment <enrollment-id> --type initial
Assessment created: <assessment-id> (type: initial, status: planned)

$ policy-forge package create --assessment <assessment-id>
Package created: <package-id> (status: draft)

$ policy-forge package export <package-id> --output ./package.zip
Package exported: package.zip
```
