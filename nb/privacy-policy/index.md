---
layout: default
title: "Personvernerklæring"
permalink: /nb/privacy-policy/
lang: nb
---

*Dette er en oversettelse. Ved uoverensstemmelse gjelder den [engelske versjonen](https://etcho.github.io/poopify-legal/privacy-policy/).*

# Poopify - Personvernerklæring

**Ikrafttredelsesdato:** 21. oktober 2026
**Versjon:** 1.0

Denne personvernerklæringen forklarer hvilke personopplysninger Poopify-appen («Appen») behandler, hvorfor, og hvilke rettigheter du har. Den gjelder Appen på alle enheter og den valgfrie tjenesten Skysynkronisering.

## Sammendrag

- **Som standard forlater aldri helseregistreringene dine enheten din.** I lokal modus lagres alt du registrerer (toalettbesøk, menstruasjonssyklus, symptomer, notater, profiler) bare på telefonen din. Vi mottar det ikke.
- **Skysynkronisering er valgfritt.** Hvis du slår den på og gir uttrykkelig samtykke, lagres en kopi av registreringene dine i skyen (Google Firebase, i EU) slik at de kan synkroniseres mellom enhetene dine. Skysynkronisering gjøres tilgjengelig gradvis og **er kanskje ikke tilgjengelig i alle regioner**.
- **Vi selger aldri dataene dine, bruker aldri helseregistreringene dine til annonsering og deler dem aldri med noen til deres egne formål.**
- Appen viser annonser og bruker analyse og krasjrapportering fra Google. Disse tjenestene mottar enhetsidentifikatorer og informasjon om bruken av appen, **men ikke innholdet i helseregistreringene dine.**
- Du kan slå av Skysynkronisering, eksportere dataene dine eller slette skykontoen din når som helst, direkte i Appen (Meny > Personvern).

---

## 1. Hvem som er ansvarlig for dataene dine

Behandlingsansvarlig for personopplysningene dine er:

Everton Carvalho Leite, uavhengig utvikler, Rio de Janeiro, Brasil
E-post: **poopify.dev@gmail.com**

- **Kontakt for personvern / Encarregado (LGPD):** Everton Carvalho Leite, poopify.dev@gmail.com

## 2. Data som bare lagres på enheten din (lokal modus)

Når du bruker Appen uten Skysynkronisering, lagres følgende data **bare på enheten din**, i Appens private lagringsområde:
- registreringene du legger inn: dato og klokkeslett, egenskaper ved avføringen, symptomer, smerte, notater om medisiner og mat, hygienemetode, informasjon om menstruasjonssyklusen, notater i fritekst;
- profilene du oppretter (navn, ikon, valgfri fødselsdato) og innstillingene i Appen.

Vi har ikke tilgang til disse dataene. De sendes ikke til oss eller til noen tredjepart, bortsett fra i følgende tilfeller, som du selv styrer:
- **Eksport og deling:** når du eksporterer en sikkerhetskopi, CSV, JSON eller PDF, opprettes filen på enheten din og sendes bare dit du velger å dele den.
- **Android-sikkerhetskopi av enheten:** avhengig av enhetsinnstillingene kan Android ta med Appens data i enhetens egen sikkerhetskopi til Google-kontoen din. Denne sikkerhetskopien styres av Google og enhetsinnstillingene dine, ikke av oss.

## 3. Skysynkronisering (valgfri)

Skysynkronisering er en valgfri funksjon som gjøres tilgjengelig gradvis. Den **er kanskje ikke tilgjengelig i alle land eller regioner**, og der den ikke er tilgjengelig, viser ikke Appen den.

### 3.1 Hva vi behandler
Hvis du slår på Skysynkronisering, behandler vi:
- **Kontodata:** en unik kontoidentifikator og e-postadressen til kontoen du logger inn med (for eksempel Google-kontoen din), som håndteres av Firebase Authentication.
- **Helseregistreringene dine:** en kopi av registreringene og profilene som er beskrevet i punkt 2, **unntatt posisjonsdata**.
- **Tekniske synkroniseringsdata:** enhetsidentifikator generert av Appen, tidspunkter for endringer og synkroniseringsstatus.
- **Samtykkeregistrering:** hvilken versjon av personvernerklæringen og vilkårene for bruk du har godtatt, og når.
- **Signaler om appens integritet:** informasjon som bekrefter at forespørslene kommer fra en ekte kopi av Appen (Firebase App Check med Google Play Integrity).

### 3.2 Hvorfor og på hvilket rettslig grunnlag
- **Formål:** utelukkende for å lagre registreringene dine og synkronisere dem mellom enhetene som er logget inn på kontoen din, og for at du skal kunne gjenopprette dem på en ny enhet.
- **Rettslig grunnlag:** ditt **uttrykkelige samtykke** (GDPR art. 6(1)(a) og art. 9(2)(a); LGPD art. 7, I og art. 11, I; og tilsvarende regler i andre jurisdiksjoner). Kontodata og tekniske data behandles fordi de er nødvendige for å levere tjenesten du har bedt om (GDPR art. 6(1)(b); LGPD art. 7, V).
- Du kan **trekke samtykket tilbake når som helst** ved å slette skydataene dine i Appen (punkt 9). Å slå av Skysynkronisering alene stopper bare synkroniseringen: kopien som allerede ligger i skyen, blir liggende der til du sletter den, og Appen tilbyr å slette den når du slår av Skysynkronisering. Tilbaketrekking påvirker ikke behandling som har skjedd før den.
- Vi bruker **ikke** skydataene dine til analyse, annonsering, profilering, forskning, trening av kunstig intelligens eller noe annet formål enn å levere Skysynkronisering til deg.

### 3.3 Hvor dataene dine lagres
Data fra Skysynkronisering lagres på Google Cloud-servere i **EU** (Firestore multi-region «eur3»). Google er vår databehandler i henhold til Firebase Data Processing and Security Terms.

### 3.4 Hvem som har tilgang
- **Gjennom Appen, bare kontoen din.** Sikkerhetsregler på serverne hindrer at andre kontoer leser eller skriver dataene dine.
- **Utvikleren, bare i unntakstilfeller.** Dataene er kryptert under overføring og i hvile, men ikke ende-til-ende: teknisk sett kan de ses gjennom tjenestens administrasjonskonsoll. Konsollen er begrenset til utviklerkontoen, beskyttet med tofaktorautentisering, og tilgangen logges. Vi ser på skydataene dine bare hvis du uttrykkelig ber oss om hjelp med kontoen din, eller hvis loven krever det.
- **Google**, som leverandør av infrastrukturen vår, behandler dataene bare for å lagre dem på våre vegne.

### 3.5 Tilgjengelighet etter region
Skysynkronisering kan være utilgjengelig i enkelte land eller regioner av rettslige eller tekniske grunner. Hvis Skysynkronisering blir utilgjengelig der du er, stopper synkroniseringen, dataene på enhetene dine påvirkes ikke, og du kan fortsatt slette skykontoen og skydataene dine når som helst i Meny > Personvern.

## 4. Annonsering

- Appen viser annonser levert av **Google AdMob**. AdMob kan behandle annonse-ID-en til enheten din, IP-adressen og informasjon om annonser som er vist og klikket på.
- I EØS, Storbritannia og Sveits, og ellers der loven krever det, ber vi om samtykket ditt før annonser tilpasses, ved hjelp av Googles samtykkeverktøy. Du kan endre valget når som helst i Appens meny, under **Personvernvalg for annonser** (vises der dette valget gjelder).
- På Android kan du også tilbakestille eller slette annonse-ID-en din i enhetsinnstillingene.
- **Innholdet i helseregistreringene dine deles aldri med AdMob og brukes aldri til å velge annonser.**
- Hvis du kjøper «Fjern annonser», vises ikke annonser lenger.
- Mer informasjon: https://policies.google.com/technologies/partner-sites

## 5. Analyse og krasjrapporter

- Vi bruker **Google Analytics for Firebase** for å forstå hvordan Appen brukes (for eksempel hvilke skjermer som åpnes og hvilke funksjoner som brukes), og **Firebase Crashlytics** for å motta rapporter om krasj og feil.
- Disse tjenestene behandler en identifikator for Appens instans, informasjon om enhet og operativsystem, omtrentlig posisjon utledet fra IP-adressen (land og region) og brukshendelser.
- Brukshendelser registrerer **at** en funksjon ble brukt (for eksempel «en registrering ble opprettet»), **aldri innholdet** i det du registrerte.
- **Rettslig grunnlag:** vår berettigede interesse i å holde Appen i drift og forbedre den (GDPR art. 6(1)(f); LGPD art. 7, IX), eller samtykket ditt der loven krever det.
- Analytics er koblet til Google AdMob bare for å måle ytelsen og inntektene til annonsene som vises i Appen. **Analysedata brukes ikke til å tilpasse annonser** (annonsetilpasning og Google-signaler er slått av i Analytics-innstillingene våre) og deles ikke med andre annonsepartnere.
- **Oppbevaring:** data om analysehendelser oppbevares i 2 måneder, og analysedata på brukernivå i inntil 14 måneder. Krasjrapporter oppbevares i inntil 90 dager.

## 6. Kjøp

Kjøp (for eksempel «Fjern annonser») behandles av **Google Play**. Vi mottar bare opplysningene som trengs for å bekrefte kjøpet (for eksempel et kjøpstoken og status). Vi mottar ikke betalingsopplysningene dine. Googles personvernerklæring gjelder for betalingen.

## 7. E-post til kundestøtte

Hvis du sender oss e-post, behandler vi e-postadressen din og innholdet i meldingen bare for å svare deg, og vi oppbevarer samtalen som en oversikt over supporthistorikken vår, til du ber oss slette den. Ikke send helseopplysninger på e-post med mindre det er nødvendig.

## 8. Hvem vi deler data med

Vi selger ikke personopplysninger, og vi «deler» dem ikke for kontekstoverskridende adferdsbasert annonsering.

Vi bruker følgende tjenesteleverandører (databehandlere), som behandler data på våre vegne og etter våre instrukser, eller som selvstendig behandlingsansvarlige der det er oppgitt:

| Leverandør | Tjeneste | Data | Rolle |
|---|---|---|---|
| Google (Firebase Authentication, Cloud Firestore, App Check) | Skysynkronisering | Konto, data fra Skysynkronisering | Databehandler |
| Google (Analytics for Firebase, Crashlytics) | Analyse og krasjrapporter | Brukshendelser, enhetsdata, identifikatorer | Databehandler |
| Google (AdMob) | Annonsering | Annonse-ID, IP, interaksjon med annonser | Selvstendig behandlingsansvarlig for annonser, se punkt 4 |
| Google (Google Play) | Kjøp | Kjøpsdata | Selvstendig behandlingsansvarlig |

Vi kan også utlevere data når loven krever det, eller for å beskytte rettighetene, sikkerheten eller tryggheten til brukere eller Appen, men bare i den grad det er strengt nødvendig, og vi vil varsle deg når loven tillater det.

## 9. Dine valg og rettigheter

### 9.1 Tilgjengelig i Appen når som helst
- **Slå av Skysynkronisering:** dataene dine blir på enheten din, og Appen fortsetter å fungere i lokal modus.
- **Slett skykontoen og skydataene dine:** i Appen (Meny > Personvern > Slett en skysynkroniseringskonto, eller Meny > Skysynkronisering > Slett skykonto og data), eller på [https://etcho.github.io/poopify-legal/nb/delete-account/](https://etcho.github.io/poopify-legal/nb/delete-account/).
- **Eksporter dataene dine** (SQL-sikkerhetskopi, CSV, JSON, PDF), for innsyn og dataportabilitet.
- **Rett eller slett registreringer** direkte i Appen.

### 9.2 Dine rettigheter
Avhengig av hvor du bor, kan du ha rett til å: få innsyn i dataene dine; rette dem; slette dem; begrense eller protestere mot behandling; dataportabilitet; trekke tilbake samtykke; ikke bli gjenstand for avgjørelser som utelukkende er basert på automatisert behandling; og få vite hvem dataene deles med.
- **EU / EØS / Storbritannia (GDPR / UK GDPR):** alle rettighetene over. Du kan også klage til din lokale personvernmyndighet (i Norge Datatilsynet).
- **Brasil (LGPD, art. 18):** bekreftelse på behandling, innsyn, retting, anonymisering, sperring eller sletting av unødvendige data, portabilitet, sletting av data som behandles på grunnlag av samtykke, informasjon om deling, informasjon om muligheten for å nekte samtykke og konsekvensene av det, og tilbaketrekking av samtykke. Du kan også klage til ANPD (Autoridade Nacional de Proteção de Dados).
- **USA:** se punkt 11 og 12.
- **Andre land:** vi respekterer tilsvarende rettigheter etter lokal lov.

For å utøve en rettighet som ikke er tilgjengelig direkte i Appen, send e-post til **poopify.dev@gmail.com**. Vi svarer innen fristen som loven krever for hver type henvendelse (for eksempel inntil 15 dager for fullstendig bekreftelse og innsyn i dataene dine etter LGPD, og én måned etter GDPR, som i noen tilfeller kan forlenges etter GDPR). Vi kan måtte bekrefte at henvendelsen kommer fra kontoinnehaveren.

## 10. Hvor lenge vi oppbevarer data

| Data | Oppbevaring |
|---|---|
| Data i lokal modus | På enheten din til du sletter dem eller avinstallerer Appen |
| Data fra Skysynkronisering | Til du sletter skykontoen eller skydataene dine; eller, senest, til kontoen ikke har vært brukt av noen enhet på 24 måneder på rad; eller til Skysynkronisering opphører. Dataene på enhetene dine påvirkes ikke i noen av disse tilfellene |
| Slettede skydata | Fjernes umiddelbart fra våre aktive systemer; restkopier i Googles sikkerhetskopisystemer slettes innen fristene som er fastsatt i Google Clouds vilkår for sletting av data |
| Samtykkeregistreringer (hvilke versjoner av disse dokumentene du har godtatt, og når) | Lagres sammen med skysynkroniseringskontoen din og slettes sammen med den, eller når du sletter skydataene dine |
| Analyse / krasjrapporter | Se punkt 5 |
| E-post til kundestøtte | Se punkt 7 |

## 11. Tilleggsinformasjon for innbyggere i USA

- **Kategorier som samles inn:** identifikatorer (konto-ID, ID for Appens instans, annonse-ID, IP-adresse); internett- eller elektronisk aktivitet (brukshendelser i Appen); omtrentlig geografisk posisjon (fra IP, til analyse); **sensitive personopplysninger / forbrukerhelsedata** (bare med Skysynkronisering, se punkt 12); kommersiell informasjon (kjøpsstatus).
- Vi selger ikke personopplysninger og deler dem ikke for kontekstoverskridende adferdsbasert annonsering, og har ikke gjort det de siste 12 månedene.
- Vi bruker sensitive personopplysninger bare for å levere tjenesten du har bedt om, så retten til å begrense bruken er anvendt som standard.
- **California, Colorado, Connecticut, Virginia, Oregon, Texas og andre delstater med forbrukervernlover om personvern:** du har rett til å få vite, få innsyn i, rette og slette personopplysningene dine, og til ikke å bli diskriminert for å bruke disse rettighetene. Du kan klage på enhver avgjørelse om henvendelsen din ved å svare på svaret vårt.
- Vi samler ikke bevisst inn personopplysninger fra barn under 13 år gjennom skysynkroniseringskontoer (se punkt 13).

## 12. Personvernerklæring for forbrukerhelsedata (Washington, Nevada, Connecticut og lignende lover)

{% include nb/consumer-health-data.md %}

## 13. Barn

- Appen er en personlig helsedagbok og er ikke rettet mot barn.
- **Skysynkroniseringskontoer er bare for voksne** (18 år eller myndighetsalderen der du bor).
- Foreldre og verger kan bruke Appen til å føre registreringer om barna sine, i separate profiler. I så fall er forelderen eller vergen ansvarlig for opplysningene og samtykker på barnets vegne.
- Hvis du tror at et barn har opprettet en skysynkroniseringskonto, kontakt oss, så sletter vi den.

## 14. Sikkerhet

Vi beskytter dataene dine med tekniske og organisatoriske tiltak som står i forhold til hvor sensitive de er, blant annet:
- kryptering under overføring (TLS) og i hvile;
- serverregler som lar hver konto bare få tilgang til sine egne data;
- kontroll av at forespørslene kommer fra den ekte Appen;
- begrenset administrativ tilgang, beskyttet med tofaktorautentisering og logget;
- dataminimering (for eksempel synkroniseres aldri posisjonsdata);
- automatiserte tester av sikkerhetsreglene våre.

Ingen system er helt sikkert. Hvis en sikkerhetshendelse berører personopplysningene dine, varsler vi de kompetente myndighetene og deg, når og slik loven krever (for eksempel innen 72 timer til tilsynsmyndigheten etter GDPR).

## 15. Internasjonale overføringer

Vi er basert i Brasil, og leverandørene våre kan behandle data i andre land. Data fra Skysynkronisering lagres i EU. Når personopplysninger overføres internasjonalt, bygger vi på egnede garantier, som EU-kommisjonens standardkontraktsklausuler, EU-USA-rammeverket for personvern (Data Privacy Framework) der det gjelder, og mekanismene i art. 33 i LGPD, slik Google tilbyr dem i sine vilkår for databehandling.

## 16. Endringer i denne erklæringen

Vi varsler deg i Appen om vesentlige endringer før de trer i kraft. Hvis en endring påvirker hvordan vi behandler data fra Skysynkronisering, ber vi om samtykket ditt på nytt. Tidligere versjoner er fortsatt tilgjengelige på adressen til den engelske versjonen etterfulgt av versjonsnummeret (for eksempel https://etcho.github.io/poopify-legal/privacy-policy/1.0/).

Denne erklæringen kan oversettes til andre språk. Ved uoverensstemmelse mellom en oversettelse og den engelske versjonen gjelder den engelske versjonen, med mindre lovene i landet ditt krever noe annet.

## 17. Kontakt

E-post: **poopify.dev@gmail.com**

## Versjonshistorikk

| Versjon | Ikrafttredelsesdato | Endringer |
|---|---|---|
| 1.0 | 21. oktober 2026 | Første versjon |
