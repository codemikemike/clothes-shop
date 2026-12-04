# Traceability Matrix

## Metadata
| Key | Value |
| --- | --- |
| ID | TM-001 |
| CrossReference | [BC-001] |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-12-04 | Proposed | S02 | S02 (AI, not independent) | Initial version | [bee994c] |

---

## Purpose

Tracks every artifact instance of the wickien webshop, its links and its latest review, and the coverage of each stakeholder concern.

## Traceability Table

| Artifact Instance | Type | Language | Domain | Upstream (Backward Link) | Downstream (Forward Link) | Last Reviewed (RC-ID) |
| --- | --- | --- | --- | --- | --- | --- |
| BC-001 | BC | da | marketing | - | SA-001, PP-001, SBL-001, DICT-001 | RC-001 |
| SA-001 | SA | da | marketing | BC-001 | PP-001, MIL-001..008 | RC-002 |
| DICT-001 | DICT | da | marketing | BC-001, SA-001 | - | RC-003 |
| SBL-001 | SBL | - | - | BC-001, PP-001 | MIL-002, MIL-003, MIL-006, MIL-007, MIL-008 (tasks) | RC-004 |
| PP-001 | PP | da | marketing | BC-001, SA-001 | MIL-001..008 | RC-005 |
| MIL-001 | MIL | da | marketing | BC-001, SA-001, PP-001 | MIL-002 | RC-006 |
| MIL-002 | MIL | da | marketing | BC-001, SA-001, PP-001, MIL-001 | MIL-003 | RC-007 |
| MIL-003 | MIL | da | marketing | BC-001, SA-001, PP-001, MIL-002 | MIL-004 | RC-008 |
| MIL-004 | MIL | da | marketing | BC-001, SA-001, PP-001, MIL-003 | MIL-005 | RC-009 |
| MIL-005 | MIL | da | marketing | BC-001, SA-001, PP-001, MIL-004 | MIL-006 | RC-010 |
| MIL-006 | MIL | da | marketing | BC-001, SA-001, PP-001, MIL-005 | MIL-007 | RC-011 |
| MIL-007 | MIL | da | marketing | BC-001, SA-001, PP-001, MIL-006 | MIL-008 | RC-012 |
| MIL-008 | MIL | da | marketing | BC-001, SA-001, PP-001, MIL-007 | - | RC-013 |

## Concern Coverage

| Concern (CN-ID) | Views that answer it | Decisions (ADR) | Quality check (TP) | Status |
| --- | --- | --- | --- | --- |
| CN-001 | - | - | - | Gap (no Architecture Description yet; MIL-002) |
| CN-002 | - | - | - | Gap (no Architecture Description yet; MIL-002) |
| CN-003 | - | - | - | Gap (no Architecture Description yet; MIL-002) |
| CN-004 | - | - | - | Gap (no Architecture Description yet; MIL-002) |
| CN-005 | - | - | - | Gap (no Architecture Description yet; MIL-002) |
| CN-006 | - | - | - | Gap (no Architecture Description yet; MIL-002) |
| CN-007 | - | - | - | Gap (no Architecture Description yet; MIL-002) |
| CN-008 | - | - | - | Gap (no Architecture Description yet; MIL-002) |
| CN-009 | - | - | - | Gap (no Architecture Description yet; MIL-002) |
| CN-010 | - | - | - | Gap (no Architecture Description yet; MIL-002) |
| CN-011 | - | - | - | Gap (no Architecture Description yet; MIL-002) |
| CN-012 | - | - | - | Gap (no Architecture Description yet; MIL-002) |
| CN-013 | - | - | - | Gap (no Architecture Description yet; MIL-002) |
| CN-014 | - | - | - | Gap (no Architecture Description yet; MIL-002) |
| CN-015 | - | - | - | Gap (no Architecture Description yet; MIL-002) |
| CN-016 | - | - | - | Gap (no Architecture Description yet; MIL-002) |
| CN-017 | - | - | - | Gap (no Architecture Description yet; MIL-002) |
| CN-018 | - | - | - | Gap (no Architecture Description yet; MIL-002) |

## Open Inconsistencies

| # | Views | Inconsistency | Found in (RC-ID) | Status | Resolved in |
| --- | --- | --- | --- | --- | --- |

None.

## Coverage Notes

No instance yet of KPI, BMC, BPMN, RA, US, UCD, UC, DM, SSD, OC, SD, DCD, ERD, TP, AD, ADR, THM, OPS, GOV. `-` in Upstream means foundational, in Downstream that nothing is built on it yet, in Last Reviewed that no RC exists yet.

---

[BC-001]: ../business-case.md
[bee994c]: https://git.tirsystem.com/MikeMike/clothes-shop/commit/bee994cb319b8bdb682a6e245564fe271ed4c57f
