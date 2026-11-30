# VA‑Simulering – Uppvidinge kommun

En offline-app i en enda HTML-fil (`va-simulering-v1.8.html`) för att **simulera scenarier som kan drabba vatten och avlopp (VA) i Uppvidinge kommun** – och se rekommenderade lösningar. Byggd för övningar och analys, t.ex. sammen med krisledningen.

## Kom igång

1. Ladda ner `va-simulering-v1.8.html` (eller öppna den rå på GitHub) och dubbelklicka – den öppnas i valfri modern webbläsare (Chrome, Edge, Firefox). Ingen installation eller internetuppkoppling krävs.
2. Välj ett av de **tio scenarierna** och ställ in **allvarlighetsgrad 1–5** – appen beräknar direkt utfallet.
3. All data (inställningar, kryssade åtgärder) sparas lokalt i webbläsaren (localStorage). Spara regelbundet med **💾 Spara som HTML‑fil** uppe till höger, eller exportera JSON.

## Scenarier

1. ❄️ Extremt snöfall & storm – elavbrott slår ut vattenverk; samhällen kan stå utan vatten
2. 🖥️ Cyberattack mot styrsystem (SCADA) – produktionen kan sänkas till 50 %
3. ☣️ Förorening av vattentäkt / PFAS över gränsvärde (Åseda 6,3 ng/L, Lenhovda 8,8 ng/L mot 4 ng/L från 2026)
4. 🌵 Torka & lågt grundvatten – alla 8 vattenverk försörjs med grundvatten
5. ⚡ Stort regionalt elavbrott – även bräddning från reningsverken
6. 🌧️ Skyfall & översvämning – låglänta pumpstationer/reningsverk, bräddning
7. 🔧 Stort ledningsbrott i huvudledning – tryckfall, kokvattenrisk
8. 🚰 Haveri på reningsverk / pumpstation – avloppsstopp och bräddning
9. 🧪 Kemikaliebrist i beredningen
10. 🧑‍🤝‍🧑 Personalbortfall i VA-organisationen

## Funktioner

- **Simulering** – per scenario och allvarlighetsgrad: dricksvattenproduktion %, personer utan kommunalt vatten, liter per person och dygn (mot krisminimum 3–5 L enligt MSB/Livsmedelsverket), varaktighet, uppskattad kostnad, påverkade orter (Åseda, Lenhovda, Norrhult‑Klavreström, Alstermo, Älghult m.fl.) och konsekvenser.
- **Tidslinje** – händelseförlopp dag för dag som kan spelas upp stegvis.
- **Jämförelse** – alla tio scenarier sida vid sida med staplar.
- **Rekommenderade lösningar i olika intensitet** – per scenario uppdelat på 🛡️ förebyggande, 🚨 akut och 🔁 återställning. I fliken visas **en knapp per scenario** – inget visas innan du klickar. Varje lösning får en **status**: ej påbörjad / planerad / pågående / klar (sparas lokalt; ”klar” = full effekt, ”pågående” = 2/3, ”planerad” = 1/3). Översikten visar totalt klara X/Y.
- **Förväntat resultat av lösningen** – i Simulering visas ett jämförelsekort ”utan åtgärder → med åtgärder” för produktion %, personer utan vatten, L/person/dygn, varaktighet och kostnad, givet vald lösningsmix (lindring max 80 %; vikter: förebyggande ×1,0, akut ×1,3, återställning ×0,7). Samma förväntade resultat finns med i övningssammanställningen.
- **Per krisintensitet** – välj en enskild lösning (eller ange en **egen lösning**) i kortet ”3b” i Simulering, så visas en tabell med förväntat resultat (”utan åtgärd → med lösning”) för alla krisintensiteter 1–5: produktion %, personer utan vatten, L/p/d, varaktighet och kostnad. Samma tabell finns med i övningssammanställningen.
- **Kommunfakta Uppvidinge** – redigerbara grundvärden: 9 061 invånare (31 dec 2024), ca 75 % bor i tätorter, 8 vattenverk (alla grundvatten i jord/berg; Åseda störst med ca 2 460 anslutna; Älghult/Alsterfors försörjs från Alstermo, Klavreström från Norrhult), 4 avloppsreningsverk + 5 biologiska dammar, >6 000 m³ avlopp/dygn, ca 2 800 avloppsabonnenter. Inklusive anläggningsregister och källor.
- **Övningssammanställning** – skriv ut eller kopiera sammanställning av valt scenario + kryssade åtgärder.

## Versionering & cache (Chrome)

- **Versionsnumret sitter i filnamnet**: aktuell fil heter `va-simulering-v1.8.html`. Vid varje ny version byter du namn på filen (t.ex. `va-simulering-v1.9.html`) och bumpar samtidigt `APP_VERSION` i filen till samma nummer (`v1.2`). Varje version får då en **egen URL**, så Chrome kan aldrig blanda ihop en gammal cachad fil med en ny – och du ser direkt på filnamnet vilken version du har.
- `APP_VERSION` visas också i sidhuvudet, webbläsarfliken, på Om-sidan, i JSON-export (`meta.version`) och i övningssammanställningen.
- Filen innehåller dessutom `<meta http-equiv="Cache-Control" content="no-cache, no-store, must-revalidate">`, `Pragma: no-cache` och `Expires: 0` som extra skydd när filen öppnas via HTTP. Öppnas den lokalt (dubbelklick) finns ingen cache.
- ”💾 Spara som HTML‑fil” skapar alltid ett **unikt filnamn** med version, kommun, datum och klockslag (t.ex. `va-simulering-v1.1-Uppvidinge_kommun-2026-11-27_kl09.33.36.html`).

## Samhällen (per-ort-förutsättningar)

I fliken **Samhällen** i appen anger du förutsättningar per samhälle i Uppvidinge (Åseda, Lenhovda, Norrhult‑Klavreström, Alstermo, Älghult, Fröseke, Lindshammar, Marhult, Sävsjöström + landsbygden): invånare, vattenverk, **reservoar-/vattentornsvolym (m³)**, **reservkraft** och **bränsletank (”el-tank”, L)** + generatorförbrukning (L/h). I Simulering visas påverkan per samhälle i kort **3c**: buffertid (h) utan produktion och personer utan vatten, utan/med utvärderad lösning.

## Övningar (Livsmedelsverket)

Fliken **Övningar** i appen länkar till Livsmedelsverkets publicerade övningsmaterial om VA/dricksvatten: digital övningsbank [”Testa din beredskap”](https://www.livsmedelsverket.se/ova/), [Handbok i krisberedskap och civilt försvar inom dricksvatten 2024](https://www.livsmedelsverket.se/491244/globalassets/publikationsdatabas/handbocker-verktyg/handbok-i-krisberedskap-och-civilt-forsvar-for-dricksvatten/handboken-i-krisberedskap-och-civilt-forsvar-for-dricksvatten_2024.pdf) med **Bilaga 2 scenariobank**, [Modul 7 – utbildning och övning](https://www.livsmedelsverket.se/globalassets/foretag-regler-kontroll/krisberedskap/krisberedskap-dricksvatten---vaka/modul-7.-utbildning-och-ovning.pdf), [övningskortlek för företag (PDF, okt 2024)](https://www.livsmedelsverket.se/4aa00c/globalassets/beredskap/scenarier-ovningskortlek-foretag-oktober-2024.pdf), stödmaterial-sida och webbinarier. Där finns också **tio övningsscenarier återskapade i appen** (sammanfattade från Handbok 2024 Bilaga 2 + övningsbanken) – var och en med frågor och en ”▶ Kör i simuleringen”-knapp – plus en kopplingstabell från deras scenarier till våra tio och en lokal **övningslogg**.

## Funktioner i v1.5–v1.6

- **Ändra parametrarna själv**: allvarlighetsgraden är ett snabbval – redigera sedan produktion %, varaktighet, L/p/d, andel utan vatten %, kostnad och scenario-specifikt värde (t.ex. reservkraftstimmar). Reglaget återställer.
- **Ett scenario i taget**: i Jämförelse och Rekommenderade lösningar väljer du ”alla” eller ett enda scenario i dropdownen.

## Funktioner i v1.7

- **Status istället för poäng** på lösningar: ej påbörjad / planerad / pågående / klar. Klar = full effekt i modellen, pågående = 2/3, planerad = 1/3. Gamla sparade poängvärden konverteras automatiskt när appen laddas.
- **Knappar per scenario** i Rekommenderade lösningar – alla lösningar syns inte på en gång; klicka på ett scenario, hantera dess lösningar, gå tillbaka med ”← Till översikten”.
- **Tio LVA-övningar återskapade i appen** i fliken Övningar (inte bara länkar): scenario-text + diskussionsfrågor + knapp som kör övningen direkt i simuleringen.

## Funktioner i v1.8 (buggfix)

- **v1.7 kunde visa en helt tom, oklickbar sida** för den som hade sparad data frå tidigare version (status-konstanter lästes innan de initierats vid inläsning). Fixad i v1.8; inläsningen är dessutom skyddad så ett oväntat fel aldrig gör sidan tom. Gamla sparade poäng konverteras fortfarande automatiskt till status.

## Viktigt

Detta är ett **övnings- och analysverktyg**. Alla utfallssiffror är grova uppskattningar för att öva resonemang – inte prognoser eller beslutsunderlag i en verklig kris. Verktyget ersätter inte risk- och sårbarhetsanalysen (RSA) eller VA‑beredskapsplanen.

## Kompletterande verktyg

Scenarierna kopplas till händelseplaner **e1–e8** i systerprojektet [VA‑Beredskapsplan – Beredskapsprogram](https://github.com/ante131/Beredskapsprogram) (`index.html`: checklista, planmall, händelseplaner, kontakter, bibliotek).

## Källor

- [Uppvidinge kommun – Dricksvatten](https://www.uppvidinge.se/bo-bygga-och-miljo/vatten-och-avlopp/dricksvatten.html)
- [Uppvidinge kommun – Kommunalt avlopp](https://www.uppvidinge.se/391.html)
- [Uppvidinge kommun – Spara vatten / vatten i kris](https://www.uppvidinge.se/kommun-och-politik/kommunens-organisation/kommunens-krisorganisation/krisberedskap/spara-vatten.html)
- [Länsstyrelsen Kronoberg – Regional vattenförsörjningsplan](https://www.lansstyrelsen.se/kronoberg/miljo-och-vatten/atgarder-och-verksamheter-i-vatten/regional-vattenforsorjningsplan.html)
- [Livsmedelsverket – Guide för planering av nödvattenförsörjning](https://www.livsmedelsverket.se/globalassets/publikationsdatabas/handbocker-verktyg/guide_for_planering_av_nodvatten.pdf)
- [MSB – Handbok i kommunal krisberedskap 2: Dricksvatten](https://rib.msb.se/filer/pdf/29212.pdf)
