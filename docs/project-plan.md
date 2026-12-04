# Project Plan – wickien webshop

## Metadata
| Key | Value |
| --- | --- |
| ID | PP-001 |
| CrossReference | [BC-001], [SA-001], [MIL-001], [MIL-002], [MIL-003], [MIL-004], [MIL-005], [MIL-006], [MIL-007], [MIL-008] |
| Language | da |
| Domain | marketing |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-12-04 | Accepted | S02 | S01 (Product Owner accepts) | Initial version; Go in RC-005; accepted by S01 | [bee994c] |

---

## Purpose

Planen fordeler arbejdet med wickien-webshoppen på otte milepæle (gateways) fra krav til lanceringsklar løsning, så hvert omfangspunkt i [BC-001] leveres ved en navngiven gateway med en Go/No-Go-beslutning. Business Case har ingen fast deadline; planen foreslår et vindue på 22 uger, som S01 bekræfter eller ændrer.

## Planning Assumptions

- Uge 1 starter 2026-12-07; planen slutter 2027-05-07. Kilde: AI-forslag, da [BC-001] Constraints ikke angiver deadline, budget eller teamstørrelse (åbent punkt OI-01).
- Fasernes længde er 2–4 uger efter omfang; julen (2026-12-24 til 2027-01-01) er indregnet i MIL-002.
- Arbejdet udføres af S02 (AI) under S01's tilsyn i autonom tilstand: S01 accepterer planen; S02 reviewer som ikke-uafhængig reviewer; S01 er sprogreviewer for de danske dokumenter (kilde: intake 2026-12-04).
- Kommunikation følger [SA-001] Communication Requirements CR1–CR3: én pull request pr. milepæl, opsummering til S01 ved hver milepæl.
- Ingen kode under `src/` eller `tests/` før den pågældende milepæl er Accepted med et Go-review (plan-first gate).

## Gateway Schedule

| Gateway | Document | Window | Decision date | Owner | Stories | Main deliverable | Milestone |
| --- | --- | --- | --- | --- | --- | --- | --- |
| G1 | [MIL-001] | 2026-12-07 – 2026-12-18 | 2026-12-18 | S01 | ingen (skriver stories) | Accepterede user stories, use case-diagram og rollematrix; afklarede åbne spørgsmål | not yet synced |
| G2 | [MIL-002] | 2026-12-21 – 2027-01-15 | 2027-01-15 | S01 | ingen (arkitektur og design) | Architecture Description, ADR'er, trusselsmodel, testplan og wireframes | not yet synced |
| G3 | [MIL-003] | 2027-01-18 – 2027-01-29 | 2027-01-29 | S01 | ingen (tekniske opgaver) | Løsningsskelet, Docker Compose, CI/CD med sikkerhedsscanning, layout og lokalisering | not yet synced |
| G4 | [MIL-004] | 2027-02-01 – 2027-02-19 | 2027-02-19 | S01 | katalog og kurv (fra MIL-001) | Katalog, produktside, kurv og informationssider | not yet synced |
| G5 | [MIL-005] | 2027-02-22 – 2027-03-05 | 2027-03-05 | S01 | konti (fra MIL-001) | Registrering, e-mailverifikation, login, nulstilling, profil | not yet synced |
| G6 | [MIL-006] | 2027-03-08 – 2027-03-26 | 2027-03-26 | S01 | betaling og ordrer (fra MIL-001) | Stripe Checkout, webhook, lagerreservation, Mine ordrer | not yet synced |
| G7 | [MIL-007] | 2027-03-29 – 2027-04-16 | 2027-04-16 | S01 | administration (fra MIL-001) | Administrationsområde med MFA og audit-log | not yet synced |
| G8 | [MIL-008] | 2027-04-19 – 2027-05-07 | 2027-05-07 | S01 | ingen (drift og test) | Operations Plan, server, overvågning, backup, DAST, release med manuel godkendelse | not yet synced |

## Timeline diagram

```plantuml
@startgantt
Project starts 2026-12-07
[G1 Krav og analyse] starts 2026-12-07 and ends 2026-12-18
[G2 Arkitektur, sikkerhed og design] starts 2026-12-21 and ends 2027-01-15
[G3 Teknisk fundament] starts 2027-01-18 and ends 2027-01-29
[G4 Katalog og kurv] starts 2027-02-01 and ends 2027-02-19
[G5 Kundekonti] starts 2027-02-22 and ends 2027-03-05
[G6 Betaling, ordrer og lager] starts 2027-03-08 and ends 2027-03-26
[G7 Administration] starts 2027-03-29 and ends 2027-04-16
[G8 Drift og lancering] starts 2027-04-19 and ends 2027-05-07
[Go/No-Go G1] happens 2026-12-18
[Go/No-Go G2] happens 2027-01-15
[Go/No-Go G3] happens 2027-01-29
[Go/No-Go G4] happens 2027-02-19
[Go/No-Go G5] happens 2027-03-05
[Go/No-Go G6] happens 2027-03-26
[Go/No-Go G7] happens 2027-04-16
[Go/No-Go G8] happens 2027-05-07
@endgantt
```

## Scope Coverage

| Business Case scope item | Gateway |
| --- | --- |
| Produktkatalog, søgning, filtrering og sortering | G4 |
| Produktvarianter med eget lager og SKU; priser i DKK | G2 (model), G4, G7 |
| Indkøbskurv med server-validering | G4 |
| Kundekonti (registrering, verifikation, login, nulstilling, profil, adresse, ordrehistorik) | G5, G6 (ordrehistorik) |
| Betaling via Stripe Checkout med verificeret, idempotent webhook | G6 |
| Ordrestyring med syv statusser og ordrebekræftelse | G6, G7 |
| Lagerreservation efter ADR | G2 (ADR), G6 |
| Administrationsområde med roller, mindste privilegium og MFA | G2 (ADR), G7 |
| De 18 sider | G2 (wireframes), G3 (layout), G4–G7 |
| Dansk og engelsk brugerflade | G3, G4–G7 |
| Sikkerhedskontroller, trusselsmodel, CI/CD med scanning og DAST, drift, overvågning, backup | G2, G3, G8 |

## Dependencies

Gateways følger en kæde: G1 → G2 → G3 → G4 → G5 → G6 → G7 → G8. G6 afhænger desuden af G4 og G5, og G5 og G6 af den accepterede trusselsmodel i G2. Ingen gateway besluttes før en gateway, den afhænger af.

Ved No-Go rettes fejlene og gateway'en reviewes igen; de efterfølgende gateways og slutdatoen skubbes med samme antal arbejdsdage. S01 beslutter enhver flytning af slutdatoen. Tre mislykkede review- eller CI-runder i træk på samme årsag stopper arbejdet, og S02 rapporterer til S01.

## Plan Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| PR1 Åbne forretningsspørgsmål (OI-02 til OI-09) besvares ikke inden G1's beslutningsdato | Middel – G2 og G6 kan ikke afsluttes | Spørgsmålene er opgaver i MIL-001 med anbefalinger; S02 bruger anbefalingen som midlertidig antagelse markeret i dokumenterne, og S01 kan ændre den. Sporer til BC R8 |
| PR2 Sprogreview af danske dokumenter (QC-LANG-001 kriterie 3, 5, 9) kan kun lukkes af S01, ikke af AI som stand-in | Høj – ingen dansk milepæl kan få Go uden S01 | S01 bekræfter sproget samtidig med accept af planen og ved hver milepæl; reviewer-træning af S01 i MIL-001 |
| PR3 Den kritiske antagelse (BC R1) holder ikke | Høj – projektets værdi | Lancer MVP til tiden; overvej en tidlig efterspørgselstest (OI-10). Sporer til BC R1 |
| PR4 .NET 10- eller værktøjsproblemer i Gitea Actions (runner, scannere) | Middel – forsinkelse i G3 | ADR med fravalgte alternativer; containerbaserede scannere (Trivy, Gitleaks) uafhængigt af runner |
| PR5 Stripe-webhook kan ikke testes fra CI | Middel – forsinkelse i G6 | Stripe CLI lokalt og signerede test-payloads i integrationstests med testhemmelighed fra CI-secrets |
| PR6 AI-review er ikke uafhængigt | Middel – fejl opdages sent | Automatiske tests og scanninger; S01 kan anfægte enhver stand-in-beslutning i opsummeringen. Sporer til BC R10 |

## Open Issues

| ID | Issue | Owner | Due |
| --- | --- | --- | --- |
| OI-01 | Budget, deadline og teamstørrelse er ikke fastlagt; slutdatoen 2027-05-07 er et forslag | S01 | 2026-12-18 |
| OI-02 | MVP-definition (anbefaling: købsflowet i "Done looks like" plus basal administration; rabatter, ønskeliste og Stripe Tax senere) | S01 | 2026-12-18 |
| OI-03 | Fragtfirma, leveringslande og fragtpriser (anbefaling: kun Danmark, fast pris, gratis over en grænse) | S01 | 2026-12-18 |
| OI-04 | Moms, sælgeroplysninger og CVR-nummer (anbefaling: priser inkl. 25 % moms, ingen Stripe Tax i MVP) | S01 | 2026-12-18 |
| OI-05 | Hosting, domæne, TLS og SMTP-udbyder med afsenderadresse | S01 | 2026-12-18 |
| OI-06 | Dataopbevaring, GDPR og cookiepolitik | S01 | 2026-12-18 |
| OI-07 | Handelsbetingelser, returpolitik og privatlivspolitik; juridisk rådgiver (S09) er ikke udpeget | S01 | 2027-04-16 |
| OI-08 | Produktkatalog og billeder med brugsret (pladsholdere under udvikling) | S01 | 2027-04-16 |
| OI-09 | Godkendelse af teknologistakken (afgøres i ADR i G2) | S01 | 2027-01-15 |
| OI-10 | Skal den kritiske antagelse afprøves før lancering (Risk Analysis, fx venteliste)? | S01 | 2026-12-18 |

---

[BC-001]: ./business-case.md
[SA-001]: ./stakeholder-analysis.md
[MIL-001]: ./milestones/mil-001-krav-og-analyse.md
[MIL-002]: ./milestones/mil-002-arkitektur-sikkerhed-design.md
[MIL-003]: ./milestones/mil-003-teknisk-fundament.md
[MIL-004]: ./milestones/mil-004-katalog-og-kurv.md
[MIL-005]: ./milestones/mil-005-kundekonti.md
[MIL-006]: ./milestones/mil-006-betaling-ordrer-lager.md
[MIL-007]: ./milestones/mil-007-administration.md
[MIL-008]: ./milestones/mil-008-drift-og-lancering.md
[bee994c]: https://git.tirsystem.com/MikeMike/clothes-shop/commit/bee994cb319b8bdb682a6e245564fe271ed4c57f
