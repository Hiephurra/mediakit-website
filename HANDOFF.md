# Overlevering: Husholdningsøkonomi-appen

Les denne før du gjør endringer. Den beskriver hva som er bygget, hvorfor, og hva som gjenstår.

## Mål (fra brukeren)

En app som holder orden på husholdningsbudsjett og regnskap med **minst mulig administrering**. Suksess = paret holder seg oppdatert uten å lete i historikken hver måned etter kvitteringer og skjermbilder. Brukes av to personer (Hiep og kona), først og fremst på **iPhone**.

Brukeren koder ikke og vil ikke lære det. Gjør alt selv, spør minst mulig, forklar på norsk i enkle steg.

## Hvor ting ligger

| Hva | Hvor |
|---|---|
| App (live) | https://hiephurra.github.io/mediakit-website/ |
| Kode-repo (offentlig, bare kode) | https://github.com/Hiephurra/mediakit-website – lokalt i `/Users/hieptran/Claude/mediakit-website` |
| Data-repo (privat) | https://github.com/Hiephurra/mediakit-data – `data.json` + `kvitteringer/<id>.txt` |
| Utgangspunkt | Claude-dashbordet «Rotvollen økonomi 2027»: https://claude.ai/artifact/SKa57vwDeJiEpPJcQWJ9xV |
| GitHub CLI | `~/.local/bin/gh` (innlogget som Hiephurra) |

Repo-navnet «mediakit-website» ble valgt av brukeren selv, selv om det ikke passer innholdet.

## Arkitektur

Ren statisk side, ingen byggesteg: `index.html`, `style.css`, `app.js` (~980 linjer), `sw.js`, `manifest.webmanifest`, `ikon.svg` + `ikon-180/192/512.png`. Excel leses med SheetJS 0.18.5 fra cdnjs.

**Faner:** Oversikt · Trenger svar · Legg inn · Overføring · Transaksjoner · Budsjett · Arkiv · Innstillinger.

**Datamodell** (`S` i app.js, lagres i localStorage `husholdningsokonomi-v1`):
- `poster` [{navn, budsjett, snitt2026?}] – variable kortbetalte poster
- `faste` [{gruppe: Inntekt|Fast kostnad|Sparing, post, belop, merknad}]
- `personer` [{navn, lonn}] – 15 %-ramme = lønn × 15/85. Oversikt viser **bare eierens egen ramme** (brukernes ønske 15.11.2026, ikke felles visning). Hvem som eier telefonen lagres bare på enheten i localStorage `husholdningsokonomi-meg` (deles ikke) og velges i Oversikt eller Innstillinger → «Denne telefonen». Private kjøp vises fortsatt i Transaksjoner og Overføring, og lønn/ramme for begge står under Budsjett.
- `transaksjoner` [{id, kort, dato, tekst, belop, status: fort|privat|utelatt|bekreft, post, fort?, eier?, grunn?, merknad, kvittering?, endret?}]
- `historikk` (2026-måneder fra regnearket), `ekstra` (arkivtabeller: strøm, SAS-voucher, ferie …), `overfort`, `innstillinger` (kort med fakturastartdag: Amex 20., øvrige 1.). Trumf er én felles konto, men konas ekstrakort får egen faktura, så appen har to kort: «Trumf – hovedkort» (`trumf`) og «Trumf – ekstrakort» (`trumf-ekstra`, lagt til i versjon 9 via `normaliser`). Kjøpene på ekstrakortet går inn i felles budsjett som de andre kortene. Velg kortet i nedtrekkslisten ved import, siden filnavnet ofte bare sier «trumf».
- `endret` (tidsstempel per del) og `slettet` (gravsteiner) – brukes av synkroniseringen

**Automatisk plassering** (`klassifiser`): innbetalinger → utelatt; «spør alltid»-ord (Ruter, Flytoget, Vy, Skyss) → spør; ellers flertall fra tidligere transaksjoner i samme butikk (`nokkel()` = to første ord). Én-gangs-utfall (utlegg for andre, refusjon, svindel) teller ikke. Privat krever minst 2 like tidligere. Så nøkkelordliste. Ellers «Trenger svar».

**Import:** CSV/XLSX, finner kolonner for dato/tekst/beløp ut fra overskrifter, snur fortegn hvis kjøp er negative, gjetter kort fra filnavn. Duplikater (overlappende fakturaer) telles per nøkkel kort|dato|beløp|tekst.

**Felles lagring:** GitHub Contents API mot `mediakit-data` med en fine-grained token som brukeren lager selv (Contents read/write, bare det repoet). Tokenet ligger i localStorage `husholdningsokonomi-synk` på hver enhet. Den andre telefonen kobles til med en «oppsettkode» (base64 av repo+token). Sammenslåing: per transaksjon (nyeste `endret` vinner) og per del (nyeste `endret[del]` vinner). Slettinger via gravsteiner. Konflikt (409/422) → hent, slå sammen og prøv igjen. Synkroniserer ved oppstart, når appen blir synlig, hvert minutt og 1,5 s etter en endring. Testet mot en simulert GitHub: sammenslåing, sletting og samtidige skrivinger virker.

## PWA (trinn 1, versjon 7, rettet i versjon 8)

- `sw.js` lagrer appfilene og SheetJS på enheten, så appen åpner uten nett. Strategi: nett først med 2,5 s tidsfrist, ellers lagret kopi. Kall til api.github.com går alltid rett på nett.
- Data ligger som før i localStorage + IndexedDB. Uten nett viser statusen «Uten nett – lagret på enheten», og appen synker selv når nettet er tilbake (`online`-hendelsen).
- Innstillinger har panelet «App på telefonen» med installasjonssteg og «Se etter ny versjon».
- **iPhone:** appen på Hjem-skjermen har eget lager, adskilt fra Safari. Den starter tom og må kobles til med oppsettkoden på nytt.
- Testet lokalt: appen laster og virker med serveren slått av. Ikke bekreftet på ekte iPhone.
- Lokal test: `/Users/hieptran/Claude/.claude/launch.json` (server «budsjett», port 8765).

## Publisering

1. Endre filene og commit (forfatter: Hiep Tran).
2. **Øk versjonsnummeret tre steder, likt:** `?v=N` i `index.html`, `VERSJON` + fillisten i `sw.js`, og `APP_VERSJON` i `app.js` (nå `10`). Ellers viser telefonen gammel kopi.
3. `git push`. Pages oppdateres på 1–2 minutter.

## Viktige beslutninger og begrensninger

- **Ingen private tall i kode-repoet.** Det er offentlig (gratis Pages). Startdataene ligger i det private data-repoet. Sjekk med `git grep` før commit.
- Claude skal aldri skrive inn eller håndtere tokens. Brukeren lager og limer inn nøkkelen selv.
- Auto-modusen blokkerer det som publiserer offentlig (offentlig repo, Pages). Brukeren må si eksplisitt ja.
- Startdataene (2026-budsjett, 182 Amex-transaksjoner + Hieps private, arkiv) er lagt inn i `mediakit-data/data.json`. Brukerens telefon er koblet til og synker.

## Åpne punkter

0. **Trinn 2 (innlogging) er droppet** etter brukerens valg 14.11.2026: han vil ikke ha Supabase. Dagens deling med GitHub-nøkkel + oppsettkode beholdes som synkronisering. Ikke foreslå innloggingstjeneste på nytt uten at han ber om det.

1. **Kanten kuttes på iPhone.** Siden var litt for bred i Safari (høyre kant kuttet). `v=6` lot menyen brytes på flere linjer og la til `overflow-x: clip`. 14.11.2026: sannsynlig årsak funnet: feltene hadde 15px skrift, og iPhone zoomer inn (og blir stående innzoomet) når man trykker i et felt under 16px. `v=8` gir felter 16px på mobil. Kan ikke vises i Chromium-emulering; lokalt er ingen fane bredere enn 375px. Ikke bekreftet på telefonen ennå – be om skjermbilde.
2. Konas telefon er sannsynligvis ikke koblet til ennå (Innstillinger → Koble til en annen telefon → oppsettkode).
3. Posten **Alkohol** har budsjett 0. I regnearket lå den inne i Husholdning. Brukeren bør bestemme beløpet.
4. **SAS Mastercard** oktober-faktura er ikke lagt inn. Ingen ekte SAS- eller Trumf-eksport er testet ennå, bare en syntetisk Amex-CSV. Første ekte fil kan avsløre kolonneformater som må håndteres.
5. Mulige forbedringer: bilde- eller PDF-import av kvitteringer med tolkning, påminnelse når fakturadato passerer, budsjett 2027 måned for måned.

## Utlegg for andre og Vipps-oppgjør (versjon 11, 25.11.2026)

Familie som handler på parets kort og Vipper tilbake per kjøp skal ikke telle som husholdning. Kortene viser ikke hvem som handlet (Amex-filene har bare kortmedlemmene i husstanden), så koblingen går via Vipps-innbetalingene i banken.

- **Innstillinger → Utlegg for andre:** personer med navn og søkeord (ord fra navnet slik det står i bankens innbetaling, skilt med |). Lagres i `innstillinger.utlegg`, ikke i koden, fordi koden er offentlig. Hver person gir plasseringen «Utlegg <navn>» (status `utelatt`, `grunn: 'Utlegg <navn>'`), som ikke teller i husholdningen og ikke læres av butikknavn (faller utenfor `engang`-regelen i `klassifiser`).
- **Legg inn:** en bankfil med kolonnen «Inn på konto» (Sbanken-eksport, CSV med semikolon) kjennes igjen automatisk (`lesBank`). Innbetalinger fra personene lagres i `innstillinger.vipps` og kobles med `matchVipps`.
- **Matching:** samme beløp til øre, kjøpet 0–3 dager før innbetalingen for runde beløp, 0–10 dager for beløp med øre. Entydig treff innen 3 dager føres automatisk. Eldre treff blir et forslag under «Trenger svar». Like beløp samme dag (flere kandidater) kobles ikke. Matchingen kjøres også etter hver kortimport, så Vipps som kom før fakturaen blir koblet når fakturaen legges inn.
- **Overføring:** panelet «Utlegg for andre» viser antall kjøp, utlegg, betalt tilbake og gjenstående per person.
- Testet på ekte data: 32 av 58 innbetalinger fant kjøp i eksisterende Amex- og SAS-filer. Resten gjelder desember/november-fakturaer som ikke er lastet inn ennå, og Vipps for ting som ikke ligger på kort.
- Versjon 12: rettet import av SAS Mastercard. Kolonnen «Utl. beløp» (utenlandsk beløp, 0 på norske kjøp) ble valgt som beløp i stedet for «Beløp», så bare kjøp i utenlandsk valuta kom med, med feil beløp. Trumf-fakturaer er PDF og leses ikke av appen; de ble lest ut med pdftotext og lagt inn via samme import (`tolkRader` + `leggTil`).

## Avstemming (versjon 13, 29.11.2026)

Mål fra brukeren: alt som er ført i budsjettet skal ha dekning på konto, og avvik skal kunne finnes raskt. Banken er Sbanken med én konto per budsjettpost (postkontoer). Fakturaene betales fra Hieps BRUKSKONTO (planlagt flyttet til en egen KORTOPPGJØR-konto). Trumf betales direkte fra HUSHOLDNING.

- **Fane «Avstemming»** (`visAvstemming`). Data: `S.kontoer` [{id, navn, type?: 'brukskonto', poster: [postnavn], saldo, saldoDato}] og `S.oppgjor` {nøkkel: dato}. Begge er nye seksjoner i `SEKSJONER` og synkes som de andre.
- **Postkontoer:** dekning = saldo − kjøp ført på postene (belopFort) i åpne fakturaer som ikke er overført. Åpen = fakturamåned ≥ `innstillinger.avstemFra`. Overført kan krysses av for hele fakturaen (`overfort['kort:mnd']`, som før) eller per post (`overfort['kort:mnd|post']`, nytt).
- **Kortoppgjør:** per åpen faktura (kort uten `direkte`): felles, privat per person, utlegg per person (Vipps-koblet), utlegg for andre, jobb, svindel osv. Avkrysning i `S.oppgjor['kort:mnd|privat:Navn']` / `'kort:mnd|Jobb'`. Viser hva som mangler for at fakturaen er dekket.
- **Kort.direkte** (Oppsett i fanen): kortet betales fra en postkonto, ikke brukskontoen.
- **Del opp (✂):** lager egne transaksjoner med `kilde: 'deling'`, `delAv: originalens id`. Originalen beholder beløpet (så reimport ikke gir duplikat). Ufordelt beløp (etter ½-knappen) flyttes først, så tas resten fra `fort`. ↩ angrer. Deler læres ikke av `klassifiser` og kobles ikke mot Vipps.
- Kontonavn og saldoer ligger bare i data, aldri i koden.
- Versjon 13 er ikke publisert fra Claude-økten (ingen GitHub-innlogging i Cowork-VM-en). Brukeren pusher selv.
