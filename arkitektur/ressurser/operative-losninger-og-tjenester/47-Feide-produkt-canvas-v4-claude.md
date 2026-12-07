# Produkt-canvas: Feide

## Navn
Feide

## Ressurs ID
SIKT-001

## Status/Livsfase
**Produksjon** - etablert nasjonal fellesløsning for innlogging og datadeling i utdannings- og forskningssektoren.

**Fakta:** Feide brukes på tvers av grunnopplæring, høyere utdanning og forskning. Sikt oppgir at løsningen brukes av rundt 1500 aktive digitale tjenester, med litt over én million innlogginger per hverdag og om lag 200 millioner innlogginger i året.

## Modenhet
**Høy funksjonell modenhet** - Feide er en innarbeidet nasjonal felleskomponent med bred sektordekning, stor bruk og moden teknisk dokumentasjon.
- Løsningen er i ordinær drift og har en etablert kundeportal, teknisk dokumentasjon, veikart og tydelige innføringsløp for vertsorganisasjoner og tjenesteleverandører.
- Feide støtter både ordinær innlogging, single sign-on, sterk autentisering og datadeling.
- Modenheten er høy som nasjonal innloggings- og datadelingstjeneste, men nytteverdien for den enkelte virksomhet avhenger av lokal identitetsforvaltning og datakvalitet hos vertsorganisasjonen.

## Kort beskrivelse
Feide er den nasjonale fellesløsningen for trygg innlogging og datadeling i utdannings- og forskningssektoren. Produktet gir elever, studenter, forskere, undervisere og ansatte én felles identitet som kan brukes på tvers av mange digitale tjenester. Feide er særlig relevant når sektoren trenger gjenbrukbar autentisering og kontrollert deling av brukeropplysninger mellom vertsorganisasjoner og tjenesteleverandører, uten at hver tjeneste må etablere egne lokale innloggingsløsninger og datamodeller.

Kontrollen over hvilke opplysninger en tjeneste får, ligger hos dataeier. I kundeportalen settes et tilgangsnivå per datakilde, og forespørsler fra tjenester godkjennes eller avslås der. Attributtgruppene som styrer hvilke opplysninger som utleveres, modereres av Sikt. Feide håndhever disse valgene når tjenesten ber om tilgang, og skiller seg dermed fra en ren identitetsleverandør som bare bekrefter hvem brukeren er.

## Kapabiliteter
- **Datautveksling og integrasjon: Dele data med andre** gjør det mulig å dele nødvendige identitets- og organisasjonsopplysninger fra vertsorganisasjonen til tilknyttede tjenester på en kontrollert måte.
- **Informasjonssikkerhet: Sikring av informasjonsflyt og datautveksling** beskytter påloggingsflyt, tokenutstedelse og overføring av brukeropplysninger mellom vertsorganisasjoner og tjenesteleverandører.
- **Digital tillit: Autentisering** er kjernefunksjonen og gjør det mulig å bekrefte identiteten til brukere på tvers av mange tjenester i sektoren.
- **Digital tillit: Tilgangskontroll** håndhever ved hvert innloggings- og datauttrekk hvilke tjenester som får hvilke opplysninger, etter tilgangsnivået dataeier har satt i kundeportalen: fri tilgang innvilges automatisk, mens nivåer som krever godkjenning må godkjennes eller avslås av dataeier før tjenesten slipper til.
- **Digital tillit: Tilgangsstyring** realiseres i kundeportalen, der dataeier setter tilgangsnivå per datakilde og godkjenner eller avslår forespørsler fra tjenester. Dette er forvaltningen av rettighetene som Tilgangskontroll deretter håndhever ved hver innlogging og hvert datauttrekk.

## Produktmål
**Primærkilder:** Feide `Om Feide`, Sikts tjenesteside for Feide og Feides prisside.

Dokumenterte mål:
- Være den nasjonale løsningen for trygg og enkel innlogging i utdanning og forskning.
- Tilrettelegge for sikker og enkel datadeling med ivaretatt personvern.
- Gi sektoren én felles innloggingsløsning i stedet for mange separate lokale løsninger.

Operative mål utledet fra de samme kildene:
- Redusere administrativt arbeid ved at bruker- og tjenesteforvaltning samles i én felles løsning.
- Gjøre det enklere for tjenesteleverandører å tilby sektorløsninger med en kjent og etablert innloggingsmekanisme.
- Heve sikkerhetsnivået i tjenester som behandler personopplysninger ved å tilby sterk autentisering og bedre kontroll over dataflyten.

## Brukerbehov
- Elever, studenter, forskere og ansatte trenger én trygg og enkel måte å logge inn på mange digitale tjenester.
- Vertsorganisasjoner trenger en felles identitets- og tilgangsløsning som reduserer lokal administrasjon.
- Tjenesteleverandører trenger standardiserte integrasjonsmønstre for autentisering og datadeling.
- Sektoren trenger sterkere kontroll på deling av brukeropplysninger enn det mange separate innloggingsløsninger gir.

## Hvem er brukerne og brukersegmentene
| Brukersegment | Primære behov | Bruksområde | Kommentar |
|---|---|---|---|
| Elever og studenter | Enkel og trygg innlogging | Tilgang til læringsressurser, prøver, opptak og administrative tjenester | Største sluttbrukergruppe |
| Forskere og ansatte | Stabil innlogging og riktig tilgang | Forskning, undervisning og administrasjon | Har ofte behov for sterk autentisering i enkelte tjenester |
| Vertsorganisasjoner | Samlet forvaltning av brukere og tjenester | Kundeportal, tilgangsstyring og lokal identitetsforvaltning | Skoler, kommuner, fylkeskommuner, universiteter og forskningsinstitutter |
| Tjenesteleverandører | Standard integrasjon mot sektoridentitet | Tilby digitale tjenester med Feide-innlogging | Trenger teknisk dokumentasjon og stabile protokoller |
| Brukere uten Feide-identitet | Komme inn i sektortjenester de har et reelt behov i | Foresatte som bruker skolens meldingstjeneste, internasjonale brukere og andre utenfor sektoren | Får ikke Feide-bruker. Feide har tilrettelagt for alternative innloggingsvalg, som ID-porten og HelseID, men tjenesten mottar da bare attributtene den valgte innloggingsmetoden gir |
| Sikt og samarbeidende forvaltere | Drift, videreutvikling og styring | Forvaltning, sikkerhet, veikart og sektorforankring | Sikt leverer tjenesten og samarbeider med Utdanningsdirektoratet om forvaltningen |

## Hovedfunksjoner
### Primære funksjoner
- Feide tilbyr felles innlogging på tvers av mange digitale tjenester. Det gjør løsningen relevant når brukeren skal bevege seg mellom flere tjenester i sektoren uten å håndtere ulike brukernavn og passord for hver enkelt.
- Feide støtter single sign-on. Denne funksjonen reduserer friksjon i brukerreisen fordi brukeren kan gå videre mellom tjenester uten å logge inn på nytt så lenge økten er gyldig.
- Feide legger til rette for kontrollert datadeling mellom vertsorganisasjoner og tjenesteleverandører. Det gjør at tjenester kan få tilgang til nødvendige opplysninger om bruker, tilhørighet og organisasjon på en mer standardisert måte.
- Feide tilbyr sterk autentisering for tjenester og brukergrupper som trenger høyere sikkerhetsnivå. Dette skiller Feide fra enklere påloggingsløsninger som bare bekrefter identitet med brukernavn og passord.
- Feide tilrettelegger for alternative innloggingsvalg for brukergrupper uten Feide-identitet. Foresatte er den tydeligste av disse gruppene: de har ikke Feide-bruker, men kan logge inn i sektortjenester med ID-porten eller HelseID der tjenesten har lagt til rette for det. Forskjellen er ikke bare hvilken knapp brukeren trykker på. En tjeneste som får en Feide-innlogging, mottar attributtene fra vertsorganisasjonen om tilhørighet og rolle; en tjeneste som får en ID-porten-innlogging, mottar bare det den innloggingsmetoden selv gir. Koblingen mellom en foresatt og riktig barn må derfor etableres et annet sted enn i Feide.
- Feide har kundeportal og administrasjonsfunksjoner for vertsorganisasjoner. Det gjør produktet til mer enn en ren påloggingsmekanisme, fordi organisasjonene også får et felles sted å administrere tjenester, tilganger og innstillinger.

### Typiske brukssituasjoner (generisk)
- Når flere digitale tjenester i utdannings- og forskningssektoren trenger felles innlogging.
- Når sektoren trenger single sign-on på tvers av mange leverandører og tjenesteflater.
- Når tjenester trenger kontrollert deling av identitets- og tilhørighetsdata fra vertsorganisasjoner.
- Når både sluttbrukere og tjenesteleverandører trenger en standardisert føderert identitetsmodell.

### Når Feide normalt ikke er førstevalg
- Når behovet er autorisasjon, representasjon eller policybasert tilgangsstyring som egen funksjon.
- Når behovet primært er meldingsformidling, hendelser eller dokumentdeling.
- Når konteksten ligger utenfor utdannings- og forskningssektorens fødererte identitetsøkosystem.

### Scope og avgrensning
| Inngår | Inngår ikke |
|---|---|
| Felles autentisering, single sign-on og datadeling | Lokal faglogikk i de tilknyttede tjenestene |
| Kundeportal og administrasjon for vertsorganisasjoner | Full lokal brukerkatalogforvaltning utenfor vertsorganisasjonen |
| Sterk autentisering for relevante tjenester og brukergrupper | Saksbehandling og domeneprosesser i tilknyttede systemer |
| Standard protokoller og teknisk dokumentasjon for integrasjon | Erstatning for alle lokale identitetskilder og HR-/elevsystemer |
| Tilrettelegging for alternative innloggingsvalg som ID-porten og HelseID | Feide-identitet til foresatte og andre utenfor sektoren, og koblingen mellom foresatt og barn |

## Veikart over kommende funksjonalitet
**Fakta:** Feide publiserer et kortsiktig veikart for de neste tolv månedene, og oppgir at dette oppdateres fortløpende når prioriteringer endrer seg. Feide videreutvikles også gjennom egne tiltak i Sikt.

**Deduksjon:** Videreutviklingen ser ut til å være konsentrert om sikkerhet, videreutvikling av datadeling og forbedringer i integrasjons- og administrasjonsløp, men detaljerte leveranser må hentes fra det publiserte veikartet og tiltaksbeskrivelsene.

## Forretningsverdi/Verdiforslag
### For sektoren
- Reduserer behovet for mange separate innloggingsløsninger i utdanning og forskning.
- Gir mer ensartet sikkerhetsnivå og bedre styring av identitetsdata.

### For vertsorganisasjoner
- Samler administrasjon av brukere, tjenester og tilganger i én løsning.
- Reduserer drifts- og supportkostnader sammenlignet med mange lokale påloggingsoppsett.

### For tjenesteleverandører
- Gir tilgang til en etablert nasjonal innloggingsmekanisme med moden dokumentasjon.
- Senker terskelen for å tilby tjenester til mange institusjoner i samme sektor.

### For sluttbrukere
- Gjør det enklere å bruke mange tjenester med samme identitet.
- Reduserer antall innlogginger og behovet for å huske flere sett med legitimasjon.

## Utfordringer og risiko
| Risikokategori | Konkret risiko | Håndtering |
|---|---|---|
| Juridisk | Feil deling av personopplysninger kan gi brudd på personvernregelverket | Tydelige datadelingsregler, minste nødvendige opplysninger og ansvarlig forvaltning hos vertsorganisasjonene |
| Teknisk | Feil i felles identitets- eller føderasjonsoppsett kan påvirke mange tjenester samtidig | Standardiserte integrasjoner, testmiljø, teknisk dokumentasjon og kontrollert endringsforvaltning |
| Sikkerhet | Uten sterk autentisering kan uvedkommende få tilgang til tjenester med sensitive opplysninger | Aktiv bruk av sterk autentisering, sikker økthåndtering og løpende sikkerhetsforbedringer |
| Leverandør/forvaltning | Sektoren blir avhengig av én nasjonal løsning og gode prioriteringer i forvaltningen | Åpen dokumentasjon, publisert veikart og tydelig rollefordeling mellom Sikt og sektoraktørene |
| Brukeropplevelse | Lokal datakvalitet og feil i identitetsgrunnlaget kan gi dårlig tilgang og feil brukeropplevelse | Bedre datakvalitet hos vertsorganisasjonene og gode administrative rutiner |

## Kanaler
- Feide: https://www.feide.no/om-feide
- Sikts tjenesteside: https://www.sikt.no/tjenester/feide
- Kundeportal: https://kunde.feide.no
- Teknisk dokumentasjon: https://docs.feide.no/
- Driftsmeldinger: https://www.feide.no/driftsmeldinger

## Plattform
Feide er en nasjonal føderert identitets- og datadelingsløsning for utdannings- og forskningssektoren.

**Fakta:**
- Teknisk dokumentasjon viser støtte for SAML 2.0, OpenID Connect og OAuth 2.0.
- Løsningen har egne administrative grensesnitt, datadelingsfunksjoner og tekniske referanser for tjenesteleverandører og vertsorganisasjoner.
- Feide tilbyr også sterk autentisering, inkludert tofaktorautentisering og innlogging via ID-porten i relevante løp.

**Ikke offentlig dokumentert i brukte kilder:** Full intern driftsarkitektur og detaljert plattformtopologi.

## Gjenbruk
**Høy gjenbruksverdi:**
- Feide er laget for å være en felles identitets- og datadelingskomponent som kan brukes av mange tjenester.
- Standardiserte protokoller og moden dokumentasjon gjør løsningen gjenbrukbar for både nye og eksisterende tjenester.
- Produktet reduserer behovet for at hver tjeneste utvikler egen autentiserings- og datadelingsmekanisme.

**Vanlige kombinasjoner med andre produkter:**
- Feide + ID-porten der tjenesteløp trenger samspill mellom sektorspesifikk og nasjonal autentisering.
- Feide + autorisasjonsløsning når autentisering må suppleres med rolle- og tilgangsstyring.
- Feide + sektorspesifikke fagsystemer og portaler der identitet og tilhørighet må fungere på tvers av mange tjenester.

**Kildekode:** Ikke offentlig dokumentert.

**Lisens:** Ikke offentlig dokumentert.

## Støtter arkitekturprinsipper
- **P4: Del og gjenbruk data** - Feide gjør det mulig å dele nødvendige bruker- og organisasjonsopplysninger kontrollert på tvers av tjenester.
- **P6: Lag digitale løsninger som støtter samhandling** - Feide gir et felles mønster for identitet og tilgang på tvers av mange aktører i sektoren.
- **P7: Sørg for tillit til oppgaveløsningen** - sikker autentisering, tilgangskontroll og beskyttet dataflyt er en del av selve løsningen.

## Finansiering
**Fakta:** Feide har publiserte prismodeller for vertsorganisasjoner i grunnopplæringen og for høyere utdanning og forskning.

**Ikke fullstendig offentlig dokumentert i brukte kilder:** Samlet finansieringsmodell for hele produktområdet og hvordan utviklingsmidler fordeles mellom sektorer og tiltak.

## Forvaltning/eier
| Ansvarsområde | Organisasjon / vurdering | Grunnlag |
|---|---|---|
| Produktansvar | Sikt | Feide og Sikt oppgir at Feide leveres av Sikt |
| Driftsansvar | Sikt | Feide framstår som driftet og forvaltet av Sikt |
| Budsjettansvar | Sikt, med sektorspesifikke prismodeller; Utdanningsdirektoratet har ansvar for betalingsmodellen i grunnopplæringen | Feides prisside |
| Styringsmodell | Sikt i samarbeid med Utdanningsdirektoratet om forvaltningen av tjenesten | Feides om-side |

## Lenke til dokumentasjon
- https://www.feide.no/om-feide
- https://www.sikt.no/tjenester/feide
- https://docs.feide.no/
- https://docs.feide.no/data_sharing/data_provider/managing_access_to_a_data_source.html
- https://www.feide.no/priser-vertsorganisasjoner
- https://www.feide.no/sterk-autentisering
- https://www.feide.no/ofte-stilte-sporsmal

## Kildegrunnlag brukt i utfyllingen
- Lokal fil: `config/templates/operative-ressurs-template.md`
- Lokal fil: `arkitektur/kapabiliteter/capabilities.yaml`
- Lokal fil: `arkitektur/prinsipper/principles.md`
- Lokal fil: `arkitektur/ressurser/produktnummerering.md`
- Lokal fil: `sources/links.md`
- Nettkilde: https://www.feide.no/om-feide (hentet 2026-03-18)
- Nettkilde: https://www.sikt.no/tjenester/feide (hentet 2026-03-18)
- Nettkilde: https://docs.feide.no/ (hentet 2026-03-18)
- Nettkilde: https://www.feide.no/priser-vertsorganisasjoner (hentet 2026-03-18)
- Nettkilde: https://www.feide.no/sterk-autentisering (hentet 2026-03-18)
- Nettkilde: https://www.feide.no/ofte-stilte-sporsmal (kontrollert 2026-10-02)

## Endringer fra forrige versjon

### Kapabilitetsoppdatering (2026-10-23, claude)
- Lagt til kapabilitetskobling til **Digital tillit: Tilgangsstyring**. `v3` beskrev allerede at dataeier setter tilgangsnivå per datakilde i kundeportalen og godkjenner eller avslår forespørsler, men koblet bare håndhevingen av dette, gjennom Tilgangskontroll. Forvaltningen av rettighetene er nå koblet for seg. Rollene til brukerne kommer fortsatt fra vertsorganisasjonenes egne brukerkataloger og forvaltes ikke i Feide.

### Analyseforbedringer
- Foresatte er skrevet inn som brukergruppe. `v2` nevnte dem ikke, og spørsmålet var om de i det hele tatt hører hjemme i beskrivelsen. Feide svarer selv på det: foresatte er en av gruppene uten Feide-identitet, og Feide har tilrettelagt for at de kan logge inn med ID-porten eller HelseID. Dette er altså ikke et fravær, men en dokumentert avgrensning med en dokumentert løsning ved siden av.
- Forskjellen mellom de to innloggingsveiene er gjort eksplisitt i `Hovedfunksjoner`: en Feide-innlogging gir tjenesten attributter om tilhørighet og rolle fra vertsorganisasjonen, mens en alternativ innlogging bare gir det den metoden selv leverer. Konsekvensen er skrevet ut, fordi den er det analytisk interessante: koblingen mellom en foresatt og riktig barn må etableres utenfor Feide.
- `Scope og avgrensning` skiller nå tilretteleggingen for alternative innloggingsvalg, som inngår, fra Feide-identitet til foresatte og fra selve koblingen foresatt–barn, som ikke gjør det.

### Tekstlige forbedringer
- Brukersegmenttabellen har fått en rad for brukere uten Feide-identitet, med foresatte, internasjonale brukere og andre utenfor sektoren.
- Henvisningen til `config/templates/produkt-canvas-template.md` i `Kildegrunnlag` er rettet til `config/templates/operative-ressurs-template.md`, som er det faktiske filnavnet.
- Øvrig tekst fra `v2` er beholdt uendret.
