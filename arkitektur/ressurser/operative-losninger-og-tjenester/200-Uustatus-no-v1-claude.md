# uustatus.no

## Navn
uustatus.no

## Ressurs ID
DIGDIR-075

## Status/Livsfase
**Aktiv** – løsningen er i drift og under videre utbygging.

**Fakta:** uustatus.no åpnet for pålogging 3. oktober 2022, og offentlige virksomheter har siden opprettet tilgjengelighetserklæringer der. Leverandørportalen ble lansert som ny funksjonalitet i mai 2025. Migreringen av leverandørvurderinger fra Feides skjemaløsning, som Sikt og Digdir samarbeider om, er ikke fullført: per midten av januar 2026 hadde bare 20 prosent av leverandørene logget inn for å stadfeste vurderingene sine, og mange vurderinger var derfor ikke synlige for offentlige virksomheter (Uutilsynet, «Korleis lage og oppdatere tilgjengelegheitserklæring?» og «Migrering av leverandørvurderinger fra Feide til uustatus.no»). Forsiden til uustatus.no oppgir fortsatt at migreringen «er godt i gang, men ikkje heilt i mål» (uustatus.no, hentet 2026-12-07).

## Modenhet
**Høy modenhet for tilgjengelighetserklæringer, middels for leverandørportalen.**

- Offentlige virksomheter har brukt løsningen siden 2022, og over 8000 erklæringer var opprettet i mai 2025 (Uutilsynet, pressemelding 27. mai 2025).
- Tilsynet kontrollerer løpende med en egenutviklet robot om virksomheter med tilgang har publisert og oppdatert erklæringen, med manuell kontroll av et utvalg (Uutilsynet, «Kontroll av publiserte tilgjengelighetserklæringer»).
- Alle ferdigstilte erklæringer publiseres som åpne data i JSON, med resultat per krav, og datasettet er registrert på data.norge.no (Uutilsynet, «Opne data frå tilgjengelegheitserklæringane»; data.norge.no).
- Leverandørportalen er drøyt et halvt år gammel, og migreringen fra Feides skjemaløsning er ikke fullført (Uutilsynet).

**Deduksjon:** Det svakeste leddet er leverandørsiden. Gjenbruksgevinsten forutsetter at leverandørene faktisk logger inn og stadfester vurderingene sine, og andelen som hadde gjort det i januar 2026 var lav. Erklæringsdelen er derimot moden: den er tatt i bruk i stor skala, er koblet til tilsyn med reaksjoner, og dataene publiseres åpent.

## Kort beskrivelse
uustatus.no er Digdirs sentrale løsning for tilgjengelighetserklæringer. Tilsynet for universell utforming av ikt (Uutilsynet), som er organisert under Digdir, har fagansvaret, og Digdir er oppgitt som ansvarlig for nettstedet. Offentlige virksomheter oppretter og publiserer her erklæringen om i hvilken grad nettstedene og appene deres oppfyller kravene til universell utforming. Private leverandører av ikt-løsninger kan opprette leverandørvurderinger som offentlige kunder kan bruke som grunnlag for egne erklæringer.

Løsningen er verktøyet som gjør kravet i `DIGDIR-070` (tilsyns- og regelverksvirkemiddelet for universell utforming av ikt) operativt: `DIGDIR-070` fastsetter og håndhever plikten til å ha en tilgjengelighetserklæring, mens uustatus.no er stedet erklæringen faktisk opprettes, oppdateres og publiseres, og datagrunnlaget tilsynet kontrollerer mot.

## Kapabiliteter
- **Tjenesteutvikling: Gjenbrukbare tjenester**
  Leverandørportalen lar en privat leverandør dokumentere én leverandørvurdering som flere offentlige kunder kan bruke som grunnlag for egne tilgjengelighetserklæringer, i stedet for at hver virksomhet vurderer den samme løsningen på nytt. Selve erklæringsløsningen er også en felles tjeneste: alle offentlige virksomheter bruker samme skjema og publiseringsløsning i stedet for å lage sine egne.
- **Datakilder: Åpne data**
  Alle ferdigstilte erklæringer publiseres som et åpent datasett i JSON, med virksomhet, ikt-løsning, samsvarsstatus og resultat for hvert enkelt krav. Datasettet er registrert på data.norge.no med lisensen CC0 og daglig oppdatering, slik at alle kan analysere status for universell utforming i offentlig sektor uten å be om tilgang.

**Vurdert og ikke tatt med:** `Digital tillit: Sporbarhet og innsyn` ble vurdert, men holdt utenfor. Beslutningen 2026-10-25 om at kapabiliteten gjelder innsynshåndtering og brukerens innsyn i egne data og logger – ikke alminnelig publisering av opplysninger – er samme grunn til at `06` eInnsyn ikke fikk koblingen. Tilgjengelighetserklæringer er generell, offentlig informasjon om en virksomhets status, ikke en innbyggers innsyn i egne data eller en logg over bruk, og realiserer derfor ikke kapabiliteten slik den nå er avgrenset. Den åpne publiseringen av erklæringene dekkes av `Datakilder: Åpne data`.

## Produktmål
**Deduksjon:** Målet er å gjøre det mulig for offentlig sektor å oppfylle plikten til å dokumentere status for universell utforming av ikt på én felles måte, å gi tilsynet et samlet datagrunnlag for kontroll, og å redusere dobbeltarbeid ved at leverandørers vurderinger kan gjenbrukes av flere kunder. Ikke funnet et eksplisitt formulert produktmål i kildene brukt her.

## Brukerbehov
Offentlige virksomheter har plikt til å dokumentere i hvilken grad nettsteder og apper oppfyller kravene til universell utforming, og til å oppdatere erklæringen minst én gang i året og etter større endringer. Private leverandører av ikt-løsninger til offentlig sektor har behov for å dokumentere løsningens tilgjengelighetsstatus én gang, i stedet for å svare på det samme fra hver enkelt kunde. Tilsynet har behov for et samlet og oppdatert grunnlag for kontroll og analyse, og innkjøpere, innbyggere, forskere og presse har behov for å kunne finne og sammenligne status på tvers av virksomheter.

## Hvem er brukerne og brukersegmentene

| Brukersegment | Primære behov | Bruksområde | Kommentar |
|---|---|---|---|
| Offentlige virksomheter | Oppfylle plikten til å ha tilgjengelighetserklæring | Opprette, publisere og årlig oppdatere erklæring for nettsteder og apper | Innlogging med ID-porten, organisasjonsnummer og PIN-kode |
| Private leverandører av ikt-løsninger | Dokumentere tilgjengelighet uten å gjenta vurderingen for hver kunde | Opprette leverandørvurdering i leverandørportalen | Gratis og frivillig; PIN-kode bestilles hos Uutilsynet |
| Innkjøpere i offentlig sektor | Sjekke dokumentert status for en løsning | Søke opp leverandørvurderinger når de er innlogget | Vurderingene er bare synlige for innloggede offentlige virksomheter |
| Uutilsynet | Følge opp etterlevelse | Robotkontroll, utvalg til tilsyn, statistikk og analyse, jf. `DIGDIR-070` | uustatus.no er datagrunnlaget tilsynet bygger på |
| Innbyggere, presse og forskere | Finne og analysere status for offentlige nettsteder og apper | Lese publiserte erklæringer, bruke oversikten på uutilsynet.no og det åpne datasettet | Datasettet har lisensen CC0 |

## Hovedfunksjoner
Den første hovedfunksjonen er **opprettelse og publisering av tilgjengelighetserklæringer**. Offentlige virksomheter logger inn i to trinn, først med ID-porten og deretter med organisasjonsnummer og PIN-kode, og fyller ut et skjema om type løsning, testresultat, tilbakemeldingsfunksjon og eget arbeid med universell utforming. Den ferdige erklæringen ligger på uustatus.no, og virksomheten lenker til den fra nettstedet eller appens nedlastingsside. Erklæringen skal oppdateres minst én gang i året og etter større endringer. Virksomheter med flere løsninger på samme rammeverk kan kopiere en produsert erklæring som utgangspunkt. Private virksomheter kan ikke lage erklæring.

Den andre er **leverandørvurderinger**. Private leverandører av ikt-løsninger logger inn med ID-porten, organisasjonsnummer og en PIN-kode de får fra Uutilsynet, og legger inn informasjon om løsningen og samsvar med WCAG-kravene. En offentlig virksomhet kan deretter velge «Basert på leverandørvurdering» når den lager en ny erklæring. Vurderingen er et grunnlag, ikke en ferdig erklæring: virksomheten må fortsatt gå gjennom skjemaet og er selv ansvarlig for det som publiseres. Leverandørvurderingen kan ikke publiseres eller lenkes til utenfor uustatus.no.

Den tredje er **datagrunnlag for tilsyn**. Tilsynet bruker erklæringene i kontroll, veiledning, statistikk og analyse. En robot sjekker løpende om virksomheter med tilgang til uustatus.no har publisert og oppdatert erklæringen, og manglende erklæring kan føre til pålegg og dagbøter.

Den fjerde er **åpne data og oversikt**. Alle ferdigstilte erklæringer publiseres som et åpent JSON-datasett med resultat per krav, og Uutilsynet publiserer en tabell over erklæringene som oppdateres hver natt, med antall besøk og markering av erklæringer som ikke er oppdatert på over ett år.

### Typiske brukssituasjoner (generisk)
- en offentlig virksomhet skal opprette eller oppdatere tilgjengelighetserklæringen for et nettsted eller en app
- en offentlig virksomhet tar i bruk en standardløsning og vil bygge erklæringen på leverandørens vurdering
- en leverandør av en ikt-løsning som brukes i offentlig sektor skal dokumentere løsningens tilgjengelighetsstatus for flere kunder samtidig
- en analytiker, forsker eller journalist vil sammenligne status for universell utforming på tvers av offentlige virksomheter
- tilsynet skal finne virksomheter som mangler erklæring eller ikke har oppdatert den

### Når uustatus.no normalt ikke er førstevalg
uustatus.no er ikke stedet for selve tilgjengelighetstestingen. Den faktiske WCAG-vurderingen gjør virksomheten eller leverandøren selv, med egne testprosedyrer og sjekklister som Uutilsynet publiserer separat; tilsynet tester ikke for virksomheten. uustatus.no er rapporterings- og publiseringsverktøyet, ikke testverktøyet.

Løsningen er heller ikke kanalen for å klage på manglende tilgjengelighet eller for selve tilsynssaken. Det håndteres av Uutilsynet som virkemiddel, beskrevet i `DIGDIR-070`. Private virksomheter som ikke leverer til offentlig sektor, har ingen bruk for løsningen.

### Scope og avgrensning
Inngår:
- opprettelse, oppdatering, kopiering og publisering av tilgjengelighetserklæringer for offentlig sektor
- leverandørvurderinger opprettet av private leverandører
- innlogging med ID-porten, organisasjonsnummer og PIN-kode
- erklæringsdataene som grunnlag for tilsynets kontroll og for det åpne datasettet

Inngår ikke:
- selve testingen av løsninger mot WCAG-kravene
- tilsyn, pålegg og sanksjoner, som ligger i `DIGDIR-070`
- regelverket som fastsetter kravene

## Veikart over kommende funksjonalitet
**Fakta:** Migrering av leverandørvurderinger fra Feides skjemaløsning til uustatus.no pågår og er ikke fullført (uustatus.no, hentet 2026-12-07). Uutilsynet skriver at det per i dag ikke finnes en åpen side for søk i alle erklæringer (Uutilsynet, «Slik bruker du leverandørportalen»).

**Ikke offentlig dokumentert:** Øvrige planer for videreutvikling av løsningen, og om en åpen søkeside er planlagt.

## Forretningsverdi/Verdiforslag
For offentlige virksomheter ligger verdien i ett felles sted å oppfylle dokumentasjonsplikten, med en fast struktur og en lenke som kan publiseres direkte, og i å kunne bygge erklæringen på leverandørens vurdering i stedet for å starte fra bunnen.

For private leverandører ligger verdien i å kunne dokumentere tilgjengelighetsstatus én gang og la flere kunder bruke vurderingen, i stedet for å svare på det samme fra hver enkelt kunde. Portalen er gratis.

For tilsynet ligger verdien i et samlet datagrunnlag som gjør robotkontroll av alle virksomheter mulig, i stedet for å oppsøke hvert nettsted.

For innbyggere, presse og forskere ligger verdien i å kunne finne og sammenligne status for offentlige nettsteder og apper, også maskinelt gjennom det åpne datasettet.

**Fakta med forbehold:** Ifølge pressemeldingen ved lanseringen av leverandørportalen sparer løsningen private leverandører og offentlig sektor for over 100 000 arbeidstimer i året, og digitaliserings- og forvaltningsministeren anslo en årlig effektivisering på 80 millioner kroner (Uutilsynet, pressemelding 27. mai 2025). Beregningsgrunnlaget er ikke publisert, og tallene er et anslag før migreringen fra Feide var gjennomført.

## Utfordringer og risiko

| Område | Risiko | Håndtering eller observasjon |
|---|---|---|
| Overgang | Gjenbruksgevinsten uteblir hvis leverandørene ikke stadfester vurderingene sine | Bare 20 prosent av leverandørene hadde logget inn per midten av januar 2026; nyere tall er ikke publisert |
| Tilgang | PIN-koden bestilles per e-post eller sendes i brev, ikke selvbetjent | Kildene beskriver to ulike utsendinger (e-post etter forespørsel og brev i Altinn ved migreringen) |
| Kvalitet | Erklæringen er en egenerklæring, og leverandørvurderinger kan bli brukt uten kontroll av innholdet | Den offentlige virksomheten er ansvarlig for erklæringen den publiserer. Om Uutilsynet kvalitetssikrer leverandørvurderinger, er ikke offentlig dokumentert |
| Brukervennlighet | Skjemaet er ikke responsivt, og Uutilsynet anbefaler PC | Oppgitt i veiledningen; ikke offentlig dokumentert om dette skal rettes |
| Juridisk | Leveransesikkerhet og driftsavtale for løsningen | Ikke offentlig dokumentert |

## Kanaler
uustatus.no er innloggings- og publiseringskanalen for både offentlige virksomheter og leverandører. Veiledning, oversikten over erklæringer og WCAG-sjekklister ligger på uutilsynet.no. De åpne dataene lastes ned fra data.uutilsynet.no og er beskrevet på data.norge.no. Pålegg fra tilsynet sendes via eFormidling eller til Altinn, og PIN-kodene ved migreringen fra Feide ble sendt i Altinn.

## Plattform
**Ikke offentlig dokumentert:** Teknisk plattform, drift og infrastruktur for uustatus.no. Innlogging skjer med ID-porten.

## Gjenbruk
Kjernefunksjonen i leverandørportalen er gjenbruk: én leverandørvurdering kan brukes av flere offentlige kunder, i stedet for at hver kunde vurderer samme løsning på nytt. Erklæringsdataene gjenbrukes også utenfor løsningen, av tilsynet og gjennom det åpne datasettet.

### Vanlige kombinasjoner med andre produkter
- `DIGDIR-070` Tilsyn og kontroll med regelverk for universell utforming av ikt, som fastsetter og håndhever kravet uustatus.no gjør operativt.
- `DIGDIR-001` ID-porten, som første trinn i innloggingen.
- `DIGDIR-007` eFormidling, som kanal for pålegg fra tilsynet.
- `DIGDIR-014` data.norge.no, der det åpne datasettet er beskrevet.
- `SIKT-001` Feide, der leverandørvurderingene tidligere lå og migreres fra.

**Kildekode:** Ikke offentlig dokumentert.

**Lisens:** Ikke offentlig dokumentert for selve løsningen. Det åpne datasettet har lisensen CC0 1.0 (data.norge.no).

## Støtter arkitekturprinsipper
- **P4: Del og gjenbruk data**
  Erklæringene publiseres som et åpent, maskinlesbart datasett med resultat per krav, slik at tilsyn, forskere og andre kan bruke de samme dataene uten å samle dem inn på nytt.
- **P5: Del og gjenbruk løsninger**
  Alle offentlige virksomheter bruker samme erklæringsløsning, og leverandørvurderinger opprettes én gang og brukes som grunnlag av flere offentlige kunder.

Spenningen ligger i tilgangen for leverandører: en PIN-kode som må bestilles per e-post eller sendes i brev, er en manuell inngang, og den lave andelen leverandører som hadde logget inn i januar 2026 viser at dette kan bremse hvor raskt gjenbruket tar seg opp.

## Finansiering
**Ikke offentlig dokumentert.** Leverandørportalen er gratis for leverandørene (Uutilsynet).

## Forvaltning/eier

| Ansvarsområde | Organisasjon / vurdering | Grunnlag |
|---|---|---|
| Faglig og forvaltningsansvar | Tilsynet for universell utforming av ikt, organisert under Digdir | uutilsynet.no; samme forvalter som `DIGDIR-070` |
| Ansvarlig for nettstedet | Digitaliseringsdirektoratet | uustatus.no |
| Migrering fra Feide | Sikt og Digdir i samarbeid | uutilsynet.no |
| Driftsansvar | Ikke offentlig dokumentert | – |
| Budsjettansvar | Ikke offentlig dokumentert | – |
| Klageorgan for pålegg og dagbøter | Digitaliserings- og forvaltningsdepartementet | uutilsynet.no |

## Lenke til dokumentasjon
- uustatus.no: https://uustatus.no/
- Om tilgjengelighetserklæring: https://www.uutilsynet.no/tilgjengelighetserklaering/tilgjengelighetserklaering/1127
- Korleis lage og oppdatere tilgjengelegheitserklæring: https://www.uutilsynet.no/tilgjengelighetserklaering/korleis-lage-og-oppdatere-tilgjengelegheitserklaering/1131
- Leverandørportal: https://www.uutilsynet.no/tilgjengelighetserklaering/leverandorportal/2886
- Slik bruker du leverandørportalen: https://www.uutilsynet.no/tilgjengelighetserklaering/slik-bruker-du-leverandorportalen/2880
- Åpne data fra tilgjengelighetserklæringene: https://www.uutilsynet.no/innsikt-og-analyse/opne-data-fra-tilgjengelegheitserklaeringane/3076
- Datasettet på data.norge.no: https://data.norge.no/en/datasets/3f80c27a-c22c-36bf-b89b-2bdd7df2c6f4/tilgjengelighetserklaeringar-med-resultat
- Uutilsynet: https://www.uutilsynet.no/

## Kildegrunnlag brukt i utfyllingen
Hentet 2026-10-29:
- uustatus.no, forside: https://uustatus.no/
- Uutilsynet, Tilgjengelighetserklæring: https://www.uutilsynet.no/tilgjengelighetserklaering/tilgjengelighetserklaering/1127

Hentet 2026-12-07:
- uustatus.no, forside: https://uustatus.no/
- Uutilsynet, Om tilgjengelegheitserklæring (sist endret 4. februar 2026): https://www.uutilsynet.no/tilgjengelighetserklaering/om-tilgjengelegheitserklaering/1128
- Uutilsynet, Korleis lage og oppdatere tilgjengelegheitserklæring? (sist endret 27. mai 2025): https://www.uutilsynet.no/tilgjengelighetserklaering/korleis-lage-og-oppdatere-tilgjengelegheitserklaering/1131
- Uutilsynet, Leverandørportal: https://www.uutilsynet.no/tilgjengelighetserklaering/leverandorportal/2886
- Uutilsynet, Slik bruker du leverandørportalen (sist endret 7. oktober 2025): https://www.uutilsynet.no/tilgjengelighetserklaering/slik-bruker-du-leverandorportalen/2880
- Uutilsynet, Migrering av leverandørvurderinger fra Feide til uustatus.no (opprettet 19. januar 2026): https://www.uutilsynet.no/tilgjengelighetserklaering/migrering-av-leverandorvurderinger-fra-feide-til-uustatusno/3135
- Uutilsynet, Kontroll av publiserte tilgjengelighetserklæringer (sist endret 13. mars 2025): https://www.uutilsynet.no/tilsyn/kontroll-av-publiserte-tilgjengelighetserklaeringer/2815
- Uutilsynet, Opne data frå tilgjengelegheitserklæringane (opprettet 11. februar 2026): https://www.uutilsynet.no/innsikt-og-analyse/opne-data-fra-tilgjengelegheitserklaeringane/3076
- Uutilsynet, Finn ei tilgjengelegheitserklæring (opprettet 15. april 2026): https://www.uutilsynet.no/innsikt-og-analyse/finn-ei-tilgjengelegheitserklaering/3145
- Uutilsynet, Pressemelding: Ny løysing for leverandørar gir milliongevinst (27. mai 2025): https://www.uutilsynet.no/tilgjengelighetserklaering/pressemelding-ny-loysing-leverandorar-gir-milliongevinst/2892
- data.norge.no, Tilgjengelegheitserklæringar med resultat: https://data.norge.no/en/datasets/3f80c27a-c22c-36bf-b89b-2bdd7df2c6f4/tilgjengelighetserklaeringar-med-resultat

Lokale kilder:
- `arkitektur/ressurser/rammer-og-virkemidler/150-Tilsyn-og-kontroll-universell-utforming-av-ikt-v2-claude.md`
- `arkitektur/ressurser/operative-losninger-og-tjenester/200-Uustatus-no-v0-claude.md`
