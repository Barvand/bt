# Bergens Tidende – Abonnementsside

En responsiv prototype av en ny abonnementsside for Bergens Tidende (BT), utviklet som en del av en caseoppgave for stillingen som Experimentation Specialist.

**HTML og CSS · Mobil først · UX og konvertering · A/B-testing**

## Om prosjektet

Målet er å gjøre det enklere for kunden å finne og velge riktig abonnement, samtidig som alle abonnementsproduktene og valgmulighetene beholdes.

Dagens abonnementsside gir god informasjon om produktene, men etter min vurdering får kunden relativt lite veiledning i selve valget. Jeg ønsket derfor å skape et tydeligere visuelt hierarki, gjøre produktforskjellene enklere å forstå og samle kjøpsprosessen rundt én tydelig knapp.

Jeg har også laget to varianter av prisvisningen for å undersøke om måten prisen presenteres på kan påvirke både abonnementssalg og kundeverdi over tid.

## Se prototypen

| Variant                       | Beskrivelse                      |
| ----------------------------- | -------------------------------- |
| [Variant A](./index.html)     | Introduksjonstilbudet fremheves. |
| [Variant B](./variant-b.html) | Ordinær månedspris fremheves.    |

Åpne `index.html` i en moderne nettleser, eller bruk en lokal utviklingsserver, for eksempel Live Server i VS Code. Ingen installasjon av avhengigheter eller byggeprosess er nødvendig.

Demo-linjen øverst gjør det mulig å bytte mellom variantene. Den er kun til demonstrasjon og skal ikke inngå i en reell A/B-test.

## Målgruppe

BT har et strategisk fokus på aldersgruppen 25–40 år, ifølge et [intervju med sjefredaktør Trond Olav Skrunes i Medier24](https://www.m24.no/bergens-tidende-digitale-abonnenter-media-city-bergen/bt-bygger-om-i-disse-dager-er-det-litt-kaos/922349) fra 26. mai 2026.

Det betyr ikke nødvendigvis at denne aldersgruppen utgjør flertallet av besøkende på abonnementssiden. Jeg har derfor valgt et moderne, mobilvennlig og gjenkjennelig design som skal være enkelt å bruke uavhengig av alder. Ungdomstilbudene har fått en tydelig plass, uten å dominere siden.

## Designvalg og begrunnelse

| Designvalg                         | Begrunnelse                                                                                                                                                                         |
| ---------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Tydeligere produkthierarki**     | Standard fremheves med et blått anbefalingsbanner og er forhåndsvalgt. Målet er å gi kunden et naturlig utgangspunkt uten å begrense valgfriheten.                                  |
| **Standard i midten på desktop**   | Plasseringen mellom Basis og Full tilgang gjør det enklere å vurdere Standard som et alternativ mellom lav pris og flere fordeler. Dette bygger på hypotesen om kompromisseffekten. |
| **Tydelige prisforskjeller**       | Full tilgang viser hva oppgraderingen koster og hva den gir: 80 kr mer per måned enn Standard, før eventuelle rabatter og tillegg. Basis merkes som laveste månedspris. |
| **Én tydelig kjøpsknapp**          | Kunden velger abonnement, konfigurerer eventuelle tillegg og går videre. Knappen og prisoppsummeringen følger valget. Målet er å gjøre neste steg tydeligere.                       |
| **Separate tilleggsvalg**          | E-avis og aldersrabatt er skilt fra produktkortene for å gjøre hovedvalget enklere. Betalte tillegg er ikke forhåndsvalgt.                                                          |
| **Gradvis visning av informasjon** | På mobil vises de viktigste produktforskjellene og prisene først. Utfyllende fordeler, nyhetskilder og sammenligning kan vises ved behov.                                           |
| **Synlige ungdomstilbud**          | BT U25 og rabatten for 25–29-åringer er plassert nær kjøpshandlingen, slik at relevante tilbud er lettere å oppdage.                                                                |
| **Tydelig prisinformasjon**        | Både introduksjonspris, ordinær månedspris og automatisk fornyelse vises i begge varianter. Kunden skal vite hva abonnementet koster etter tilbudsperioden.                         |
| **Gjenkjennelig visuelt uttrykk**  | BTs lyseblå bakgrunn, blå aksentfarge og redaksjonelle typografi er videreført. Jeg ønsket å modernisere kjøpsopplevelsen uten å endre merkevarens identitet.                       |

Anbefalingen av Standard er inspirert av produktfordelingen i caseoppgaven. Det er ikke dokumentert at Standard er det mest lønnsomme abonnementet eller det beste valget for alle. Anbefalt og valgt abonnement har derfor egne visuelle markeringer, og kunden kan enkelt velge et annet produkt.

Designvalgene er hypoteser som bør valideres, ikke dokumenterte konverteringsforbedringer.

## Mobil og desktop

Prototypen er bygget med mobil som førsteprioritet.

På mobil vises kompakte abonnementskort med navn, pris og sentrale produktforskjeller. Standard vises først, deretter Full tilgang og Basis, slik at oppgraderingen vises før det rimeligere alternativet. Nyhetskildene i Full tilgang vises i en utvidbar seksjon. Det valgte kortet viser flere detaljer. En oppsummering med kjøpsknapp følger produktdelen ved hjelp av `position: sticky`.

På desktop vises Basis, Standard og Full tilgang side om side. CSS Grid og `subgrid` brukes for å holde priser, produktforskjeller og fordeler på linje, slik at abonnementene er lettere å sammenligne.

## To prisvarianter

|                      | Variant A – Introduksjonspris                       | Variant B – Ordinær pris                                                               |
| -------------------- | --------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Hovedpris (Standard) | **1 kr første måned**                               | **299 kr/md.**                                                                         |
| Sekundær pris        | Deretter 299 kr/md.                                 | Første måned 1 kr.                                                                     |
| Hypotese             | Lav introduksjonspris kan senke terskelen for kjøp. | Tydeligere ordinær pris kan bidra til riktigere prisforventninger og flere fornyelser. |

Produkter, priser, tilbud, anbefaling, kjøpsflyt og øvrig design er ment å være identiske. Kun prisens visuelle plassering og fremheving varierer. Begge variantene viser de samme prisvilkårene.

## Forslag til testing

Jeg ville først gjennomført en kort brukertest på mobil og desktop for å undersøke om kunden forstår forskjellene mellom abonnementene, finner ungdomstilbudene og vet hva abonnementet vil koste etter første måned.

Deretter ville jeg testet redesignet mot dagens landingsside, og sammenlignet de to nye prisvariantene for å isolere effekten av prisvisningen. Ved tilstrekkelig trafikk kan dette gjennomføres som en A/B/C-test. Alternativt kan det gjennomføres som to separate A/B-tester. I en direkte test av de to nye variantene ville jeg fordelt besøkende tilfeldig 50/50, med stabil gruppetilhørighet.

| Måleparameter                                  | Hva ønsker jeg å undersøke?                                                         |
| ---------------------------------------------- | ----------------------------------------------------------------------------------- |
| Konverteringsrate                              | Fullførte betalte abonnement per besøkende i testgruppen.                           |
| Fullføringsrate i kjøpsprosessen               | Hvor mange som fullfører etter å ha startet bestillingen.                           |
| Produktfordeling                               | Om designet påvirker hvilke abonnementer som velges.                                |
| Tidlige oppsigelser og første fornyelse        | Om kundene fortsetter etter introduksjonsperioden.                                  |
| Inntekt per besøkende etter 30, 60 og 90 dager | Hvilken variant som skaper størst inntekt over tid, også når besøkende ikke kjøper. |

BT U25-aktiveringer rapporteres separat fra betalte abonnementer. Mobil og desktop kan også analyseres hver for seg dersom datagrunnlaget er tilstrekkelig.

Før testen bør man definere hovedmål, ønsket minste effekt, nødvendig utvalgsstørrelse og testperiode. Dersom langsiktig inntekt er hovedmålet, ville jeg foreslått inntekt per besøkende etter 90 dager som beslutningsgrunnlag, med konvertering og fornyelser som støttemål. Alle grupper må få like lang oppfølgingstid.

**Flest nye abonnement er ikke nødvendigvis det beste kommersielle resultatet.** En variant med lavere konvertering kan fortsatt skape høyere inntekt dersom flere kunder fortsetter å betale.

## Teknisk løsning

Prototypen bruker semantisk HTML og ren CSS, uten JavaScript, rammeverk eller backend.

- CSS Grid, Flexbox, `subgrid` og mobile-first media queries for responsiv layout.
- Radioknapper, avkrysningsbokser, `:checked` og `:has()` for produktvalg, faner, tilleggsvalg og prisoppsummering.
- Native `details` / `summary` for utvidbar informasjon.
- To HTML-filer med felles, modulær CSS for å holde variantene konsistente.

```text
v3/
├── index.html          # Variant A
├── variant-b.html      # Variant B
├── README.md
└── css/
    ├── styles.css      # Hovedfil
    ├── fonts.css
    ├── base.css
    ├── buttons.css
    ├── header.css
    ├── tabs.css
    ├── plans.css
    ├── checkout.css
    ├── switch.css
    ├── compare.css
    ├── why.css
    ├── footer.css
    └── demo.css
```

Bruk av native HTML-elementer gjør det mulig å demonstrere de viktigste interaksjonene uten JavaScript. Moderne nettlesere med støtte for `:has()` anbefales. Før produksjonssetting må tilgjengelighet, tastaturnavigasjon, fokus, kontrast og alle kombinasjoner av produkt- og tilleggsvalg testes.

## Avgrensninger

- Prototypen omfatter digitale abonnementer, papiravis, e-avis, ungdomstilbud og produktinformasjon basert på BTs abonnementssider i desember 2026. Priser og vilkår kan endres.
- Kampanjen for Full tilgang med The New York Times og lenken til bedriftsabonnement er bevisst utelatt. De er sekundære tilbud som ikke påvirker valget mellom hovedproduktene, og jeg har prioritert å holde fokus på det valget.
- Rabattprisene er beregnet ut fra oppgitt 50 % rabatt. Avrunding, rabatt på e-avis og eventuell påvirkning på introduksjonspris må bekreftes av BT.
- Prototypen verifiserer ikke alder, håndterer ikke betaling eller bestillinger og inneholder ikke et reelt eksperimentoppsett. Eventuelle kjøpslenker til BT må behandles som eksterne lenker; integrasjon med kassen og produktkoder må verifiseres.
- Enkelte produktfordeler og vilkår, blant annet BT Fordel i Full tilgang og papirproduktene, krever ytterligere avklaring.
- BTs logo, varemerke og eventuelle merkevarespesifikke skrifttyper tilhører sine respektive rettighetshavere. Bruk av slike ressurser i en offentlig demo må avklares med BT. Dette er en uoffisiell prototype, ikke BTs faktiske abonnementsside.

## Kilder og inspirasjon

- [BT – Abonnement](https://kampanje.bt.no/abonner) og [BT U25](https://kampanje.bt.no/u25) – produktinformasjon og eksisterende tilbud.
- [Medier24 – BT bygger om (26.05.2026)](https://www.m24.no/bergens-tidende-digitale-abonnenter-media-city-bergen/bt-bygger-om-i-disse-dager-er-det-litt-kaos/922349) – målgruppe og kundelojalitet.
- [Simonson (1989) – Choice Based on Reasons: The Case of Attraction and Compromise Effects](https://doi.org/10.1086/209205) – kompromisseffekten.
- [Chernev, Böckenholt & Goodman (2015) – Choice Overload: A Conceptual Review and Meta-Analysis](https://doi.org/10.1016/j.jcps.2014.08.002) – valgkompleksitet.
- [Nielsen Norman Group – Progressive Disclosure](https://www.nngroup.com/articles/progressive-disclosure/) og [Comparison Tables](https://www.nngroup.com/articles/comparison-tables/) – gradvis visning og sammenligning av produkter.

---

Utviklet som en selvstendig caseoppgave av Bart van den Berg.
