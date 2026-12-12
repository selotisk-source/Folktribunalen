# Evidensnot – 4 december 2026
## Hormuz: UKMTO #229

UKMTO:s incidentlista visar en verifierad rapport daterad 2 december 2026: en LNG-tanker träffades av ett okänt projektilföremål under utgående passage genom Hormuzsundet. Besättningen uppges vara säker. Skadebedömning och miljöpåverkan var ännu okända i notisen. Händelsen ska beskrivas enligt UKMTO:s klassificering; den fastställer inte projektilens ursprung eller ansvarig aktör.

UKMTO listar även #228, en tankerträff 27 november norr om Khasab, Oman. Håll incidenterna åtskilda och slå inte ihop dem till en totalsiffra utan fartygsidentitet, tid, position och oberoende bekräftelse.

Primärkälla: https://www.ukmto.org/recent-incidents
Kontrolltid: 4 december 2026.

## USA:s kongress – resultattavla

NPR:s AP-baserade resultattavla, uppdaterad 4 december 2026 00:54 ET, visar 260 demokratiska och 173 republikanska mandat i representanthuset. Senatens resultattavla visar 54 demokrater, två oberoende som grupperar sig med demokraterna och 44 republikaner. Siffrorna beskriver valresultat/mandat i den tillträdande kongressen, inte den ännu sittande kongressens mandatfördelning före 3 januari 2027.

Källa: https://apps.npr.org/2026-election-results/
Kontrolltid enligt resultatsidan: 4 december 2026 00:54 ET.

## Europas AI-infrastruktur – EuroHPC

EuroHPC:s officiella upphandlingssida står fortsatt som Open och anger:
- Lot 2: 30 december 2026 kl. 17.00 (Europe/Luxembourg).
- Frågor om Lot 2: senast 9 december 2026.
- Lot 1: 4 februari 2027 kl. 17.00.
- Tidigare utkast och inlämnade anbud ska återskapas och lämnas via de nya länkarna.

Ingen tilldelning eller vinnande konsortiegrupp identifieras på den kontrollerade utlysningssidan.

Primärkälla: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
Oberoende kontroll: https://www.hellotender.eu/en/tenders/call-for-tenders-for-the-selection-of-artificial-i-821175-2026

## Render – teknisk kontroll

Render-listning 4 december visar:
- `folktribunalen` statisk webbplats: aktiv, ej suspenderad, auto-deploy från `main`.
- `folktribunalen-editorial` backend: aktiv, ej suspenderad, auto-deploy från `main`.
- `folktribunalen-db`: status `available`, men databasens `ipAllowList=[]`.

En read-only anslutningskontroll med `SELECT 1` avvisades uttryckligen av Render eftersom IP-allowlisten är tom. Ingen SQL-ändring eller annan databasändring gjordes.

Databasens registrerade utgångstid är 2026-12-04 21:18:55 UTC (23:18:55 Sofia-tid). Detta är dagens konkreta driftprioritet. Tjänsternas aktiva status innebär inte att publik route eller artikelinnehåll är tillgängligt.

## PR- och godkännandespärr

PR #71 och #73:s senaste registrerade review submissions och inline review threads var tomma vid kontrollen. Den senast inlästa masterplanen anger PR #71 Open/Draft, head `69aa097e38f29a4c3b797b56c6b1d9f451bb570e`, utan godkännande av aktuell version. Endast äldre commit `d7a9d7e907f6e3bccfb2a6e212402ca297d06b7a` har dokumenterat versionsbundet chefredaktörsgodkännande.

PR #71 ska ligga kvar i Draft. Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller LIVE-publicering får ske på grundval av det äldre godkännandet.

Nästa huvudartikel (PR #38, Synkronicitetsprotokollet) förblir parkerad tills artikel 2 har separat godkännande av exakt aktuell commit, publicerats genom den anslutna redaktionella adminvägen och verifierats LIVE med korrekt HTTP-status, rubrik, ingress och fulltext.
