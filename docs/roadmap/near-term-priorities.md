# Near-Term Priorities

- Improve control history visibility.
- Add regression alerts for previously remediated findings.
- Expand authorization package export formats.
- Improve AI-assisted drafting with explicit human approval.
- Support restricted-network and air-gapped operating models.
- Broaden scanner integration coverage.
  - Now available: AWS Security Hub, Inspector, and GuardDuty findings map to controls (RA-5 for Inspector, SI-4 for GuardDuty, and NIST mappings when AWS provides them) and get stable identities.
  - A Security Hub finding closes when AWS reports a verified passing result. Current limitation: other findings resolved in AWS may stay open until you review them.
