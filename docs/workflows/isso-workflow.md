# ISSO Workflow

ISSOs use Policy Forge to review remediation, maintain POA&M integrity, and prepare assessments.

1. Review open and recently resolved findings.
2. Inspect remediation evidence and source scan context.
3. Open a POA&M item for a finding that cannot be fixed now, and record why.
4. Close a POA&M item when the evidence supports it, its status is `pending_review`, and its owner, target date and recommendation are filled in.
5. Check control posture, which is calculated from the evidence.
6. Prepare assessment-ready records.

## Correcting a bad import

When an import brought in wrong data, remove it through **Triage > Import removals**:

1. Preview which records the removal would affect.
2. Request the removal with a reason.
3. A second person approves the request.
4. The import's records are hidden, not deleted.
5. If the removal was a mistake, restore the import.

The ISSO workflow preserves compliance accountability without blocking engineering remediation.
