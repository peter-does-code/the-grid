# Musikmotoren

Sådan følger The Grid musikken. Motoren ligger i `src/shared/music-engine.js`, og lydkæden i `src/renderer/music.js`.

Butterchurn måler selv bas, mellemtone og diskant i forhold til de sidste par sekunder, som MilkDrop gør. Det får presets til at reagere på lyden. Musikmotoren tilføjer det, MilkDrop i Winamp gjorde ud over det: den bestemmer, *hvornår* der skiftes preset, og *hvilket* preset der passer til musikken lige nu.

## Lydkæden

```
Spotify-lyd (loopback) → forsinkelse ─┬→ rå analyse → musikmotoren
                                      └→ automatisk lydniveau → begrænser → Butterchurn og mini-spektrum
```

- **Forsinkelse (0-500 ms):** synkroniserer billedet med lyden, fx med Bluetooth-hovedtelefoner. Den gælder også motorens analyse.
- **Automatisk lydniveau** (`src/shared/agc.js`): en langsom trim pr. nummer. Den udligner Spotifys lydstyrkeskyder og forskellen mellem numre, men ikke forskellen mellem høje og stille passager i et nummer. Butterchurn måler nemlig selv bas, mellemtone og diskant mod de sidste ca. 4 s, så en forstærkning på samme tidsskala får et højere omkvæd til at se roligere ud end verset (research 02-10-2026, `.claude/plans/2026-10-02-visualizer-research.md`). Indtil da fulgte niveauet med 0,4 s op og 4 s ned og mål-RMS 0,18.
  - Niveauet følges med τ 25 s, og forstærkningen glider mod målet (RMS 0,09, ca. -21 dBFS) med τ 8 s. Et trin fra -24 til -14 dB ser i Butterchurn højere ud end gennemsnittet i 8,6 s og falder aldrig under 0,89 af det (modelleret i `test/agc.test.js`; før: under 1 efter 2,4 s, ned til 0,80).
  - Forstærkningen ligger mellem 0,5 og 12 gange. Lidt forstærkning er nødvendig, fordi Butterchurn læser 8-bit-samples (ét trin er ca. -42 dBFS).
  - Kun overstyring rettes hurtigt: ville RMS efter forstærkning komme over 0,5, tages forstærkningen ned til 0,45 med det samme, og trimmen fortsætter nedad derfra. Det sker typisk, når et stille intro har skruet op, før bandet kommer ind.
  - **Måles forfra** ved nummerskift fra Spotify, når musikken vender tilbage efter mindst 3 s stilhed (motorens `wake` med `newSong`), og når Init stopper: de første 0,2 s med lyd måles, og forstærkningen sættes direkte uden at glide. Ellers kom en ny sang ind med den forriges forstærkning, fx ca. 14 dB for varmt efter introens Init.
  - Den justeres kun, mens der er musik, så svag baggrundslyd ikke pustes op. Slået fra under Settings (Automatic level) er forstærkningen 1.
- **Begrænser:** forhindrer klipning. Med det lave mål er den kun et sikkerhedsnet.
- Motoren analyserer den **rå** lyd, så sangens dynamik bevares.

## Hvad motoren hører

Hvert billede (60 pr. sekund) analyseres et spektrum med 2048 punkter.

| Mål | Bruges til |
|---|---|
| Spektral flux (hvor meget nyt der kom til) plus stigning i kick-båndet 40-130 Hz | Slag og tempo |
| Bas 20-320 Hz, mellemtone 320-2800 Hz, diskant 2800-11025 Hz (samme bånd som MilkDrop) | Sangens klang og dens dele |
| Lydstyrke (RMS) | Dele, drops og stilhed |
| Kick-båndets effekt og diskantens stigning (`kick`, `trebFlux`), plus motorens kick-onset (`lastKickOnset`) | Kun Tron-laget (`src/shared/band-drive.js`); motoren selv bruger dem ikke |

## Tempo og slag

- Onset-kurven samples ved 100 Hz i et 10-sekunders vindue. Et tempo mellem 60 og 190 BPM findes med autokorrelation.
- En kandidat vinder, hvis dens periode gentager sig efter 1, 2 og 4 slag (en takt). En blød forventning om ca. 120 BPM trækker også med. Det gør dobbelt tempo, halvt tempo og triol-pulser sjældnere.
- **Klæbrigt tempo:** er det nuværende tempo stadig mindst 80 % så stærkt som den bedste kandidat, bevares det. Et nyt tempo skal holde i 3 sekunder, før der skiftes.
- **Tempo-oktav:** over 150 BPM er vinderen typisk hi-hatten. Er det halve tempo mindst 35 % så stærkt, vælges det.
- **Halvtid:** under 75 BPM vælges det dobbelte tempo, hvis det er mindst 75 % så stærkt. Et skift på en hel oktav (fx 130 → 65, når trommerne spiller halvtid i en del) væk fra oktaven nærmest 120 BPM kræver, at det nuværende tempo er næsten forsvundet (under 35 %) i 6 s; den anden vej går hurtigt. Sangens tempo tæller halvtid som heltid.
- **3:2-kandidater** (fx 62 og 93 BPM, typisk en synkoperet baslinje eller trioler): er de næsten lige stærke (85 %), vinder den nærmest ca. 120 BPM. Har motoren allerede det tempo, der ligger nærmest, skal en 3:2-kandidat være klart stærkere og holde i 6 s; ellers vinder kandidaten allerede efter 1,5 s.
- **Sangens tempo:** kandidaternes styrke lægges sammen hen over sangen og glemmes langsomt (90 s). Hi-hattens dobbelte tempo over 150 BPM tæller for det halve. Efter 15 s musik er sangens tempo det "typiske" i stedet for de faste 120 BPM (også i 3:2-reglen). Er sangens tempo mindst 80 % så stærkt som den bedste kandidat, vælges det. Tilbage til sangens tempo går på 1,5 s, væk fra det kræver 6 s. Det holder et langsomt shuffle-nummer på 90 BPM, hvor triolpulsen (120) og 3:2-pulsen (135) ellers vinder i de rolige passager.
- **Nyt tempo i en ny del:** i 8 s efter en ny del eller et drop må et nyt tempo tage over efter to målinger (1 s), hvis det gamle er faldet under 60 % af det nye, det nye står klart (ingen ubeslægtet kandidat over 75 %), og det ikke er et simpelt forhold af det gamle (2:1 ±7 %, 3:2 og 4:3 ±4 %: halvtid og trioler er ikke et nyt tempo). Sangens tempo-hukommelse svækkes så, så den ikke trækker tilbage. Et syntetisk skift fra 90 til 128 BPM følges på 6,6 s mod 12 s før (delen opdages 2,8 s efter skiftet). Prisen: ét kort udsving mere i Febersvan (151 BPM i 5 s).
- **Hurtig lås:** et meget tydeligt slag (sikkerhed ≥ 3,2) låses efter én måling i stedet for to.
- **Slag meldes 40 ms før tid** (`beatLead`). Slagene er forudsagt, og lydfangsten og tegningen gør ellers, at billedet kommer lidt efter lyden, man hører. Hændelsens tidspunkt er stadig det forudsagte slag.
- Fasen findes som det tidspunkt, der rammer flest onsets over mindst 4 s og mindst 8 slag. En faselåst sløjfe retter små fejl blidt og springer kun, når tre målinger i træk er enige om den nye fase. Et spring på en tredjedel af et slag (triolens sidste node i et shuffle) kræver seks.
- **Taktens første slag** er det af de fire slag, hvor kick-båndet oftest er kraftigst.

## Dele af sangen

Hvert kvarte sekund gemmes et øjebliksbillede af lydstyrke, fordeling mellem bånd og antal onsets.

- **Ny del:** de seneste 4 sekunder sammenlignes med den foregående del, op til 12 sekunder tilbage. Forskellen skal holde i hele vinduet. Der skal gå mindst 12 sekunder mellem to nye dele.
- **Drop:** lydstyrken over cirka et slag stiger mere end 8 dB over medianen af de foregående 1-6 sekunder, og mindst 4 dB over niveauet de sidste 1,5 s, så et crescendo ikke tæller. Det opdages samme billede som det første kraftige slag. Uden en opbygning skal droppet i sangens første 20 s være 3 dB større (en rolig intro, hvor instrumenterne kommer ind ét ad gangen), og det skal lande højst 2 dB under sangens normale niveau (det kraftigste 4-sekunders-niveau indtil nu, der glemmes med 3 dB i minuttet), så musikken, der vender tilbage efter en stille passage, ikke tæller.
- **Opbygning** (build-up før et drop): en ret linje gennem lydstyrken de seneste 6 s stiger mindst 0,9 dB/s med forklaringsgrad R² ≥ 0,8 og stiger i begge halvdele af vinduet (et trin fra vers til omkvæd gør det ikke). Eller slagene bliver jævnt tættere (en trommehvirvel, målt på slag det seneste sekund), mens niveauet ikke falder. Aldrig i sangens første 10 s eller 8 s efter et drop. Den slutter, når stigningen har stået stille i 1,5 s, efter højst 24 s, eller med droppet.
- **Drop efter en opbygning:** rampen løfter niveauet op til droppet, så springet måles mod det højeste niveau de sidste 1,5 s og skal kun være 4,5 dB, eller 1,5 dB hvis bassens andel samtidig stiger mindst 15 procentpoint (bassen er ofte filtreret væk i opbygningen og kommer tilbage på droppet).
- **Stilhed:** tærsklen afhænger af, hvad Spotify melder.

| Spotify | Stille under | Slukker efter |
|---|---|---|
| Spiller på denne pc | -70 dB (kun digital stilhed) | 2 s |
| Pause eller afspilning et andet sted | -42 dB | 0,5 s |
| Ukendt | -48 dB | 2 s |

På Peters pc giver andre programmer svag baggrundslyd på -55 til -63 dB. Den må ikke vække billedet.

Billedet vågner efter 0,15 s lyd. Har det sovet i mindst 3 s (`newSongAfterSilenceSec`), glemmer motoren sangen, og `wake`-hændelsen har `newSong: true`, så app.js også måler lydniveauet forfra.

"Spiller på denne pc" kræver, at Spotifys enhedsnavn passer på pc'ens navn (`src/main/this-computer.js`): `os.hostname()` eller Windows' `COMPUTERNAME`, uden forskel på store og små bogstaver, eller det ene navn er det andet uden domæne ("DESKTOP-ABC" og "desktop-abc.lan"; en bindestreg er ikke et skel). Før blev kun hostname sammenlignet, og præcist. Et navn, der ikke passede, gav -42 dB og 0,5 s, så stille musik blev sort. `npm run diagnose` viser begge navne og resultatet ved hver enhed.

"Ukendt" er også et tomt svar fra Spotify (ingen aktiv afspiller) og en afspilning uden enhed (`playbackHint`). Kun en udtrykkelig pause eller afspilning på en anden enhed giver -42 dB. Mens Spotify melder pause, spørges Spotify med det samme (højst hvert 2. sekund), når den rå lyd kommer over RMS 0,004 (ca. -48 dB), i stedet for at vente op til 3 s på næste opdatering.

- **Tempoet overlever korte pauser.** Stilhed under 10 s (fra lyden forsvandt, til den kom igen) og billedhuller under 2 s (fx et minimeret vindue) beholder tempoet (`tempoKeepSilenceSec`, `tempoKeepGapSec`). Slagene fortsætter fra første billede efter opvågning. Slag, der faldt i pausen, springes over i stedet for at blive meldt på én gang, og et billedhul tæller som pladser uden onsets. Efter pause og afspil ligger slagene et andet sted, så den første fasemåling med 1,5 s ny musik må springe med det samme (`phaseRelockSec`; ellers kræves tre enige målinger). Stilheden i onset-kurven tæller ens for alle faser, så målingen ser mest den nye musik. Ved længere stilhed glemmes tempoet, og tilstanden bliver præcis som før ændringen: tempoet findes forfra efter cirka 4 s. Før nulstillede hver søvn og hvert billedhul over 0,75 s tempoet, så takt-synkrone skift manglede i 4-5 s efter hver opvågning.
- Målt på den syntetiske sang (128 BPM, 02-10-2026): efter 5 s stilhed er tempoet der fra første billede, og alle slag rammer inden for 40 ms. Med flyttet fase rammer slagene igen efter 1,9 s (2,8 s uden springet). Efter 15 s stilhed er alt som før. Musiktesten og benchmarken (Init og den syntetiske sang) gav samme resultat før og efter.

## Instruktøren: hvornår der skiftes

| Årsag | Hvordan | Krav |
|---|---|---|
| Drop | Hårdt klip med det samme | Mindst 0,5 s siden sidste hårde klip (et skift i opbygningen lige før spærrer ikke) |
| Opbygning | Efter 2 takter et skift hver takt, fra takt 4 hver halve takt, med korte overgange (et halvt slag) | Kræver fundet tempo, takt-synkronisering og hårde klip slået til |
| Stort slag i en intens del | Hårdt klip, som MilkDrops "hard cuts" | Højst hvert 45. s, med 15 % sandsynlighed (25 s og 35 % før 05-10-2026), og mindst 3/4 af den indstillede tid siden sidste skift (mindst 12 s) |
| Nyt nummer i Spotify | Blødt skift på næste taktstart | Mindst 2 s siden sidste skift |
| Ny del af sangen | Blødt skift på næste taktstart | Mindst halvdelen af den indstillede tid siden sidste skift (mindst 8 s) |
| Tiden er gået | Blødt skift på næste taktstart | Indstillet tid ±15 % (standard 40 s), mindst 6 s |

- Bløde skift varer altid hele takter (højst 8 s), så de både begynder og slutter på en taktstart. Det tal af takter vælges, der kommer tættest på den indstillede overgangstid.
- Uden fundet tempo skiftes der med det samme.
- Standardtiden var 20 s indtil 05-10-2026, hvor Peter syntes, det skiftede for meget. Nye dele kunne så skifte hvert 8. s. Nu er den 40 s, og nye dele og accenter venter i forhold til den. Brugere med den gamle standard på 20 s flyttes én gang til 40 s (`cycleRaised` i `store.js`); en anden valgt tid bliver stående.
- Mens der er stille, står tælleren stille, og der skiftes ikke.

## Hvilket preset

Hvert preset har to slags profil:

- **Fra koden** (`profilePreset`): hvor ofte ligningerne og shaderne bruger `bass`, `mid` og `treb`. Det giver en fordeling over båndene og en gættet reaktivitet.
- **Målt** (`src/renderer/presets/preset-stats.js`, fra preset-testen, se `docs/presets.md`): lysstyrke, bevægelse, takt, farver og detaljer. Hvert mål er gemt som placering blandt alle 1.016 presets (0-1).
  - **Intensiteten** er 50 % bevægelse, 30 % takt og 20 % lysstyrke (`presetIntensity`).

Ved et automatisk skift scores presets ud fra hvorfor der skiftes og hvad der vises nu (`selectionContext(reason, current)` og `scorePreset`):

- **Intensitet:** sangens energi giver en ønsket intensitet: 0,2 i rolige dele, 0,45 normalt og 0,65 i høje dele. Under en opbygning er den 0,75 og på et drop 0,85. Indtil 05-10-2026 var det 0,25/0,55/0,8/0,88/0,95; Peter og hans gæster syntes, det var for kaotisk til en fest. Vægten er 1,6 for at ramme den.
- **Bånd:** fordelingen skal passe til de bånd, der fylder mere end normalt lige nu (vægt 1,0).
- **Takt:** med et tempo får presets, der følger slaget, op til 0,25 ekstra (0,5 før 05-10-2026).
- **Overgang:** et blødt skift går helst til en lignende lysstyrke (op til 0,6), så skiftet ikke blænder eller mørklægger. Et drop belønner kontrast i intensitet (op til 0,8).
- **Tilfældighed:** 0,6.

Valget trækkes blandt de 20 bedste, vægtet efter score (temperatur 0,35), og de sidste 150 viste kommer ikke igen foreløbig. Med kun det bedste og 25 udelukkede kom de samme ca. 60 presets igen og igen: 57-81 forskellige pr. 200 skift, simuleret. Presets uden målinger bruger den gamle score med reaktivitet.

**Tilfældighed** (Peter 02-10-2026: hverken favoritterne eller forudsigelsen må tage over):
- 20 % af skiftene er helt tilfældige blandt dem, der ikke er vist for nylig (`RANDOM_SHARE`).
- Når favoritterne vægtes (fra 20, se `docs/presets.md`), er der et loft: højst 4 favoritter blandt de seneste 20 skift (`FAVORITE_CAP`, `FAVORITE_WINDOW`). Er loftet nået, venter alle favoritter.

Simuleret 02-10-2026 med de 1.054 målte presets (`favoritter` = antal tilfældigt valgte favoritter):

| | Forskellige pr. 1.000 skift (0 / 20 / 50 favoritter) | Favoritandel (20 / 50) | Intensitet roligt / normalt / højt (mål 0,25 / 0,55 / 0,8) |
|---|---|---|---|
| Før (top 12, 0,25, ingen loft) | 420-453 / 357-371 / 208-246 | 34 % / 71 % | 0,31 / 0,55 / 0,79 |
| 02-10-2026 | 494-549 / 511-542 / 526-554 | 18 % / 19 % | 0,35 / 0,54 / 0,73 |
| Roligere mål (05-10-2026, mål 0,2 / 0,45 / 0,65) | 195-199 pr. 200 | 18 % / 20 % | 0,31 / 0,46 / 0,61 |

Pr. 200 skift er det 176-200 forskellige. Prisen er, at høje dele rammer lidt mindre intenst (0,73 mod 0,79), fordi hvert femte skift er tilfældigt.

Det sker kun ved tilfældig rækkefølge med "Vælg presets, der reagerer på den del af musikken, der fylder mest" slået til.

## Sanghukommelse

The Grid husker, hvad musikmotoren har hørt i hver sang, til næste gang den spilles (Peter 05-10-2026). Kun med Spotify: nummerets id og positionen i nummeret kommer fra afspillerstatussen.

- **Optagelse** (`SongRecorder` i `src/shared/song-memory.js`, kaldt fra `songMemoryFrame` i `app.js`): tempo, nye dele, opbygninger og drops efter positionen i sangen, og lydstyrken pr. 4 s. Kun en afspilning, der begyndte i de første 10 s, varede mindst 45 s og nåede halvvejs, tæller, så "intet drop før 1:00" er en oplysning.
- **Fletning** (`mergeSong`): et fund tæt på et kendt (drop ±1,5 s, del og opbygning ±3 s) flytter det lidt og tælles; ellers er det nyt. Et fund regnes for kendt, når det er hørt i mindst halvdelen af de gange, sangen blev hørt så langt (`knownEvents`). Tempoet gennemsnittes, når det ligger inden for 4 %; et enkelt afvigende bud (fx dobbelt tempo) tager ikke over.
- **Brug næste gang:**
  - Tempoet sættes fra første sekund (`setKnownTempo`): det bruges som sangens tempo og vinder over en kandidat, når det har mindst halvdelen af dens styrke. Det fjerner oktav- og 3:2-fejl i starten; selve låsningen tager stadig et par sekunder, fordi slagene skal høres.
  - Kendte drops og nye dele fyres, når positionen når dem. Hørte drops inden for ±2 s og dele inden for ±6 s af et kendt fjernes, så de ikke kommer to gange, og et falsk drop, der ikke kom igen, glemmes. Kun hørte fund noteres, ikke de planlagte, så hukommelsen ikke bekræfter sig selv.
- **Mærker** (`songTags`): genrer fra Spotify (`GET /artists/{id}`, én kunstner ad gangen, højst 3 pr. nummer, gemt pr. kunstner; batch-opslaget er fjernet i 2026) plus det, motoren hørte: `slow`/`mid-tempo`/`fast`, `dynamic` (mindst 15 dB mellem stille og høje dele), og `drops`/`build-ups`, når det samme er hørt mindst to gange. T viser dem efter titlen. Spotify svarede med tomme genrer for både Sleep Token og Radiohead (05-10-2026), så i praksis kommer mærkerne fra motoren. `quiet` blev fjernet: lydstyrken måles før det automatiske niveau og afhænger af pc'ens volumen.
- **Også med vinduet minimeret** (05-10-2026): Chromium stopper `requestAnimationFrame`, så musikmotoren kører da på en timer (ca. 30 gange i sekundet, `scheduleMusicLoop`), og afspillerstatussen hentes stadig. Før blev numre, der spillede, mens vinduet var minimeret, ikke gemt. Det nummer, der spiller ved lukning, gemmes også (`beforeunload`).
- **Lagring** (`src/main/song-store.js`): `%APPDATA%\The Grid\song-memory.json`, højst 5.000 sange (de senest spillede), skrives 2 s efter en ændring og ved lukning. Kun målinger og tidspunkter.
- **Næste trin** (ikke bygget): planlæg presets for hele sangen (roligt til intro, det stærkeste til det største drop), brug mærkerne i valget, og genkend sange uden Spotify med et lydfingeraftryk.

## Uden Spotify

Musikmotoren hører kun lyden, så The Grid virker uden Spotify (guiden: "Just visualize what's playing", Peter 05-10-2026). Uden login er `setAudioOnly(true)`:

- Tærsklen for stilhed er -54 dB (`silenceDbAudioOnly`) i stedet for -48: stille musik må ikke slukke billedet, men Peters baggrundslyd (-55 til -63 dB) må stadig ikke vække det.
- **Nyt nummer** findes ud fra pausen mellem numrene: mindst 0,8 s under tærsklen (`trackGapSec`) efter mindst 30 s musik (`trackMinSongSec`), eller musik efter en stilhed på mindst 3 s. Motoren glemmer så sangen (tempo, niveau), og instruktøren skifter preset, som når Spotify melder et nyt nummer. Numre uden pause (DJ-mix, crossfade) opdages ikke; der skiftes så kun ved nye dele og drops.

## Tempo og reaktion

To indstillinger under Settings → Visualizer (Peter 05-10-2026: "for kaotisk/for hurtigt", meget af Winamps charme var væk):

- **Speed** (`maxFps`, standard 30 fra 05-10-2026, før 60): ca. så mange billeder i sekundet (`setMaxFps` i `visualizer.js`). Der tegnes på hver n-te skærmopdatering, så takten er jævn: 144 Hz giver 28,8 ved 30 og 72 ved 60 (`src/shared/frame-pacer.js`, se Rendering i `docs/architecture.md`). Et MilkDrop-preset flytter billedet et fast stykke pr. billede (zoom, rotation, fade), og Butterchurn tegnede, så hurtigt skærmen kunne. På en 120-144 Hz-skærm eller et tv kørte alt derfor 2-2,5 gange for hurtigt. 30 er det gamle Winamp-udtryk; "Screen rate" er som før.
- **React to the music** (`reactivity`, standard 70 %): Butterchurn giver presets `bass`, `mid` og `treb` som forholdet til et langt gennemsnit (1 = normalt), som MilkDrop. Udsvinget omkring 1 ganges med indstillingen (`setReactivity`, `src/shared/punch.js`), så 50 % giver halvt så store hop. Den går til 130 %: over 100 slår presets hårdere på slagene end i MilkDrop. Den automatiske lydstyrke betyder derimod næsten intet for presets, netop fordi de måles mod deres eget gennemsnit. Review-tilstanden bruger altid 100 %.

## Overgange

`installTransitions` i `visualizer.js` styrer Butterchurns overgang uden at ændre dens filer:

- **Mønster:** Butterchurns tre "mixType" er 1 (en kant fejer hen over billedet), 2 (plasma, en organisk opløsning) og 3 (en cirkel, der åbner sig fra midten). Butterchurn trækker mønsteret tilfældigt. Nu vælger `transitionFor` i `app.js`:
  - en opbygning fejer;
  - en rolig del opløses som plasma;
  - en ny høj del (omkvædet) åbner sig fra midten;
  - ellers enten fejning eller plasma.
- **Forløb i ryk på slagene:** med tempo går overgangen frem i ryk. Hvert slag skubber den 1/n frem i løbet af slagets første 35 % (en blød kurve), og imellem står den stille.
  - Overgangen varer hele takter, så ryk og slag passer.
  - Et manuelt skift med pilene glider jævnt som før.
- **Blink-vagten** (`src/shared/flash-guard.js`): blinker billedet konstant (mindst 55 % af målingerne over 4 s er et lysspring, to vinduer i træk), skiftes der videre. Ikke de første 6 s efter et skift, højst hvert 30. s, og ikke når brugeren selv har valgt med pilene. Blink på slaget (op til 180 BPM) giver højst ca. 20 % og får lov at blive. Tærsklerne gælder for 30 målinger i sekundet (`SAMPLE_RATE`); visualizeren måler efter tid, uanset billedraten.
- **Pilene** (taster og knapper) sætter de automatiske skift på pause. Mellemrum skifter og starter dem igen.
- **Drop:** det hårde klip får et lysglimt på ca. 0,18 s (`flashCut`), så klippet ser villet ud.

## Målte resultater

`npm run musictest` bruger en syntetisk sang på 48 sekunder ved 128 BPM med vers, omkvæd, breakdown og drop:

| Mål | Resultat |
|---|---|
| Tempo | 127,9 BPM, fundet efter 5 s |
| Slag inden for 40 ms | 100 % af 66 |
| Median afvigelse | 2 ms |
| Omkvæd opdaget | Én gang, ingen falske dele |
| Drop opdaget | 10 ms efter første kraftige slag, hårdt klip |
| Skift på taktstart | Alle bløde skift |
| CPU pr. billede | 0,2 ms |

`npm run musictest -- --file=...` gav dette på en 73 sekunders jam fra Peters Downloads-mappe:

- Hele filens tempo er tvetydigt, med kandidater ved 59, 117 og 80 BPM.
- Motoren holdt 80 BPM stabilt i 29 sekunder.
- 78 % af slagene landede regelmæssigt.
- Alle bløde skift kom på taktstart.

### Benchmark (`node scripts/bench-music.js`, 30-09-2026)

Kører musiktesten på Init, fire af Peters egne optagelser i Downloads og den syntetiske sang. "Rigtigt" kræver et kendt tempo (Init: 92,95 BPM fra beat-kortet).

| Fil | Før | Efter |
|---|---|---|
| Syntetisk: tempo låst | 5 s | 4 s |
| Init: rigtigt tempo låst | 18 s, via en forkert 62 BPM | 16 s, direkte fra det dobbelte tempo |
| Init: jævne slag | 92,5 % | 94,2 % |
| Peter jam #1: jævne slag | 78,1 % | 83,3 % |
| slappa da bass: jævne slag | 81,1 % | 82,1 % |
| Falske opbygninger i de fem filer | – | 0 |

Anden runde, samme dag, med "The Gospel of John Hurt" (langsomt shuffle, 90 BPM, stille passager; ligger i `test/audio/`):

| Fil | Før | Efter |
|---|---|---|
| John Hurt: rigtigt tempo (90 BPM) | 52 % (120 i intro og ved 140-170 s, 135 ved 205-290 s) | 95 % (fra 20 s) |
| John Hurt: jævne slag | 92,4 % | 94,6 % |
| John Hurt: falske drops (hårde klip) | 3 (6, 17 og 295 s) | 0 |
| Init: rigtigt tempo / jævne slag | ikke målt / 94,2 % | 85 % / 95,6 % |
| Peter jam #1: jævne slag | 83,3 % | 91,0 % |

Tredje runde, samme dag, med "Everything In Its Right Place" (Radiohead, 124 BPM i 10/4) og "Febersvan" (ca. 130 BPM, dele i halvtid):

| Fil | Før | Efter |
|---|---|---|
| Everything In Its Right Place: rigtigt tempo / jævne slag | 99 % / 99,6 % | uændret |
| Febersvan: tempoet | skiftede mellem 64, 85 og 130 BPM (hele dele ved 64) | 127-136 BPM hele vejen, ét kort udsving til 85 |
| Febersvan: jævne slag | 93,5 % | 95,3 % |

Musiktesten har også en anden syntetisk sang med en opbygning som i dansemusik (16 s trommehvirvel og støj-riser, så drop). Opbygningen findes efter 7 s, skiftene kommer hver takt og så hver halve takt, og det hårde klip rammer droppet 55 ms efter det første slag.

## Kendte begrænsninger

- Meget tvetydige rytmer som shuffle, 12/8 og fri takt kan give et tempo, der er 3:2 eller 2:1 fra det, man selv føler, indtil sangens tempo er lært (ca. 15-20 s). En rolig intro kan derfor have forkert tempo. Slagene er stadig regelmæssige.
- Takten antages at være 4 slag. En taktart-genkendelse (autokorrelation af slagenes styrke over 3-12 slag, `meterDetect`) er bygget, men slået fra: den fandt Radioheads 10/4 for sent og gav falske 3 og 5 i Init og Febersvan. Resten af motoren (taktstart, overgange på hele takter, opbygningens skift) følger `beatsPerBar`, når den slås til.
- Stilhed måles på Windows' standard-lydenhed. The Grid følger med, når standardenheden skifter. Er Spotify selv sat til en anden højttaler end standarden, er billedet sort.
- Spotifys egne analysedata (takt, dele) kan ikke bruges, fordi de er lukket for nye udvikler-apps siden 2024.
