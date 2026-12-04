# Domain Dictionary (PO and IT terms)

## Metadata
| Key | Value |
| --- | --- |
| ID | DICT-001 |
| CrossReference | [BC-001], [SA-001] |
| Language | da |
| Domain | marketing |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-12-04 | Accepted | S02 | S02 (AI, not independent) | Initial version; Go in RC-003 | [bee994c] |

---

## Purpose and Scope

Ordbogen knytter hvert begreb fra Product Owner (PO) til dets faglige IT-begreb. PO-sprog: da (dansk), domæne `marketing`. Ordbogen dækker begreberne i webshoppens katalog, kurv, konti, betaling, ordrer, lager og administration.

## Dictionary

| PO term | Language | IT term | Definition | Used as PO term in | Used as IT term in |
| --- | --- | --- | --- | --- | --- |
| Administrator | da | Administrator | Bruger med administratorrollen, der styrer katalog, lager og ordrer i administrationsområdet. | BC, US, UC, DM | OC, SD, DCD, ERD |
| Betaling | da | Payment | Kundens betaling for en ordre, gennemført i Stripe Checkout og bekræftet af en verificeret webhook-hændelse. | BC, US, UC, DM | OC, SD, DCD, ERD |
| Betalingssession | da | CheckoutSession | Stripe Checkout-session, som serveren opretter for en ordre med priser fra databasen. | BC, US, UC, DM | OC, SD, DCD, ERD |
| Farve | da | Colour | Farve, som en variant findes i. | BC, US, UC, DM | OC, SD, DCD, ERD |
| Forsendelse | da | Shipment | Afsendelse af en ordre med fragtfirma og sporingsnummer. | BC, US, UC, DM | OC, SD, DCD, ERD |
| Fragtpris | da | ShippingCost | Pris for levering af en ordre i DKK. | BC, US, UC, DM | OC, SD, DCD, ERD |
| Kategori | da | Category | Gruppe af produkter, fx T-shirts eller Jakker. | BC, US, UC, DM | OC, SD, DCD, ERD |
| Kunde | da | Customer | Person med en verificeret konto, der kan købe og se sine egne ordrer. | BC, US, UC, DM | OC, SD, DCD, ERD |
| Kurv | da | Cart | Kundens indkøbskurv med de varianter og antal, kunden vil købe. | BC, US, UC, DM | OC, SD, DCD, ERD |
| Kurvlinje | da | CartItem | Én variant og dens antal i en kurv. | BC, US, UC, DM | OC, SD, DCD, ERD |
| Lager | da | Stock | Antal stk. på lager af en variant; kan aldrig være negativt. | BC, US, UC, DM | OC, SD, DCD, ERD |
| Lagerreservation | da | StockReservation | Midlertidig reservation af lager for en ordre, mens betalingen er i gang. | BC, US, UC, DM | OC, SD, DCD, ERD |
| Leveringsadresse | da | ShippingAddress | Adresse, som en ordre sendes til. | BC, US, UC, DM | OC, SD, DCD, ERD |
| Ordre | da | Order | Kundens bestilling med ordrelinjer, priser, status og ordrereference. | BC, US, UC, DM | OC, SD, DCD, ERD |
| Ordrelinje | da | OrderLine | Én købt variant i en ordre med antal og pris på købstidspunktet. | BC, US, UC, DM | OC, SD, DCD, ERD |
| Ordrereference | da | OrderReference | Unik, læsbar reference, der identificerer en ordre over for kunden og Stripe. | BC, US, UC, DM | OC, SD, DCD, ERD |
| Ordrestatus | da | OrderStatus | Ordrens tilstand: Afventer betaling, Betalt, Under behandling, Afsendt, Leveret, Annulleret eller Refunderet. | BC, US, UC, DM | OC, SD, DCD, ERD |
| Pris | da | Price | Varens pris i DKK inkl. moms, fastsat af serveren ud fra databasen. | BC, US, UC, DM | OC, SD, DCD, ERD |
| Produkt | da | Product | Tøjvare med navn, beskrivelse, billeder, kategori og varianter. | BC, US, UC, DM | OC, SD, DCD, ERD |
| Produktbillede | da | ProductImage | Billede af et produkt, uploadet af en administrator. | BC, US, UC, DM | OC, SD, DCD, ERD |
| Rolle | da | Role | Adgangsrolle for en bruger: Kunde eller Administrator. | BC, US, UC, DM | OC, SD, DCD, ERD |
| Størrelse | da | Size | Størrelse, som en variant findes i, fx S, M, L eller XL. | BC, US, UC, DM | OC, SD, DCD, ERD |
| Varenummer | da | Sku | Unikt varenummer (SKU) for en variant. | BC, US, UC, DM | OC, SD, DCD, ERD |
| Variant | da | ProductVariant | Kombination af produkt, størrelse og farve med eget varenummer og eget lager. | BC, US, UC, DM | OC, SD, DCD, ERD |

## Rules

- Domænemodellen, use cases og user stories bruger PO-begrebet; Operation Contract, Sequence Diagram, Design Class Diagram og ERD bruger IT-begrebet.
- Ét IT-begreb pr. PO-begreb og ét PO-begreb pr. IT-begreb; ingen synonymer.
- Rækkerne står i stigende orden efter PO-begrebet (uden hensyn til store og små bogstaver, efter det danske alfabet), så et begreb kan findes uden søgning.

---

[BC-001]: ./business-case.md
[SA-001]: ./stakeholder-analysis.md
[bee994c]: https://git.tirsystem.com/MikeMike/clothes-shop/commit/bee994cb319b8bdb682a6e245564fe271ed4c57f
