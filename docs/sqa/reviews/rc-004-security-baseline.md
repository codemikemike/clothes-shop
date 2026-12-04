# Review Record RC-004: SBL-001

## Metadata
| Key | Value |
| --- | --- |
| ID | RC-004 |
| CrossReference | [SBL-001], [QC-SBL-001] |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-12-04 | Proposed | S02 | S02 (AI, not independent) | Initial version | [bee994c] |

---

## Artifact Under Review

- Instance reviewed: [SBL-001]
- Checklist used: [QC-SBL-001]
- Scope: full review
- Language and domain: n/a
- Language reviewer: none
- Mode: autonomous, not independent (the reviewer S02 is the AI that also wrote the artifact)

## Checklist Results

| # | Criterion | Status | Evidence/Notes |
| --- | --- | --- | --- |
| 1 | The ID (`SBL-NNN`) matches the registry and the filename, and is unique | Pass | SBL-001 matches registry and file. |
| 2 | The project's profile is one of the template's profiles (internal documents only; internal service; exposed service or personal data), with the reason for choosing it | Pass | Exposed service or personal data, with reason. |
| 3 | Every control of the template baseline (B01 to B18) has exactly one decision, `Applies` or `Opted out`; none is missing or added without a reason | Pass | B01-B18, each `Applies`. |
| 4 | Every `Applies` control names how it is met: the artifact, workflow, check or task (issue) that implements it | Pass | Each names the artifact, workflow or milestone task. |
| 5 | Every opt-out records its reason and fills every field of the opt-out table of the Security Baseline template | N-A | No opt-outs. |
| 6 | The approver of an opt-out is not its owner, and is the stakeholder the governance document names for risk exceptions | N-A | No opt-outs. |
| 7 | An opt-out past its expiry date counts as a missing control and is a blocking finding | N-A | No opt-outs. |
| 8 | A control the profile requires is opted out only by a risk exception | N-A | No opt-outs. |
| 9 | The risk exception register lists every risk exception, and each one meets criterion 12 of [QC-GOV-001] | N-A | No risk exceptions. |
| 10 | Every control cites its source practice by `S-NNN` and clause, and the mapping agrees with the gap analysis | Pass | SSDF and SAMM columns kept from the template. |
| 11 | Legal and customer obligations that apply (for example cyber security law, contract terms) are named, or the baseline says that none was found | Pass | GDPR, consumer, e-commerce, bookkeeping, PCI DSS, Stripe terms. |
| 12 | The baseline claims no conformance to a standard or law beyond what was assessed | Pass | No conformance claimed. |
| 13 | The Threat Model and the Operations Plan are linked, and the controls they implement are named | Fail | Optional. Threat Model and Operations Plan do not exist yet (MIL-002, MIL-008). |
| 14 | A next review date is set, and the baseline names what triggers an earlier one: a profile change, an incident, an expired opt-out | Pass | Next review 2027-06-04 with triggers. |

## Overall Verdict

Go — every Mandatory criterion passes; Optional findings have action items. Mode: autonomous, not independent.

## Action Items

| Action | Owner | Due |
| --- | --- | --- |
| Link THM and OPS in CrossReference once created (criterion 13) | S02 | 2027-05-07 |

---

[SBL-001]: ../../security/security-baseline.md
[QC-SBL-001]: ../../../framework/qc/artifacts/qc-security-baseline.md
[bee994c]: https://git.tirsystem.com/MikeMike/clothes-shop/commit/bee994cb319b8bdb682a6e245564fe271ed4c57f
