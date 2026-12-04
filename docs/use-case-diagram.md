# Use Case Diagram – wickien webshop

## Metadata
| Key | Value |
| --- | --- |
| ID | UCD-001 |
| CrossReference | [SA-001], [BC-001], [US-001] |
| Language | da |
| Domain | marketing |

## Version History
| Date | Status | Author | Reviewer | Change | Commit |
| --- | --- | --- | --- | --- | --- |
| 2026-12-04 | Proposed | S02 | S02 (AI, not independent) | Initial version | pending |

---

## Purpose and Scope

Systemgrænsen er wickien-webshoppen: den offentlige butik (katalog, kurv, konti, betaling og ordrer) og det beskyttede administrationsområde. Stripe (betaling) og e-mailtjenesten (transaktionsmails) er eksterne systemer uden for grænsen. Diagrammet viser aktørernes mål i MVP'en (minimum viable product) og stammer fra [US-001] og stakeholderne i [SA-001].

## Diagram

```plantuml
@startuml
left to right direction
skinparam packageStyle rectangle
actor "Kunde" as K <<Actor>>
actor "Administrator" as A <<Actor>>
actor "Stripe" as S <<System>>
actor "E-mailtjeneste" as E <<System>>

rectangle "wickien webshop" {
  usecase "UC-01 Find produkter" as UC01
  usecase "UC-02 Vælg variant" as UC02
  usecase "UC-03 Administrer kurv" as UC03
  usecase "UC-04 Opret konto" as UC04
  usecase "UC-05 Log ind" as UC05
  usecase "UC-06 Nulstil adgangskode" as UC06
  usecase "UC-07 Rediger profil" as UC07
  usecase "UC-08 Betal ordre" as UC08
  usecase "UC-09 Bekræft betaling" as UC09
  usecase "UC-10 Se mine ordrer" as UC10
  usecase "UC-11 Læs butiksinformation" as UC11
  usecase "UC-12 Log ind som administrator" as UC12
  usecase "UC-13 Administrer produkter" as UC13
  usecase "UC-14 Upload produktbilleder" as UC14
  usecase "UC-15 Administrer stamdata" as UC15
  usecase "UC-16 Administrer lager" as UC16
  usecase "UC-17 Behandl ordrer" as UC17
  usecase "UC-18 Se salgsstatistik" as UC18
}

K --> UC01
K --> UC02
K --> UC03
K --> UC04
K --> UC05
K --> UC06
K --> UC07
K --> UC08
K --> UC10
K --> UC11
UC08 ..> UC05 : <<include>>
UC08 --> S
S --> UC09
UC09 --> E
UC04 --> E
UC06 --> E
UC14 ..> UC13 : <<extend>>

A --> UC12
A --> UC13
A --> UC15
A --> UC16
A --> UC17
A --> UC18
@enduml
```

Krydsninger: layoutet er ikke renderet og talt endnu, fordi projektet ikke har en PlantUML-server (`PlantUML server` i registret er ikke sat). Opstillingen med kundens mål til venstre, administratorens nederst og de eksterne systemer til højre er valgt for at undgå krydsninger; antallet bekræftes ved første rendering.

## Actor Table

| Actor | Stereotype | Stakeholder ID (SA) | Goals (use cases) |
| --- | --- | --- | --- |
| Kunde | `<<Actor>>` | S03 | UC-01, UC-02, UC-03, UC-04, UC-05, UC-06, UC-07, UC-08, UC-10, UC-11 |
| Administrator | `<<Actor>>` | S04 | UC-12, UC-13, UC-14, UC-15, UC-16, UC-17, UC-18 |
| Stripe | `<<System>>` | S05 | UC-08 (støtteaktør), UC-09 (primær aktør) |
| E-mailtjeneste | `<<System>>` | S06 | UC-04, UC-06, UC-09 (støtteaktør) |

## Use Case Table

| Use Case | Actor(s) | Goal | Story | Priority |
| --- | --- | --- | --- | --- |
| UC-01 Find produkter | Kunde | Gennemse, søge, filtrere og sortere katalog | US-001.01, US-001.02 | Must – kernen i salget |
| UC-02 Vælg variant | Kunde | Se produktdetaljer og vælge størrelse og farve | US-001.03 | Must – nødvendig for køb |
| UC-03 Administrer kurv | Kunde | Lægge i kurv, ændre antal, fjerne og se total med fragt | US-001.04, US-001.05 | Must – del af købsflowet |
| UC-04 Opret konto | Kunde, E-mailtjeneste | Registrere sig og verificere e-mail | US-001.06 | Must – fast krav før køb |
| UC-05 Log ind | Kunde | Logge ind og ud | US-001.07 | Must – forudsætning for køb |
| UC-06 Nulstil adgangskode | Kunde, E-mailtjeneste | Få ny adgangskode via e-mail | US-001.08 | Must – specifikationskrav |
| UC-07 Rediger profil | Kunde | Rette profil og leveringsadresse | US-001.09 | Should – adresse kan tastes i Checkout |
| UC-08 Betal ordre | Kunde, Stripe | Betale kurven via Stripe Checkout | US-001.10 | Must – O1, O2 |
| UC-09 Bekræft betaling | Stripe, E-mailtjeneste | Få ordren bekræftet efter gennemført betaling | US-001.11, US-001.12 | Must – SC2, SC3 |
| UC-10 Se mine ordrer | Kunde | Følge egne ordrer og status | US-001.13 | Must – specifikationskrav |
| UC-11 Læs butiksinformation | Kunde | Skifte sprog og læse betingelser, privatliv, levering, kontakt og om os | US-001.14, US-001.15 | Must – lovkrav og sprogkrav |
| UC-12 Log ind som administrator | Administrator | Logge ind med MFA | US-001.16 | Must – CN-012 |
| UC-13 Administrer produkter | Administrator | Oprette, rette og deaktivere produkter og varianter | US-001.17 | Must – O3 |
| UC-14 Upload produktbilleder | Administrator | Tilføje billeder til et produkt | US-001.18 | Must – billeder er krav |
| UC-15 Administrer stamdata | Administrator | Styre kategorier, størrelser og farver | US-001.19 | Should – startværdier kan seedes |
| UC-16 Administrer lager | Administrator | Opdatere lager pr. variant | US-001.20 | Must – SC2 |
| UC-17 Behandl ordrer | Administrator | Ændre ordrestatus og registrere forsendelse | US-001.21, US-001.22 | Must – ordrer skal afvikles |
| UC-18 Se salgsstatistik | Administrator | Se omsætning, ordrer, kunder og topprodukter | US-001.23 | Should – måler SC8 |

## Relationships

| Relationship | Justification |
| --- | --- |
| UC-08 Betal ordre `<<include>>` UC-05 Log ind | Kunden skal altid være logget ind med verificeret e-mail for at betale (fast krav). |
| UC-14 Upload produktbilleder `<<extend>>` UC-13 Administrer produkter | Billedupload er en valgfri udvidelse, mens et produkt redigeres. |

## Role Matrix

Forslag til godkendelse af Product Owner (S01). Rollerne er bygget af aktørerne efter mindste privilegium; administratoren er en separat rolle og arver ikke kundens data. Matrixen siger, hvilken rolle der må udføre hvilken use case, ikke hvilke data rollen må se (det afgøres i ADR for autorisation i [MIL-002]).

| Use Case | Gæst (ikke logget ind) | Kunde | Administrator |
| --- | --- | --- | --- |
| UC-01 Find produkter | Ja | Ja | Ja |
| UC-02 Vælg variant | Ja | Ja | Ja |
| UC-03 Administrer kurv | Ja | Ja | Nej |
| UC-04 Opret konto | Ja | Nej | Nej |
| UC-05 Log ind | Ja | Ja (log ud) | Nej (bruger UC-12) |
| UC-06 Nulstil adgangskode | Ja | Ja | Ja |
| UC-07 Rediger profil | Nej | Ja (kun egen) | Nej |
| UC-08 Betal ordre | Nej | Ja (kun verificeret e-mail) | Nej |
| UC-10 Se mine ordrer | Nej | Ja (kun egne) | Nej |
| UC-11 Læs butiksinformation | Ja | Ja | Ja |
| UC-12 Log ind som administrator | Nej | Nej | Ja (med MFA) |
| UC-13 – UC-18 Administration | Nej | Nej | Ja |

UC-09 Bekræft betaling udføres kun af Stripe via signeret webhook og er ikke knyttet til en brugerrolle. Delte use cases: UC-01, UC-02, UC-06 og UC-11 deles af flere roller. Administratorrollen kræver godkendelse af S01, før en konto får den.

---

[SA-001]: ./stakeholder-analysis.md
[BC-001]: ./business-case.md
[US-001]: ./user-stories.md
[MIL-002]: ./milestones/mil-002-arkitektur-sikkerhed-design.md
