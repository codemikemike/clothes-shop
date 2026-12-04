# MIL-004 Produktkatalog og kurv

## Metadata
| Key | Value |
| --- | --- |
| ID | MIL-004 |
| CrossReference | [BC-001], [SA-001], [PP-001] |
| Language | da |
| Domain | marketing |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-12-04 | Accepted | S02 | S02 (AI, not independent) | Initial version; Go in RC-009 | [bee994c] |

---

## Purpose

Beslutter, om kunden kan finde, filtrere og vælge produkter og lægge varianter i kurven med priser og lager valideret på serveren.

## Deliverable

Forside, katalog med søgning, filtrering og sortering, produktside med størrelse og farve, kurv med fragtpris og total, alle med server-validering af pris og lager.

## Go / No-Go Criteria

| # | Criterion (objectively checkable) | Go | No-Go |
| --- | --- | --- | --- |
| 1 | Filtrering på kategori, størrelse, farve, pris og lagerstatus samt søgning og sortering virker | Alle E2E-scenarier for katalog består | Mindst ét fejler |
| 2 | Kurven beregner pris, fragt og total på serveren; manipulerede klientpriser ignoreres | Negativ test består | Klientpris accepteres |
| 3 | Varianter uden lager kan ikke lægges i kurven | Test består | Test fejler |
| 4 | 0 tilgængelighedsfejl (WCAG 2.2 A/AA) på forside, katalog, produktside og kurv | 0 fejl | Mindst én fejl |
| 5 | Koden har RC-review mod qc-programming-csharp med verdict Go | Go | Ikke Go |

## Dependencies

| Depends on | Reason |
| --- | --- |
| MIL-003 | Kræver løsningsskelet, database, layout og CI |

## Traceability

| Business Case objective / KPI / user story | Reference |
| --- | --- |
| O1, O4 | [BC-001] Objectives |
| SC1, SC5, SC6 | [BC-001] Success Criteria |

## Ownership

| Role | Stakeholder ID (SA) |
| --- | --- |
| Owner | S01 |
| Approving reviewer | S02 (AI, not independent; S01 as language reviewer) |

## Target Date

2027-02-19 — inden for planens vindue i [PP-001]; Business Case har ingen fast deadline (åbent punkt).

## Tasks

| # | Task | Summary | Needs its own Use Case/User Story? | Reference |
| --- | --- | --- | --- | --- |
| 1 | Kunde gennemser og søger i kataloget | Katalogside med kategorier, søgning, filtrering på størrelse, farve, pris og lagerstatus samt sortering; produktkort med store billeder og røde udsalgs- og nyhedsmærker. | Yes | US/UC fra MIL-001 |
| 2 | Kunde ser produktdetaljer og vælger variant | Produktside med billeder, beskrivelse, pris i DKK, SKU, lagerstatus og valg af størrelse og farve; kun tilgængelige varianter kan vælges. | Yes | US/UC fra MIL-001 |
| 3 | Kunde administrerer kurven | Læg i kurv, ændr antal, fjern linjer og se fragtpris og total; pris og lager valideres altid på serveren. | Yes | US/UC fra MIL-001 |
| 4 | Lav forside med hero | Stor modeorienteret hero med gradient-overlay, sektionstitler med dekorative linjer og udvalgte produkter. | No | wireframes |
| 5 | Seed testkatalog med pladsholderbilleder | Testdata for de syv kategorier med varianter og egne eller licensfri pladsholderbilleder, så intet ophavsretligt materiale bruges. | No |  |
| 6 | Lav informationssider | Kontakt, Om os, Handelsbetingelser, Privatlivspolitik samt Levering og returnering med udkast markeret 'kræver juridisk gennemgang'. | No |  |

---

[BC-001]: ../business-case.md
[SA-001]: ../stakeholder-analysis.md
[PP-001]: ../project-plan.md
[bee994c]: https://git.tirsystem.com/MikeMike/clothes-shop/commit/bee994cb319b8bdb682a6e245564fe271ed4c57f
