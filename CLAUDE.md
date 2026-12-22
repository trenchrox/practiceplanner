# PracticePlanner

Planeringsverktyg för träningspass och säsong, för tränare på iPad. En del av Handbollssviten (Tracker, Teambuilder, Playbook, Matchanalys). Appen är på svenska (UI, kommentarer och commit-meddelanden).

Det gemensamma för sviten (jämförelse av apparna, förslaget om gemensam profil) står i `trenchrox/handbollssviten`, `CLAUDE.md`. ID-regler och dataformat står i `suite-schema.md` i det här repot. Läs den innan du ändrar ID:n eller export/import.

## Hårda regler

- **Appen är en enda HTML-fil**, `practiceplanner.html`. Dela inte upp CSS eller JS i separata filer.
- Inget byggsteg, inga beroenden, ingen paketfil. Filen öppnas direkt i webbläsaren eller serveras statiskt.
- Allt är på klientsidan. Ingen server, inget konto, ingen inloggning. Appen kan hantera uppgifter om barn (spelar-ID från Teambuilder), så det här är inte förhandlingsbart.
- Ändra aldrig lagringsnyckeln eller datamodellen utan migrering. Användarna har riktig data på sina enheter.
- Lägg inte till PIN eller lösenord. Inloggning i sviten hör hemma på svitens startsida (se "Gemensam profil").
- Byt aldrig namn på repot eller på `practiceplanner.html` när appen väl ligger ute. Lagring och service worker är knutna till adressen.

## Filer

| Fil | Innehåll |
|---|---|
| `practiceplanner.html` | Hela appen (~470 kB, varav ca 280 kB bilder). Typsnitten är base64-inbäddade i `@font-face`. |
| `index.html` | Liten omdirigering till `practiceplanner.html`, så att rotadressen öppnar appen i stället för att ge 404. Ingen app-kod, ingen version att höja. |
| `docs/manual.html` | Manualen (källan), med skärmbilderna inbäddade. Manualen uppdateras enligt regeln "Manualen: samla tio ändringar" nedan. |
| `docs/make_manual_pdf.cjs` | Bygger `docs/practiceplanner-manual.pdf` ur manualen (`node docs/make_manual_pdf.cjs`). Webbsidan och PDF:en kopieras till `trenchrox/handbollssviten` (`manualer/`). |
| `.nojekyll` | Tom fil som stänger av Jekyll på Pages. |
| `suite-schema.md` | Sviteövergripande ID- och dataformat, version 1. Kopia, ska hållas lika i alla repon. |
| `CLAUDE.md` | Den här filen. |

Finns inte än: `manifest.json`, `sw.js`, ikoner. Se "Att göra".

## Design

Följer Tracker (`trenchrox/handball_g_trk`), eftersom båda är arbetsverktyg för iPad. Kompendierna (Roboto Slab och Open Sans, ljust papper) är dokument och ska inte vara förebild.

- **Typsnitt:** `Big Shoulders` 700 för rubriker och siffror (smalt, rubrikstorlekarna är därför höjda ca 40 %), `Instrument Sans` 400 och 700 för text. Båda är kopierade som base64 ur Trackers fil. Vikt 600 mappas till 700.
- **Hörn:** 0 (skarpa), som Tracker.
- **Accent:** turkos, `--accent: #1ed6bd` (mörkt) och `#087a6c` (ljust, mörkare sedan 2.8 för att vit text ska nå 4,5:1). Vald för att ingen annan app i sviten använder den. Gult är Tracker, blått Teambuilder, grönt Playbook, rött/rosa, orange och ljusblått används av kompendierna och manualerna. Använd turkos för primärknappar, aktiv menyrad, fokusring och filter. Gult, grönt och rött finns bara som statusfärger (påbörjad, planerad, för långt) och i övningsgruppernas färger.
- **Tokens** på `:root`: `--bg`, `--panel`, `--card`, `--card2`, `--line`, `--text`, `--muted`, `--accent`, `--on-accent`, `--yellow`, `--blue`, `--green`, `--purple`, `--red`. Ytor är Trackers `#1c1c1e` och `#2c2c2e`.
- **Ljust tema:** `body.light` ändrar tokens. Valet sparas i `S.theme` (`'dark'` eller `'light'`, saknas = mörkt) och `applyTheme()` sätter klassen och `theme-color`.
- **Övningsgrupper** har färg i konstanten `GROUPS` (FP, SK, HA, LK, FS, OF, målvakt, BAS, EG). Färgerna är Apple-paletten som Tracker använder.
- **Stående iPad (≤980 px):** menyn blir en rad med `Mer ▾` för filåtgärder och tema. Övningsbanken är en utfällbar panel (knappen `#bankToggle` sätter klassen `bank-open` på `#planView`). Varje övning har en `+`-knapp, eftersom drag och släpp är svårt med touch. Samma `+`-knapp visas på alla enheter utan hover.
- **Utskrift** (`#print`) har egen CSS i `@media print` och är vit.

## Filens struktur

1. `<head>`: meta (viewport med `viewport-fit=cover`, `theme-color`, `color-scheme`, `apple-mobile-web-app-capable`), `@font-face`, ett `<style>`-block.
2. `<body>`: `<nav class="side">`, översiktsvyn `#overView`, planvyn `#planView` (bank + passplan), dialogerna `#dlgEx`, `#dlgSess`, `#dlgNewEx`, `#dlgDg`, `#dlgAsk`, `#print` och `#toast`.
3. Ett `<script>` utan moduler. Ordning: `APP_VERSION`, konstanter (`BUILTIN` = inbyggda övningar, `GROUPS`, `CHIPS`, `KEY`), tillstånd (`S`), `load`/`save`, hjälpfunktioner (`rid`, `esc`, `toast`), bank (`renderBank`), passplan (`render`, `addBlock`, drag och släpp), dialoger, import/export, utskrift (`buildPrint`), säsong och översikt (`occurrences`, `renderOverview`, `renderSetup`), `show()`.

### Vyer

| Vy | Syfte |
|---|---|
| `#overView` | Säsongsöversikt: alla träningar vecka för vecka med status. Om säsong saknas visas inställningen för den. |
| `#planView` | Ett pass: övningsbank till vänster (panel i stående), tidslinje med ett spår per nivå eller plan. |

`show()` växlar mellan dem med `S.view` (`'over'` eller `'plan'`).

## Konventioner i koden

- Vanilla JS, ingen ramverkskod. Rendering sker genom att bygga HTML-strängar och sätta `innerHTML`. **Användartext ska alltid gå genom `esc()`.**
- ID:n skapas med `rid(prefix)`: `prefix_` plus 8 tecken a–z och 0–9, som i `suite-schema.md`. Inbyggda övningar har kompendiets kod (`ex_FS11`). Egna övningar får `ex_eg_…` och koden `EG1`, `EG2` …
- Skriv ändringar till `S` och anropa sedan `save()`.

## Datamodell

Lagring: `localStorage`, nyckel `handbollssviten.practiceplanner.v1` (äldre nyckel `handbollssviten.passplaneraren.v1` läses om den nya saknas). **Hela appens data är ett JSON-objekt `S`.** `save()` skriver hela objektet. Utanför `S` finns en enda nyckel till: `handbollssviten.practiceplanner.backup` (tidpunkten för senaste export, millisekunder som text, sedan 2.8). Den visas som "Senaste backup" i menyn, följer inte med i exporten och kan läsas av startsidan.

```
S = { own: [exercise],        // egna övningar (inbyggda ligger i BUILTIN i koden)
      sessions: [session],
      groups: [group],        // importerade träningsgrupper från Teambuilder
      seasons: [season],
      season?, current, view, theme? }

session = { id: ses_…, name, date, venue, lengthMin, levelSplit, doubleCourt,
            time?,              // starttid "TT:MM" (från träningsdagen eller "Ändra passet"); finns den visas klockslag i stället för minuter
            seasonId?,
            dayId?,             // koppling till träningsdag i säsongen
            tracks: [{ id: trk_…, name, court: 'A'|'B'|'G', groupId: grp_…|null,
                       kind?: 'gk' }],   // kind 'gk' = målvaktsspår, max ett per pass, alltid sist
            blocks: [{ id: blk_…, exerciseId, trackId: trk_…|'all', startMin, durMin }] }
```

Målvaktsspåret är ett vanligt spår med `kind: 'gk'` (valfritt fält, saknas på äldre pass). `targetTrack(s, e)` väljer spår för plusknappen: målvaktsövningar (`isGk(e)`: grupp RE, PO, ST, UK, SF, eller egen övning med `gk: true`) till målvaktsspåret om det finns, annars första spåret. Blocken med `trackId: 'all'` gäller även målvaktsspåret. Säsongens träningsdagar har valfria `gkTrack: true`, som ger nya pass ett målvaktsspår (påverkar inte pass som redan finns). Fälten `kind` och `gk`, id-prefixet `dgm_`, planbilderna (`handbollssviten/diagram@1`) och `extraDiagrams` är tillägg till `suite-schema.md` v1 (införda där 2026-11-18, som valfria fält utan ny version). Kopiorna av `suite-schema.md` i de andra repona behöver uppdateras med.

**Planbilder** ritas i Playbook och sparas som data. `exDiagrams(e)` läser dem och `diagramList(e)` skriver: egna övningar har `e.diagrams`, inbyggda övningar har `S.extraDiagrams[exerciseId]` (valfritt fält, saknas hos äldre användare). Båda är listor av `{id: dgm_…, caption, diagram}` där `diagram` har formen `handbollssviten/diagram@1`: `{schema, court:'half', defense, tokens[], paths[]}` (meter på halvplanen, se Playbooks `CLAUDE.md`). Egna övningars bilder följer med i exporten (`exercises`), `S.extraDiagrams` följer med som `extraDiagrams` i exportfilen. `diagramSVG()` ritar bilden (en kopia av Playbooks plan och symboler, med pilspetsar och stegnummer när det finns flera steg) och `cleanDiagram()` rensar all data som kommer in (både från Playbook och vid import): okända fält bort, längder och antal begränsade.

Ritverktyget är Playbook i en iframe: knappen **+ Planbild** i förklaringen anropar `openDiagramEditor()`, som öppnar `#dlgDg` med `../playbook-handboll/playbook.html?embed=1` (samma adress, annan sökväg) och pratar med den via `postMessage`. Protokollet och reglerna står i Playbooks `CLAUDE.md` ("Inbäddat läge"). Planeraren släpper bara igenom meddelanden från samma adress och från den egna iframen. Det fungerar inte från en lokal fil (`file://`) och kräver uppkoppling första gången (ritverktyget ligger i Playbook, inte här). Ändra inte meddelandena utan att ändra Playbook i samma veva. De inbyggda bilderna i `IMG` kan inte redigeras.

Bilderna i förklaringarna ligger i konstanten `IMG` (övnings-id → lista med `{a, w, h, d}`, `d` är en data-URL i WebP, högst 520 px). De kommer ur kompendierna i `trenchrox/handbollssviten` och är kopplade till övningar utifrån bildtext och sammanhang. Nu finns 27 bilder på 18 övningar. Raden är mycket lång, så skriv inte ut den. Fler bilder läggs till med samma format (förminska till högst 520 px, WebP). `IMG` följer inte med i export.

Säsongsobjektet (`seasons[]`: namn, första och sista träning, träningsdagar, uppehåll) är härlett ur `renderSetup` och `occurrences`. Läs koden innan du förlitar dig på fälten.

Export och import är filen `{ schema: 'handbollssviten/planner@1', exercises, sessions, groups, extraDiagrams, seasons, season }`. `seasons` (säsongerna) och `season` (id för den säsong som visas) är valfria fält sedan 2.7 och saknas i äldre filer. Vid import rensas säsonger med `cleanSeason()`, nya läggs till, och en som finns med samma id men annat innehåll ersätts bara efter fråga. **Tema, vy och aktuellt pass följer inte med.** Ångra (`undoStack`, `pushUndo`, `undo`) ligger bara i minnet och sparas inte. Import och export ska följa `suite-schema.md`. Ändras formatet höjs versionen i `schema` (`planner@2`) och äldre filer ska fortfarande kunna läsas.

Sedan 2.8:
- **Inget demopass.** En ny användare börjar med `sessions: []` och säsongsinställningen har en tom träningsdag. Inga klubbnamn står i koden. "Grupp och dag" i passdialogen hämtas ur säsongens träningsdagar (`venueOptions()`); ett värde som redan står på ett pass finns alltid kvar i listan.
- **Dialoger:** öppna dem med `openDlg(d)` (namn från rubriken, markören i första fältet). Enter i ett fält klickar dialogens `.btn.primary`, Esc stänger. Använd `ask({title, text, ok, danger, input?})` i stället för `confirm()` och `prompt()`, och `fieldErr(input, text)` för besked vid ett fält.
- **Ångra** täcker även ett borttaget pass (`removeSession`, posten `{del, idx}` i `undoStack`) och "Utgå från förra passet" (`copyFrom`). `toast(text, {label, fn})` ger ett besked med knapp.
- **Klockslag:** `clk(s, min)`, `rangeTxt(s, b)` och `l1Txt()` skriver tider. Använd dem i stället för att skriva ut `startMin` direkt.
- **Menyn:** huvudknappen är "Planera nästa träning" (`planNext()`), "Löst pass" skapar ett pass utanför säsongen.
- **Översikten** börjar vid aktuell vecka; veckor som passerat ligger bakom knappen "Visa tidigare veckor" (`showPastWeeks`, bara i minnet).

Nya fält läggs till som valfria med standardvärde (som `S.theme`) i stället för att kräva ny data.

## Versionering

- Versionen står i en enda konstant: `const APP_VERSION = '2.0'` överst i scriptet. Den visas i sidomenyn (`#appVersion`). Ändra den inte på något annat ställe.
- **Regel, gemensam för hela sviten** (alla appar och startsidan började på 2.0 den 2026-12-03, därefter räknar varje app sin egen version):
  - **Andra siffran höjs** vid nya funktioner och fixar (2.0 → 2.1).
  - **Första siffran höjs** vid stora steg, och alltid när lagringsformatet ändras (till exempel byte från `localStorage` till IndexedDB). Då krävs alltid en migrering av befintlig data.
  - Äldre versionsnummer (1.x) i texter och commits avser tiden före omräkningen. Numren jämförs aldrig som tal.
- **Höj alltid versionen vid varje ändring av `practiceplanner.html`.** När en service worker finns styr versionen dess cache.
- Appens version och `schema`-versionen i exportfilen är två olika saker.

## Gemensam profil (inte beslutad)

Inloggning i sviten ska ske på startsidan, inte i varje app. Förslaget i `trenchrox/handbollssviten` (`CLAUDE.md`, "Förslag: gemensam profil") är en profil i `localStorage` under nyckeln `svit_session` med `{version, lagId, namn, logga?, farg?, aldersgrupp?}`. Det är ingen riktig inloggning, eftersom GitHub Pages inte kan kontrollera lösenord.

När det är beslutat ska PracticePlanner:
- läsa `svit_session` vid start och inte ha någon egen inloggning,
- knyta sin data till `lagId` så att import till fel lag stoppas,
- fungera fristående när profilen saknas.

Inget av detta är byggt, med ett undantag: Svitbandet (se längst ner) läser `svit_session` bara för att visa klubbens namn och logga. Skriv aldrig till `svit_session`, och använd den inte till något annat förrän det är beslutat. Öppen fråga: på iPad kan en app på hemskärmen ha egen lagring, så profilen från startsidan syns kanske inte i en installerad app. Det måste provas på en riktig iPad.

## Servering

- Appen serveras från GitHub Pages ur det här repot (`trenchrox/practiceplanner`).
- Adress: `https://trenchrox.github.io/practiceplanner/practiceplanner.html` (bekräftad av användaren). Rotadressen `https://trenchrox.github.io/practiceplanner/` skickar vidare dit via `index.html`.
- Lägg inte till en `sw.js` med brett scope som kan ersätta en annan apps service worker på samma domän. Använd cachenamnet `handboll-planner-v` + `APP_VERSION` och radera bara cacher med det prefixet.

## Att göra

- `manifest.json`, `sw.js` och ikoner (appen är inte installerbar än).
- Beslut om lagring: nuvarande `localStorage` räcker för små datamängder men tål mindre än IndexedDB. Byte kräver migrering och version 2.0.
- Gemensam profil (se ovan).
- Testa på en riktig iPad: stående och liggande, touch, tillägg via `+`, utskrift, och särskilt **+ Planbild** (Playbook i en iframe, ritning med fingret, både i Safari och som installerad app).
- Drag och släpp med touch är obeprövat på iPad.

## Manualen: samla tio ändringar (regel från 2026-12-07)

Manualen (`docs/manual.html` och `docs/practiceplanner-manual.pdf`) skrivs **inte om vid varje ändring**. Samla ändringar i `docs/manual-att-uppdatera.md`, en rad per ändring som påverkar vad en användare ser eller gör (version, vad som ändrats, vilket avsnitt som berörs). När listan har **10 ändringar**: skriv om manualen, bygg om PDF:en (`node docs/make_manual_pdf.cjs`) och kopiera båda till `trenchrox/handbollssviten` (`manualer/`), töm listan och sätt manualens versionstext till den nya versionen. Fram till dess står manualens versionstext kvar på den version den senast uppdaterades till. Versionshöjning, tester och commit-meddelanden gäller som vanligt. Användaren kan be om en uppdatering före tio, och då gäller det den gången. Regeln är gemensam för hela sviten.

## Arbetssätt

- **Fråga alltid före commit och push.** Efter varje ändring: beskriv vad som ändrats och fråga om det ska pushas. Skapa aldrig PR utan att användaren ber om det.
- Läs bara de delar av filen som behövs. De första raderna med `@font-face` är enorma base64-rader, så använd `grep -n` och undvik att skriva ut hela rader.
- Verifiera ändringar genom att öppna filen i en webbläsare (Playwright med Chromium). Testa både tomt tillstånd (ny säsong) och med data, i mörkt och ljust tema, samt stående (820 px) och liggande (1180 px) format.
- Commit-meddelanden på svenska.

## Svitbandet (infört 2026-12-03)

Överst i appen ligger ett 44 px högt band med **Hem**, namnen på de andra apparna (länkar, den aktiva markerad) och klubbens namn och logga från `svit_session` (bara visning, appen skriver aldrig dit). Det är ett eget `<script data-app="practiceplanner">` längst ner i filen som bygger bandet och sin egen CSS. **Koden är identisk i alla appar**: ändra den inte här för sig, utan i `svitband.js` i `trenchrox/handbollssviten` och kopiera till alla. Hem-knappen i sidomenyn är borttagen. Bandet döljs vid utskrift. Lagval i bandet finns inte än.
