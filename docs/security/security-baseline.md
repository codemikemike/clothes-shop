# Security Baseline

## Metadata
| Key | Value |
| --- | --- |
| ID | SBL-001 |
| CrossReference | [BC-001], [SA-001], [PP-001] |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-12-04 | Accepted | S02 | S02 (AI, not independent) | Initial version; Go in RC-004 (autonomous, not independent) | [bee994c] |

---

## Purpose

States which security and operations controls the wickien webshop applies (all eighteen), how each is met, and who answers for it. It carries out the Security Requirements of [BC-001]. S01 (Product Owner) is accountable for every decision; S02 (AI) implements and reviews, not independently.

## Profile

Profile: exposed service or personal data

Reason: the shop is reachable from the internet, takes payments through Stripe and stores customer accounts, addresses and orders (personal data under GDPR).

## Controls

One decision for each control. `Expected` in a profile column means the control
applies to that profile unless a risk exception opts it out; `Optional` means the
project may opt out with the fields of the next section. The sources are
S-006 (NIST SSDF 1.1) and S-009 (OWASP SAMM) of `registry/sources.md`.

The ISO/IEC 27001 column is a cross-reference to the Annex A controls of the 2022
edition (S-019), by number only. It is provisional: it was made from secondary
sources, not from the text of the standard. `(loose)` means that no Annex A control
states the same thing. The column claims no conformance, and it does not cover the
management system the standard requires (clauses 4 to 10).

| # | Control | Internal documents only | Internal service | Exposed service or personal data | SSDF 1.1 (S-006) | OWASP SAMM (S-009) | ISO/IEC 27001 Annex A (S-019) | Decision | How it is met |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| B01 | Security requirements and data classification | Expected | Expected | Expected | PO.1 | Security Requirements | A.5.12, A.8.26 | Applies | Security Requirements and data classification in [BC-001]; refined per use case in the Threat Model. Task in MIL-002. |
| B02 | Threat model | Optional | Expected | Expected | PW.1 | Threat Assessment | A.8.27 (loose) | Applies | STRIDE threat model `docs/security/threat-model.md` before authentication, payment and administration are built. Task in MIL-002. |
| B03 | Design review | Optional | Expected | Expected | PW.2 | Architecture Assessment | A.8.27 | Applies | Architecture Description and ADRs reviewed (RC records) before code; design artifacts per use case. Tasks in MIL-002. |
| B04 | Secure coding and code review | Expected | Expected | Expected | PW.5, PW.7 | Secure Architecture, Secure Build | A.8.4, A.8.28 | Applies | `coding-conventions` (C#), `qc-programming-csharp` review before every PR, .editorconfig and Directory.Build.props with analyzers as errors. Tasks in MIL-003 onwards. |
| B05 | Dependency inventory, SBOM and scanning | Expected | Expected | Expected | PW.4, RV.1 | Secure Build | A.5.21, A.8.8 | Applies | `dotnet list package --vulnerable`, Renovate/Dependabot (decided in ADR), Trivy SBOM (CycloneDX) per image. Task in MIL-003. |
| B06 | Secret handling and scanning | Expected | Expected | Expected | PO.5, PS.1 | Secure Deployment | A.5.17, A.8.24 | Applies | Secrets only in git-ignored `stripe.env` / `.env` or the server's secret store; Gitleaks in CI and pre-commit; live Stripe keys rejected at startup in Development. Tasks in MIL-003 and MIL-006. |
| B07 | Static analysis (SAST) in CI | Optional | Expected | Expected | PW.7 | Security Testing | A.8.29 | Applies | SAST in CI (tool chosen in ADR: SonarQube/SonarCloud, CodeQL or Semgrep) and .NET analyzers. Task in MIL-003. |
| B08 | Security and negative tests in the Test Plan | Optional | Expected | Expected | PW.8 | Requirements-driven Testing | A.8.29 | Applies | Test Plan with security and negative tests (IDOR, invalid webhook signature, duplicate events, admin access, CSRF, rate limit) and DAST with OWASP ZAP. Tasks in MIL-002 and MIL-008. |
| B09 | Protected branch, reviewed merge, signed tags | Expected | Expected | Expected | PS.1 | Secure Deployment | A.8.4, A.8.32 | Applies | Protected `main` on Gitea, PR with green checks, signed commits and tags as the repository requires. Task in MIL-003. |
| B10 | Release integrity (checksums, signatures, provenance) | Optional | Optional | Expected | PS.2, PS.3 | Secure Deployment | A.5.21, A.8.24 (loose) | Applies | Container images tagged by digest, SBOM and checksum attached to the release, image signing (cosign) decided in ADR. Task in MIL-008. |
| B11 | Deployment with dry run, approval and rollback | Optional | Expected | Expected | PO.5 | Secure Deployment | A.8.19, A.8.31, A.8.32 | Applies | Deployment job with dry run (compose config/pull), manual approval and documented rollback to the previous image tag. Task in MIL-008. |
| B12 | Hardening and patching | Optional | Expected | Expected | PO.5 | Environment Management | A.8.8, A.8.9 | Applies | Debian hardening (unattended security upgrades, SSH keys only, firewall), minimal non-root images, Trivy image scan, monthly patch window. Tasks in MIL-008. |
| B13 | Monitoring and alerts | Optional | Expected | Expected | none in SSDF | Incident Management | A.8.15, A.8.16 | Applies | Prometheus, Grafana, Loki, Alloy and Alertmanager monitoring availability, latency, errors, failed logins, webhook failures, backups and TLS expiry. Task in MIL-008. |
| B14 | Backup and a tested restore | Optional | Expected | Expected | none in SSDF | Operational Management | A.8.13 | Applies | Automated encrypted PostgreSQL and image-volume backups off the host, quarterly restore test (RPO 24 h, RTO 4 h). Task in MIL-008. |
| B15 | Incident response and post-incident review | Optional | Expected | Expected | RV.2, RV.3 | Incident Management | A.5.24-A.5.27 | Applies | Incident response procedure in the Operations Plan, including GDPR 72-hour breach notification and a post-incident review. Task in MIL-008. |
| B16 | Vulnerability handling with response times and disclosure | Optional | Expected | Expected | RV.1-RV.3 | Defect Management | A.8.8 | Applies | Vulnerability handling with response times (Critical 2 days, High 7 days, Medium 30 days) and a `security.txt` contact. Task in MIL-008. |
| B17 | Decommissioning: data deleted, secrets revoked, archive kept | Optional | Expected | Expected | PS.3 | Operational Management | A.8.10 | Applies | Decommissioning section of the Operations Plan: data export and deletion, Stripe and SMTP keys revoked, backups retained per bookkeeping law. Task in MIL-008. |
| B18 | Security roles and training | Optional | Expected | Expected | PO.2 | Education and Guidance | A.5.2, A.6.3 | Applies | Roles in [SA-001] (S01 accountable, S02 implements); OWASP Top 10 and ASVS used as references; S01 completes the framework's reviewer training before acting as independent reviewer. Task in MIL-001. |

## Opt-outs

None. Every control applies to this profile.

## Risk exception register

| Finding | Owner (S-ID) | Approver (S-ID) | Expires | Compensating controls |
| --- | --- | --- | --- | --- |

## Obligations

Checked 2026-12-04:

- GDPR (EU 2016/679) and the Danish Data Protection Act: lawful basis, privacy notice, data subject rights (access, erasure), data processing agreements with Stripe, the hosting provider and the SMTP provider, breach notification within 72 hours.
- Danish Consumer Contracts Act (forbrugeraftaleloven): pre-contract information, 14-day right of withdrawal, order confirmation on a durable medium.
- Danish E-commerce Act (e-handelsloven) and the cookie order (cookiebekendtgørelsen): seller identity, consent before non-essential cookies.
- Danish Bookkeeping Act (bogføringsloven): sales records kept for 5 years.
- PCI DSS: card data handled only by Stripe Checkout (SAQ A scope); our systems never receive card numbers.
- Stripe Services Agreement: webhook signature verification, keys kept secret, test mode in development.

## Review

Next review: 2027-06-04. An earlier review follows a profile change, an incident or an expired opt-out.

---

[BC-001]: ../business-case.md
[SA-001]: ../stakeholder-analysis.md
[PP-001]: ../project-plan.md
[bee994c]: https://git.tirsystem.com/MikeMike/clothes-shop/commit/bee994cb319b8bdb682a6e245564fe271ed4c57f
