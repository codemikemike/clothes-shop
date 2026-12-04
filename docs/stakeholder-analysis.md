# Stakeholder Analysis – wickien webshop

## Metadata
| Key | Value |
| --- | --- |
| ID | SA-001 |
| CrossReference | [BC-001] |
| Language | da |
| Domain | marketing |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-12-04 | Accepted | S02 | S02 (AI, not independent) | Initial version from intake; Go in RC-002 | [bee994c] |

---

## Purpose

Analysen identificerer alle, der påvirker eller påvirkes af wickien-webshoppen, klassificerer dem efter magt og interesse (Mendelow-matrix), registrerer deres bekymringer med stabile ID'er (CN-NNN), mapper dem til FURPS+ og sporer dem til målene i Business Case [BC-001]. Stakeholder-ID'erne (S01, S02, …) bruges i alle andre artefakter til ejerskab, review og RACI og bliver aldrig omnummereret eller genbrugt.

## Stakeholder Summary Table

| ID | Name | Role/Title | Organization | Power Level | Interest Level | Quadrant | Primary Concern (Business Language) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| S01 | MikeMike | Product Owner, ejer af brandet og godkender (approver) af planer og leverancer | wickien | HIGH | HIGH | Manage Closely | At brandet kommer på markedet med en troværdig shop, der sælger og er lovlig |
| S02 | AI-assistent (Claude) | Udvikler, forfatter af artefakter og reviewer (autonomt, ikke uafhængigt) | wickien (værktøj under S01) | MEDIUM | HIGH | Keep Informed | At planen er klar og godkendt, så arbejdet kan udføres efter frameworket |
| S03 | Kunde | Forbruger 18–60 år, der køber moderigtigt tøj; inkl. besøgende uden konto | Offentligheden | MEDIUM | HIGH | Keep Informed | Nemt og trygt at finde, købe og følge sin ordre; sikre persondata |
| S04 | Administrator | Medarbejder i administrationsrollen, der styrer produkter, lager og ordrer | wickien | MEDIUM | HIGH | Keep Informed | Hurtig og fejlfri styring af katalog, lager og forsendelser |
| S05 | Stripe | Betalingsudbyder (hostet Checkout, webhooks) | Stripe, Inc. | HIGH | LOW | Keep Satisfied | At integrationen følger deres regler og sikkerhedskrav |
| S06 | Hosting- og e-mailudbydere | Databehandlere for server og transaktionsmails (ikke valgt endnu) | Ekstern leverandør | MEDIUM | LOW | Monitor | Korrekt brug af tjenesten og en databehandleraftale |
| S07 | Tilsynsmyndigheder | Datatilsynet og Forbrugerombudsmanden | Danske myndigheder | HIGH | LOW | Keep Satisfied | Overholdelse af GDPR, forbrugeraftaleloven og e-handelsloven |
| S08 | Fragtfirma | Leverer pakker til kunderne (ikke valgt endnu) | Ekstern leverandør | LOW | MEDIUM | Keep Informed | Korrekte adresser og forsendelsesdata |
| S09 | Juridisk rådgiver | Gennemgår handelsbetingelser, privatlivspolitik og returpolitik (ikke udpeget endnu) | Ekstern rådgiver | MEDIUM | LOW | Monitor | At de juridiske tekster er korrekte før lancering |

## Power/Interest Classification Rationale

- **Manage Closely – S01:** MikeMike ejer brandet, finansierer projektet, beslutter omfang og godkender planen; han har både størst magt og størst interesse.
- **Keep Satisfied – S05, S07:** Stripe kan lukke betalingskontoen, og myndighederne kan give påbud eller bøder; begge har stor magt, men følger ikke projektet dagligt. De skal holdes tilfredse gennem overholdelse af deres krav, ikke gennem løbende dialog.
- **Keep Informed – S02, S03, S04, S08:** S02 udfører arbejdet og har høj interesse, men beslutter ikke omfang. Kunder (S03) og administratorer (S04) er de primære brugere med høj interesse og middel indflydelse (deres adfærd afgør succesen). Fragtfirmaet (S08) har interesse i korrekte forsendelsesdata, men lille magt.
- **Monitor – S06, S09:** Hosting-/e-mailudbydere og juridisk rådgiver er endnu ikke valgt; de følges og inddrages ved den milepæl, hvor de bliver nødvendige.

## Primary Concerns and FURPS+ Mapping

| Concern ID | Stakeholder | Concern | FURPS+ attribute |
| --- | --- | --- | --- |
| CN-001 | S01 | Shoppen skal kunne sælge fra dag ét: hele købsflowet skal virke | Functionality |
| CN-002 | S01 | Shoppen skal se premium og troværdig ud og afspejle brandet | Usability |
| CN-003 | S01 | Salg skal være lovligt (moms, fortrydelsesret, privatliv, cookies) | + (Legal constraints) |
| CN-004 | S01 | Efterspørgslen skal kunne måles (ordrer, kunder, salg) | Functionality |
| CN-005 | S03 | Let at finde tøj i rette størrelse og farve | Usability |
| CN-006 | S03 | Betalingen skal være sikker, og kortdata må ikke deles med shoppen | Functionality (Security) |
| CN-007 | S03 | Mine persondata og ordrer må kun ses af mig | Functionality (Security) |
| CN-008 | S03 | Shoppen skal virke på mobil og være tilgængelig, på dansk og engelsk | Usability |
| CN-009 | S03 | Siderne skal være hurtige | Performance |
| CN-010 | S04 | Lager pr. variant skal være korrekt; ingen oversalg | Reliability |
| CN-011 | S04 | Produkter, priser, ordrer og forsendelser skal kunne styres ét sted | Functionality |
| CN-012 | S04 | Administrationen skal være beskyttet (roller, MFA) | Functionality (Security) |
| CN-013 | S05 | Webhooks verificeres med signatur; testnøgler i udvikling; hemmeligheder beskyttes | + (Interface constraints) |
| CN-014 | S07 | Persondata behandles efter GDPR med databehandleraftaler og sletning | + (Legal constraints) |
| CN-015 | S01 | Shoppen skal være oppe, og data skal kunne gendannes | Reliability, Supportability |
| CN-016 | S02 | Klar, godkendt plan og målbare acceptkriterier før kode | Supportability |
| CN-017 | S08 | Korrekte leveringsadresser og sporingsdata | Functionality |
| CN-018 | S09 | Juridiske tekster gennemgås før lancering | + (Legal constraints) |

## Communication Requirements

| ID | Channel | Frequency | Deliverable | Phase / Milestone |
| --- | --- | --- | --- | --- |
| CR1 | Chat (Claude-session) med S01 | Ved hver plan og ved hver milepælsafslutning | Plan (dry-run), opsummering af merges, RC-records og stand-in-beslutninger | Alle milepæle |
| CR2 | Gitea pull requests og issues | Pr. milepæl | PR med `Closes #N`, CI-resultat | Alle milepæle |
| CR3 | Gitea milestones | Ved hver ændring af status | Milepælsstatus og opgaver | Alle milepæle |
| CR4 | Webshoppens sider (handelsbetingelser, privatliv, levering/retur) og e-mails | Ved lancering og ved ændring | Juridiske tekster, ordrebekræftelser | Lancering |
| CR5 | Stripe Dashboard og dokumentation | Ved integration og ved nøgleskift | Konfiguration, webhook-endpoint | Betalingsmilepæl |
| CR6 | E-mail til S09 (via S01) | Én gang før lancering | Udkast til juridiske tekster til gennemgang | Før lancering |
| CR7 | Overvågning (Grafana/Alertmanager) til S01 | Løbende ved alarmer, ugentligt overblik | Alarmer og dashboards | Drift efter lancering |

## Conflicting Interests and Mitigations

| Conflict | Stakeholders | Mitigation |
| --- | --- | --- |
| Hurtig lancering mod fuld sikkerheds- og juridisk dækning | S01 vs S07, S09 | MVP med alle sikkerhedskontroller, der beskytter persondata og betaling; juridiske tekster gennemgås før lancering; øvrige funktioner udskydes |
| Krav om konto og e-mailverifikation mod friktionsfrit køb | S03 vs S01 (specifikation) | Kort registrering; kurven bevares under login; e-mailverifikation er fast krav (BC Constraints) og kan kun ændres af S01 |
| AI er både forfatter og reviewer | S02 vs S01 | Review-records markeres "Mode: autonomous, not independent"; automatiske tests og scanninger som uafhængig kontrol; S01 kan anfægte enhver beslutning |
| Gem data til statistik mod dataminimering | S01, S04 vs S07, S03 | Kun nødvendige data; aggregeret statistik; sletning efter opbevaringsregler (bogføringsloven 5 år for regnskabsdata) |
| Premium-design med store billeder mod hurtige sider | S01 vs S03 | Responsive, komprimerede billeder og lazy loading; ydeevnemål SC6 |

## Traceability Analysis

### Stakeholder to Actor / Use Case

| Stakeholder | Actor | Use cases (candidates) |
| --- | --- | --- |
| S03 | Kunde (primær aktør) | Gennemse og søg i katalog, Administrer kurv, Opret konto og verificer e-mail, Log ind/ud, Nulstil adgangskode, Betal ordre, Se mine ordrer, Rediger profil og adresse |
| S04 | Administrator (primær aktør) | Administrer produkter og varianter, Administrer kategorier, størrelser og farver, Administrer lager, Administrer ordrer og status, Registrer forsendelse, Se salgsstatistik |
| S05 | Stripe (støtteaktør) | Betal ordre (Checkout-session, webhook) |
| S06 | E-mailudbyder (støtteaktør) | Opret konto og verificer e-mail, Nulstil adgangskode, Ordrebekræftelse |

### Business Goal Alignment

| Stakeholder | Concern | Business Case objective |
| --- | --- | --- |
| S01 | CN-001, CN-004 | O1, O6 |
| S01 | CN-002 | O4 |
| S01 | CN-003 | O1, O5 |
| S01 | CN-015 | O5 |
| S02 | CN-016 | O5 |
| S03 | CN-005, CN-008, CN-009 | O1, O4 |
| S03 | CN-006, CN-007 | O2, O5 |
| S04 | CN-010 | O2 |
| S04 | CN-011, CN-012 | O3 |
| S05 | CN-013 | O2 |
| S07 | CN-014 | O5 |
| S08 | CN-017 | O3 |
| S09 | CN-018 | O1 |

## Sign-Off

| Stakeholder | Role | Decision | Date |
| --- | --- | --- | --- |
| S02 | Reviewer (AI, not independent) | Go (RC-002) | 2026-12-04 |
| S01 | Product Owner, approver, language reviewer | Accepted (plan accepted in chat) | 2026-12-04 |

---

[BC-001]: ./business-case.md
[bee994c]: https://git.tirsystem.com/MikeMike/clothes-shop/commit/bee994cb319b8bdb682a6e245564fe271ed4c57f
