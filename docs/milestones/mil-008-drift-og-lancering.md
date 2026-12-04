# MIL-008 Drift, sikkerhedstest og lanceringsklar

## Metadata
| Key | Value |
| --- | --- |
| ID | MIL-008 |
| CrossReference | [BC-001], [SA-001], [PP-001] |
| Language | da |
| Domain | marketing |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-12-04 | Accepted | S02 | S02 (AI, not independent) | Initial version; Go in RC-013 | [bee994c] |

---

## Purpose

Beslutter, om webshoppen er klar til produktion: drift, overvågning, backup, sikkerhedstest og juridiske tekster er på plads, og produktionsudrulning kan godkendes manuelt af S01.

## Deliverable

Operations Plan, Debian-server med Docker Compose, Nginx og TLS, overvågning med Prometheus, Grafana, Loki, Alloy og Alertmanager, automatisk backup med testet gendannelse, DAST-rapport, ydeevnetest og release-pipeline med manuel godkendelse.

## Go / No-Go Criteria

| # | Criterion (objectively checkable) | Go | No-Go |
| --- | --- | --- | --- |
| 1 | 0 åbne High/Critical-fund fra SAST, afhængigheds-, container- og DAST-scanning | 0 | Mindst ét |
| 2 | Gendannelse af backup er testet: RTO ≤ 4 timer, RPO ≤ 24 timer | Test-log viser succes | Ikke testet eller fejlet |
| 3 | Alarmer for tilgængelighed, fejl, webhookfejl, mislykkede logins, backup og TLS-udløb er aktive | Alle aktive | Mindst én mangler |
| 4 | 95 % af sidevisninger under 500 ms ved 50 samtidige brugere | Ydeevnetest består | Fejler |
| 5 | Juridiske tekster er gennemgået af S09 eller accepteret af S01 som risiko | Ja | Nej |
| 6 | Produktionsudrulning kræver manuel godkendelse og har dokumenteret rollback | Ja | Nej |

## Dependencies

| Depends on | Reason |
| --- | --- |
| MIL-007 | Hele funktionaliteten skal være færdig før lanceringstest |

## Traceability

| Business Case objective / KPI / user story | Reference |
| --- | --- |
| O5, O6 | [BC-001] Objectives |
| SC4, SC6, SC7, SC9 | [BC-001] Success Criteria |

## Ownership

| Role | Stakeholder ID (SA) |
| --- | --- |
| Owner | S01 |
| Approving reviewer | S02 (AI, not independent; S01 as language reviewer) |

## Target Date

2027-05-07 — inden for planens vindue i [PP-001]; Business Case har ingen fast deadline (åbent punkt).

## Tasks

| # | Task | Summary | Needs its own Use Case/User Story? | Reference |
| --- | --- | --- | --- | --- |
| 1 | Skriv Operations Plan | Overvågning, patching, backup og gendannelse, rollback, hændelseshåndtering inkl. GDPR-anmeldelse inden for 72 timer, sårbarhedshåndtering og afvikling (kontrol B11–B17). | No | OPS |
| 2 | Opsæt Debian-server og reverse proxy | Docker Compose, Nginx med TLS (Let's Encrypt), firewall, SSH kun med nøgler, automatiske sikkerhedsopdateringer og netværkssegmentering af database. | No | ADR |
| 3 | Opsæt overvågning og alarmer | Prometheus, Grafana, Loki, Alloy og Alertmanager med dashboards og alarmer for de 11 overvågningspunkter i specifikationen, uden adgangskoder, tokens eller unødige persondata i logs. | No | OPS |
| 4 | Opsæt backup og test gendannelse | Krypteret automatisk backup af PostgreSQL og billeder uden for serveren og en dokumenteret gendannelsestest. | No | OPS |
| 5 | Kør DAST og ydeevnetest | OWASP ZAP mod et kontrolleret testmiljø og ydeevnetest mod SC6; fund rettes eller får en risikoundtagelse. | No | TP |
| 6 | Opsæt release og udrulning med manuel godkendelse | Release-pipeline med image-digest, SBOM og checksum samt udrulningsjob med dry run, manuel godkendelse og rollback; aldrig automatisk produktionsudrulning. | No | ADR |
| 7 | Få juridiske tekster gennemgået | Handelsbetingelser, privatlivspolitik, levering og returnering samt cookiepolitik gennemgås af S09 eller accepteres af S01. | No |  |

---

[BC-001]: ../business-case.md
[SA-001]: ../stakeholder-analysis.md
[PP-001]: ../project-plan.md
[bee994c]: https://git.tirsystem.com/MikeMike/clothes-shop/commit/bee994cb319b8bdb682a6e245564fe271ed4c57f
