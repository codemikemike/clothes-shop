# MIL-006 Betaling, ordrer og lager

## Metadata
| Key | Value |
| --- | --- |
| ID | MIL-006 |
| CrossReference | [BC-001], [SA-001], [PP-001] |
| Language | da |
| Domain | marketing |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-12-04 | Accepted | S02 | S02 (AI, not independent) | Initial version; Go in RC-011 | [bee994c] |

---

## Purpose

Beslutter, om kunden kan betale via Stripe Checkout, og om ordrer kun bekræftes og lager kun trækkes ved en verificeret, idempotent webhook uden oversalg.

## Deliverable

Kasse, Stripe Checkout-session fra serveren, webhook med signaturkontrol og idempotens, lagerreservation efter ADR, ordrebekræftelse pr. e-mail, siderne Betaling gennemført og Betaling annulleret samt Mine ordrer.

## Go / No-Go Criteria

| # | Criterion (objectively checkable) | Go | No-Go |
| --- | --- | --- | --- |
| 1 | Vellykket testbetaling (kort 4242 4242 4242 4242) giver en betalt ordre, lagertræk og ordrebekræftelse | E2E består | E2E fejler |
| 2 | Webhook med ugyldig signatur afvises, og ingen ordre ændres | Test består | Test fejler |
| 3 | Samme webhook-hændelse sendt to gange giver ét lagertræk og én e-mail | Test består | Dobbelt træk |
| 4 | Samtidige køb af den sidste vare giver højst én betalt ordre og aldrig negativt lager | Samtidighedstest består | Oversalg |
| 5 | Mislykkede, annullerede og udløbne betalinger frigiver reservationen | Tests består | Lager forbliver reserveret |
| 6 | Redirect til Betaling gennemført bekræfter aldrig en ordre | Test består | Ordre bekræftet via redirect |
| 7 | Live-nøgler afvises i udvikling, og ingen nøgle er i repository eller logs | Tjek og Gitleaks består | Fund |

## Dependencies

| Depends on | Reason |
| --- | --- |
| MIL-004 | Kræver kurv og varianter |
| MIL-005 | Kun verificerede kunder kan betale |
| MIL-002 | ADR for lagerreservation og trusselsmodel skal være accepteret |

## Traceability

| Business Case objective / KPI / user story | Reference |
| --- | --- |
| O1, O2 | [BC-001] Objectives |
| SC1, SC2, SC3 | [BC-001] Success Criteria |

## Ownership

| Role | Stakeholder ID (SA) |
| --- | --- |
| Owner | S01 |
| Approving reviewer | S02 (AI, not independent; S01 as language reviewer) |

## Target Date

2027-03-26 — inden for planens vindue i [PP-001]; Business Case har ingen fast deadline (åbent punkt).

## Tasks

| # | Task | Summary | Needs its own Use Case/User Story? | Reference |
| --- | --- | --- | --- | --- |
| 1 | Kunde betaler en ordre via Stripe Checkout | Kassen opretter ordren som Afventer betaling, reserverer lager og opretter en Stripe Checkout-session med priser fra databasen. | Yes | US/UC fra MIL-001 |
| 2 | Stripe bekræfter betaling via webhook | Webhook-endpoint verificerer signaturen, behandler hændelser idempotent, kontrollerer status, valuta, beløb og ordrereference og markerer ordren Betalt. | Yes | US/UC fra MIL-001 |
| 3 | Implementer lagerreservation efter ADR | Reservation, frigivelse ved udløb, annullering eller fejl og endeligt træk ved betaling med atomiske opdateringer og samtidighedstest. | No | ADR |
| 4 | Send ordrebekræftelse | Ordrebekræftelse med ordrereference og købte varer sendes én gang efter bekræftet betaling. | No |  |
| 5 | Kunde ser Mine ordrer | Ordrehistorik og ordredetaljer, kun for kundens egne ordrer. | Yes | US/UC fra MIL-001 |
| 6 | Konfigurer Stripe-testnøgler sikkert | Nøgler i ignoreret `stripe.env`, læst som konfiguration, aldrig som kommandolinjeargument; afvis live-nøgler i udvikling; Stripe CLI til lokal webhooktest. | No | SBL-001 |

---

[BC-001]: ../business-case.md
[SA-001]: ../stakeholder-analysis.md
[PP-001]: ../project-plan.md
[bee994c]: https://git.tirsystem.com/MikeMike/clothes-shop/commit/bee994cb319b8bdb682a6e245564fe271ed4c57f
