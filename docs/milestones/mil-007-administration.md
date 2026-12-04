# MIL-007 Administration

## Metadata
| Key | Value |
| --- | --- |
| ID | MIL-007 |
| CrossReference | [BC-001], [SA-001], [PP-001] |
| Language | da |
| Domain | marketing |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-12-04 | Accepted | S02 | S02 (AI, not independent) | Initial version; Go in RC-012 | [bee994c] |

---

## Purpose

Beslutter, om administratorer sikkert kan styre katalog, lager og ordrer, og om kunder aldrig kan nå administrationen.

## Deliverable

Beskyttet administrationsområde med MFA: produkter og varianter, billedupload, kategorier, størrelser og farver, priser, lager, ordrer og status, forsendelsessporing, salgsstatistik og audit-log.

## Go / No-Go Criteria

| # | Criterion (objectively checkable) | Go | No-Go |
| --- | --- | --- | --- |
| 1 | En kunde eller anonym bruger får 403/redirect på alle administrationssider og -handlinger | Negative tests består | Adgang muligt |
| 2 | Administratorer skal bruge MFA | Test består | Login uden MFA muligt |
| 3 | Billedupload accepterer kun tilladte billedtyper og størrelser og gemmer med nye filnavne | Tests består | Farlig fil accepteres |
| 4 | Lager kan aldrig sættes negativt | Test består | Negativt lager muligt |
| 5 | Administrative ændringer logges i audit-log med bruger og tid | Test består | Mangler |
| 6 | Koden har RC-review mod qc-programming-csharp med verdict Go | Go | Ikke Go |

## Dependencies

| Depends on | Reason |
| --- | --- |
| MIL-006 | Ordrestyring bygger på ordrer og betalinger |

## Traceability

| Business Case objective / KPI / user story | Reference |
| --- | --- |
| O3 | [BC-001] Objectives |
| SC2, SC4 | [BC-001] Success Criteria |

## Ownership

| Role | Stakeholder ID (SA) |
| --- | --- |
| Owner | S01 |
| Approving reviewer | S02 (AI, not independent; S01 as language reviewer) |

## Target Date

2027-04-16 — inden for planens vindue i [PP-001]; Business Case har ingen fast deadline (åbent punkt).

## Tasks

| # | Task | Summary | Needs its own Use Case/User Story? | Reference |
| --- | --- | --- | --- | --- |
| 1 | Administrator styrer produkter og varianter | Opret, rediger og deaktiver produkter og varianter med SKU, pris, størrelse og farve. | Yes | US/UC fra MIL-001 |
| 2 | Administrator uploader produktbilleder | Sikker upload med validering af type og størrelse, nye filnavne og lagring uden for webroden. | Yes | US/UC fra MIL-001 |
| 3 | Administrator styrer kategorier, størrelser og farver | Vedligehold af stamdata, der bruges i katalog og filtre. | Yes | US/UC fra MIL-001 |
| 4 | Administrator styrer lager | Opdater lager pr. variant uden negative værdier, med audit-log. | Yes | US/UC fra MIL-001 |
| 5 | Administrator styrer ordrer og forsendelse | Se ordrer, skift status efter tilladte overgange og registrer sporingsnummer. | Yes | US/UC fra MIL-001 |
| 6 | Administrator ser salgsstatistik | Dashboard med omsætning, antal ordrer, kunder og bedst sælgende produkter (måler SC8). | Yes | US/UC fra MIL-001 |
| 7 | Opsæt MFA og audit-log for administratorer | TOTP-MFA via Identity for administratorrollen og audit-log for alle administrative handlinger. | No | ADR |

---

[BC-001]: ../business-case.md
[SA-001]: ../stakeholder-analysis.md
[PP-001]: ../project-plan.md
[bee994c]: https://git.tirsystem.com/MikeMike/clothes-shop/commit/bee994cb319b8bdb682a6e245564fe271ed4c57f
