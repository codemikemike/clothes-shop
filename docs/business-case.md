# Business Case – wickien webshop

## Metadata
| Key | Value |
| --- | --- |
| ID | BC-001 |
| CrossReference | [SA-001] |
| Language | da |
| Domain | marketing |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-12-04 | Accepted | S02 | S02 (AI, not independent) | Initial version from intake; Go in RC-001 | [bee994c] |

---

## Executive Summary

wickien er et nyt, uafhængigt tøjbrand uden eksisterende kunder. Brandet har i dag ingen salgskanal, og uden en egen webshop kan det hverken nå kunder, tage imod betaling eller lære, om produkterne sælger. Projektet bygger en moderne, sikker webshop med dansk og engelsk brugerflade, hvor forbrugere kan finde tøj, vælge størrelse og farve, oprette en konto, betale via Stripe Checkout og følge deres ordrer, og hvor brandet selv kan styre produkter, lager og ordrer. Første udgivelse er en minimal, men komplet salgskanal (MVP), så den mest kritiske antagelse – at kunder vil købe fra et nyt, uafhængigt brand til vores priser – kan afprøves med rigtige ordrer så tidligt som muligt.

## Methodological and Standards Foundation

- Proces og dokumentation følger SQA- og QC-frameworket i `framework/` (artefaktkæde, QC-tjeklister, review-records og plan-first-gate).
- Analyse og design følger Larman, *Applying UML and Patterns* (use cases, domænemodel, SSD, operation contracts).
- Kvalitetskrav vurderes efter ISO/IEC 25010:2023; kvalitetskrav måles efter ISO/IEC 25002 og ISO/IEC 25019.
- Sikkerhed følger Security by Design og Defense in Depth med OWASP ASVS, OWASP Top 10 og NIST SSDF som reference.
- Persondata behandles efter GDPR (databeskyttelsesforordningen); salg til forbrugere følger forbrugeraftaleloven og e-handelsloven.

## Problem Statement

- wickien har ingen salgskanal: brandet kan ikke sælge, tage imod betaling eller levere til kunder.
- Brandet er ukendt og har ingen kunder endnu, så der er ingen data om efterspørgsel, priser eller hvilke produkter der sælger.
- Et nyt brand uden tillid hos kunderne har brug for en professionel, troværdig og sikker købsoplevelse; en usikker eller rodet shop koster salg og omdømme.
- Lager pr. variant (fx sort hættetrøje i M og XL) skal styres præcist; oversalg og forkerte lagertal giver aflyste ordrer og utilfredse kunder.
- Betaling og persondata medfører juridiske og sikkerhedsmæssige forpligtelser (PCI DSS-omfang, GDPR, forbrugerregler), som skal opfyldes fra første salg.

## Business Opportunity

Med en egen webshop kan wickien sælge direkte til forbrugeren uden mellemled, beholde hele avancen, eje kunderelationen og kundedata (med samtykke, hvor det kræves) og afprøve priser, kollektioner og markedsføring hurtigt. En shop med hostet Stripe Checkout holder kortdata ude af vores systemer, og en lille, veldokumenteret løsning kan udvides med flere lande, kampagner og kanaler, når efterspørgslen er bevist.

## Objectives

1. O1 – Lancere en webshop, hvor en kunde kan gennemføre hele købsflowet: finde et produkt, vælge størrelse og farve, lægge i kurv, oprette og verificere en konto, betale via Stripe Checkout og se ordren under "Mine ordrer".
2. O2 – Bekræfte ordrer udelukkende ud fra en verificeret Stripe-webhook, med serverberegnede priser og uden oversalg af nogen variant.
3. O3 – Give brandet et beskyttet administrationsområde til produkter, kategorier, størrelser, farver, priser, lager, ordrestatus, forsendelsessporing og basal salgsstatistik.
4. O4 – Levere webshoppen på dansk og engelsk med et moderne, minimalistisk og tilgængeligt design.
5. O5 – Drive løsningen sikkert i containere på en Debian-server med CI/CD, sikkerhedsscanning, overvågning, backup og testet gendannelse, og med manuel godkendelse af produktionsudrulning.
6. O6 – Afprøve den kritiske antagelse (se Assumptions) med rigtige ordrer inden for de første 3 måneder efter lancering.

## Scope

### In Scope

- Produktkatalog med kategorierne T-shirts, Hættetrøjer, Sweatshirts, Skjorter, Bukser, Jakker og Tilbehør; søgning, filtrering og sortering på kategori, størrelse, farve, pris og lagerstatus.
- Produktvarianter (størrelse × farve) med eget lagertal og SKU; priser i DKK.
- Indkøbskurv med server-validering af pris og lager.
- Kundekonti: registrering, e-mailverifikation, login, logout, nulstilling af adgangskode, profil, leveringsadresse og ordrehistorik.
- Betaling via hostet Stripe Checkout (testtilstand under udvikling), verificeret webhook, idempotent behandling og håndtering af mislykkede, annullerede og udløbne betalinger.
- Ordrestyring med statusserne Afventer betaling, Betalt, Under behandling, Afsendt, Leveret, Annulleret og Refunderet; ordrebekræftelse pr. e-mail.
- Lagerreservation efter en strategi, der besluttes i en ADR før implementering.
- Administrationsområde med rollebaseret adgang, mindste privilegium og MFA for administratorer.
- De 18 sider fra specifikationen (forside, katalog, produktside, kurv, kasse, betaling gennemført/annulleret, login, registrering, nulstilling af adgangskode, profil, mine ordrer, administration, kontakt, om os, handelsbetingelser, privatlivspolitik, levering og returnering).
- Dansk og engelsk brugerflade.
- Sikkerhedskontroller, trusselsmodel, CI/CD med SAST, afhængigheds-, hemmeligheds- og containerscanning samt DAST, containerbaseret drift, overvågning, backup og gendannelsestest.

### Out of Scope

- Salg uden for de leveringslande, der besluttes i Project Plan (åbent spørgsmål; anbefaling: kun Danmark i første udgivelse).
- Rabatkoder, gavekort, ønskelister, anmeldelser og loyalitetsprogram.
- Marketplace-integrationer, fysisk butik og kassesystem (POS).
- Automatisk integration til fragtfirmaer (sporingsnummer indtastes manuelt).
- Automatisk momsberegning for flere lande (Stripe Tax) og regnskabsintegration.
- Mobilapp.
- Automatisk produktionsudrulning uden manuel godkendelse.

## Expected Benefits

### Tangible Benefits

- En salgskanal, hvor der i dag ingen er: omsætning fra første ordre.
- Ingen kortdata i vores systemer (hostet Stripe Checkout), hvilket holder PCI DSS-omfanget på det mindste niveau (SAQ A).
- Ingen oversalg og ingen dobbelte lagertræk, så færre aflyste ordrer og refusioner.
- Mindre manuelt arbejde: ordrer, lager og status håndteres i administrationsområdet.

### Intangible Benefits

- Troværdighed og et premium-indtryk, som et nyt brand har brug for.
- Ejerskab over kunderelationen og data om, hvad kunderne efterspørger.
- Et dokumenteret, testet og sikkert grundlag, der kan udvides uden at starte forfra.

## Strategic Alignment

Projektet er wickiens første og eneste salgskanal og dermed forudsætningen for at blive en rigtig virksomhed. Det understøtter målet om en reel lancering ved at levere en komplet, lovlig og sikker shop, og ved at gøre efterspørgslen målbar, så videre investeringer i kollektioner og markedsføring kan baseres på data.

## Success Criteria

Målene er AI-forslag, som Product Owner (S01) bekræfter eller ændrer i Project Plan.

| # | Criterion | Target | Measure |
| --- | --- | --- | --- |
| SC1 | Hele købsflowet virker ende-til-ende | 100 % af E2E-testscenarierne for køb (Stripe testtilstand) består | CI-testrapport |
| SC2 | Ingen oversalg | 0 varianter med negativt lager eller flere solgte end på lager, også ved samtidige køb | Samtidighedstest + daglig lagerkontrol i produktion |
| SC3 | Ordrer bekræftes kun via verificeret webhook | 100 % af betalte ordrer har en verificeret webhook-hændelse; 0 ordrer bekræftet via redirect | Integrationstest + audit-log |
| SC4 | Ingen kendte alvorlige sårbarheder ved lancering | 0 åbne fund med Critical/High fra SAST, afhængigheds-, container- og DAST-scanning | CI-scanningsrapporter |
| SC5 | Tilgængelighed | 0 fejl på niveau A og AA efter WCAG 2.2 i automatisk test af de 18 sider | Automatiseret a11y-test (axe) |
| SC6 | Ydeevne | 95 % af sidevisninger svarer på under 500 ms ved 50 samtidige brugere | Ydeevnetest |
| SC7 | Oppetid | ≥ 99,5 % pr. måned efter lancering | Prometheus/Alertmanager |
| SC8 | Efterspørgsel (kritisk antagelse) | ≥ 30 betalte ordrer fra mindst 25 forskellige kunder inden for 3 måneder efter lancering | Ordredata i administrationsområdet |
| SC9 | Gendannelse | Backup gendannet med succes mindst én gang pr. kvartal; gendannelse ≤ 4 timer, datatab ≤ 24 timer | Gendannelsestest-log |

## Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| R1 Kunder køber ikke fra et nyt, ukendt brand til vores priser (kritisk antagelse) | Høj – ingen omsætning | Lancere en minimal shop hurtigt; måle SC8; tilbyde en tidlig efterspørgselstest (venteliste/forhåndstilmelding) via Risk Analysis; justere pris og sortiment efter data. Ejer: S01 |
| R2 Oversalg ved samtidige køb eller gentagne webhooks | Høj – aflyste ordrer, tillidstab | Lagerreservation besluttet i ADR; atomiske databaseopdateringer; idempotent webhook-behandling; samtidighedstest. Ejer: S02 |
| R3 Betalingssvindel eller falsk betalingsbekræftelse | Høj – tabt vare og omsætning | Kun verificeret Stripe-webhook bekræfter ordren; signatur, beløb, valuta og ordrereference kontrolleres; redirect er aldrig bevis. Ejer: S02 |
| R4 Brud på persondatasikkerheden (kundedata, konti) | Høj – bøder, tillidstab | Trusselsmodel før implementering; Identity med sikker hashing; MFA for administratorer; IDOR-beskyttelse; audit-log; ingen persondata i logs. Ejer: S02 |
| R5 Lækkede hemmeligheder (Stripe-nøgler) | Høj – misbrug af konto | Hemmeligheder kun i ignoreret `stripe.env`/secret store; Gitleaks i CI; live-nøgler afvises under udvikling. Ejer: S02 |
| R6 Nedetid eller datatab på serveren | Middel – tabt salg | Containerdrift med health checks; automatisk backup; kvartalsvis gendannelsestest; overvågning og alarmer. Ejer: S02 |
| R7 Juridiske mangler (handelsbetingelser, fortrydelsesret, privatlivspolitik, cookies, moms) | Middel – påbud og klager | Udkast fra AI markeret "kræver juridisk gennemgang"; Product Owner godkender før lancering; åbne punkter i Project Plan. Ejer: S01 |
| R8 Ubesvarede beslutninger (fragt, lande, moms, SMTP, hosting, domæne) forsinker lanceringen | Middel – forsinkelse | Registreret som åbne punkter i Project Plan med ejer og frist; blokerer kun de milepæle, der afhænger af dem. Ejer: S01 |
| R9 Ophavsretskrænkelse fra billeder eller design | Middel – krav og omdømme | Kun egne, licenserede eller pladsholderbilleder; eget design; ingen kopiering af andre brands. Ejer: S01 |
| R10 AI-review er ikke uafhængigt | Middel – fejl opdages sent | Alle review-records markeres "Mode: autonomous, not independent"; Product Owner kan anfægte enhver beslutning i opsummeringen; automatiske tests og scanninger som uafhængig kontrol. Ejer: S01 |

## Assumptions

- Kritisk antagelse (ikke afprøvet): kunder vil købe fra et nyt, uafhængigt brand til vores priser. Idéen er en hypotese; der findes ingen kunder endnu.
- Målgruppen er forbrugere på 18–60 år, der søger moderigtigt, stilfuldt tøj ("Fashion Stylish"), på tværs af køn ("All").
- Kunder accepterer at oprette og verificere en konto for at kunne købe.
- Stripe Checkout er tilgængelig for virksomheden og understøtter DKK.
- Product Owner leverer produktdata (navne, beskrivelser, priser, størrelser, farver, lager) og billeder med brugsret før lancering.
- Product Owner (S01) kan ikke nå målgruppen gennem eksisterende kunder; efterspørgslen afprøves derfor med rigtige ordrer efter lancering og eventuelt en forudgående efterspørgselstest.

## Constraints

- Reel virksomhedslancering; budget, deadline og teamstørrelse er ikke fastlagt (åbent punkt i Project Plan).
- Primært repository er Gitea (`git.tirsystem.com/MikeMike/clothes-shop`); GitHub er et spejl.
- Valuta er DKK; produkterne er fysisk tøj.
- Kortdata håndteres udelukkende af Stripe (hostet Checkout); udvikling sker i Stripe testtilstand med testnøgler.
- Hemmeligheder må aldrig committes, udskrives, logges eller sendes til frontend.
- Kunder skal verificere deres e-mail, før de kan gennemføre et køb.
- Foretrukken teknologi (med forbehold for arkitekturreview): C#, .NET 10, ASP.NET Core, Blazor Web App, ASP.NET Core Identity, Entity Framework Core, PostgreSQL, Docker og Docker Compose, xUnit, Gitea Actions.
- Ingen kode under `src/` eller `tests/` før en milepæl er accepteret med et Go-review.
- Produktionsudrulning kræver manuel godkendelse.
- Designpalet og designprincipper er fastlagt i specifikationen (mørk baggrund #0b0b0b, rød accent #e2231a, system-ui).

## Cost–Benefit Assessment

Vurderingen er kvalitativ, fordi budget, priser og forventet salgsvolumen endnu ikke er fastlagt (åbent punkt). Den kvantificeres i Project Plan, når Product Owner har angivet budget og prisniveau.

| Costs | Benefits |
| --- | --- |
| Udviklingstid (AI-assisteret, superviseret af Product Owner) | En salgskanal fra dag ét, hvor der i dag ingen er |
| Server/hosting (Debian VPS), domæne og TLS (Let's Encrypt, gratis) | Fuld avance og ejerskab over kunderelationen |
| Stripe-gebyrer pr. transaktion (ingen fast pris) | Ingen kortdata i egne systemer (mindste PCI-omfang) |
| SMTP-udbyder til transaktionsmails | Målbar efterspørgsel, der styrer videre investering |
| Juridisk gennemgang af betingelser og privatlivspolitik | Lavere risiko for bøder, klager og tillidstab |
| Drift: overvågning, backup, opdateringer | Færre fejl og aflyste ordrer gennem automatisering og tests |

## Stakeholders

| Stakeholder ID (SA) | Interest in this project |
| --- | --- |
| S01 | Product Owner og godkender; ejer omfang, budget og lancering |
| S02 | Udvikler og reviewer (AI, ikke uafhængig) |
| S03 | Køber tøj; tryghed, brugervenlighed og beskyttelse af persondata |
| S04 | Styrer katalog, lager og ordrer |
| S05 | Betalingsudbyder; korrekt og sikker integration |
| S06 | Databehandlere for hosting og e-mail |
| S07 | Overholdelse af GDPR og forbrugerregler |
| S08 | Korrekte forsendelsesdata |
| S09 | Gennemgang af juridiske tekster |

## Security Requirements

- Data, der skal beskyttes: kundekonti og adgangskoder (hashes), navne, e-mails, leveringsadresser, ordrehistorik, administratorkonti, Stripe-nøgler og webhook-hemmelighed, audit-log og backups.
- Klassifikation: **Fortroligt** – adgangskode-hashes, hemmeligheder, tokens; **Personoplysninger (GDPR)** – kundedata og ordrer; **Internt** – lager, salgsstatistik, logs; **Offentligt** – produktkatalog.
- Juridiske forpligtelser: GDPR (persondata, ret til indsigt og sletning, databehandleraftaler med Stripe, SMTP- og hostingudbyder), forbrugeraftaleloven (14 dages fortrydelsesret), e-handelsloven og cookiereglerne, bogføringsloven (opbevaring af ordre-/salgsdata).
- Kortdata håndteres af Stripe (PCI DSS SAQ A); vores systemer modtager aldrig kortnumre.

## Recommendation

Proceed — byg en minimal, komplet og sikker webshop (MVP), så den kritiske antagelse kan afprøves med rigtige ordrer, mens de åbne forretningsbeslutninger afklares i Project Plan.

---

[SA-001]: ./stakeholder-analysis.md
[bee994c]: https://git.tirsystem.com/MikeMike/clothes-shop/commit/bee994cb319b8bdb682a6e245564fe271ed4c57f
