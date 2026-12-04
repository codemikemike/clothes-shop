# User Stories – wickien webshop

## Metadata
| Key | Value |
| --- | --- |
| ID | US-001 |
| CrossReference | [UCD-001], [BC-001], [MIL-001], [MIL-002], [MIL-003], [MIL-004], [MIL-005], [MIL-006], [MIL-007], [MIL-008] |
| Language | da |
| Domain | marketing |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-12-04 | Proposed | S02 | S02 (AI, not independent) | Initial version | pending |

---

## Purpose and Scope

Dokumentet indeholder de kandidat-user stories, der dækker MVP'en (minimum viable product) for wickien-webshoppen: katalog og kurv (epic [MIL-004]), kundekonti ([MIL-005]), betaling, ordrer og lager ([MIL-006]), administration ([MIL-007]) og sprog ([MIL-003]). Aktørerne er dem i [UCD-001]. Prioriteten er MoSCoW (Must, Should, Could, Won't now) med begrundelse; Product Owner (S01) træffer den endelige beslutning.

## Story List

### US-001.01

**Som** kunde **vil jeg** gennemse produkter efter kategori, **så** jeg hurtigt finder den type tøj, jeg leder efter.

**Acceptance Criteria**

- Givet at kataloget har aktive produkter i kategorien Hættetrøjer, når kunden vælger Hættetrøjer, så vises kun aktive produkter fra den kategori.
- Deaktiverede produkter vises aldrig i kataloget.

- **Traces to:** UC-01 i [UCD-001], epic [MIL-004]
- **Priority:** Must – Kernen i O1; uden katalog intet salg
- **Size:** passer i én iteration

### US-001.02

**Som** kunde **vil jeg** søge, filtrere og sortere produkter på kategori, størrelse, farve, pris og lagerstatus, **så** jeg kun ser tøj, der passer mig og kan købes.

**Acceptance Criteria**

- Givet filteret størrelse M og farve sort, når kunden anvender det, så vises kun produkter med mindst én variant i M og sort.
- Sortering på pris stigende viser den laveste pris først.
- Filteret 'på lager' skjuler produkter, hvor ingen variant har lager.
- Søgetekst behandles som data og kan ikke udføre kode eller ændre forespørgslen (sikkerhed: XSS og SQL-injektion afvises).

- **Traces to:** UC-01 i [UCD-001], epic [MIL-004]
- **Priority:** Must – Specifikationskrav; CN-005
- **Size:** passer i én iteration

### US-001.03

**Som** kunde **vil jeg** se produktdetaljer og vælge størrelse og farve, **så** jeg ved præcis hvad jeg køber.

**Acceptance Criteria**

- Produktsiden viser navn, beskrivelse, billeder, pris i DKK, varenummer, kategori og lagerstatus.
- Kun kombinationer af størrelse og farve, der findes som variant, kan vælges.
- En variant uden lager kan ikke lægges i kurven.

- **Traces to:** UC-02 i [UCD-001], epic [MIL-004]
- **Priority:** Must – Nødvendig for valg af variant
- **Size:** passer i én iteration

### US-001.04

**Som** kunde **vil jeg** lægge varianter i kurven, ændre antal og fjerne linjer, **så** jeg kan samle min bestilling.

**Acceptance Criteria**

- Givet en variant med lager 3, når kunden forsøger at lægge 4 i kurven, så afvises det med en besked, og kurven har højst 3.
- Pris og lager hentes altid fra serveren; en pris sendt fra klienten ignoreres (sikkerhed).
- Kurven bevares, når kunden logger ind.

- **Traces to:** UC-03 i [UCD-001], epic [MIL-004]
- **Priority:** Must – Del af købsflowet (SC1)
- **Size:** passer i én iteration

### US-001.05

**Som** kunde **vil jeg** se varernes total, fragtpris og samlet pris i kurven, **så** jeg kender den endelige pris før betaling.

**Acceptance Criteria**

- Totalen er summen af linjernes serverberegnede priser plus fragtprisen.
- Fragtprisen følger reglen i Project Plan OI-03.

- **Traces to:** UC-03 i [UCD-001], epic [MIL-004]
- **Priority:** Must – Forbrugerlovgivning kræver samlet pris før køb
- **Size:** passer i én iteration

### US-001.06

**Som** kunde **vil jeg** oprette en konto med e-mail og adgangskode og verificere min e-mail, **så** jeg kan købe og følge mine ordrer.

**Acceptance Criteria**

- Efter registrering sendes en verifikationsmail med et link, der udløber efter 24 timer.
- En kunde med ikke-verificeret e-mail kan ikke gå til betaling.
- Adgangskoden gemmes kun som hash via Identity og logges aldrig (sikkerhed).
- Registrering med en e-mail, der allerede findes, afslører ikke, at kontoen findes (sikkerhed).

- **Traces to:** UC-04 i [UCD-001], epic [MIL-005]
- **Priority:** Must – Fast krav: verificeret e-mail før køb
- **Size:** passer i én iteration

### US-001.07

**Som** kunde **vil jeg** logge ind og ud, **så** kun jeg har adgang til min konto.

**Acceptance Criteria**

- Efter 5 mislykkede forsøg låses kontoen i 15 minutter.
- Login-endpointet er rate-begrænset pr. IP-adresse.
- Efter logout giver den gamle session ingen adgang (sikkerhed).

- **Traces to:** UC-05 i [UCD-001], epic [MIL-005]
- **Priority:** Must – Forudsætning for køb og Mine ordrer
- **Size:** passer i én iteration

### US-001.08

**Som** kunde **vil jeg** nulstille min adgangskode via e-mail, **så** jeg kan komme ind igen, hvis jeg glemmer den.

**Acceptance Criteria**

- Nulstillingslinket virker én gang og udløber efter 1 time.
- Svaret er det samme, uanset om e-mailen findes (sikkerhed).

- **Traces to:** UC-06 i [UCD-001], epic [MIL-005]
- **Priority:** Must – Specifikationskrav; færre supporthenvendelser
- **Size:** passer i én iteration

### US-001.09

**Som** kunde **vil jeg** redigere min profil og leveringsadresse, **så** mine ordrer sendes til den rigtige adresse.

**Acceptance Criteria**

- Ændringer valideres på serveren (postnummer 4 cifre for Danmark).
- En kunde kan kun se og ændre sin egen profil; forsøg på en andens ID giver 404 (sikkerhed, IDOR).

- **Traces to:** UC-07 i [UCD-001], epic [MIL-005]
- **Priority:** Should – Adressen kan også indtastes i Stripe Checkout; derfor ikke Must
- **Size:** passer i én iteration

### US-001.10

**Som** kunde **vil jeg** betale min kurv sikkert via Stripe Checkout, **så** jeg kan købe uden at dele kortdata med shoppen.

**Acceptance Criteria**

- Ved klik på Til betaling oprettes en ordre med status Afventer betaling og en Stripe Checkout-session med priser fra databasen.
- Kortdata indtastes kun hos Stripe; shoppen modtager aldrig kortnumre (sikkerhed).
- Med testkort 4242 4242 4242 4242 ender ordren som Betalt efter webhook.
- Siden Betaling gennemført ændrer aldrig ordrens status.

- **Traces to:** UC-08 i [UCD-001], epic [MIL-006]
- **Priority:** Must – O1, O2; kernen i forretningen
- **Size:** passer i én iteration

### US-001.11

**Som** Stripe **vil jeg** give shoppen besked om udfaldet af en betaling, **så** ordren kun bekræftes, når betalingen faktisk er gennemført.

**Acceptance Criteria**

- En hændelse med ugyldig signatur afvises med 400, og ingen ordre ændres (sikkerhed).
- Samme hændelse modtaget to gange giver ét lagertræk og én e-mail.
- Beløb, valuta (DKK) og ordrereference skal matche ordren, ellers markeres hændelsen som fejl og logges.
- Udløbne eller annullerede sessioner frigiver lagerreservationen.

- **Traces to:** UC-09 i [UCD-001], epic [MIL-006]
- **Priority:** Must – O2, SC2, SC3; beskytter mod falsk betaling
- **Size:** passer i én iteration

### US-001.12

**Som** kunde **vil jeg** modtage en ordrebekræftelse pr. e-mail, **så** jeg har dokumentation for mit køb.

**Acceptance Criteria**

- E-mailen sendes én gang efter verificeret betaling og indeholder ordrereference, varer, priser og leveringsadresse.
- E-mailen indeholder ingen adgangskoder eller betalingsdata (sikkerhed).

- **Traces to:** UC-09 i [UCD-001], epic [MIL-006]
- **Priority:** Must – Forbrugeraftaleloven kræver bekræftelse
- **Size:** passer i én iteration

### US-001.13

**Som** kunde **vil jeg** se mine ordrer og deres status, **så** jeg kan følge min levering.

**Acceptance Criteria**

- Mine ordrer viser kundens ordrer med ordrereference, dato, total og status.
- En kunde kan ikke se en anden kundes ordre; forsøg giver 404 (sikkerhed, IDOR).

- **Traces to:** UC-10 i [UCD-001], epic [MIL-006]
- **Priority:** Must – Specifikationskrav; CN-007
- **Size:** passer i én iteration

### US-001.14

**Som** kunde **vil jeg** skifte mellem dansk og engelsk, **så** jeg kan handle på det sprog, jeg foretrækker.

**Acceptance Criteria**

- Alle 18 sider findes på dansk og engelsk; dansk er standard.
- Valget huskes i sessionen.

- **Traces to:** UC-11 i [UCD-001], epic [MIL-003]
- **Priority:** Must – Fast krav: dansk og engelsk
- **Size:** passer i én iteration

### US-001.15

**Som** kunde **vil jeg** læse handelsbetingelser, privatlivspolitik, levering og returnering, kontakt og om os, **så** jeg kender mine rettigheder før køb.

**Acceptance Criteria**

- Siderne kan nås fra sidefoden på alle sider.
- Handelsbetingelserne beskriver 14 dages fortrydelsesret.

- **Traces to:** UC-11 i [UCD-001], epic [MIL-004]
- **Priority:** Must – Lovkrav (CN-003)
- **Size:** passer i én iteration

### US-001.16

**Som** administrator **vil jeg** logge ind med MFA, **så** administrationen er beskyttet mod overtagne adgangskoder.

**Acceptance Criteria**

- En administrator uden aktiveret MFA kan ikke åbne administrationsområdet.
- En kunde eller anonym bruger får adgang nægtet på alle administrationssider og -handlinger (sikkerhed).

- **Traces to:** UC-12 i [UCD-001], epic [MIL-007]
- **Priority:** Must – CN-012; mindste privilegium
- **Size:** passer i én iteration

### US-001.17

**Som** administrator **vil jeg** oprette, redigere og deaktivere produkter og varianter med pris, størrelse, farve og varenummer, **så** kataloget altid er korrekt.

**Acceptance Criteria**

- Varenummer er unikt; et dubleret varenummer afvises.
- En pris skal være større end 0 DKK.
- Et deaktiveret produkt forsvinder fra kataloget, men bevares i ordrehistorikken.
- Ændringen logges i audit-loggen med administrator og tidspunkt (sikkerhed).

- **Traces to:** UC-13 i [UCD-001], epic [MIL-007]
- **Priority:** Must – O3; uden katalogstyring intet salg
- **Size:** passer i én iteration

### US-001.18

**Som** administrator **vil jeg** uploade produktbilleder, **så** kunderne kan se tøjet.

**Acceptance Criteria**

- Kun JPEG, PNG og WebP op til 5 MB accepteres, kontrolleret på filens indhold (sikkerhed).
- Billeder gemmes med et nyt, genereret filnavn uden for webroden (sikkerhed).

- **Traces to:** UC-14 i [UCD-001], epic [MIL-007]
- **Priority:** Must – Produktbilleder er et krav for hvert produkt
- **Size:** passer i én iteration

### US-001.19

**Som** administrator **vil jeg** styre kategorier, størrelser og farver, **så** filtre og produkter bruger de samme værdier.

**Acceptance Criteria**

- En kategori, størrelse eller farve i brug kan ikke slettes, kun deaktiveres.

- **Traces to:** UC-15 i [UCD-001], epic [MIL-007]
- **Priority:** Should – Startværdier kan seedes; derfor ikke Must
- **Size:** passer i én iteration

### US-001.20

**Som** administrator **vil jeg** opdatere lageret for hver variant, **så** kunderne kun kan købe det, der findes.

**Acceptance Criteria**

- Lager kan ikke sættes under 0 eller under det reserverede antal.
- Ændringen logges i audit-loggen (sikkerhed).

- **Traces to:** UC-16 i [UCD-001], epic [MIL-007]
- **Priority:** Must – SC2; CN-010
- **Size:** passer i én iteration

### US-001.21

**Som** administrator **vil jeg** se ordrer og ændre deres status, **så** ordrerne bliver behandlet og sendt.

**Acceptance Criteria**

- Kun tilladte overgange accepteres (fx Betalt til Under behandling, Under behandling til Afsendt).
- En ordre kan ikke sættes til Betalt manuelt; kun webhooken gør det (sikkerhed).

- **Traces to:** UC-17 i [UCD-001], epic [MIL-007]
- **Priority:** Must – O3; ordrer skal kunne afvikles
- **Size:** passer i én iteration

### US-001.22

**Som** administrator **vil jeg** registrere fragtfirma og sporingsnummer for en ordre, **så** kunden kan følge sin pakke.

**Acceptance Criteria**

- Sporingsnummeret vises på kundens ordre under Mine ordrer.
- Registreringen sætter status til Afsendt.

- **Traces to:** UC-17 i [UCD-001], epic [MIL-007]
- **Priority:** Should – Kan klares med status alene i første uge efter lancering
- **Size:** passer i én iteration

### US-001.23

**Som** administrator **vil jeg** se basal salgsstatistik, **så** jeg kan måle efterspørgslen.

**Acceptance Criteria**

- Dashboardet viser omsætning, antal betalte ordrer, antal kunder og de 5 bedst sælgende produkter for en valgt periode.
- Tallene stemmer med ordredata (måler SC8).

- **Traces to:** UC-18 i [UCD-001], epic [MIL-007]
- **Priority:** Should – Måler den kritiske antagelse (SC8); kan læses fra databasen i nødstilfælde
- **Size:** passer i én iteration

## Won't now

Rabatkoder, gavekort, ønskelister, anmeldelser, Stripe Tax og levering uden for Danmark (jf. [BC-001] Out of Scope).

## INVEST Check

Alle 23 stories er uafhængige (afhængigheder ligger i milepælenes rækkefølge, ikke i stories), forhandlingsbare, værdifulde for kunde eller administrator, estimerbare, små nok til én iteration og testbare via Given/When/Then-kriterierne. Undtagelse: US-001.11 har Stripe som aktør (et eksternt system), fordi bekræftelsen af betalingen er et mål for det system og ikke for kunden.

---

[UCD-001]: ./use-case-diagram.md
[BC-001]: ./business-case.md
[MIL-001]: ./milestones/mil-001-krav-og-analyse.md
[MIL-002]: ./milestones/mil-002-arkitektur-sikkerhed-design.md
[MIL-003]: ./milestones/mil-003-teknisk-fundament.md
[MIL-004]: ./milestones/mil-004-katalog-og-kurv.md
[MIL-005]: ./milestones/mil-005-kundekonti.md
[MIL-006]: ./milestones/mil-006-betaling-ordrer-lager.md
[MIL-007]: ./milestones/mil-007-administration.md
[MIL-008]: ./milestones/mil-008-drift-og-lancering.md
