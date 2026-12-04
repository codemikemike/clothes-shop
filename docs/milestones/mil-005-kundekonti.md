# MIL-005 Kundekonti

## Metadata
| Key | Value |
| --- | --- |
| ID | MIL-005 |
| CrossReference | [BC-001], [SA-001], [PP-001] |
| Language | da |
| Domain | marketing |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-12-04 | Accepted | S02 | S02 (AI, not independent) | Initial version; Go in RC-010 | [bee994c] |

---

## Purpose

Beslutter, om kunder sikkert kan oprette konto, verificere e-mail, logge ind og ud, nulstille adgangskode og kun se deres egne data.

## Deliverable

Registrering, e-mailverifikation, login, logout, nulstilling af adgangskode, profil og leveringsadresse med ASP.NET Core Identity.

## Go / No-Go Criteria

| # | Criterion (objectively checkable) | Go | No-Go |
| --- | --- | --- | --- |
| 1 | Ikke-verificerede kunder kan ikke gå til betaling | Test består | Test fejler |
| 2 | En kunde kan ikke læse eller ændre en anden kundes profil eller ordrer (IDOR) | Negative tests består | Adgang muligt |
| 3 | Login er rate-begrænset, og mislykkede logins logges uden adgangskoder | Test og logkontrol består | Mangler |
| 4 | E-mails til verifikation og nulstilling sendes og virker i testmiljøet (Mailpit) | E2E består | E2E fejler |
| 5 | Koden har RC-review mod qc-programming-csharp med verdict Go | Go | Ikke Go |

## Dependencies

| Depends on | Reason |
| --- | --- |
| MIL-003 | Kræver Identity-opsætning, database og e-mail i compose |
| MIL-002 | Trusselsmodellen skal være accepteret før autentifikation bygges |

## Traceability

| Business Case objective / KPI / user story | Reference |
| --- | --- |
| O1, O5 | [BC-001] Objectives |
| SC1, SC4 | [BC-001] Success Criteria |

## Ownership

| Role | Stakeholder ID (SA) |
| --- | --- |
| Owner | S01 |
| Approving reviewer | S02 (AI, not independent; S01 as language reviewer) |

## Target Date

2027-03-05 — inden for planens vindue i [PP-001]; Business Case har ingen fast deadline (åbent punkt).

## Tasks

| # | Task | Summary | Needs its own Use Case/User Story? | Reference |
| --- | --- | --- | --- | --- |
| 1 | Kunde opretter konto og verificerer e-mail | Registrering med e-mail og adgangskode, adgangskodepolitik og verifikationsmail med tidsbegrænset token. | Yes | US/UC fra MIL-001 |
| 2 | Kunde logger ind og ud | Login med sikker cookie (HttpOnly, Secure, SameSite), lockout og rate limiting; logout ugyldiggør sessionen. | Yes | US/UC fra MIL-001 |
| 3 | Kunde nulstiller adgangskode | Nulstilling via e-mail uden at afsløre, om kontoen findes. | Yes | US/UC fra MIL-001 |
| 4 | Kunde redigerer profil og leveringsadresse | Profilside og leveringsadresse med inputvalidering; adgang kun til egne data. | Yes | US/UC fra MIL-001 |
| 5 | Opsæt transaktionsmails | E-mailtjeneste bag et interface, Mailpit i udvikling og SMTP-udbyder i produktion; skabeloner på dansk og engelsk. | No |  |

---

[BC-001]: ../business-case.md
[SA-001]: ../stakeholder-analysis.md
[PP-001]: ../project-plan.md
[bee994c]: https://git.tirsystem.com/MikeMike/clothes-shop/commit/bee994cb319b8bdb682a6e245564fe271ed4c57f
