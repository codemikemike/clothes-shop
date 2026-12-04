# MIL-002 Arkitektur, sikkerhed og design

## Metadata
| Key | Value |
| --- | --- |
| ID | MIL-002 |
| CrossReference | [BC-001], [SA-001], [PP-001] |
| Language | da |
| Domain | marketing |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-12-04 | Accepted | S02 | S02 (AI, not independent) | Initial version; Go in RC-007 | [bee994c] |

---

## Purpose

Beslutter, om arkitekturen, trusselsmodellen, teststrategien og wireframes er godkendt, så implementeringen kan begynde på et dokumenteret og sikkert grundlag.

## Deliverable

Accepteret Architecture Description med Clean Architecture-lag og afhængighedsregler, ADR'er for de vigtige beslutninger, trusselsmodel (STRIDE), testplan og wireframes for de 18 sider.

## Go / No-Go Criteria

| # | Criterion (objectively checkable) | Go | No-Go |
| --- | --- | --- | --- |
| 1 | Architecture Description har RC-review med verdict Go | Go | Ikke Go |
| 2 | ADR'er for teknologistak, lagdeling, lagerreservation, autorisation, CI/CD-værktøjer og hosting er Accepted | 6 af 6 | Mindst én mangler |
| 3 | Trusselsmodellen dækker autentifikation, betaling og administration, og hver High/Critical-trussel har en mitigering | 100 % | En High/Critical-trussel uden mitigering |
| 4 | Testplanen indeholder alle 13 testscenarier fra specifikationen med målbare kriterier | 13 af 13 | Mindst ét mangler |
| 5 | Wireframes for alle 18 sider er godkendt af S01 | 18 af 18 | Mindst én ikke godkendt |

## Dependencies

| Depends on | Reason |
| --- | --- |
| MIL-001 | Arkitektur og design bygger på accepterede user stories og use cases |

## Traceability

| Business Case objective / KPI / user story | Reference |
| --- | --- |
| O2, O3, O5 | [BC-001] Objectives |
| SC2, SC3, SC4 | [BC-001] Success Criteria |

## Ownership

| Role | Stakeholder ID (SA) |
| --- | --- |
| Owner | S01 |
| Approving reviewer | S02 (AI, not independent; S01 as language reviewer) |

## Target Date

2027-01-15 — inden for planens vindue i [PP-001]; Business Case har ingen fast deadline (åbent punkt).

## Tasks

| # | Task | Summary | Needs its own Use Case/User Story? | Reference |
| --- | --- | --- | --- | --- |
| 1 | Skriv Architecture Description | Beskriv løsningen med lagene Domain, Application, Infrastructure og Presentation (Blazor Web App, MVVM) samt Tests, afhængighedsreglerne mellem lagene og de views, der besvarer stakeholdernes bekymringer CN-001 til CN-018. | No | AD |
| 2 | ADR: teknologistak | Beslut og dokumenter C#/.NET 10, ASP.NET Core, Blazor Web App, Identity, EF Core, PostgreSQL, Docker og xUnit med fravalgte alternativer. | No | ADR |
| 3 | ADR: lagerreservation | Beslut strategien mod oversalg: reservation ved start af betaling med atomisk opdatering eller rækkelås, udløb sammen med Stripe-sessionen og endelig træk på verificeret webhook. Krav fra specifikationen før implementering. | No | ADR |
| 4 | ADR: autentifikation og autorisation | Beslut rollemodel (Kunde, Administrator), politikker, MFA for administratorer, sessionhåndtering og IDOR-beskyttelse efter mindste privilegium. | No | ADR |
| 5 | ADR: CI/CD- og sikkerhedsværktøjer | Vurder SonarQube/SonarCloud, Trivy, Gitleaks, OWASP ZAP, CodeQL og Dependabot/Renovate på Gitea Actions; dokumenter valg og fravalg. | No | ADR |
| 6 | ADR: hosting og drift | Beslut Debian-server med Docker Compose, Nginx reverse proxy, TLS, firewall, netværkssegmentering og overvågning med Prometheus, Grafana, Loki, Alloy og Alertmanager. | No | ADR |
| 7 | Skriv trusselsmodel | STRIDE-trusselsmodel for alle tillidsgrænser: browser, Blazor-server, database, Stripe Checkout og webhook, SMTP og administration. Krav fra specifikationen før autentifikation, betaling og administration bygges. | No | THM |
| 8 | Skriv testplan | Teststrategi for enheds-, integrations-, E2E-, sikkerheds-, ydeevne-, tilgængeligheds- og gendannelsestest med de 13 scenarier fra specifikationen. GUI- og E2E-test kører i Docker-container (Linux), aldrig på værtens skrivebord. | No | TP |
| 9 | Lav wireframes for de 18 sider | Wireframes efter designprincipperne (centreret brandheader, versal navigation, hero, produktkort, mørk palet med rød accent) til godkendelse af S01, før præsentationslaget bygges. | No |  |
| 10 | Lav domænemodel og ERD | Domænemodel med Produkt, Variant, Kategori, Kurv, Ordre, Ordrelinje, Lagerreservation og Betaling, og en ERD for PostgreSQL, så lagerregler og ordrestatus er entydige. | No | DM, ERD |

---

[BC-001]: ../business-case.md
[SA-001]: ../stakeholder-analysis.md
[PP-001]: ../project-plan.md
[bee994c]: https://git.tirsystem.com/MikeMike/clothes-shop/commit/bee994cb319b8bdb682a6e245564fe271ed4c57f
