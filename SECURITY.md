# Security Policy

## Reporting a vulnerability

Report security bugs and vulnerabilities to
**[shain.singh@owasp.org](mailto:shain.singh@owasp.org)** — or use GitHub's private
vulnerability reporting: [Report a vulnerability](https://github.com/shsingh/ai-sec-lab/security/advisories/new).
Do not open a public issue for an unreported vulnerability.

Email reports may be encrypted to the OpenPGP keys below. Include a description of
the issue, steps to reproduce, and the affected version or commit. Reports are
triaged within a few days; accepted issues receive a fix and a release. Honour
responsible disclosure until an advisory is published.

**Post-quantum certificate — preferred** (RFC 9980 v6: ML-DSA-65+Ed25519 signing · ML-KEM-768+X25519 encryption subkey).

- Fingerprint: `4782E4E6B734FCA0D5DA7EB134089DA2AA306113C755E8290C626905BA1E153E`
- Fetch, verify, then encrypt (the fingerprint comparison after download is
  mandatory: keyserver lookups by email are not authenticated, and
  keys.openpgp.org cannot serve v6 certificates by fingerprint URL at
  all — its by-fingerprint endpoint accepts 40-hex v4 fingerprints only):

  ```
  curl -fsSL https://keys.openpgp.org/vks/v1/by-email/shain.singh@owasp.org -o shain-singh-pq.asc
  sq inspect shain-singh-pq.asc   # fingerprint MUST match 4782E4E6… above
  sq encrypt --for-file shain-singh-pq.asc -o msg.pgp report.txt
  ```

  Do not send reports through clients that auto-fetch keys by email
  without fingerprint verification (e.g. Thunderbird's automatic mode).
  Current v6-9980-aware verifiers: Sequoia (`sq`) and RNP 0.19 prerelease
  (Thunderbird's post-quantum pilot). GnuPG cannot parse v6 certificates
  yet — use the classical key below there.

**Classical fallback** (RSA-4096, verifiable by GnuPG and all current OpenPGP tooling).

- Fingerprint: `9CB1781DC2BB28D37A0155DCAAF8226F3F4C1712`
- Fetch: <https://keys.openpgp.org/vks/v1/by-fingerprint/9CB1781DC2BB28D37A0155DCAAF8226F3F4C1712>

Both keys belong to the same maintainer; the classical key stays active while v6 support rolls out.

## How this repository maintains security hygiene

**Supply-chain and dependency integrity**

- OpenSSF Scorecard — ongoing checks of repo security posture, score published on the badge ([results](https://api.securityscorecards.dev/projects/github.com/shsingh/ai-sec-lab)).
- OpenSSF Best Practices — project [15100](https://www.bestpractices.dev/projects/15100): criteria for releases, change control and security.
- Dependency Review — every PR is checked for license and vulnerability differences versus its base ([.github/workflows/dependency-review.yml](.github/workflows/dependency-review.yml)).
- Dependabot — dependency manifests kept current; security updates and alerts enabled ([alerts](https://github.com/shsingh/ai-sec-lab/security/dependabot)).
- `dep-contract` CI — the toolchain and rule contract is validated on every change ([.github/workflows/dep-contract.yml](.github/workflows/dep-contract.yml)).

**Secret hygiene**

- Secret scanning and push protection enabled — blocked pushes containing credentials ([configured features](https://github.com/shsingh/ai-sec-lab/settings/security_analysis)).
- gitleaks scans every commit through pre-commit (staged changes, redacted output).

**Reproducibility controls**

- pre-commit.ci runs the hook set on every PR — formatting, YAML/JSON/TOML validity, large-file and case-conflict guards, secret detection ([.pre-commit-config.yaml](.pre-commit-config.yaml)).
- The lab builds from a pinned Nix flake (`flake.lock`) — the same commit everywhere.
- Content-based dependency isolation: the cluster pulls only images and modules referenced by reviewed manifests.

**Known boundaries, stated plainly**

- Code scanning setup is `default` for Actions and Python. GitHub's AI-assisted code scanning check can fail inside GitHub's own analysis service (their `400 — model is not supported`); that failure is service-side and unrelated to the repository.
- Secrets printed in lab output stay local; the canary key in the victim application is a deliberate fixture.

Open a [general issue](https://github.com/shsingh/ai-sec-lab/issues/new) for non-sensitive questions; security reports follow the channels above.
