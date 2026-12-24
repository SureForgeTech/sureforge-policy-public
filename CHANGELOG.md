# Changelog

This file is the operator-facing release ledger. Every pull request adds one
line under `## Unreleased` with one of the allowed section labels, or
applies the `changelog-skip` label for a purely no-impact change.

Allowed entry labels:

- `[BREAKING]` - incompatible API, data, deployment, or operator change.
- `[FEATURE]` - new user-visible or operator-visible capability.
- `[FIX]` - bug fix or compatibility repair.
- `[INTERNAL]` - tests, CI, docs, refactors, generated artifacts, or process.
- `[SECURITY]` - vulnerability fix, security control, or hardening change.

PR title prefix matches the highest-tier label added:
`[BREAKING]` -> `[major]`, `[FEATURE]` -> `[minor]`, others -> `[patch]`.

## Unreleased

### [BREAKING]

- None.

### [FEATURE]

- Document release v4.4.0 capabilities: reversible import removal with two-person approval, accepted risk counted separately with a reason, and POA&Ms for findings synced from integrations (README, continuous monitoring and ISSO workflows).
- Document POA&M timeliness showing `UNKNOWN` when serious findings have no POA&M.
- Add v4.4.0 security principles to `docs/security/security-model.md` and release file signing, SBOMs and scan reports to `docs/security/sbom-and-supply-chain.md`.
- Note AWS Security Hub, Inspector and GuardDuty control mapping, and the current closing limitation, in the roadmap pages.

### [FIX]

- Show only commands that the product has, with output from a test installation, and say how to ask for access before showing them.
- Say that SureForge Policy is the product's name and Policy Forge its earlier name.
- Bring the README, workflows, security pages, roadmap and image contract in line with the current product.
- Point `SECURITY.md`, `docs/security/vulnerability-disclosure.md` and `NOTICE` at the moved and renamed repository `SureForgeTech/sureforge-policy-public`.
- State the supported container platforms and that Kubernetes deployment is no longer offered; drop Kubernetes from the image contract's secret-mount note.
- Document that the image contains no `curl` and give the health probe command; list the vulnerability scan reports among release verification files.
- Point `SECURITY.md` and `docs/security/vulnerability-disclosure.md` at the enabled GitHub private vulnerability reporting channel instead of an unnamed one.

### [INTERNAL]

- Remove an unused agent stub, an unused notes folder and an unused placeholder logo.
- Define Plans of Action and Milestones at first mention in the README.
- Link the README’s Roadmap section to the public roadmap.
- Add `lychee.toml` with retry, timeout and 429-acceptance tuning so transient external failures stop redding the required Link check; no hosts are excluded and every link is still checked.
- Run Markdown lint, Link check and Secret scan on GitHub-hosted Ubuntu for fork pull requests. Keep private-path findings out of public CI logs. Link directly to the organization’s contribution guide source.
- Wire scripts/check-no-private-paths.sh into the secret-scan workflow so CI validates private path and identifier restrictions on every pull request and push to main (#23).
- Correct stale workflow comments: `LINUX_RUNNER_LABELS` and `MACOS_RUNNER_LABELS` are repository variables set to GitHub-hosted labels that override the organization's self-hosted values, not org variables holding self-hosted labels.
- Pull requests are now welcome with a DCO sign-off (`git commit -s`): `CONTRIBUTING.md` says so, and a new `dco` workflow checks the sign-off on pull requests from outside contributors.
- State in `CONTRIBUTING.md` that issues are welcome and outside pull requests are not accepted for now, and label the pull request checklist as a maintainer step.
- `NOTICE` now names SureForgeTech as the copyright holder and in the attribution line; the CC BY 4.0 licence text is unchanged.
- Regenerate the fleet-core block in `AGENTS.md` to the current standard.
- Refresh the generated fleet core while preserving public repository guidance.
- Replace `CODE_OF_CONDUCT.md` with the Contributor Covenant 2.1, with a named enforcement contact.

- Route the four workflows to the org's self-hosted runners (`LINUX_RUNNER_LABELS`, `MACOS_RUNNER_LABELS`); install Node via `actions/setup-node` and lychee and gitleaks as checksum-verified, architecture-matched binaries in user space.
- Adopt the fleet agent-file standard: `AGENTS.md` with the shared core and repository rules (including the public-repository text guard), and a `CLAUDE.md` that only imports it.
- CI hygiene: every workflow job has a `timeout-minutes` sized from its recorded run times, and the three pull-request workflows cancel a superseded pull-request run (push-to-main runs are never cancelled).
- Drop the retired EAS standard citation from this file's introduction and the matching stale note in `AGENTS.md`; the section labels above remain the rule.

### [SECURITY]

- Default the manual macOS smoke workflow to no token permissions and grant read access only to its validation job.
