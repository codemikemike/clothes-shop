# MIL-003 Teknisk fundament og CI/CD

## Metadata
| Key | Value |
| --- | --- |
| ID | MIL-003 |
| CrossReference | [BC-001], [SA-001], [PP-001] |
| Language | da |
| Domain | marketing |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-12-04 | Accepted | S02 | S02 (AI, not independent) | Initial version; Go in RC-008 | [bee994c] |

---

## Purpose

Beslutter, om løsningens skelet, byggekæden og sikkerhedsscanningen virker, så funktioner kan bygges med grøn CI fra første dag.

## Deliverable

Clean Architecture-løsning der bygger, Docker Compose med app og PostgreSQL, Gitea Actions-pipeline med build, test, format, SAST, afhængigheds- og hemmelighedsscanning og containerscanning, fælles stylesheet med CSS-variabler, dansk/engelsk lokalisering og layout med header og navigation.

## Go / No-Go Criteria

| # | Criterion (objectively checkable) | Go | No-Go |
| --- | --- | --- | --- |
| 1 | CI-pipelinen kører restore, build, unit- og integrationstest, formatkontrol, SAST, afhængigheds-, hemmeligheds- og containerscanning | Alle trin grønne på main | Et trin mangler eller er rødt |
| 2 | `docker compose up` starter app og database, og health check svarer 200 | Ja | Nej |
| 3 | Arkitekturtest håndhæver afhængighedsreglerne mellem lagene | Testen findes og består | Mangler eller fejler |
| 4 | Ingen hemmeligheder i repository | Gitleaks 0 fund | Mindst ét fund |
| 5 | Koden har RC-review mod qc-programming-csharp med verdict Go | Go | Ikke Go |

## Dependencies

| Depends on | Reason |
| --- | --- |
| MIL-002 | Løsningsstrukturen og værktøjerne følger de accepterede ADR'er og Architecture Description |

## Traceability

| Business Case objective / KPI / user story | Reference |
| --- | --- |
| O4, O5 | [BC-001] Objectives |
| SC4 | [BC-001] Success Criteria |

## Ownership

| Role | Stakeholder ID (SA) |
| --- | --- |
| Owner | S01 |
| Approving reviewer | S02 (AI, not independent; S01 as language reviewer) |

## Target Date

2027-01-29 — inden for planens vindue i [PP-001]; Business Case har ingen fast deadline (åbent punkt).

## Tasks

| # | Task | Summary | Needs its own Use Case/User Story? | Reference |
| --- | --- | --- | --- | --- |
| 1 | Opret løsningsstruktur efter Clean Architecture | Projekterne Domain, Application, Infrastructure og Web (Blazor) plus testprojekter med xUnit, `Directory.Build.props` fra frameworket og `.editorconfig` til C#. | No | AD |
| 2 | Tilføj arkitekturtest for lagdeling | Automatisk test, der fejler, hvis Domain eller Application afhænger af Infrastructure eller Web. | No | AD |
| 3 | Opsæt Docker og Docker Compose | Multi-stage Dockerfile med ikke-root-bruger, compose med app, PostgreSQL og Mailpit, health checks og hemmeligheder fra ignorerede env-filer. | No | ADR |
| 4 | Opsæt EF Core og PostgreSQL | DbContext, første migration og forbindelse via konfiguration; kun parametriserede forespørgsler via EF Core. | No | ERD |
| 5 | Opsæt Gitea Actions-pipeline | Restore, build, unit- og integrationstest, `dotnet format --verify-no-changes`, SAST, afhængigheds- og hemmelighedsscanning, Docker-build og Trivy-scanning. Verificer de krævede statuschecks mod branch protection. | No | ADR |
| 6 | Opsæt sikkerheds-middleware | HTTPS/HSTS, sikkerhedsheadere (CSP, X-Content-Type-Options, frame-ancestors), antiforgery, rate limiting, sikker fejlhåndtering uden detaljer og struktureret logning uden persondata. | No | THM |
| 7 | Lav fælles stylesheet og layout | Ét centralt stylesheet med CSS-variabler for paletten, system-ui, centreret brandheader, versal navigation med tynde kanter, responsiv mobilnavigation og knapper der bliver røde ved hover. | No | wireframes |
| 8 | Opsæt dansk og engelsk lokalisering | Ressourcefiler for da og en, sprogvalg i headeren og dansk som standard. | No |  |

---

[BC-001]: ../business-case.md
[SA-001]: ../stakeholder-analysis.md
[PP-001]: ../project-plan.md
[bee994c]: https://git.tirsystem.com/MikeMike/clothes-shop/commit/bee994cb319b8bdb682a6e245564fe271ed4c57f
