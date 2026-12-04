# MIL-001 Krav og analyse

## Metadata
| Key | Value |
| --- | --- |
| ID | MIL-001 |
| CrossReference | [BC-001], [SA-001], [PP-001] |
| Language | da |
| Domain | marketing |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-12-04 | Accepted | S02 | S02 (AI, not independent) | Initial version; Go in RC-006 | [bee994c] |

---

## Purpose

Beslutter, om kravene til MVP'en er klare, prioriterede og målbare nok til, at arkitektur og design kan begynde, og om de åbne forretningsspørgsmål er afklaret eller har en ejer og en frist.

## Deliverable

Accepterede user stories med MoSCoW-prioritet og målbare acceptkriterier (`docs/user-stories.md`), use case-diagram med rollematrix (`docs/use-case-diagram.md`), opdateret ordbog og et Project Plan, hvor hvert åbent spørgsmål er besvaret eller har ejer og frist.

## Go / No-Go Criteria

| # | Criterion (objectively checkable) | Go | No-Go |
| --- | --- | --- | --- |
| 1 | Alle user stories har en MoSCoW-prioritet og mindst ét målbart acceptkriterium | 100 % | Mindst én story mangler prioritet eller acceptkriterium |
| 2 | US og UCD har et RC-review med verdict Go og rækken Accepted | Begge Go | En af dem er ikke Go |
| 3 | Rollematrixen (Kunde, Administrator) er godkendt af S01 | Godkendt i chat eller review | Ikke godkendt |
| 4 | Hvert åbent spørgsmål i Project Plan har et svar eller en ejer og en frist | 0 spørgsmål uden ejer | Mindst ét uden ejer |

## Dependencies

| Depends on | Reason |
| --- | --- |
| Ingen | Første milepæl; bygger på det accepterede Business Case og Stakeholder Analysis |

## Traceability

| Business Case objective / KPI / user story | Reference |
| --- | --- |
| O1, O3, O4 | [BC-001] Objectives |
| SC1, SC8 | [BC-001] Success Criteria |

## Ownership

| Role | Stakeholder ID (SA) |
| --- | --- |
| Owner | S01 |
| Approving reviewer | S02 (AI, not independent; S01 as language reviewer) |

## Target Date

2026-12-18 — inden for planens vindue i [PP-001]; Business Case har ingen fast deadline (åbent punkt).

## Tasks

| # | Task | Summary | Needs its own Use Case/User Story? | Reference |
| --- | --- | --- | --- | --- |
| 1 | Skriv user stories med acceptkriterier | Udled user stories for Kunde (S03) og Administrator (S04) fra Business Case-målene O1–O4 og specifikationen: katalog, kurv, konti, betaling, ordrer, lager og administration. Hver story får MoSCoW-prioritet og målbare acceptkriterier. | No | US |
| 2 | Lav use case-diagram og rollematrix | Del stories med flere aktørmål op i use cases på brugermålsniveau, og lav en rollematrix for rollerne Kunde og Administrator efter mindste privilegium. Rollematrixen godkendes af S01. | No | UCD |
| 3 | Afklar forsendelse, leveringslande og fragtpriser | Få S01's beslutning om fragtfirma, leveringslande (anbefaling: kun Danmark) og fragtpriser (anbefaling: fast pris og gratis over en grænse), og skriv den ind i Project Plan. | No |  |
| 4 | Afklar moms, sælgeroplysninger og CVR | Få S01's beslutning om moms (anbefaling: priser inkl. 25 % dansk moms, ingen Stripe Tax i MVP) og om sælgeroplysninger og CVR-nummer, som handelsbetingelserne kræver. | No |  |
| 5 | Afklar hosting, domæne, TLS og SMTP | Få S01's beslutning om Debian-server, domæne, TLS (anbefaling: Let's Encrypt) og SMTP-udbyder med afsenderadresse (anbefaling under udvikling: Mailpit i Docker). | No |  |
| 6 | Afklar GDPR, dataopbevaring og cookies | Fastlæg opbevaringsperioder (bogføringsloven 5 år for salgsdata), sletning af konti og cookiepolitik (anbefaling: kun nødvendige cookies, intet samtykkebanner i MVP). | No |  |
| 7 | Opdater ordbogen med nye begreber | Tilføj de begreber, user stories og use cases introducerer, til `docs/dictionary.md`, så PO- og IT-begreber holdes i trit. | No | DICT-001 |
| 8 | Gennemfør reviewer-træning for S01 | S01 gennemgår frameworkets reviewer-træning, så S01 kan være uafhængig reviewer og sprogreviewer for de danske dokumenter (kontrol B18). | No | SBL-001 |

---

[BC-001]: ../business-case.md
[SA-001]: ../stakeholder-analysis.md
[PP-001]: ../project-plan.md
[bee994c]: https://git.tirsystem.com/MikeMike/clothes-shop/commit/bee994cb319b8bdb682a6e245564fe271ed4c57f
