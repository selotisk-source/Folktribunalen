## Senaste arbetskontroll – 2 januari 2027, 08:24 EET

- PR #71 är Closed / Merged för exakt godkänd head d32d071563ffb7551907ddd079bc81ca3b17f281; merge commit 53461a463508a8ca4998f0a726287c66c9fff2f4. Detta är GitHub-merge, inte LIVE-publicering.
- PR #92 är Open / Draft, inte mergad. Dagens artikeluppdatering och evidensnot är sparade i PR #92:s branch. Senaste head efter dagens skrivningar: 60b047fc0a298986e3d94ad4136552c96bd8f945. Denna exakta version saknar chefredaktörsgodkännande. Håll Draft.
- PR #73 är Open / Draft, inte mergad. Dagens masterplan och Daily Desk har sparats i dokumentationsgrenen; senaste head 2ec1ef588130b443a2de83fc96497a0e50a0b9a0. Ingen rebase eller synk mot main.
- EuroHPC Lot 2 stängde 30 december. Reuters återger fem anbud från Tyskland, Italien, Spanien och Portugal. EuroHPC:s 21 december-notis kräver återskapande/ny inlämning av tidigare drafts och submitted tenders. HelloTender/TED-återgivning anger offentlig öppning 7 januari kl. 15.00, men detta måste primärbekräftas i Funding & Tenders/TED.
- IMO bekräftar 192 regionala incidenter och 33 dödsfall per 1 januari. UKMTO Warning 002-27 rapporterar tanker träffad av okänd projektil 31 december i Hormuz; UKMTO Advisory 003-27 den 2 januari varnar för betydande militär aktivitet och möjlig AIS-/kommunikationsstörning, inte för en bekräftad fartygsattack eller formell stängning.
- Render: frontend senaste Live 16 november (Meta/Ofcom-commit a43f1579058824a36ccad6245d4616551505431e); backend senaste Live 4 november (6a835783553565f239864a9da7160d9f79f692b2). Postgres available/not_suspended men ipAllowList tom. Backendens DATABASE_URL saknas enligt senaste inventering. Dagens webbkällöppningar av frontend, artikelroute och health misslyckades; ingen HTTP-status. Tidigare dokumenterad sidkontroll visade fel H1/ingress och database:false.
- Ingen deployment, databas-/allowlist-/miljövariabeländring eller frontendändring. Huvudartikel 2 är inte korrekt LIVE-verifierad. Nästa huvudartikel får inte starta.

---

## Aktuell arbetskontroll – 2 januari 2027, 03:06 EET

### Huvudartikel 2 – versions- och publiceringsstatus
- **PR #71** är Closed / Merged. GitHub PR-metadata anger merge-tid 1 januari 2027 02:01:38 UTC, merged head `d32d071563ffb7551907ddd079bc81ca3b17f281` och merge commit `53461a463508a8ca4998f0a726287c66c9fff2f4`. PR #73:s tidigare arbetslogg anger att ett separat chefredaktörsgodkännande av exakt head `d32d071563ffb7551907ddd079bc81ca3b17f281` registrerades i GitHub issue-kommentar 8270680820 den 1 januari 2027 02:01:31 UTC. GitHub formella review-lista för PR #71 är tom; godkännandet var en versionsbunden redaktionell kommentar, inte en formell GitHub APPROVE-review.
- **PR #92** är skapad 2 januari 2027 01:07:53 UTC som Open / Draft, base main @ `53461a463508a8ca4998f0a726287c66c9fff2f4`, head `ad5056515981fe03d9fa2918a1aa3981d4133619`. Den innehåller en daterad komplettering till samma huvudartikel, inte en ny huvudartikel. PR #92 har 1 commit, 1 ändrad fil, inte mergad; review submissions och inline review threads är tomma. Den ska förbli Draft tills separat chefredaktörsgodkännande av exakt aktuell head.
- Artikelns nuvarande kanoniska fil på main före PR #92 hade blob `8838cca7bd52f17be4e99d8087559e5444611505`. PR #92:s uppdaterade artikelblob efter återläsning är `db3abf65815a9748da97a7ab996fc7f80b3a0f0d`.
- PR #73 förblir Open / Draft. Dess branch `editorial/masterplan-status-2026-11-18-draft-gate` jämförd mot main den 2 januari: 250 commits före och 4 bakom; status diverged. Ingen rebase, merge eller synk har utförts. Denna arbetsnotering ligger i samma Draft-branch; main är oförändrad.

### EuroHPC – materiell proceduruppgift 21 december
- EuroHPC:s officiella utlysningssida, uppdaterad 21 december 2026, säger att av tekniska skäl kommer alla inlämningar som då finns i systemet – både draft och submitted tenders, oavsett lot – inte att beaktas. Alla anbud måste återskapas och skickas in via de nya inlämningslänkarna. EuroHPC anger att endast länkarna ändrats, inte upphandlingsdokumentens innehåll.
- Lot 2:s publicerade frist 30 december 2026 kl. 17.00 Luxemburg-tid har passerat; Lot 1:s frist är 4 februari 2027 kl. 17.00. Utlysningssidan visar fortfarande etiketten Open. Den etiketten är inte bevis för att Lot 2-fristen förlängts eller att nya Lot 2-anbud fortfarande tas emot.
- Reuters 30 december återger kommissionstalesperson Thomas Regniers uppgift om fem anbud: Tyskland två, Italien ett, Spanien ett, Portugal ett. Reuters anger separat, med anonym källa, att Domyn ledde Italiens anbud. Ingen offentlig primärlista över samtliga konsortier eller kontroll av att varje anbud återskapades via de nya länkarna har identifierats.
- Portugals regering bekräftade 30 december en egen kandidatur. Resolução do Conselho de Ministros n.º 234/2026 anger att plats, infrastruktur, operatör och anslutningspunkter inte var fastställda i resolutionens skede och att nätkapacitet måste kunna tillhandahållas på en tidsplan som passar projektet. Spanien och Portugal lämnade separata kandidaturer enligt EFE/La Voz de Galicia 1 januari; fullständiga spanska primärhandlingar återstår.
- Primärkällor: EuroHPC, https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en ; Portugals regering, https://portugal.gov.pt/gc25/comunicacao/comunicados/portugal-submete-candidatura-a-gigafabrica-de-inteligencia-artificial ; Diário da República, https://files.diariodarepublica.pt/1s/2026/12/23500/0000300004.pdf .
- Oberoende rapportering: Reuters 30 december, https://www.reuters.com/legal/litigation/domyn-leads-italys-bid-host-eu-ai-gigafactory-2026-12-30/ ; EFE återgiven av La Voz de Galicia 1 januari, https://www.lavozdegalicia.es/noticia/economia/2026/12/31/portugal-espana-competiran-finalmente-separado-gigafactoria-europea-ia/00031798740193051266112.htm ; ECO 2 januari, https://eco.sapo.pt/especiais/ha-tres-gigafabricas-de-grande-escala-e-cinco-candidatos-quem-sao-os-concorrentes-de-portugal/ .
- Öppet: EuroHPC:s bekräftelse av giltig nyinlämning för samtliga fem anbud; fullständig konsortielista; officiella platser; utvärderings-/tilldelningsdatum; bindande finansieringsåtaganden och nätanslutningar.

### Render och publik route – 2 januari
- Frontend `folktribunalen`, service `srv-dblpumgm7kps73bv55e0`: static site, branch main, auto-deploy yes, not_suspended. Senaste Live deployment i Render-listan är fortfarande 16 november 2026, commit `a43f1579058824a36ccad6245d4616551505431e` (“Set Meta Ofcom as current lead story”). AI-infrastrukturdeploymenten `0df0bf37902287b6bab130d727ec1b862a7bb262` är deactivated.
- Backend `folktribunalen-editorial`, service `srv-dblq2r0n74is73cchqh0`: web service, branch main, auto-deploy yes, not_suspended. Senaste Live deployment är 4 november 2026, commit `6a835783553565f239864a9da7160d9f79f692b2`.
- Direkt curl 2 januari mot startsida, AI-artikelns hash-route och backend `/api/health` gav DNS-fel `Could not resolve host`, exit 6 / HTTP 000 för samtliga. Webbkällans öppningar av samma tre URL:er misslyckades. Ingen sidtext eller HTTP-status kunde hämtas i denna körning. PR #73:s redan dokumenterade direkta kontroll 1 januari efter PR #71-merge hade däremot fått HTTP 200 på startsida och hash-route, men H1/ingress var fortfarande Meta/Ofcom medan brödtexten var AI-infrastruktur; backend `/api/health` svarade `{"ok":true,"database":false}`. Senaste observerade lyckade sidinnehåll är alltså felmappat och inte korrekt LIVE-publicering.
- Postgres `folktribunalen-editorial-db`, ID `dpg-dcjj65l6e07s73d630eg-a`: `available`, `not_suspended`, Free, PostgreSQL 18, Frankfurt, `ipAllowList=[]`, `connectionPool=none`, expiresAt `2027-01-19T01:44:54Z`. Ingen SQL-anslutning eller skrivning har utförts. Den tomma allowlisten och avsaknaden av connection pool innebär att DB-publiceringskedjan inte är verifierad.

### Publiceringsspärr och fortsatt ordning
- PR #71:s merge är historiskt godkänd för exakt head `d32d071563ffb7551907ddd079bc81ca3b17f281`, men den är inte bevis på LIVE-publicering. Ingen korrekt LIVE-route-kontroll har genomförts.
- PR #92 är den enda aktuella ändrings-PR:n för huvudartikel 2 och ska förbli Draft. Ingen Ready for review, merge, cherry-pick, deploy, databasändring, frontendändring eller publicering före separat chefredaktörsgodkännande av exakt PR #92-head.
- DNS-resolution och faktisk route-/HTTP-kontroll saknas. Adminväg och DB-publiceringskedja är inte end-to-end-verifierade. Ingen alternativ publiceringsväg ska användas.
- Huvudspår 3 – Synkronicitetsprotokollet – och övriga huvudspår förblir parkerade som huvudartiklar tills artikel 2:s godkända version faktiskt publicerats via ansluten adminväg och publika route kontrollerats med korrekt HTTP-status, rubrik, ingress och fulltext.
- Återkommande hyllningar till Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski kvarstår. Levski-underlaget ska hänvisa till National Museum Vasil Levski – Documentary Heritage och Bulgariens nationalbiblioteks Levski's Notebook; inga citat utan kontroll mot originaltext.

---

## Aktuell arbetskontroll – 1 januari 2027, efter merge av artikel 2

### GitHub och redaktionell status
- PR #71, **Europas AI-infrastruktur – faktakontrollerad version 1 januari 2027**, har godkänts av chefredaktören för exakt head `d32d071563ffb7551907ddd079bc81ca3b17f281`, markerats Ready for review och squash-mergats till `main`.
- Merge commit: `53461a463508a8ca4998f0a726287c66c9fff2f4`.
- Artikelns fil i `main`: `editorial/drafts/2026-11-13-europe-ai-infrastructure.md`; blob SHA `8838cca7bd52f17be4e99d8087559e5444611505`. Artikeln är mergad i GitHub, men detta bevisar inte att den är publicerad på den publika webbplatsen.
- PR #73 är fortfarande Open / Draft. Denna arbetskontroll läggs endast i PR #73:s dokumentationsgren; `main` ändras inte av denna dokumentationsuppdatering.

### Render – aktuell deploymentinventering
- Frontend `folktribunalen`, service `srv-dblpumgm7kps73bv55e0`: auto-deploy från `main`, inte suspenderad. Senaste Live deployment som Render returnerar är fortfarande commit `a43f1579058824a36ccad6245d4616551505431e` från 16 november 2026. Ingen deployment av merge commit `53461a463508a8ca4998f0a726287c66c9fff2f4` finns i den aktuella deploylistan.
- Redaktionell backend `folktribunalen-editorial`, service `srv-dblq2r0n74is73cchqh0`: auto-deploy från `main`, inte suspenderad. Senaste Live deployment är fortfarande commit `6a835783553565f239864a9da7160d9f79f692b2` från 4 november 2026.
- GitHub Actions-listningen för merge committen och push-eventet returnerade inga workflow runs. Detta fastställer inte i sig Render-status, som kontrollerats separat ovan.

### Publik HTTP-/sidkontroll
- Publika startsidan svarar och visar fortfarande Meta/Ofcom som huvudrubrik och lead story.
- Hash-routen `/#/artikel/europas-ai-infrastruktur` svarar med AI-infrastrukturtext i brödtexten men fel H1 och ingress: **”Meta lämnade fel WhatsApp Business-data till Ofcom”**. Det är en bekräftad rubrik-/ingress-/brödtextmismatch på den publika sidan.
- Direkt path `/europa-ai-infrastruktur` returnerar `Not Found`; den publika routen använder SPA-hashformat.
- Backendens `/api/health` svarar `{"ok":true,"database":false}`. Backendprocessen svarar alltså, men health-resultatet visar att databasanslutning inte är tillgänglig enligt endpointen.
- Render visar att backendens miljövariabler endast är `NODE_ENV` och `SESSION_SECRET`; `DATABASE_URL` saknas. Källkoden skapar endast en Postgres-pool när `DATABASE_URL` finns och health-endpointen rapporterar poolens existens. Detta identifierar den direkta konfigurationsorsaken till `database:false`. Databasen finns och är `available`, men har tom extern IP-allowlist; extern read-only SQL-kontroll nekas därför. Ingen anslutningssträng eller hemlighet har hämtats eller ändrats.
- Nytt live-innehållstest av 49 204 tecken bekräftar att 1 januari-kompletteringen, Portugals regeringsbekräftelse och uppgiften om fem anbud saknas i den publika texten. Den publika sidan innehåller fortfarande äldre AI-infrastrukturtext under Meta/Ofcom-rubriken. Den godkända GitHub-versionen är därför inte publicerad där.

### Beslut, spärr och nästa steg
- Artikel 2 är mergad till GitHub men **inte LIVE-verifierad**. Ingen manuell Render-deploy eller alternativ statisk publiceringsväg har utförts.
- Nästa tekniska arbete är att återställa den ordinarie publiceringskedjan: få Render att bygga/serva aktuell `main`, återställa backendens databasanslutning via den avsedda redaktionella infrastrukturen och korrigera den befintliga slug-/rubrikmappningen så att rätt H1, ingress och artikeltext hör ihop.
- Källkodskontroll av `main` visar ytterligare en arkitekturspärr: `src/app.js` innehåller hårdkodade publika `articles`-kort och `articleBodies`; AI-artikelns korttitel är fortfarande Meta/Ofcom och dess body är en äldre statisk text. `server.js` exponerar `/api/articles` endast bakom `requireAuth`, inte som publik artikelkälla. Att enbart lägga till `DATABASE_URL` räcker därför inte för att publicera den godkända Markdown-artikeln. Det krävs en avsedd, säker publiceringsintegration mellan godkänd artikelversion och publik läsvy; ingen sådan kodändring har gjorts.
- PR #38, **Synkronicitetsprotokollet**, förblir parkerad. Nästa huvudartikel får inte startas förrän artikel 2 är korrekt publicerad via redaktionens system och den publika routen har kontrollerats med rätt HTTP-svar, rubrik, ingress och fulltext.
- Ingen databasändring, miljövariabeländring, frontendkodändring eller manuell deployment har utförts i denna kontroll.

---

## Aktuell arbetskontroll – 30 december 2026, 03:09 EET

### Aktiv huvudartikel

**Huvudspår 2 – Europas AI-infrastruktur** är fortsatt enda aktiva huvudartikel. PR #71 är Open / Draft och inte mergad. Dagens artikeluppdatering har lagts till i befintlig komplett artikel och lästs tillbaka från GitHub.

- PR #71 branch: `editorial/europe-ai-infrastructure-review-2026-11-17`.
- Dagens artikeltextcommit: `06965eb68ca80fe050c1484e954ce17566effded`.
- Dagens evidensnotcommit: `6da068bed16b83a2181e3c6127b944c63d36e643`.
- Evidensnot: `editorial/evidence-notes/2026-12-30-eurohpc-lot2-italy-finland.md`.
- Nytt underlag: EuroHPC Lot 2-frist 30 december kl. 17.00 Luxemburg-tid; Reuters 28 december om inställt TIM-styrelsemöte; Finlands statsråds uppgift om villkorat Phase 1-åtagande upp till 80 miljoner euro, endast om vald fabrik ligger i Finland. Inget av detta utgör bevis för faktisk tilldelning eller färdig fabrik.
- PR #71:s äldre godkännande täcker inte dagens version. Separat chefredaktörsgodkännande saknas.
- PR #38 Synkronicitetsprotokollet förblir parkerad tills artikel 2 har separat versionsbundet godkännande, gått via ansluten adminväg och faktisk publik route har kontrollerats med korrekt HTTP-status, rubrik, ingress och fulltext.

### EuroHPC – kontroll 30 december

- Officiell utlysning EUROHPC-2026-CEI-AIGF-01 är markerad Open.
- Lot 2: sista anbudsdag 30 december 2026 kl. 17.00 Europe/Luxembourg.
- Lot 1: sista anbudsdag 4 februari 2027 kl. 17.00 Europe/Luxembourg.
- EuroHPC-sidan anger att Lot 2-fristen förlängdes 25 november och att uppdateringen 21 december gäller frågor om Phase 2 och offentlig finansiering.
- Ingen tilldelning visas. Open-status bevisar inte vilka konsortier som lämnat in anbud.
- Primärkälla: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
- Agence Europe, 27 november: https://agenceurope.eu/en/bulletin/article/13991/24/ai-gigafactories-eurohpc-postpones-tender-submission-deadline-to-30-december

### Italien och Finland

- Reuters 28 december rapporterar att TIM ställt in planerat styrelsemöte 29 december om Italiens kandidatur. Reuters hänvisar till personer med insyn; bolagen och regeringsföreträdare kommenterade inte. Detta är inte ett formellt tillbakadragande eller bevis för uteblivet anbud. https://www.reuters.com/world/tim-drops-board-review-italys-bid-eu-backed-ai-gigafactory-sources-say-2026-12-28/
- Finlands statsråd uppger att Valtori fått mandat att ingå avtal om beräkningskapacitet upp till 80 miljoner euro. Åtagandet gäller endast Phase 1 och förutsätter att den valda fabriken ligger i Finland. Statsrådet säger att detta inte innebär att en fabrik redan kommer att etableras; urval/avtal väntas tidigast våren 2027. https://valtioneuvosto.fi/-/10623/eurooppalaisiin-tekoalygigatehtaisiin-panostaminen-etenee-seuraavaan-vaiheeseen?languageId=sv_SE

### GitHub-status 30 december

- PR #71: Open / Draft, merged=false, mergeable=true, head efter dagens skrivningar ska kontrolleras på nytt. Dagens artikelcommit `06965eb68ca80fe050c1484e954ce17566effded`; evidensnotcommit `6da068bed16b83a2181e3c6127b944c63d36e643`.
- PR #73: Open / Draft, merged=false, mergeable=false vid senaste metadatahämtning; head före denna masterplanuppdatering `d3cfe48f185bddc36616d25da533eb8c4b947ca3`, 231 commits och 43 ändrade filer.
- Review submissions: PR #71 0; PR #73 0. Inget aktuellt versionsbundet chefredaktörsgodkännande har identifierats.
- `main` ändras inte. Ingen merge, rebase, cherry-pick eller publicering.

### Render – direkt kontrollerat 30 december

Workspace My Workspace, ID `tea-dbjt81flk1mc73a82rg0`.

- Frontend `folktribunalen`, service `srv-dblpumgm7kps73bv55e0`: static_site, branch main, autoDeploy yes, status not_suspended, public URL https://folktribunalen.onrender.com. Render events-listan för senaste sju dagarna returnerade tom lista; senaste servicekonfigurationens updatedAt är 16 november. Ingen ny deployment har identifierats i denna kontroll.
- Backend `folktribunalen-editorial`, service `srv-dblq2r0n74is73cchqh0`: web_service, branch main, autoDeploy yes, status not_suspended, public URL https://folktribunalen-editorial.onrender.com. Events-listan för senaste sju dagarna returnerade tom lista; servicekonfigurationens updatedAt är 4 november. Ingen ny deployment har identifierats i denna kontroll.
- Postgres `folktribunalen-editorial-db`, ID `dpg-dcjj65l6e07s73d630eg-a`: available, not_suspended, Free, Frankfurt, PostgreSQL 18, ipAllowList tom, expiresAt `2027-01-19T01:44:54Z`. Ingen SQL-anslutning, schemaändring, migrering eller miljövariabeländring har gjorts.

### Publik route – direkta tester 30 december 03:09 EET

Curl mot startsidan, AI-artikelns hash-route och backend `/api/health` gav alla `Could not resolve host`, curl exit 6 och HTTP 000. Ingen HTTP-status eller sidtext erhölls. Därmed kan aktuell rubrik, ingress och fulltext inte kontrolleras LIVE. Render `not_suspended` är inte bevis på fungerande publik route.

### Beslut och spärr

PR #71 och PR #73 ska förbli Draft. Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering. Huvudartikel 2 är enda aktiva huvudartikel. Övriga spår fortsätter endast som källinsamling/evidensnoteringar. Återkommande hyllningar till Gutenberg, Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski kvarstår; Levski ska fortsatt källbeläggas med museets dokumentarv och nationalbibliotekets anteckningsbok.

---

## Aktuell arbetskontroll – 29 december 2026, 08:52 EET

### Aktiv huvudartikel
**Huvudspår 2 – Europas AI-infrastruktur** är fortsatt enda aktiva huvudartikel. PR #71 är Open / Draft, inte mergad. Ingen separat chefredaktörsapproval för aktuell head har identifierats.

- PR #71: branch `editorial/europe-ai-infrastructure-review-2026-11-17`; senaste kontrollerade head `356a4119c55623eabbdf9a4545ee503d3974fa32`; 109 commits; 13 ändrade filer; GitHub `mergeable=true`.
- Artikelns fulltext har en daterad komplettering till 28 december om Finland, Norge, Danmark och Frankrike. Fulltexten återlästes från PR-branchen; blob `834bfd600191911518d89dabe23d71260294bb1b`.
- PR-kommentar 28 december bekräftar att den senaste evidensnoten är `editorial/evidence-notes/2026-12-28-eurohpc-ai-factories-vs-gigafactories.md`, commit/head vid kontroll `356a4119c55623eabbdf9a4545ee503d3974fa32`.
- Det enda dokumenterade äldre versionsbundna godkännandet gäller `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93`; det omfattar inte aktuell version.
- PR #38 Synkronicitetsprotokollet förblir parkerad tills artikel 2 har separat versionsbundet LIVE-godkännande, gått via ansluten adminväg och faktisk publik route har kontrollerats med korrekt HTTP-status, rubrik, ingress och fulltext.

### Ny utveckling efter morgonens sökning – 29 december
Reuters rapporterade 28 december att TIM ställt in det planerade styrelsemötet den 29 december om Italiens AI-gigafabrikskandidatur. Uppgiften kommer från två personer med insyn; TIM, Poste Italiane och regeringsföreträdare kommenterade inte. Det är en stark signal om att italienskt anbud är osannolikt, men inte ett formellt tillbakadragande. Källa: https://www.reuters.com/world/tim-drops-board-review-italys-bid-eu-backed-ai-gigafactory-sources-say-2026-12-28/.

IMO:s register visar 187 bekräftade regionala incidenter och 32 bekräftade dödsfall bland sjöfolk per 28 december. OCEAN FREEDOM skadades i Hormuz den 28 december med en skadad sjöfarare; SPM COLOSSUS skadades 26 december. Reuters 29 december återger två UKMTO-rapporter om tankfartyg träffade nära Oman 28 december. Händelser ska matchas innan summering för att undvika dubbelräkning. Källor: https://www.imo.org/en/mediacentre/hottopics/pages/middle-east-highlighted-incidents.aspx ; https://www.reuters.com/world/middle-east/two-tankers-struck-by-projectiles-near-oman-while-transiting-hormuz-ukmto-says-2026-12-28/.

C-SPAN:s briefing anger att 120:e kongressen tillträder 3 januari 2027 med D-majoriteter 260–175 i representanthuset och 56–44 i senaten. AP rapporterar att demokratiska ledare förbereder kongressåtgärder efter Kuba-insatsen; det är kommande tillsyn/konflikt, inte redan genomförd åtgärd.

### EuroHPC – ny kontroll 29 december
EuroHPC:s officiella utlysning `EUROHPC-2026-CEI-AIGF-01` är fortfarande markerad **Open** vid dagens webbsökning. Senaste daterade upphandlingsuppdatering på sidan är 21 december och gäller frågor om Phase 2 samt tillgången till och villkoren för offentlig finansiering.

- Lot 2 anbudsfrist: **30 december 2026 kl. 17.00 Europe/Luxembourg**.
- Lot 1 anbudsfrist: **4 februari 2027 kl. 17.00 Europe/Luxembourg**.
- Den offentliga utlysningssidan visar inget tilldelningsbeslut.
- Anbud hanteras konfidentiellt; Open-status bevisar inte vilka konsortier som faktiskt lämnat in anbud.
- Primärkälla: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
- Tender Specifications v3, inklusive utvärderings-/tilldelningsprocess: https://ec.europa.eu/info/funding-tenders/opportunities/portal/screen/opportunities/tender-details/docs/bc712395-692d-41ab-aa25-8e254ae86eb2-CN/CfT%20AIGF%20-%20Tender%20Specifications%20v3_V2.pdf
- Agence Europe, 27 november, om Lot 2-fristens förlängning: https://agenceurope.eu/en/bulletin/article/13991/24/ai-gigafactories-eurohpc-postpones-tender-submission-deadline-to-30-december

### GitHub-status 29 december
- PR #71: Open / Draft; inte mergad; aktuell head `356a4119c55623eabbdf9a4545ee503d3974fa32`; 109 commits; 13 ändrade filer; mergeable=true. PR-diskussionen innehåller äldre versionsbundna godkännanden men inget som godkänner aktuell head.
- PR #73: Open / Draft; inte mergad; branch `editorial/masterplan-status-2026-11-18-draft-gate`; 226 commits; 42 ändrade filer; mergeable=false. Denna masterplanuppdatering skrivs endast till PR #73:s Draft-branch.
- `main` ändras inte av denna arbetsrunda.
- Ingen rebase, synk, merge, cherry-pick, deploy, databasändring, frontendändring eller publicering.

### Render och Postgres – direkt kontroll 29 december
Render workspace: My Workspace.

- Frontend `folktribunalen`, service `srv-dblpumgm7kps73bv55e0`: `not_suspended`, auto-deploy från `main`. Senaste Live deployment `dep-dbt4qddg1s2s738p7bmg`, commit `a43f1579058824a36ccad6245d4616551505431e`, 16 november 2026. Föregående AI-infrastrukturdeployment `0df0bf37902287b6bab130d727ec1b862a7bb262` är deaktiverad.
- Redaktionell backend `folktribunalen-editorial`, service `srv-dblq2r0n74is73cchqh0`: `not_suspended`, auto-deploy från `main`. Senaste Live deployment `dep-dblq3nafngtc73c0l87g`, commit `6a835783553565f239864a9da7160d9f79f692b2`, 4 november 2026.
- Ny Postgres `folktribunalen-editorial-db`, ID `dpg-dcjj65l6e07s73d630eg-a`: `available`, `not_suspended`, Free, Frankfurt, PostgreSQL 18, `ipAllowList=[]`, expiresAt `2027-01-19T01:44:54Z`. Ingen SQL-anslutning, schemaändring, migrering eller miljövariabeländring har gjorts.
- Kodgranskningens tidigare blockerare kvarstår: statisk frontend använder hårdkodade artikeldata; adminens relativa API-anrop och backendens origin är inte end-to-end-kopplade; publiceringsmodellen binder inte beslutet till exakt godkänd GitHub-commit.

### Publik route – direkta tester 29 december
Nya curl-försök från arbetsmiljön mot:
- https://folktribunalen.onrender.com/
- https://folktribunalen.onrender.com/#/artikel/europas-ai-infrastruktur
- https://folktribunalen-editorial.onrender.com/api/health

Samtliga misslyckades med `Could not resolve host`, curl exit 6; ingen HTTP-status erhölls. Webbläsaröppning av frontend och backend health gav också att URL:erna inte var åtkomliga via verktyget. Därför kan varken den tidigare H1-mismatchen från 25 december eller backendens tidigare HTTP 503 omtestas idag. Ingen aktuell LIVE-kontroll av artikelns rubrik, ingress eller fulltext.

### Redaktionell status och återkommande hyllningar
Huvudspår 1 är tidigare publicerat. Huvudspår 2 är enda aktiva huvudartikel. Huvudspår 3 – Synkronicitetsprotokollet – och huvudspår 4–9 förblir parkerade/research. Inga parallella huvudartiklar startas.

Varje utgåva ska fortsätta ge plats åt Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; Vasil Ivanov Kunchev, 1837–1873). Levski-materialet ska bygga på museets dokumentarv och nationalbibliotekets digitala anteckningsbok:
- https://vlevskimuseum-bg.org/en/documentary-heritage/
- https://www.nationallibrary.bg/levski/
Skilj arkivbelagda uppgifter från hyllning/tolkning; citera inte Levski utan kontroll mot originaltext.

### Beslut och spärr
PR #71 och PR #73 ska förbli Draft. Aktuell artikelcommit saknar separat chefredaktörsgodkännande. Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering. Nästa huvudartikel får inte startas före korrekt LIVE-kontroll av artikel 2 efter uttryckligt godkännande.

---

## Aktuell arbetskontroll – 27 december 2026, 03:14 EET

### Aktiv huvudartikel

**Huvudspår 2 – Europas AI-infrastruktur** är fortsatt enda aktiva huvudartikel. PR #71 är Open / Draft och inte mergad. Artikelutkastet har kompletterats med en daterad kontroll av EuroHPC:s officiella utlysning.

- PR #71:s artikelgren: `editorial/europe-ai-infrastructure-review-2026-11-17`.
- Dagens artikelcommit: `57fd291c2392a7ffa0c8c649e4b3c2374bc4da96`.
- PR #71:s föregående head före denna uppdatering: `14c0aa1f80db082c7943121f0f78d3fc9ba507dd`.
- Ingen separat chefredaktörsapproval för dagens version har identifierats. PR #71 ska förbli Draft.

### Källkontroll – EuroHPC 27 december

- EuroHPC:s officiella utlysning EUROHPC-2026-CEI-AIGF-01 kontrollerades 27 december och är fortsatt markerad Open.
- Senaste daterade upphandlingsuppdatering på sidan är 21 december och gäller frågor om Phase 2 samt villkoren för offentlig finansiering från EU och medlemsstaterna.
- Lot 2:s anbudsfrist: 30 december 2026 kl. 17.00 Europe/Luxembourg.
- Lot 1:s anbudsfrist: 4 februari 2027 kl. 17.00 Europe/Luxembourg.
- Offentliga sidan visar inget tilldelningsbeslut. Eftersom anbud hanteras konfidentiellt kan Open-status inte användas som bevis för vilka konsortier som lämnat anbud.
- Primärkälla: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
- Tender Specifications v3: https://ec.europa.eu/info/funding-tenders/opportunities/portal/screen/opportunities/tender-details/docs/bc712395-692d-41ab-aa25-8e254ae86eb2-CN/CfT%20AIGF%20-%20Tender%20Specifications%20v3_V2.pdf
- Reuters 22 december om TIM/Poste Italiane är fortsatt uppgift från anonyma källor; den ska inte omformuleras till ett formellt italienskt tillbakadragande.

### GitHub-status 27 december

- PR #71: Open / Draft, inte mergad, head efter dagens artikelcommit ska kontrolleras på nytt; före uppdateringen var head `14c0aa1f80db082c7943121f0f78d3fc9ba507dd`, 106 commits och 12 ändrade filer. Dagens artikelcommit är `57fd291c2392a7ffa0c8c649e4b3c2374bc4da96`.
- PR #73: Open / Draft, inte mergad, branch `editorial/masterplan-status-2026-11-18-draft-gate`; före dagens dokumentationscommit var head `9a4c212104b5e78b159802454bb8fbe4be9d5c2d`, 220 commits och 40 ändrade filer, mergeable=false.
- Inga artikelgodkännanden för aktuell PR #71-version. Ingen merge, rebase, cherry-pick eller main-ändring.

### Render och databas – direkt kontroll

- Render-workspace: My Workspace, ID `tea-dbjt81flk1mc73a82rg0`.
- Frontend `folktribunalen`, service `srv-dblpumgm7kps73bv55e0`: `not_suspended`, auto-deploy från `main`; senaste Live deployment `dep-dbt4qddg1s2s738p7bmg`, commit `a43f1579058824a36ccad6245d4616551505431e`, 16 november 2026. AI-infrastrukturdeploymenten `dep-dbt4nouc6qcc73anq15g` är deaktiverad.
- Backend `folktribunalen-editorial`, service `srv-dblq2r0n74is73cchqh0`: `not_suspended`, auto-deploy från `main`; senaste Live deployment `dep-dblq3nafngtc73c0l87g`, commit `6a835783553565f239864a9da7160d9f79f692b2`, 4 november 2026.
- Ny Postgres `folktribunalen-editorial-db`, ID `dpg-dcjj65l6e07s73d630eg-a`: `available`, Free, Frankfurt, PostgreSQL 18, expires 19 januari 2027, `ipAllowList=[]`. Ingen databas- eller anslutningsändring har gjorts.

### Publik route – test 27 december

Direkt curl mot startsida, AI-artikelns hash-route och backend `/api/health` gav DNS-fel `Could not resolve host`, curl exit 6 och HTTP 000 för samtliga. Webbkällans öppningsförsök kunde inte komma åt någon av adresserna. Ingen ny HTTP-status eller sidtext är fastställd. Senaste tidigare lyckade HTTP-kontroll 25 december visade AI-route HTTP 200 med Meta/Ofcom-rubrik över AI-artikelns ingress/brödtext samt backend health HTTP 503; detta är historiskt test, inte dagens resultat.

### Redaktionell spärr

- PR #71 och PR #73 ska förbli Draft.
- Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering har genomförts i denna kontroll.
- PR #38 Synkronicitetsprotokollet är fortsatt parkerad tills artikel 2 har separat versionsbundet chefredaktörsgodkännande, publicerats via ansluten adminväg och faktisk LIVE-kontroll har bekräftat HTTP-status, korrekt rubrik, ingress och fulltext.
- Övriga huvudspår 3–9 fortsätter endast som källinsamling/evidensnoteringar, inte parallella huvudartiklar.

---

## Nyhetsuppdatering – 26 december 2026, 08:53 EET

### Hormuz och sjöfarten
- IMO:s bekräftade regionala incidentregister visar 183 incidenter per 24 december 2026 och 30 bekräftade dödsfall bland sjöfolk. Detta gäller Hormuz och det bredare Mellanösternområdet, inte endast sundet. IMO:s lista anger AL TARF skadad 24 december i Omanbukten; tre sjömän skadade och två saknade. Källa: https://www.imo.org/en/mediacentre/hottopics/pages/middle-east-highlighted-incidents.aspx
- UKMTO-270, 25 december: tredje part rapporterade tanker träffad av okänd projektil cirka 66 NM nordost om Al Jubail i norra Arabiska viken; brand släckt, besättning säker, ingen rapporterad miljöpåverkan. Detta är inte en incident i Hormuzsundet. Källa/återgivning: https://hormuz.stevenstills.com/ ; UKMTO-notisen ska användas som primärnotis när den kan öppnas direkt.
- Iranska IRGC-påståenden om flera tankfartyg som träffats av minor är partsuppgifter. De ska inte räknas som IMO-bekräftade incidenter utan separat fartygs-/notismatch.

### USA:s kongress
- House Clerk visar fortfarande 119:e kongressen som sittande; representanthuset är ajournerat till 28 december 10.30. 120:e kongressen tillträder 3 januari 2027. C-SPAN:s 22-decemberöversikt anger demokratisk majoritet 260–175 i representanthuset och 56–44 i senaten för den nya kongressen. Håll avgående och tillträdande kongress åtskilda. Källor: https://clerk.house.gov/ ; https://www.c-span.org/ (120th Congress briefing, 22 Dec 2026).

### Palantir
- SEC:s Q3 2026-rapport daterad 2 november är fortsatt senaste identifierade kvartalsrapport. Omsättning cirka 2,3 md USD, +96 % år över år; amerikanska kommersiella intäkter +148 %. Q4-guidance är prognos, inte redovisat Q4-resultat. Primärkälla: https://www.sec.gov/Archives/edgar/data/1321655/000132165526000045/a2026q3ex991pressrelease.htm ; oberoende Reuters: https://www.reuters.com/technology/palantir-tops-third-quarter-revenue-estimates-strong-ai-software-demand-2026-11-02/ .

### Svenska Gripen över Polen
- Försvarsmakten bekräftar JAS 39 Gripen-insats över Polen natten till 20 november 2026 efter upptäckt av oidentifierade objekt. Detta är senaste identifierade officiella bekräftelse; ingen ny insats den 26 december har identifierats. Källa: https://www.forsvarsmakten.se/en/contact/press-and-media/swedish-jas-gripen-in-allied-air-defence-oper/ .

### Artikel- och PR-status
- PR #71: Open / Draft / merged=false, aktuell head 14c0aa1f80db082c7943121f0f78d3fc9ba507dd, 106 commits, 12 filer; senaste metadata mergeable=true. Detta är ingen approval.
- PR #73: Open / Draft / merged=false / mergeable=false, head före denna uppdatering 1f7fa00b75514fa30e75729a444c6dcc559d9843.
- PR #71:s fullständiga artikeltext och evidensnot är uppdaterade och återlästa. Aktuell textcommit 14c0aa1f80db082c7943121f0f78d3fc9ba507dd saknar versionsbundet chefredaktörsgodkännande.
- Ingen merge, rebase/synk, deploy, databasändring, frontendändring eller LIVE-publicering.

---
## Metadatauppdatering – 26 december 2026, 08:50 EET

- Ny GitHub-metadatahämtning efter senaste skrivning: PR #71 Open / Draft / merged=false, aktuell head 14c0aa1f80db082c7943121f0f78d3fc9ba507dd, 106 commits, 12 filer, mergeable=true. Mergeability-värdet har växlat mellan hämtningar; det är endast en GitHub-statusindikator och inget godkännande.
- PR #73 Open / Draft / merged=false / mergeable=false, aktuell head 4ee59fd60bafbc7b70252b8da3f69fbe71bf8044.
- Inget versionsbundet chefredaktörsgodkännande för PR #71:s aktuella head. Inga merge-, deploy-, DB-, frontend- eller publiceringsåtgärder.

---

## Slutlig kontrollkorrigering – 26 december 2026, 08:47 EET

- PR #71 efter artikeländringen: Open, Draft, merged=false, mergeable=false; aktuell head 14c0aa1f80db082c7943121f0f78d3fc9ba507dd, 106 commits, 12 ändrade filer. Tidigare mergeable=true är supersederat.
- PR #73 före denna korrigering: Open, Draft, merged=false, mergeable=false; head 423a6a3869bd603c02f4d7cc8989cf76edfcd90c.
- Direkt curl 26 december 08:42 EET: startsida, AI-hashroute och backend /api/health gav curl exit 6, Could not resolve host, HTTP 000. Senaste lyckade routehämtning 25 december visade fel H1 Meta/Ofcom på AI-route; backend health 503.
- Postgres är available/not_suspended men SELECT 1 blockeras av tom ipAllowList. Detta är inte billing-suspendering. Ingen IP-regel eller databas har ändrats.
- Artikeltextcommit 14c0aa1f80db082c7943121f0f78d3fc9ba507dd är läst tillbaka. Inget separat chefredaktörsgodkännande finns för den aktuella versionen.
- Ingen merge, rebase/synk, deploy, databasändring, frontendändring eller LIVE-publicering. Nästa huvudartikel får inte starta.

---

## Korrigering och artikeluppdatering – 26 december 2026, 08:42 EET

- PR #71:s artikeltext har nu kompletterats med ett fullständigt avsnitt om Sveriges tre skilda infrastrukturlager (svensk nod/50 MEUR-åtagande, Arrhenius/Sweden AI Factory och AI Gigafactory Northern) samt Google/Torsboda och Fossefalls rättsliga invändning. Ny artikeltextcommit: 14c0aa1f80db082c7943121f0f78d3fc9ba507dd. Filen lästes tillbaka; ny blob 7e29c24a2954ce9cb362d3cff929da5bf82f6ce8.
- PR #71 har även separat evidensnot 2026-12-26-sweden-torsboda-eurohpc-ai-infrastructure.md. Efter de två nya filändringarna är PR-head den senaste skrivna committen 14c0aa1f80db082c7943121f0f78d3fc9ba507dd; metadata före senaste artikeluppdatering visade 105 commits/12 filer. PR ska förbli Draft och inte mergas.
- PR #73 masterplan uppdaterad i Draft-grenen. Senaste masterplancommit före denna korrigering var aeda6673b3fae1d6b5204518e7babd6d1995b42f; ny head ska kontrolleras efter commit.
- Direkt curl 26 december 08:42 EET: folktribunalen.onrender.com/ HTTP 000 / curl exit 6 (Could not resolve host); artikelns hash-route samma DNS-fel; folktribunalen-editorial.onrender.com/api/health HTTP 000 / exit 6. Detta är DNS-fel före HTTP-anslutning, inte en HTTP 503.
- Render-listning: frontend och backend not_suspended, auto-deploy från main. Postgres folktribunalen-editorial-db available, Free, expiresAt 2027-01-19T01:44:54Z, ipAllowList tom. SELECT 1 blockerades av tom allowlist; Render angav 216.24.60.108/32, 216.24.60.109/32, 216.24.60.110/32. Ingen nätverksregel eller DB ändrad.
- Senaste separat liveinnehållskontroll dokumenterad i PR #71-kommentar 25 december: startsida HTTP 200; AI-route HTTP 200 men fel H1 Meta/Ofcom över AI-ingress/brödtext; backend health HTTP 503. Ingen korrekt LIVE-publicering.
- Publiceringsspärren gäller oförändrad: ingen merge, rebase/synk, deploy, databasändring, frontendändring eller LIVE-publicering före separat chefredaktörsgodkännande av exakt aktuell artikelcommit.

---
## Arbetskontroll – 26 december 2026, 08:35 EET

### Aktiv huvudartikel – Europas AI-infrastruktur (PR #71)

- GitHub: Open / Draft, inte mergad, 104 commits, 11 filer, mergeable=true i aktuell metadatahämtning. Head fded0070d9b2989ed69f3cd17affc6a250aee196. Ingen review eller separat versionsbunden editorapproval för denna head; äldre godkännande gäller inte.
- Ny evidensnot sparad i PR #71:s Draft-branch: editorial/evidence-notes/2026-12-26-sweden-torsboda-eurohpc-ai-infrastructure.md. Den skiljer Sveriges 50 MEUR/5-åriga beräkningskraftsåtagande från en separat svensk gigafabrik; Arrhenius/Sweden AI Factory från AIGF-upphandlingen; AI Gigafactory Northern:s anbudsavsikt från faktisk inlämning; och Torsboda/Google från övriga projekt.
- Riksdagens beslut FiU12 21 oktober 2026 och regeringens besked 22 oktober bekräftar upp till 50 MEUR över fem år samt en svensk nod kopplad till AI-gigafabrik i Finland. De bekräftar inte en separat svensk gigafabrik eller vald plats.
- EuroHPC invigde Arrhenius med NAISS i Linköping 8 september. Sweden AI Factory/Mimer är en separat AI Factory-satsning.
- AI Gigafactory Northern: Telia, Nokia, Nscale, Verda och Skeleton har uttryckt avsikt att lämna anbud. KTH bekräftade 10 december medverkan genom KCSC. Faktisk anbudsinlämning och svensk plats är inte bekräftade.
- Computer Weekly rapporterade 5 oktober om Fossefalls begäran om rättslig prövning av Timrå/Sundsvalls Google/Torsboda-affär. Uppgifterna om 2,1 mdkr, potentiell 1 GW och 500 arbeten ska attribueras; Fossefalls argument är inte domstolsfastställda.
- EuroHPC:s officiella utlysning fortfarande Open 26 december: Lot 2 30 december 2026 kl. 17.00 Europe/Luxembourg; Lot 1 4 februari 2027 kl. 17.00. Uppdatering 21 december hänvisar frågor om Phase 2/offentlig finansiering till Funding & Tenders Portal. Ingen tilldelning visas.

### Render / publiceringsväg

- Frontend folktribunalen: not_suspended, static site, auto-deploy från main.
- Backend folktribunalen-editorial: not_suspended, web service, auto-deploy från main.
- Postgres folktribunalen-editorial-db: available, PostgreSQL 18, Frankfurt, Free, expiresAt 2027-01-19T01:44:54Z, ipAllowList tom.
- Read-only SELECT 1 blockerades uttryckligen av tom IP-allowlist. Render anger 216.24.60.108/32, 216.24.60.109/32 och 216.24.60.110/32 för MCP-anslutning. Ingen allowlist- eller DB-ändring.
- Senaste faktiska HTTP-kontroll dokumenterad i PR #71, 25 december: startsida 200, artikelroute 200 men fel H1 (Meta/Ofcom) över AI-ingress/brödtext, backend /api/health 503. Det är inte korrekt LIVE-publicering. Inget nytt HTTP-test genomfört i denna körning.

### Masterplan och spärr

- PR #73: Open / Draft, inte mergad, mergeable=false, 215 commits, 40 ändrade filer, head 699d6c436c1de73b51a2158994edabd9c117cf87 före denna masterplanuppdatering. Ingen rebase/synk mot main.
- Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller LIVE-publicering.
- PR #71 förblir enda aktiva huvudartikel och Draft. PR #38 Synkronicitetsprotokollet är parkerad tills exakt aktuell PR #71-commit fått uttryckligt chefredaktörsgodkännande, gått via ansluten adminväg och kontrollerats LIVE med rätt HTTP-status, rubrik, ingress och fulltext.

---
## Aktuell arbetskontroll – 26 december 2026, 03:07 EET

### Aktiv huvudartikel – Europas AI-infrastruktur

PR #71 har fått en daterad komplettering i den befintliga artikeltexten. Ny artikelcommit: fded0070d9b2989ed69f3cd17affc6a250aee196; artikelblob: 981528def930bfb980da613ddd8c97e1f024f7fe. Ändringen behandlar EuroHPC:s officiella uppdatering 21 december om frågor kring Phase 2 och villkoren/tillgången till framtida offentlig finansiering, samt återbekräftar att Reuters uppgifter om Italiens kandidatur bygger på anonyma källor.

- EuroHPC:s officiella utlysning är fortsatt Open. Lot 2: 30 december 2026 kl. 17.00 Europe/Luxembourg. Lot 1: 4 februari 2027 kl. 17.00 Europe/Luxembourg. Uppdateringen 21 december hänvisar anbudsgivare till Funding & Tenders Portal för Phase 2-frågor; inget tilldelningsbeslut visas.
- Reuters 22 december rapporterar att TIM/Poste Italiane ifrågasätter projektets ekonomiska bärkraft, baserat på tre anonyma källor. TIM:s styrelsemöte anges till 29 december. Inget formellt tillbakadragande är fastställt.
- PR #71 ska förbli Open / Draft. Äldre versionsbundet godkännande täcker inte commit fded0070d9b2989ed69f3cd17affc6a250aee196. Ingen merge, rebase/synk, cherry-pick, deploy, databasändring, frontendändring eller publicering.

### GitHub-status – 26 december

- PR #71 före dagens uppdatering: Open / Draft, inte mergad, head e228dbb79123c4d7e47960ef66e63024f780454d, 103 commits, 11 filer, mergeable=true. Dagens artikelcommit är fded0070d9b2989ed69f3cd17affc6a250aee196; PR-metadata ska hämtas på nytt efter commit.
- PR #73 före dagens uppdatering: Open / Draft, inte mergad, head fe3e07c7cafb301037ec2a83e6914915b974aa66, 214 commits, 40 filer, mergeable=false. Ingen synk/rebase utförs på den divergerade grenen.
- Aktuell masterplan på main lästes först i denna körning (blob fb8c1c6f3ded8a312a21d96ea7ec4dd6b8b4708d). Denna statusnot skrivs endast i PR #73:s Draft-gren.

### Render, Postgres och publik route – direkt kontroll 26 december

- Frontend folktribunalen: not_suspended, auto-deploy från main. Senaste Live-deployment i listan: 16 november, commit a43f1579058824a36ccad6245d4616551505431e (“Set Meta Ofcom as current lead story”). AI-infrastrukturdeploymenten 0df0bf37902287b6bab130d727ec1b862a7bb262 är deaktiverad.
- Backend folktribunalen-editorial: not_suspended, auto-deploy från main. Senaste Live: 4 november, commit 6a835783553565f239864a9da7160d9f79f692b2.
- Ny Postgres folktribunalen-editorial-db, ID dpg-dcjj65l6e07s73d630eg-a: available, not_suspended, Free, Frankfurt, PostgreSQL 18, utgång 19 januari 2027; ipAllowList=[]. Ingen anslutnings- eller schemaändring har gjorts.
- Direkt curl 26 december mot startsida, AI-route och backend /api/health gav Could not resolve host, exit 6; ingen HTTP-status kunde erhållas (HTTP 000). Ingen LIVE-verifiering.
- Render-tjänsternas not_suspended-status bevisar inte att publika routes eller API fungerar.

### Övriga spår och återkommande hyllningar

Huvudspår 1 är tidigare publicerat. Huvudspår 3 – Synkronicitetsprotokollet – är fortsatt parkerat. Huvudspår 4–9 och serierna ODJURET UR DJUPET, Skaga kapell, Religion, Folket och Tradition fortsätter som källinsamling/evidensnoteringar, inte parallella huvudartiklar. Återkommande hyllningar till Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski ska kvarstå i varje utgåva. Levski-fakta ska stödjas av museets Documentary Heritage och nationalbibliotekets digitala anteckningsbok; arkivuppgift skiljs från hyllning/tolkning och citat kontrolleras mot original.

### Nästa arbetssteg

1. Kontrollera efter TIM:s styrelsemöte 29 december och Lot 2-fristen 30 december om anbudsläge eller officiell upphandlingsinformation ändrats.
2. Håll PR #71 och #73 i Draft; ingen synk/rebase av divergerade grenar före separat versionsbundet chefredaktörsgodkännande.
3. DNS och publik HTTP-route måste kunna testas. Databasens tomma IP-allowlist blockerar extern SQL; ingen allowliständring utan kontoägarbeslut.
4. Först efter uttryckligt godkännande av exakt artikelcommit får den versionen gå via ansluten adminväg; därefter kontrolleras HTTP-status, rubrik, ingress och fulltext.
5. Huvudspår 3 startas inte före faktisk LIVE-kontroll av artikel 2.

---

## Aktuell arbetskontroll – 25 december 2026, 03:07 EET

### Aktiv huvudartikel

**Huvudspår 2 – Europas AI-infrastruktur** är fortsatt enda aktiva huvudartikel. Dagens nya daterade komplettering i PR #71 behandlar Reuters rapportering 22 december om osäkerhet kring Italiens AI-gigafactory-kandidatur. Reuters uppger, med hänvisning till anonyma källor, att TIM och Poste Italiane ifrågasätter projektets finansiella bärkraft; TIM väntas diskutera frågan 29 december. Detta är inte bevis för formellt tillbakadragande eller uteblivet anbud.

- PR #71: Open / Draft, inte mergad; senast hämtade head före dagens skrivning 7803560cc7841cd5807f33abe91db30d9ed17ccd. Dagens artikelcommit: e228dbb79123c4d7e47960ef66e63024f780454d.
- EuroHPC:s officiella utlysning är fortsatt markerad Open vid kontroll 25 december. Lot 2-frist 30 december 2026 kl. 17.00 Luxemburg-tid; Lot 1-frist 4 februari 2027 kl. 17.00. Ingen tilldelning visas. Källa: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
- Reuters, 22 december 2026: https://www.reuters.com/world/europe/italys-bid-eu-backed-ai-gigafactory-risk-state-backed-firms-balk-sources-say-2026-12-22/ . Partsuppgift/rapportering från anonyma källor ska inte omformuleras till officiellt italienskt beslut.
- PR #71 ska förbli Draft. Äldre versionsbundet godkännande täcker inte dagens commit. Ingen merge, rebase/synk, cherry-pick, deploy, databasändring, frontendändring eller publicering.

### GitHub-status – hämtad 25 december

- PR #71: Open / Draft, inte mergad; 102 commits, 11 filer; mergeable=true före dagens commit. Branch editorial/europe-ai-infrastructure-review-2026-11-17.
- PR #73: Open / Draft, inte mergad; 208 commits, 39 filer; mergeable=false. Branch editorial/masterplan-status-2026-11-18-draft-gate. Den är divergerad från main; ingen synk/rebase görs.
- Masterplanens innehåll hämtades först från main (blob fb8c1c6f3ded8a312a21d96ea7ec4dd6b8b4708d) innan aktuell PR-status och evidens uppdaterades. Dagens statusnot skrivs endast i PR #73:s Draft-gren.
- Ingen artikelbundet godkännande för aktuell PR #71-version har påträffats i PR-tidslinjen; det äldre godkännandet gäller endast äldre commit 3fd648ab3ff197eb7099ff8b9149fdd70a79fa93.

### Render och databas – direkt kontroll 25 december

- Frontend folktribunalen: not_suspended, auto-deploy från main; senaste Live-deployment i listan är 16 november, commit a43f1579058824a36ccad6245d4616551505431e (Set Meta Ofcom as current lead story). AI-infrastrukturdeploymenten från 16 november är deaktiverad.
- Backend folktribunalen-editorial: not_suspended, auto-deploy från main; senaste Live-deployment är 4 november, commit 6a835783553565f239864a9da7160d9f79f692b2.
- Ny Postgres folktribunalen-editorial-db, ID dpg-dcjj65l6e07s73d630eg-a: available, not_suspended, Free, Frankfurt, PostgreSQL 18, utgång 19 januari 2027. ipAllowList=[]; ingen anslutnings- eller schemaändring har gjorts.
- Frontend och backend har inte fått ny deployment i denna kontroll. Tjänsternas not_suspended-status bevisar inte publik tillgänglighet.

### Publik route

Ingen ny direkt HTTP-kontroll har genomförts i denna körning. Senaste dokumenterade direkta curl-kontroll 24 december gav DNS-fel, exit 6 och HTTP 000 för startsida, AI-artikelroute och backend health. Därför är faktisk LIVE-status, HTTP-status och aktuell sidtext inte fastställda. Ingen LIVE-verifiering får påstås.

### Övriga spår och återkommande hyllningar

Huvudspår 1 är tidigare publicerat. Huvudspår 3 – Synkronicitetsprotokollet – är fortsatt parkerat. Huvudspår 4–9 och serierna ODJURET UR DJUPET, Skaga kapell, Religion, Folket och Tradition fortsätter som källinsamling/evidensnoteringar, inte parallella huvudartiklar. Återkommande hyllningar till Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski ska kvarstå i varje utgåva. Levski-fakta ska stödjas av museets Documentary Heritage och nationalbibliotekets digitala anteckningsbok; arkivuppgift skiljs från hyllning/tolkning och citat kontrolleras mot original.

### Nästa arbetssteg

1. Fortsätt faktakontrollen av PR #71; kontrollera efter 29–30 december TIM:s besked och EuroHPC:s faktiska anbuds-/portalstatus.
2. Håll PR #71 och #73 i Draft; ingen synk/rebase av divergerade grenar före separat versionsbundet chefredaktörsgodkännande.
3. DNS och publik HTTP-route måste kunna testas. Databasens tomma IP-allowlist blockerar extern SQL; ingen allowliständring utan kontoägarbeslut.
4. Först efter uttryckligt godkännande av exakt artikelcommit får den versionen gå via ansluten adminväg; därefter kontrolleras HTTP-status, rubrik, ingress och fulltext.
5. Huvudspår 3 startas inte före faktisk LIVE-kontroll av artikel 2.

---

## Korrigerad teknisk status – 24 december 2026, 02:50 EET

Den tidigare statusraden i denna fil angav att PR #71:s mergeability skulle hämtas efter artikelcommit. Den kontrollen är nu gjord.

- PR #71: Open / Draft, inte mergad, senaste artikelcommit `7803560cc7841cd5807f33abe91db30d9ed17ccd`; artikelblob `153812616cb0ec72e76a931652a35e4d058002d5`. Metadata efter commit: mergeable=false. Jämförelse mot main: diverged, 102 commits före och 3 bakom, merge base `04e00e97b35bb984d783bab652011a3d7441a0cd`. Ingen rebase/synk utförs före separat versionsbundet godkännande. Inga review submissions för PR #71 vid senaste hämtning.
- PR #73: Open / Draft, inte mergad, mergeable=false. Jämförelse mot main: diverged, 205 commits före och 3 bakom, samma merge base `04e00e97b35bb984d783bab652011a3d7441a0cd`. Ingen rebase/synk utförs.
- GitHub compare anger main-head `c2162d31e5fc5adfd1f7fcff24d96345e72722f5`. Detta är en dokumentationsrelaterad main-avvikelse som redan finns i historiken; dagens arbete har inte skrivit till main. Ingen ny artikel-, frontend- eller publiceringskod har mergats.
- PR #71:s nya 24-decemberavsnitt har lästs tillbaka från Draft-grenen. Det innehåller EuroHPC:s aktuella deadline, Nokias egen uppgift om AI Gigafactory Northern och kommissionens konsultationsstatus.
- Render-listan kontrollerad 24 december: frontendens senaste Live-deploy 16 november (`a43f1579058824a36ccad6245d4616551505431e`); backendens senaste Live-deploy 4 november (`6a835783553565f239864a9da7160d9f79f692b2`). Postgres `dpg-dcjj65l6e07s73d630eg-a` är `available`/`not_suspended`, men `ipAllowList=[]`.
- Ny curl-kontroll 24 december 02:49 EET mot startsida, AI-artikelroute och backend `/api/health`: samtliga DNS-fel `Could not resolve host`, HTTP 000, curl exit 6. Ingen LIVE-kontroll.
- PR #71 och #73 förblir Draft. Ingen merge, rebase, cherry-pick, deploy, databasändring, frontendändring eller publicering. Nästa huvudartikel är fortsatt spärrad.

---

## Aktuell arbetskontroll – 24 december 2026, 02:44 EET

### Aktiv huvudartikel

**Huvudspår 2 – Europas AI-infrastruktur** är fortsatt enda aktiva huvudartikel. PR #71 är Open / Draft och inte mergad. Dagens artikelkomplettering gäller EuroHPC:s Lot 2-frist 30 december 2026, Nokia-konsortiet AI Gigafactory Northern och statusen för EU:s datacenterkonsultation.

- EuroHPC:s officiella utlysning EUROHPC-2026-CEI-AIGF-01 är fortsatt markerad Open. Lot 2: 30 december 2026 kl. 17.00 Europe/Luxembourg; Lot 1: 4 februari 2027 kl. 17.00 Europe/Luxembourg. Ingen tilldelning visas i utlysningen. Källa: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
- Nokia meddelade 16 november att Nokia, Nscale, Skeleton, Telia och Verda bildat AI Gigafactory Northern och avser lämna anbud. De beskriver planerade platser i Oulu, Iru och Valmiera; svensk plats är ännu inte bestämd. Detta är partsuppgift och anbudsavsikt, inte bevis på inlämnat anbud, tilldelning eller drift. Källa: https://www.nokia.com/newsroom/european-technology-leaders-form-ai-gigafactory-northern-consortium-to-build-trusted-sustainable-ai-infrastructure/
- EU-kommissionens konsultation om minimiprestandastandarder stängde 14 december. Förslag planeras Q2 2027; standarderna är inte gällande rätt. Källa: https://energy.ec.europa.eu/topics/energy-efficiency/energy-efficiency-targets-directive-and-rules/energy-efficiency-directive/energy-performance-data-centres_en
- PR #71:s artikelkomplettering har commitats i Draft-grenen; separat chefredaktörsgodkännande av exakt ny commit saknas. PR #71 ska förbli Draft.
- PR #38 Synkronicitetsprotokollet är fortsatt parkerad tills PR #71 godkänts separat, publicerats via ansluten adminväg och den publika route:n LIVE-kontrollerats med korrekt HTTP-status, rubrik, ingress och fulltext.

### GitHub-status 24 december

- PR #71: Open / Draft, inte mergad, 101 commits, 11 ändrade filer, mergeable=true före dagens artikelcommit. Efter commit ska PR-head och metadata hämtas på nytt. Äldre versionsbundet godkännande täcker inte den nya versionen.
- PR #73: Open / Draft, inte mergad, 204 commits, 39 ändrade filer, mergeable=false vid senaste hämtning. Dokumentationsuppdateringen hålls i dess Draft-gren; ingen merge eller synk mot main.
- Main ska inte ändras som del av denna arbetsrunda.

### Render och databas – ny kontroll 24 december

- Render-workspace: My Workspace (tea-dbjt81flk1mc73a82rg0).
- Frontend folktribunalen (srv-dblpumgm7kps73bv55e0): senaste Live-deploy i listan är 16 november 2026, commit a43f1579058824a36ccad6245d4616551505431e, med Meta/Ofcom som lead story. AI-infrastrukturdeploymenten 0df0bf37902287b6bab130d727ec1b862a7bb262 är deaktiverad.
- Backend folktribunalen-editorial (srv-dblq2r0n74is73cchqh0): senaste Live-deploy i listan är 4 november 2026, commit 6a835783553565f239864a9da7160d9f79f692b2.
- Postgres folktribunalen-editorial-db (dpg-dcjj65l6e07s73d630eg-a): status available, not_suspended, Free, Frankfurt, PostgreSQL 18, utgång 19 januari 2027. ipAllowList är tom. Ingen IP-allowlist-, miljövariabel-, schema-, migrerings- eller databasändring har gjorts.
- Inga end-to-end-tester av admin/API/DB-publiceringskedjan har genomförts.

### Publik route

Ingen LIVE-kontroll har kunnat styrka publik artikelroute i denna körning. Historisk DNS-felkod från 23 december ska inte återges som dagens testresultat; en ny direkt HTTP-kontroll återstår. Render-deploymentens live-etikett betyder endast att deploymenten är aktiv i Render, inte att rätt artikeltext är LIVE på publik route.

### Övriga redaktionella spår

Huvudspår 1 är tidigare publicerat. Huvudspår 3 – Synkronicitetsprotokollet – är parkerat. Huvudspår 4–9 och serierna ODJURET UR DJUPET, Skaga kapell, Religion, Folket och Tradition fortsätter som källinsamling/evidensnoteringar, inte parallella huvudartiklar. Fastställd ordning ändras inte.

### Återkommande hyllningar

Varje utgåva ska ge återkommande plats åt Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; Vasil Ivanov Kunchev, 1837–1873). Levski-texten ska grunda dokumenthistoriska påståenden i museets Documentary Heritage och Nationalbibliotekets digitala anteckningsbok. Arkivfakta, hyllning och tolkning ska hållas isär; citat får inte tillskrivas utan kontroll mot originaltext.

### Beslut och spärr

PR #71 och PR #73 ska förbli Draft. Inget separat chefredaktörsgodkännande av den nya PR #71-versionen finns. Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering. Nästa huvudartikel får inte startas före godkänd publicering via ansluten adminväg och faktisk LIVE-kontroll av artikel 2.

---

## Aktuell arbetskontroll – 23 december 2026, 03:12 EET

### Aktiv huvudartikel

**Huvudspår 2 – Europas AI-infrastruktur** är fortsatt enda aktiva huvudartikel. PR #71 är Open / Draft och inte mergad. Den 23 december har artikelutkastet kompletterats med primärkällebelagt svenskt deltagande i EuroHPC: riksdagsbeslut 21 oktober 2026 (2026/27:FiU12), ett ekonomiskt åtagande på upp till 50 miljoner euro under fem år och regeringens besked 22 oktober om Skatteverkets befogenhet att ingå avtalet. Regeringens besked beskriver en svensk nod kopplad till AI-gigafabrik i Finland; fysisk plats, operatör, installerad effekt och faktisk driftsättning är inte fastställda i dessa källor.

- PR #71:s nya artikelcommit: `c5ff88e5396e2832b3fca65c332ae3b586430d72`. Denna version saknar separat chefredaktörsgodkännande och ska förbli Draft.
- PR #38 Synkronicitetsprotokollet är fortsatt parkerad tills PR #71 har separat versionsbundet chefredaktörsgodkännande, gått via ansluten adminväg och den publika route:n har kontrollerats LIVE med korrekt HTTP-status, rubrik, ingress och fulltext.
- PR #71 före dagens uppdatering var Open / Draft, inte mergad, mergeable=true, head `eb66f9b92709079bf64c4270b0da25f5ae47ce21`; efter uppdateringen är aktuell head `c5ff88e5396e2832b3fca65c332ae3b586430d72`, Open / Draft, inte mergad, mergeable=true. Review submissions: 0.

### Render-status 23 december

- Statisk frontend `folktribunalen`: `not_suspended`, auto-deploy från `main`; senaste Live-deploy vid kontrollen är 16 november 2026, commit `a43f1579058824a36ccad6245d4616551505431e` (Meta/Ofcom som lead story). AI-infrastrukturdeploymenten `0df0bf37902287b6bab130d727ec1b862a7bb262` är `deactivated`.
- Redaktionell backend `folktribunalen-editorial`: `not_suspended`, auto-deploy från `main`; senaste Live-deploy är 4 november 2026, commit `6a835783553565f239864a9da7160d9f79f692b2`.
- Ny Postgres `folktribunalen-editorial-db`, ID `dpg-dcjj65l6e07s73d630eg-a`, har status `available`, Free, Frankfurt, PostgreSQL 18, utgångsdatum 19 januari 2027 och tom `ipAllowList`. Ingen anslutnings-, miljövariabel-, schema- eller databasändring har gjorts.
- Frontend och backend har inte verifierad integration med den nya databasen. Ingen admin-/DB-publiceringskedja har testats end-to-end.

### Publik route

Direkt curl 23 december mot startsida, AI-artikelroute och backend health gav DNS-fel, exit 6 och HTTP 000 för samtliga. Webbkällans direkta öppning misslyckades också. Ingen faktisk LIVE-status, HTTP-status eller sidtext är fastställd. Render-tjänsternas `not_suspended`-status är inte bevis på fungerande publika routes.

### Källkontroll 23 december

- Sveriges riksdag, beslut 21 oktober 2026, betänkande 2026/27:FiU12: https://www.riksdagen.se/sv/webb-tv/video/beslut/teckensprakstolkat-beslut-regeringen-ska-kunna_hec5xgwhndewgocucazbtt/
- Regeringen, 22 oktober 2026, Skatteverkets befogenhet och svensk nod kopplad till AI-gigafabrik i Finland: https://www.regeringen.se/pressmeddelanden/2026/10/nasta-steg-i-satsningen-pa-europeiska-ai-gigafabriker
- EuroHPC JU, upphandling EUROHPC-2026-CEI-AIGF-01: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
- DataCenterSweden, 26 oktober 2026, oberoende komplettering om oklar plats/operatör/effekt för svensk nod: https://www.datacentersweden.se/sv/news/riksdagen-eurohpc-ai-gigafactories-2026-10/

### Övriga redaktionella spår

Huvudspår 1 är tidigare publicerat men separat uppdateringsarbete får inte gå före avslut av spår 2. Huvudspår 3 – Synkronicitetsprotokollet – är parkerat. Huvudspår 4–9 och serierna ODJURET UR DJUPET, Skaga kapell, Religion, Folket och Tradition samt övriga researchbankar fortsätter som källinsamling/evidensnoteringar, inte parallella huvudartiklar. Den fastställda ordningen ändras inte.

### Beslut och spärr

PR #71 och PR #73 ska hållas i Draft. Inget separat chefredaktörsgodkännande för den nya PR #71-versionen har registrerats. Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering har genomförts i artikelkedjan. Nästa huvudartikel får inte startas före godkänd publicering via ansluten adminväg och faktisk LIVE-kontroll av artikel 2.

---

## Aktuell arbetskontroll – 22 december 2026, 03:15 EET

# Evidensnot – 22 december 2026 – AI-infrastruktur och publiceringsstatus

## Offentliga källor kontrollerade 22 december

- **EuroHPC JU:** utlysning EUROHPC-2026-CEI-AIGF-01 fortsatt Open. Lot 2: 30 december 2026 kl. 17.00; Lot 1: 4 februari 2027 kl. 17.00, Luxemburg-tid. Ingen tilldelning/vinnare visas. https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
- **EU-kommissionen:** datacenterkonsultationen stängde 14 december 2026. Förslag om minimiprestanda planeras Q2 2027; ännu inte gällande minimikrav. https://energy.ec.europa.eu/news/minimum-performance-standards-data-centres-europe-public-consultation-launched-2026-09-21_en ; https://energy.ec.europa.eu/topics/energy-efficiency/energy-efficiency-targets-directive-and-rules/energy-efficiency-directive/energy-performance-data-centres_en
- **Svenska kraftnät:** förtydligandet 15 december preciserar att restriktionen gäller vissa besked och väsentliga avtalsändringar för enskilda elanvändare med minst 50 MW till 30 juni 2027. Utredningar fortsätter, signerade avtal påverkas inte, ny elproduktion omfattas inte och myndigheten säger att den inte prioriterar branscher. Detta är inte ett generellt anslutningsstopp. https://www.svk.se/press-och-nyheter/nyheter/elmarknad-allmant/2026/fortydliganden-om-vad-beslutet-om-restriktiv-hanteringen-av-stora-elanslutningar-innebar
- **Vasil Levski:** National Museum Vasil Levski redovisar färre än 200 dokumentenheter skrivna eller undertecknade av Levski; Nationalbibliotekets digitala projekt presenterar hans anteckningsbok. Arkivfakta hålls åtskilda från hyllning; inga citat tillskrivs utan kontroll mot originaltext. https://vlevskimuseum-bg.org/en/documentary-heritage/ ; https://www.nationallibrary.bg/levski/

## GitHub-status

- **PR #71:** Open / Draft, inte mergad; aktuell head efter 22 december-uppdateringen `eb66f9b92709079bf64c4270b0da25f5ae47ce21`, 99 commits, 11 filer, mergeable=false vid senaste hämtning. Äldre versionsbundet godkännande gäller endast `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93`. Ny artikelnot införd i befintligt komplett utkast; inga review submissions eller inline review threads har påvisats. Ingen merge, rebase, deploy eller publicering.
- **PR #73:** Open / Draft, inte mergad; före denna dokumentationsuppdatering head `9ee6056899e5df2cd49cd983e9d929173ba7989f`, 198 commits, 37 filer, mergeable=true. Denna evidensnot och masterplanstillägg ligger endast i Draft-grenen.
- **main:** ingen ändring utförd i denna körning.

## Render och route

- Frontend `folktribunalen` är `not_suspended`; senaste Live-deploy i aktuell lista är 16 november 2026, commit `a43f1579058824a36ccad6245d4616551505431e`, med meddelandet “Set Meta Ofcom as current lead story”. AI-infrastrukturdeployen `0df0bf37902287b6bab130d727ec1b862a7bb262` är deaktiverad.
- Backend `folktribunalen-editorial` är `not_suspended`; senaste Live-deploy är 4 november 2026, commit `6a835783553565f239864a9da7160d9f79f692b2`.
- Ny Postgres `folktribunalen-editorial-db`, ID `dpg-dcjj65l6e07s73d630eg-a`, är `available`, Free, Frankfurt, PostgreSQL 18; registrerat utgångsdatum 19 januari 2027. Databasens IP-allowlist är tom. Ingen allowlist-, miljövariabel-, schema- eller databasändring har gjorts.
- Direkt curl 22 december mot `https://folktribunalen.onrender.com/`, `https://folktribunalen.onrender.com/#/artikel/europas-ai-infrastruktur` och `https://folktribunalen-editorial.onrender.com/api/health` gav DNS-fel, curl exit 6 och HTTP 000. Ingen route eller sidtext kunde kontrolleras LIVE.
- Publiceringsvägens kända kodproblem kvarstår: statisk hårdkodad artikeldata, adminens relativa API-anrop mot fel origin och avsaknad av bindning mellan exakt godkänd GitHub-commit och publicerad artikelversion. Ingen kodändring har gjorts.

## Redaktionell spärr

Huvudspår 2 – Europas AI-infrastruktur – är fortsatt enda aktiva huvudartikel. PR #38 Synkronicitetsprotokollet är parkerad. Ingen huvudartikel startas därefter förrän exakt aktuell PR #71-version godkänts separat av chefredaktören, förts via ansluten adminväg och den publika route:n kontrollerats med HTTP-status, korrekt rubrik, ingress och fulltext.

---

# Arbetskontroll – 21 december 2026, 02:39 EET – PR #71 uppdaterad, Draft-spärr kvar

**Denna kontroll och dagens redaktionella ändringar ligger endast i PR #73:s Draft-gren och PR #71:s Draft-gren. `main` är oförändrad.**

## Aktiv huvudartikel
- **Huvudspår 2 – Europas AI-infrastruktur** är fortfarande den enda aktiva huvudartikeln. PR #71 är Open / Draft, inte mergad. Den 21 december uppdaterades den befintliga kompletta artikeltexten med ny daterad källnot om EuroHPC, den avslutade EU-konsultationen och Lombardiets rättsläge. Artikeltextcommit: `e5997a3f8531d272d058d32f0ef8bc8bb19bd05a`; artikelblob: `a089ba7085737256dfd9a5209eabd2e8a0a3a816`. Efter uppdateringen ska PR-head kontrolleras på nytt innan status rapporteras.
- Versionsbundet ”Go” finns endast för äldre commit `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93`. Det godkännandet gäller inte artikelns aktuella eller senare versioner. PR #71 har inga review submissions eller inline review threads i den senaste kommentarshämtningen. Ingen separat godkännandehandling för aktuell version.
- PR #38 Synkronicitetsprotokollet är fortsatt parkerad. Ingen ny huvudartikel startas före separat godkännande av exakt aktuell PR #71-head, publicering via ansluten adminväg och faktisk LIVE-kontroll av HTTP-status, korrekt rubrik, ingress och fulltext.

## Källkontroll 21 december
- **EuroHPC:** officiell utlysning EUROHPC-2026-CEI-AIGF-01 fortsatt Open. Lot 2 anbudsfrist 30 december 2026 kl. 17.00 (Luxemburg); Lot 1 4 februari 2027 kl. 17.00. Frågefristerna: Lot 2 9 december (passerad), Lot 1 27 januari 2027. Ingen vinnare/tilldelning anges. Primärkälla: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en . Oberoende: Agence Europe 27 november 2026: https://agenceurope.eu/en/bulletin/article/13991/24/ai-gigafactories-eurohpc-postpones-tender-submission-deadline-to-30-december .
- **EU:s datacenterstandarder:** DG Energy anger att konsultationen/call for evidence hölls 21 september–14 december 2026 och att ett lagstiftningsförslag planeras till Q2 2027. Konsultationen är stängd; inga bindande minimiprestandakrav har därmed antagits. Primärkälla: https://energy.ec.europa.eu/topics/energy-efficiency/energy-efficiency-targets-directive-and-rules/energy-efficiency-directive/energy-performance-data-centres_en .
- **Lombardiet:** ANCI Lombardia cirkulär 692/26 (3 december) säger att organisationen då ännu inte fått texten till ändringarna som fullmäktige godkänt 30 november. ANSA 30 november rapporterade bland annat 60-procentskrav för förnybar energi; ANCE Lombardia publicerade 17 december en mer detaljerad sekundär tolkning. Ingen promulguerad fulltext för ändringslagen i BURL har identifierats i denna körning. Slutlig lydelse, beräkningsbas, övergångsregler och ikraftträdande förblir öppna rättskällefrågor. Källor: https://anci.lombardia.it/dettaglio-circolari/20261231032-legge-regionale-3-giugno-2026-n-11-sui-centri-dati-%E2%80%93-modifiche-approvate-dal-consiglio-regionale-iniziative-di-anci-lombardia/ ; https://www.ansa.it/lombardia/notizie/consiglio_lombardia/2026/11/30/in-consiglio-regionale-ok-a-modifiche-legge-lombardia-sui-data-center_da037291-0d80-4e7e-8202-1f10b29cbdab.html ; https://lombardia.ance.it/2026/12/17/seconda-legge-regionale-di-revisione-normativa-ordinamentale-2026/ .
- **Återkommande hyllning – Vasil Levski:** museets dokumentarvssida anger färre än 200 bevarade dokument skrivna eller undertecknade av Levski 1856–början av 1873, cirka 100 egenhändigt skrivna brev, en fickanteckningsbok med saknade sidor och ett handskrivet utkast till regelverk/program för befrielserörelsen. Nationalbibliotekets digitala projekt anger Vasil Ivanov Kunchev (1837–1873) och tillhandahåller avlästa texter samt skannade versioner av anteckningsboken. Detta stöder dokumenthistoriska påståenden; hyllning och tolkning ska märkas separat. Inga citat tillskrivs utan kontroll mot originaltext. Källor: https://vlevskimuseum-bg.org/en/documentary-heritage/ ; https://www.nationallibrary.bg/levski/ ; direkt digital vy/nedladdning: https://www.nationallibrary.bg/levski/indexmobile.html .
- **IMO regional bevakning:** den officiella listan anger 171 bekräftade incidenter och 27 bekräftade dödsfall bland sjöfolk per 17 december 2026. Geografin omfattar Hormuz och det bredare Mellanösternområdet; inte samtliga incidenter har inträffat i själva sundet. Källa: https://www.imo.org/en/mediacentre/hottopics/pages/middle-east-highlighted-incidents.aspx . Detta är sidospårsbevakning, inte skäl att ändra huvudartikelordningen.

## Render, databas och publik route – direktkontrollerat 21 december
- Frontend `folktribunalen` (`srv-dblpumgm7kps73bv55e0`) och backend `folktribunalen-editorial` (`srv-dblq2r0n74is73cchqh0`) listas `not_suspended`, båda auto-deploy från `main`.
- Senaste frontend Live-deploy: 16 november 2026, commit `a43f1579058824a36ccad6245d4616551505431e` (“Set Meta Ofcom as current lead story”). AI-infrastrukturdeployen från 16 november är deaktiverad. Backendens senaste Live-deploy: 4 november 2026, commit `6a835783553565f239864a9da7160d9f79f692b2`.
- Render Postgres `folktribunalen-editorial-db`, ID `dpg-dcjj65l6e07s73d630eg-a`, är `available`, `not_suspended`, PostgreSQL 18, Frankfurt, Free-plan, med registrerat utgångsdatum 19 januari 2027. `ipAllowList=[]`; en read-only SQL-anslutning blockeras därför. Ingen allowliständring, schemaändring, migrering eller skrivning har gjorts. Backendens databasvariabler har inte ändrats.
- Direkt curl 21 december mot startsida, AI-route och backend `/api/health` gav DNS-fel `Could not resolve host`, exit 6; ingen HTTP-status. Ingen publik LIVE-kontroll.
- Den tekniska publiceringsrevisionen från 20 december gäller fortsatt: statiska hårdkodade artikeldata, kort-/slug-mismatch, adminens relativa `/api`-anrop och ingen verifierad koppling mellan exakt godkänd GitHub-commit och publicerad artikel. Inga frontend- eller backendändringar har gjorts.

## Åtgärder denna körning
- PR #71:s befintliga artikelutkast uppdaterades; ingen separat huvudartikel skapades.
- PR #71 och PR #73 hålls Open / Draft. Ingen review-statusändring, merge, rebase/synk, cherry-pick, deploy, databasändring, frontendändring eller publicering.
- Fullständig arbetsnot och evidensnot sparas i denna Draft-gren. `main` förblir oförändrad.

---

# Arbetskontroll – 20 december 2026, 08:38 EET – Render DB-status kompletterad

**Denna notering gäller endast PR #73:s Draft-gren. `main` är oförändrad.**

- Render-workspace `My Workspace` har nu en Postgres-resurs i listningen: `folktribunalen-editorial-db`, ID `dpg-dcjj65l6e07s73d630eg-a`, region Frankfurt, PostgreSQL 18, plan Free, status `available`, `not_suspended`, skapad 20 december 2026 01:44:54 UTC och registrerad utgång 19 januari 2027 01:44:54 UTC.
- Denna resurs är ny i dagens listning och dess relation till den tidigare saknade databasen är inte fastställd. Ingen uppgift om schema, innehåll, migrering eller återställd data är verifierad. `ipAllowList=[]`; ingen extern databasanslutning eller SQL-kontroll har gjorts. Skapa inte ytterligare databas och gör inga ändringar innan resursens innehåll/ägarskap och eventuell datamigrering klarlagts.
- Frontend `folktribunalen` och backend `folktribunalen-editorial` listas `not_suspended`, båda auto-deploy från `main`. Publik startsida och backend `/api/health` gick inte att öppna via webbkällkontrollen; ingen HTTP-status erhölls.
- PR #71 aktuell head vid kontroll: `98d8745890cd000430db212a88da405a14ed1c2e`, Open / Draft, 97 commits, 11 filer, mergeable=true; review submissions 0, review threads 0. Äldre Go gäller endast `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93`.
- PR #73 före denna notering: `e168f861b93b778b63f80ae6078e3b13dcf930da`, Open / Draft, mergeable=true.
- PR #84: `c7a2c1e39153bc9deefd9beb03c14fb08f5f663e`, Open / Draft. PR #91: `bcb1d1fca30b3e43adfc656969d706cb7acaf962`, Open / Draft.
- Aktuella öppna PR-listningen returnerade 77 poster; 0 poster saknade `draft=true`. Detta är listningens resultat, inte ett fullständigt historiskt påstående om alla PR:er.

**Ingen merge, rebase/synk, deploy, databasändring, schemaändring, frontendändring eller LIVE-publicering.**

---

# Arbetskontroll – 20 december 2026, 08:38 EET

**Denna korrigering gäller endast PR #73:s Draft-gren. `main` är oförändrad.**

## Dagens verifierade status
- PR #71 – Europas AI-infrastruktur: Open / Draft, inte mergad; aktuell GitHub-head `98d8745890cd000430db212a88da405a14ed1c2e`, 97 commits, 11 ändrade filer, `mergeable=true`. PR-titel anger faktakontrollerad version 20 december. Inga review submissions och inga inline review threads. Äldre ”Go” gäller endast commit `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93`, inte aktuell head.
- PR #73 – masterplan: Open / Draft, inte mergad; före denna korrigering head `e168f861b93b778b63f80ae6078e3b13dcf930da`, 186 commits, 31 ändrade filer, `mergeable=true`.
- PR #84 – Hormuz supplemental: Open / Draft, head `c7a2c1e39153bc9deefd9beb03c14fb08f5f663e`.
- PR #91 – CRMA supplemental: Open / Draft, head `bcb1d1fca30b3e43adfc656969d706cb7acaf962`.
- PR #71 och #73 har inga review submissions enligt aktuell hämtning. Inga PR:er konverteras till Ready for review.

## Dagens offentliga källkontroll
- IMO:s senast hittade officiella incidentregister anger 171 bekräftade incidenter och 27 dödsfall bland sjöfolk per 17 december 2026. Geografin är Hormuz och det bredare Mellanösternområdet, inte endast sundet: https://www.imo.org/en/mediacentre/hottopics/pages/middle-east-highlighted-incidents.aspx
- UKMTO/JMIC Advisory Update 123 (17 december) listar flera separata incidenter 14–17 december. SS MERAK, OCEAN LOYALTY, LILAC och flera tankers ska hållas som separata händelser och geografier: https://www.ukmto.org/-/media/ukmto/products/jmic_advisory_update_123_final_17-dec-2026.pdf
- Reuters 17 december återger IRGC:s påstående om två tankfartyg som träffat minor under ship-to-ship-överföring. Reuters kunde inte verifiera påståendet oberoende; CENTCOM uppgav att de primära farlederna var minröjda och säkra. Klassificera som omstritt parts-påstående, inte bekräftad incident: https://www.reuters.com/world/iran-says-two-tankers-hit-mines-during-oil-transfers-part-new-hormuz-management-2026-12-17/
- EuroHPC:s officiella utlysning är fortsatt Open: Lot 2 anbud 30 december 2026 kl. 17.00 och Lot 1 anbud 4 februari 2027 kl. 17.00 (CET/Luxemburg). Inga vinnare/tilldelningar visas i utlysningen: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
- AP rapporterar att kongressen den 17 december åsidosatte presidentens veto i Epstein-records-lagen: senaten 98–1 och representanthuset 415–5. Detta är en konkret tvåpartimässig begränsning av presidentens kongressinflytande; lagen och rättsliga invändningar ska beskrivas sakligt, utan att antyda att Trump anklagats för brott i dessa handlingar: https://apnews.com/article/de06349c70ec020b657821abf48e9105
- Reuters 17 december beskriver samma veto-override och bredare republikanska avståndstaganden: https://www.reuters.com/legal/government/day-republican-defiance-exposes-limits-trumps-power-2026-12-17/
- AP 19 december återger tillträdande demokratiska ledaren Hakeem Jeffries agenda för första 100 timmarna i den nya kongressen, inklusive Medicaid, Iran-kriget, tullar och AI Bill of Rights. Detta är partiets annonserade agenda, inte antagen lag: https://apnews.com/article/d34e282bba04d5ba3f165959ab3c931a
- Palantir/FAA och State Department: specialiserade sekundärkällor rapporterar FAA:s avsikt att göra ett sole-source Foundry-licensavtal och att State Department-option höjt ordern till 2,29 miljoner USD. Detta ska kontrolleras mot FAA:s notice och USAspending/State Department primärposter innan det skrivs som bekräftat kontrakt: https://foundrynews.org/fridays/2026-12-18
- Sveriges Patriot-insats vid Rzeszów (start 7 december) är skild från Gripen-bidraget till NATO Air Policing. Regeringens besked 6 oktober beskriver både bidragen separat: https://www.government.se/press-releases/2026/10/swedish-air-defence-unit-to-nato-operations-in-poland/

## Render och publik åtkomst
- Dagens Render-kontroll: frontend och backend ej suspenderade, auto-deploy från main; Postgres-listningen gav ”No Postgres instances found” och tidigare database-ID returnerade 404. Databasens existens/status är därför **olöst**, inte styrkt som fortsatt billing-suspenderad.
- Curl 20 december mot startsida, AI-route och backend /api/health gav DNS-fel, exit 6 / HTTP 000. Ingen HTTP-status eller LIVE-innehållskontroll.
- Källkodsrevisionen dokumenterar hårdkodade publika artikeldata i `src/app.js`, slug-/kortmismatch, relativ `/api`-åtkomst från admin och avsaknad av bindning mellan publicerad artikel och exakt godkänd commit. Se `editorial/evidence-notes/2026-12-20-publishing-path-audit.md`.
- Nästa tekniska steg: fastställ om Postgres finns under annat ID eller behöver återskapas, utred eventuell dataförlust/kostnad innan ny DB skapas; åtgärda DNS; verifiera API/admin; bind publicerad artikel till exakt godkänd commit.

## Redaktionell ordning och spärr
- PR #71 är enda aktiva huvudartikel. PR #38 Synkronicitetsprotokollet är parkerad.
- PR #84 Hormuz och PR #91 CRMA är supplemental/evidensleveranser, inte nya aktiva huvudartiklar.
- Inget nytt versionsgodkännande för PR #71:s aktuella head. Ingen merge, rebase/synk, cherry-pick, deploy, databasändring, frontendändring eller LIVE-publicering.
- Nästa artikel får inte starta förrän exakt godkänd PR #71-version publicerats via ansluten adminväg och faktisk HTTP-status, rubrik, ingress och fulltext kontrollerats LIVE.

---

**Denna uppdatering gäller enbart PR #73:s Draft-gren. `main` är oförändrad.**

## Aktuell versions- och publiceringskontroll

- **Aktiv huvudartikel:** PR #71 – Europas AI-infrastruktur. Efter dagens faktakontroll är aktuell head `98d8745890cd000430db212a88da405a14ed1c2e`; PR är Open / Draft, inte mergad, 97 commits och 11 ändrade filer. GitHub anger `mergeable=false`; jämförelsen visar att grenen ligger en commit bakom `main`. Ingen synk/rebase har gjorts.
- **Godkännande:** det tidigare versionsbundna ”Go” gäller endast `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93`. Det omfattar inte aktuell head. PR #71 förblir Draft.
- **Dagens artikeluppdatering:** en daterad lägesnot 20 december har lagts till om EuroHPC:s upphandlingsstatus, EU:s avslutade konsultation om datacenterstandarder och Lombardiets L.R. 34/2026. Exakta bestämmelser i artikel 9 hålls öppna tills den officiella promulguerade BURL-texten jämförts rad för rad.
- **PR #73:** dokumentationsgrenen var före denna uppdatering Open / Draft, 184 commits och 30 ändrade filer; 184 före och 1 bakom `main`, GitHub `mergeable=true`. Denna arbetskontroll och tekniska evidensnot läggs endast i Draft-grenen.

## Render och publik åtkomst – direktkontrollerat 20 december

- Statisk tjänst `folktribunalen`: ej suspenderad, auto-deploy från `main`; senaste Live-deploy är 16 november 2026, commit `a43f1579058824a36ccad6245d4616551505431e`. AI-infrastrukturdeployen från 16 november är deaktiverad.
- Redaktionell backend `folktribunalen-editorial`: ej suspenderad, auto-deploy från `main`; senaste Live-deploy är 4 november 2026, commit `6a835783553565f239864a9da7160d9f79f692b2`.
- Render Postgres-listningen i My Workspace returnerade **No Postgres instances found**. Den tidigare dokumenterade databasen gav 404 vid ID-hämtning. Statusen är därför inte längre styrkt som ”suspended by billing”; det går inte att avgöra om den tagits bort, flyttats eller om ID:t är inaktuellt. Ingen databas har skapats eller ändrats.
- Curl 20 december mot publik startsida, AI-artikelns route och backend `/api/health` gav DNS-fel, exit 6 / HTTP 000. Ingen HTTP-status eller LIVE-innehållskontroll.
- Källkodsgranskningen visar hårdkodade publika artikeldata i `src/app.js`, en kort-/slug-mismatch för AI-infrastrukturartikeln, relativ `/api`-åtkomst från admin-klienten och avsaknad av bindning mellan publicerad artikel och exakt godkänd GitHub-commit. Full teknisk not: `editorial/evidence-notes/2026-12-20-publishing-path-audit.md`.

## Nästa tekniska åtgärder

1. Fastställ om Postgres finns kvar under annat ID eller om den måste återskapas; klargör eventuell dataförlust och kostnad innan ny databas skapas.
2. Åtgärda DNS-/domänåtkomst och testa HTTP/API på nytt.
3. Bygg om admin/publiceringskedjan så att hela artikeltexten och källorna importeras och publicerad version binds till exakt godkänd commit.
4. Rätta frontendens artikelkort/slug först efter separat godkännande av relevant ändring.

**Ingen merge, rebase/synk, deploy, databasändring, frontendändring eller LIVE-publicering har gjorts. PR #71 och #73 förblir Draft.**

---

# Arbetskontroll – 19 december 2026, 08:52 EET

**Denna uppdatering gäller enbart Draft-grenen för PR #73. `main` är oförändrad.**

## Dagens nyhets- och källkontroll

### Hormuz och sjöfarten
- IMO:s officiella register anger 171 bekräftade incidenter i det bredare Mellanösternområdet per 17 december 2026 och 27 bekräftade dödsfall bland sjöfolk. Detta är inte 171 incidenter enbart i Hormuzsundet. Källa: https://www.imo.org/en/mediacentre/hottopics/pages/middle-east-highlighted-incidents.aspx
- UKMTO/JMIC:s advisory update 123, daterad 17 december, listar flera separata händelser 14–17 december. Den skiljer bland annat SS MERAK (attack i Hormuz, rapporterad 14 december), en tanker i Arabiska viken, OCEAN LOYALTY vid Fujairah, LILAC i Adenviken samt två separata tankerincidenter i Hormuz den 17 december. Händelserna får inte slås samman till ett enda incidentförlopp. Källa: https://www.ukmto.org/-/media/ukmto/products/jmic_advisory_update_123_final_17-dec-2026.pdf
- Reuters 17 december återger Irans revolutionsgardes påstående om tankfartyg som träffat minor under ship-to-ship-överföring. Reuters kunde inte verifiera uppgifterna oberoende; CENTCOM uppgav att de primära farlederna var minröjda och säkra. Klassificera som omstritt parts-påstående, inte bekräftade incidenter. Källa: https://www.reuters.com/world/iran-says-two-tankers-hit-mines-during-oil-transfers-part-new-hormuz-management-2026-12-17/

### Sverige, Polen och NATO
- Regeringskansliet meddelade 17 december att den svenska luftvärnsinsatsen vid Rzeszów inleddes 7 december. Sverige skyddar Natos logistikhub för Ukrainastödet med luftvärnssystem 103/Patriot; detta är första gången Sverige använder systemet i en internationell Natoledd insats. Källa: https://www.regeringen.se/pressmeddelanden/2026/12/statsministern-besoker-svenskt-luftvarnsforband-vid-natoinsats-i-polen
- Håll detta åtskilt från Sveriges separata Gripen-bidrag till Natos integrerade luft- och robotförsvar från oktober. Patriotinsatsen är inte en Gripen-insats.

### Strategiska råvaror
- EU-kommissionens aktuella CRMA-sida anger att 19 strategiska projekt utanför EU antogs 8 december 2026. Detta är en urvals-/strategisk status, inte bevis för finansiering, gruvtillstånd, byggstart eller kommersiell produktion. Källa: https://single-market-economy.ec.europa.eu/sectors/raw-materials/areas-specific-interest/critical-raw-materials/strategic-projects-under-crma_en
- Håll PR #91 som evidensleverans i Draft och för in den i spår 5 först efter kontroll av projektlistan och nationella primärkällor.

### Europas AI-infrastruktur
- EuroHPC:s officiella utlysning är fortfarande Open. Lot 2: 30 december 2026 kl. 17.00 Europe/Luxembourg; Lot 1: 4 februari 2027 kl. 17.00. Ingen tilldelning/vinnare visas i den kontrollerade utlysningen. Källa: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
- UKMTO/IMO:s uppdaterade incidentmaterial och Reuters uppgifter har inte ändrat EuroHPC:s upphandlingsstatus.
- EU:s datacenterkonsultation stängde 14 december; ett planerat förslag under Q2 2027 är inte gällande lag.

### Palantir
- Foundry News 18 december uppger att FAA avser ingå ett sole-source-avtal om Foundry-licenser och att State Department höjt en order från 897 253 till 2,29 miljoner USD. Detta är en sekundär specialiserad bevakningskälla och ska kontrolleras mot FAA-/USAspending-/State Department-primärposter innan publicering. Källa: https://foundrynews.org/fridays/2026-12-18
- Palantirs Agent SDK blev enligt samma bevakning allmänt tillgängligt 15 december. Produktstatus ska verifieras mot Palantirs egna release notes innan artikeltexten ändras.

## PR- och artikelspärr
- PR #71 är fortsatt enda aktiva huvudartikel och ska hållas Draft. Den tidigare dokumenterade äldre ”Go”-markeringen gäller endast den exakta äldre commit som angavs i tidigare logg; den godkänner inte senare ändringar.
- PR #38 Synkronicitetsprotokollet är nästa huvudartikel men förblir parkerad tills PR #71 har separat godkännande av exakt aktuell commit, därefter publicering via ansluten adminväg och faktisk LIVE-kontroll av HTTP-status, rubrik, ingress och fulltext.
- PR #84 Hormuz och PR #91 CRMA förblir supplemental/evidensleveranser i Draft, inte nya aktiva huvudartiklar.
- Inga PR:er konverteras till Ready for review. Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller LIVE-publicering utan artikelbundet uttryckligt chefredaktörsgodkännande av exakt commit.

## Teknik och åtkomst
- Dagens GitHub-filåtkomst fungerar för PR #73:s Draft-gren; denna uppdatering skrivs endast där.
- Ingen ny Render-workspace-/Postgres-kontroll har genomförts i denna uppdatering. Tidigare billing-/DNS-status ska behandlas som historisk tills ny resurs- och HTTP-kontroll är möjlig.
- Ingen adminpublicering, databasanslutning eller publik HTTP-status har verifierats i denna körning.

## Arbetsordning
1. Fortsätt PR #71 som enda aktiva huvudartikel.
2. Kontrollera PR #71:s exakta aktuella head och reviewhistorik före varje nytt versionsbeslut.
3. Fortsätt CRMA- och Hormuz-evidensnoterna separat.
4. Nästa huvudartikel är PR #38, men startar först efter godkännande och LIVE-verifiering av artikel 2.

**Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering har genomförts i denna arbetsrunda.**

---

# Arbetskontroll – 19 december 2026, 02:54 EET

**Denna status gäller PR #73:s Draft-gren. `main` är oförändrad.**

## Aktuell kontroll

### Huvudartikel 2 – Europas AI-infrastruktur
- PR #71: Open / Draft, inte mergad. Före dagens ändringar: head `fd6cdf9e33addbdb1934f99c68aaa94f72dfac23`, 93 commits, 9 ändrade filer, GitHub `mergeable=true`.
- Dagens artikeltextcommit: `1c74dd8617b294a3556fb2319c60769c9eb17e35`.
- Dagens evidensnotcommit: `1399e117894cf7854568a6e7390d16339ec474a9`.
- Artikeltexten har daterad lägesnot 19 december och ny evidensnot. Uppdateringen har inte ändrat PR-status.
- Review submissions hämtade före ändringarna: 0. Inget nytt versionsbundet chefredaktörsgodkännande har inkommit. Äldre ”Go” gäller inte dagens commit. PR ska förbli Draft.
- Masterplanen på `main` dateras 18 november och innehåller inaktuella arbetsuppgifter: den säger bland annat att PR #71 är redo för granskning, men aktuell GitHub-metadata visar `draft=true`. Denna motsägelse ska rättas i nästa main-uppdatering först efter separat godkännande; ingen main-ändring görs här.

### Nya källkontroller
- EuroHPC:s officiella utlysning är Open. Lot 2: 30 december 2026 kl. 17.00, Europe/Luxembourg; frågor 9 december passerade. Lot 1: 4 februari 2027 kl. 17.00. Ingen tilldelning/vinnare på utlysningssidan. https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
- EU-kommissionens konsultation om minimiprestandastandarder för datacenter löpte 21 september–14 december 2026. Förslag planerat Q2 2027; tidslinjen är indikativ och inte gällande rätt. https://energy.ec.europa.eu/news/minimum-performance-standards-data-centres-europe-public-consultation-launched-2026-09-21_en
- Consiglio regionale della Lombardia listar Legge Regionale 14 dicembre 2026, n. 34. ANCE Lombardia anger publicering i BURL Supplement n. 51 den 16 december. Monitorimmobiliare/Studio Inzaghi beskriver artikel 9 som ändring av L.R. 11/2026. Den promulguerade officiella fulltexten har inte hämtats och jämförts rad för rad; PDL 219 är inte slutlig lagtext. Exakta skyldigheter, undantag och övergångsregler kvarstår som kontrollpunkter. https://www.consiglio.regione.lombardia.it/ ; https://lombardia.ance.it/2026/12/17/seconda-legge-regionale-di-revisione-normativa-ordinamentale-2026/ ; https://www.monitorimmobiliare.it/monitorimmobiliare/notizia/data-center-in-lombardia-nuove-regole-su-localizzazione-e-autorizzazione_2026-12-18114132/

### Render och publik route – 19 december
- Render-workspace: inte kontrollerad i denna körning. Verktyget rapporterade att ingen workspace är vald och kräver att användaren väljer/konfirmerar en workspace. Därför återges inga nya service-, database- eller deploymentstatusar som dagens fakta. Senaste masterplanstatus från 18 december är historisk tills en ny workspace-kontroll görs.
- Publik startsida https://folktribunalen.onrender.com/ och AI-route https://folktribunalen.onrender.com/#/artikel/europas-ai-infrastruktur öppnades via webbläsarkontroll; båda returnerade URL not accessible / internal error. Ingen HTTP-status eller sidtext erhölls. Inte LIVE-verifierad.
- Ingen Render-ändring, DB-anslutning, DNS-ändring, deploy eller publiceringsåtgärd gjordes.

### PR #73
- PR #73 är Open / Draft, inte mergad. Före dagens masterplancommit var head `d323de052dfafe89525ad3b66aca4f6429dbf825`, 182 commits, 30 ändrade filer, `mergeable=true`.
- Dagens masterplanuppdatering ligger endast i denna Draft-gren. `main` är oförändrad.

### Nästa steg och spärr
1. Hämta officiell promulguerad fulltext till L.R. 34/2026 från BURL och jämför artikel 9 rad för rad.
2. Fortsätt följa EuroHPC:s Lot 2-frist 30 december.
3. För att kontrollera Render krävs att korrekt workspace väljs och bekräftas; därefter kan service-, Postgres- och deploymentstatus läsas.
4. PR #71 ska ligga kvar Draft tills separat chefredaktörsgodkännande av exakt aktuell commit.
5. Ingen huvudartikel 3 före versionsbundet godkännande, ansluten adminpublicering och faktisk LIVE-kontroll av HTTP-status, korrekt rubrik, ingress och fulltext.

**Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering har genomförts.**

---
# Arbetskontroll – 18 december 2026, 08:54 EET

**Denna status gäller PR #73:s Draft-gren. `main` är oförändrad.**

## Dagens komplettering

### Hormuz – ny primärkälla och uppdaterad totalsiffra
- IMO:s officiella register anger **171 bekräftade regionala incidenter per 17 december 2026** och 27 bekräftade dödsfall bland sjöfolk. Geografin är Hormuz och det bredare Mellanösternområdet; skriv inte att samtliga inträffat i själva sundet. Källa: https://www.imo.org/en/mediacentre/hottopics/pages/middle-east-highlighted-incidents.aspx
- UKMTO Warning 254-26, daterad 17 december, återger befälhavarens rapport om att en tanker träffats av ett okänt projektilföremål under passage genom Hormuz. Ingen miljöpåverkan rapporterades. Händelsen ska hållas separat från Irans påstående om minträffar. Källa: https://www.ukmto.org/-/media/ukmto/products/20261217-ukmto_warning_254_26.pdf
- Reuters 17 december återger Irans revolutionsgardes påstående om två tankfartyg som träffat minor under ship-to-ship-överföring. Reuters kunde inte verifiera uppgiften oberoende; CENTCOM uppgav att de primära farlederna var minröjda och säkra. Klassificering: omstritt parts-påstående, inte bekräftade incidenter. Källa: https://www.reuters.com/world/iran-says-two-tankers-hit-mines-during-oil-transfers-part-new-hormuz-management-2026-12-17/
- PR #84:s supplementalnoteringar är kvar i Draft. Ingen ny huvudartikel och ingen ändring av artikelordningen.

### AI-infrastruktur – källgränser
- EuroHPC Lot 2:s anbudsfrist är 30 december 2026 kl. 17.00; Lot 1:s frist är 4 februari 2027 kl. 17.00. Agence Europe rapporterade 27 november att Lot 2-fristen skjutits till 30 december: https://agenceurope.eu/en/bulletin/article/13991/24/ai-gigafactories-eurohpc-postpones-tender-submission-deadline-to-30-december
- EU-kommissionens datacenterkonsultation stängde 14 december. Planerat förslag under Q2 2027 är inte redan gällande lag.
- ABB:s investering i europeisk produktion ska beskrivas som komponenttillverkning och bolagsinvestering, inte som bevis för färdigställd datacenterkapacitet eller faktisk drift.
- PR #71 är Open/Draft. Dagens GitHub API-kontroll: head `fd6cdf9e33addbdb1934f99c68aaa94f72dfac23`, 93 commits, 9 filer, `mergeable=true`. Endast äldre commit `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93` har dokumenterat versionsbundet ”Go”. Nuvarande head saknar godkännande.
- PR #71:s review submissions och inline review threads är tomma vid dagens kontroll.

### Strategiska råvaror
- Ny PR #91 finns i öppna PR-portföljen som Draft: **”CRMA: 19 nya strategiska råvaruprojekt utanför EU – evidensnot 16 december 2026”**. Detta är en ny evidensleverans, inte en färdig huvudartikel. Den ska föras in i spår 5 och faktakontrolleras mot EU-kommissionens och nationella primärkällor innan användning.

### GitHub-status och PR-spärr
- PR #71: Open/Draft, head `fd6cdf9e33addbdb1934f99c68aaa94f72dfac23`.
- PR #73: Open/Draft, head `d413da08b2d6b995a239f4f0f3062018c8ec4a20`.
- PR #84: Open/Draft, head `f522b8bc87fe7d6ec5becc6c88feb766dbdb20de`.
- PR #91: Open/Draft enligt aktuell lista över öppna PR:er.
- PR #89: Open/Draft; senaste uppdatering 18 december 06:13 UTC.
- Samtliga öppna PR:er i den hämtade portföljen har `draft=true`; ingen av de listade är mergad.
- Inga PR:er konverteras till Ready for review. Inga merge-, cherry-pick-, deploy-, databas-, frontend- eller LIVE-åtgärder före uttryckligt godkännande av exakt artikelcommit.

### Redaktionell ordning
- PR #71 är fortsatt enda aktiva huvudartikel.
- PR #38 Synkronicitetsprotokollet är nästa huvudartikel men förblir parkerad tills PR #71 har separat godkännande av exakt aktuell version, publicerats via ansluten adminväg och den publika route:n har kontrollerats LIVE med korrekt HTTP-status, rubrik, ingress och fulltext.
- Ingen ny huvudartikel startas i denna körning.

### Teknik
- Den tillgängliga körningen har inte gjort en ny Render-resurskontroll, databasanslutning eller publik HTTP/curl-kontroll.
- Senast dokumenterade teknikspärr i masterplanen är Postgres/billing och tidigare DNS-fel. Dessa uppgifter är historiska tills ny kontroll har gjorts; de ska inte beskrivas som nytestade idag.
- Ingen merge, deploy, databasändring, frontendändring eller LIVE-publicering har genomförts.

---

# Arbetskontroll – 18 december 2026, 08:11 EET

**Denna status gäller PR #73:s Draft-gren. `main` är oförändrad.**

## Dagens portföljleverans – Varna/Svarta havet
- Föregående desk 17 december avancerade Frölunda och angav Varna/Svarta havet som nästa spår. Dagens körning fortsätter i befintlig PR #89, inte i en ny huvudartikel.
- Ny evidensnot: `editorial/evidence-notes/2026-12-18-varna-naim-exhibition-museum-reopening.md`, commit `3a0a147db3a45b253ea17bbe761629777315c338`.
- NAIM–BAS:s utställning *Prehistoric Archaeology in Bulgaria: Perspectives of a New Millennium* öppnade 26 november 2026 i National Archaeological Museum i Sofia, består av 23 affischer och visas till 14 mars 2027. Varna-nekropolen och den nedsänkta bosättningen i Sozopol nämns. Detta är en forskningsöversikt, inte ett nytt fynd. Källa: https://naim.bg/en/content/news/600/857/1615/
- Varna Regional Museum of History meddelade 10 december att Archaeological Museum är stängt 15–18 december för reparationer och enligt meddelandet återöppnar 19 december med 10.00–17.00. Detta är planerad tid, inte en egen bekräftelse av faktisk återöppning. Källa: https://www.museumvarna.com/15-18-dekemvri-nepaboten-za-arheologi/
- PR #89 är Open/Draft, inte mergad; head `3a0a147db3a45b253ea17bbe761629777315c338`, 7 commits, 5 filer. Senaste GitHub-metadata efter dagens commit anger mergeable=true. Reviews 0, inline review threads 0.

## Hormuz – endast supplemental
- UKMTO Warning 254-26: incident 17 december 09:11 UTC; tankerbefälhavaren rapporterade träff av okänd projektil på styrbordssidan i Hormuz; ingen miljöpåverkan rapporterad. Identitet, besättningsstatus och ansvarig aktör ej fastställda i varningstexten. Separat fil i PR #84: `editorial/evidence-notes/2026-12-18-hormuz-ukmto-254-tanker-strike.md`, commit `e94c6b998e2bea736dd5ea5094ce09f850e807e0`. Källa: https://www.ukmto.org/-/media/ukmto/products/20261217-ukmto_warning_254_26.pdf
- Reuters 17 december återger Irans revolutionsgardes påstående om två tankfartyg som träffat minor öster om sundet under ship-to-ship-överföring. Reuters kunde inte verifiera uppgiften oberoende; CENTCOM:s motstående uppgift hålls separat. Separat fil: `editorial/evidence-notes/2026-12-18-hormuz-iran-two-tankers-mine-claim.md`, commit `f522b8bc87fe7d6ec5becc6c88feb766dbdb20de`. Källa: https://www.reuters.com/world/iran-says-two-tankers-hit-mines-during-oil-transfers-part-new-hormuz-management-2026-12-17/
- Ingen händelsesammanslagning, ny huvudartikel eller ändring av portföljrotation.

## Aktiv huvudartikel och godkännandekö
- PR #71 – Europas AI-infrastruktur: Open/Draft, aktuell head `fd6cdf9e33addbdb1934f99c68aaa94f72dfac23`, 93 commits, 9 filer, mergeable=true. Endast äldre commit `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93` har dokumenterat versionsbundet ”Go”; aktuell head saknar godkännande.
- Nästa huvudartikel PR #38 – Synkronicitetsprotokollet: Open/Draft och parkerad tills PR #71 har separat godkännande av exakt aktuell version, gått via ansluten adminväg och den publika route:n kontrollerats LIVE med rätt HTTP-status, rubrik, ingress och fulltext.
- Övriga huvudspår: Palantir/offentlig makt; Sofia/staden under staden; strategiska råvaror; NVIDIA/aktiepant; Libanons kristna historia; kyrkorna som överlevde imperierna; Fennoskandien. Separata projekt/serier: Skaga kapell, Storsjö kapell/Cladonia, Frölunda, Cypern, Varna/Svarta havet, ODJURET UR DJUPET, Böckernas väg till Athos, Från skrift till storebror och Religion, Folket och Tradition.

## Tekniskt och publiceringsläge
- PR #84: Open/Draft, inte mergad; head `f522b8bc87fe7d6ec5becc6c88feb766dbdb20de`, 11 commits, 11 filer; mergeable=false efter dagens commits. Konfliktorsak ej fastställd; ingen rebase/konfliktlösning.
- PR #73: Open/Draft, inte mergad. Denna uppdatering gäller enbart dokumentationsgrenen.
- Railway-produktionen innehåller browser-chromium, browser-use-runner, mindcloud-osiris, Cognee Memory och Osiris-mindcloud-ui. Ingen tjänst heter Hermes; extern/separat drift är inte kontrollerad.
- Render My Workspace: frontend och editorial backend listas; Postgres folktribunalen-db är suspended av billing, Free-plan, tom IP-allowlist. Ingen DB-anslutning eller skrivning.
- Senaste faktiska route-test i masterplanen 18 december: startsida, AI-route och backend health DNS exit 6 / HTTP 000. Ingen publik HTTP-respons eller LIVE-kontroll.
- Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering.

## Nästa rotation
Skaga kapell är nästa sidospår, fortsätt i befintligt PR #69 enligt den dokumenterade åttadelade briefen. Huvudartikelordningen ändras inte.

## Återkommande hyllning
Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; Vasil Ivanov Kunchev, 1837–1873). Källor: https://vlevskimuseum-bg.org/en/documentary-heritage/ och https://www.nationallibrary.bg/levski/. Inga citat utan originalkontroll.

---

# Arbetskontroll – 18 december 2026, 03:15 EET

**Denna status gäller PR #73:s Draft-gren. `main` har inte ändrats.**

**Metadataavstämning efter skrivning:** PR #71 är fortsatt Draft och GitHub anger nu `mergeable=true`; PR #73 är Draft och GitHub anger `mergeable=false` efter dokumentationscommits. Detta är den senaste metadatahämtningen.

## Aktiv huvudartikel – spår 2
- PR [#71](https://github.com/selotisk-source/Folktribunalen/pull/71): Open / Draft, inte mergad. GitHub efter dagens ändring: head `fd6cdf9e33addbdb1934f99c68aaa94f72dfac23`, 93 commits, 9 ändrade filer, `mergeable=true`.
- Dagens artikeltextcommit: `74d0907e5f9d3a177c1cfe24d288d75419a5b325`. Dagens evidensnot: `editorial/evidence-notes/2026-12-18-eurohpc-eu-datacenter-lombardy-law34.md`, commit `fd6cdf9e33addbdb1934f99c68aaa94f72dfac23`.
- PR-kommentarflödet dokumenterar uttryckligt versionsbundet ”Go” endast för äldre commit `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93`. Det omfattar inte dagens head. PR #71 förblir Draft.
- Dagens faktakontroll: EuroHPC-utlysningen är Open; Lot 2 anbud 30 december 2026 kl. 17.00 Luxemburg, Lot 1 anbud 4 februari 2027 kl. 17.00 Luxemburg; Lot 2-frågefrist passerad 9 december. Ingen tilldelning/vinnare visas.
- EU:s datacenterkonsultation stängde 14 december; lagstiftningsförslag planeras Q2 2027. Inget antal svar eller resultatsammanställning har verifierats.
- **Lombardiet – materiell ny uppgift:** regionfullmäktiges officiella webbplats listar L.R. 14 december 2026, n. 34. En juridisk sekundärkälla anger BURL Supplement 16 december och ikraftträdande 17 december. PDL 219 artikel 9 visar lagstiftningsversionens innehåll om förnybara elavtal, kylning/vatten och nätanslutning. Den slutliga promulguerade fulltexten har ännu inte jämförts rad för rad mot PDL-texten; inga exakta rättsregler/undantag ska därför beskrivas som slutligt fastställda utifrån enbart PDL-versionen.
- Primärkällor och kontrollpunkter finns i dagens evidensnot och artikelns lägesnot.

## GitHub – dokumentationsspår
- PR [#73](https://github.com/selotisk-source/Folktribunalen/pull/73): Open / Draft, inte mergad. Senaste efter-skrivning-metadata anger `mergeable=false`; orsaken är inte fastställd. Head-SHA och commit-/filantal ändras av varje dokumentationscommit och kontrolleras direkt i PR-metadata.
- Masterplanen på `main` lästes först; dess översta arbetskontroll är daterad 18 november och inaktuell. Denna uppdatering görs endast på PR #73:s befintliga Draft-gren.

## Render – direkt kontrollerat 18 december
- Workspace: My Workspace (`tea-dbjt81flk1mc73a82rg0`).
- Frontend `folktribunalen` (`srv-dblpumgm7kps73bv55e0`): `not_suspended`, auto-deploy från `main`. Senaste Live `dep-dbt4qddg1s2s738p7bmg`, commit `a43f1579058824a36ccad6245d4616551505431e`, 16 november; meddelande ”Set Meta Ofcom as current lead story”. AI-infrastrukturdeployment `dep-dbt4nouc6qcc73anq15g` är deaktiverad.
- Backend `folktribunalen-editorial` (`srv-dblq2r0n74is73cchqh0`): `not_suspended`, auto-deploy från `main`. Senaste Live `dep-dblq3nafngtc73c0l87g`, commit `6a835783553565f239864a9da7160d9f79f692b2`, 4 november.
- Postgres `folktribunalen-db` (`dpg-dblq2fqfngtc73c0h9gg-a`): `suspended`, `suspenders=[billing]`, Free-plan, `expiresAt=2026-12-04T21:18:55.067Z`, `ipAllowList=[]`. Billing måste hanteras av kontoägaren i Render Dashboard. Ingen resume, allowlist- eller DB-ändring.

## Publik route – faktiskt curl-test 18 december
- `https://folktribunalen.onrender.com/`: DNS-fel, curl exit 6, HTTP 000.
- `https://folktribunalen.onrender.com/#/artikel/europas-ai-infrastruktur`: DNS-fel, curl exit 6, HTTP 000.
- `https://folktribunalen-editorial.onrender.com/api/health`: DNS-fel, curl exit 6, HTTP 000.
- Samtliga: `Could not resolve host`. Ingen HTTP-respons eller sidtext; ingen LIVE-kontroll.

## Publiceringsspärr och kö
- Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering har genomförts.
- PR #71 förblir enda aktiva huvudartikel. PR #38 Synkronicitetsprotokollet är parkerad tills artikel 2 har separat versionsbundet godkännande, gått via ansluten adminväg och kontrollerats LIVE med rätt HTTP-status, rubrik, ingress och fulltext.
- Övriga huvudspår kvarstår enligt ordningen: Sofia/staden under staden; strategiska råvaror; NVIDIA/aktiepant; Libanons kristna historia; kyrkorna som överlevde imperierna; Fennoskandien. Separata serier och researchbankar förblir evidensspår, inte parallella huvudartiklar.
- Återkommande hyllningar i varje utgåva: Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; Vasil Ivanov Kunchev, 1837–1873). Levski-underlag: https://vlevskimuseum-bg.org/en/documentary-heritage/ och https://www.nationallibrary.bg/levski/. Inga citat utan originalkontroll.

---

# Arbetskontroll – 17 december 2026, 02:36 EET

**Aktuell status på PR #73:s Draft-gren.** Main är inte uppdaterad genom denna arbetskörning.

## Aktiv huvudartikel – spår 2
- PR #71: Open / Draft, inte mergad. Före dagens ändringar rapporterade GitHub head 8ba87d34d2f8a8ad414517fc50d6701902e30b36, 89 commits, 7 filer och mergeable=true. PR-beskrivningens senaste statusnot är daterad 14 december och släpar efter faktisk head; PR-kommentarflödet innehåller inget godkännande av den aktuella senare versionen.
- Dagens artikeltextcommit: 050db4bf121404d1753cd0ff8ca440f1a3f0d24d. Ny evidensnot commit: f9f35cf3ac9ee27deb4fee8d65887b35670baae0. PR #71:s head har därmed flyttats efter dessa två ändringar; inget versionsbundet godkännande av den nya headen finns.
- EuroHPC officiellt Open; Lot 2 frågor 9 december passerade, anbud 30 december 2026 kl. 17.00 Luxemburg; Lot 1 anbud 4 februari 2027 kl. 17.00 Luxemburg. EU-kommissionens datacenterkonsultation stängde 14 december; förslag planeras Q2 2027, inte gällande minimikrav. Lombardiets slutliga lagtext/BURL/ikraftträdande förblir obekräftat.

## GitHub – dokumentationsspår
- PR #73: Open / Draft, inte mergad. Före dagens uppdatering head 7f9ce2f388293cac8d0930da76575f45a0ecfb47, 167 commits, 28 ändrade filer, mergeable=true.
- REDAKTIONELL_MASTERPLAN.md på main lästes först. Dess översta status är daterad 18 november 2026 och är inaktuell. Uppdateringen görs endast i PR #73:s Draft-gren.

## Render – direkt kontrollerat 17 december
- Workspace: My Workspace (tea-dbjt81flk1mc73a82rg0).
- Frontend folktribunalen (srv-dblpumgm7kps73bv55e0): not_suspended, auto-deploy från main. Senaste Live dep-dbt4qddg1s2s738p7bmg, commit a43f1579058824a36ccad6245d4616551505431e, 16 november; meddelande anger Meta/Ofcom som lead story. Tidigare AI-infrastrukturdeployment är deaktiverad.
- Backend folktribunalen-editorial (srv-dblq2r0n74is73cchqh0): not_suspended, auto-deploy från main. Senaste Live dep-dblq3nafngtc73c0l87g, commit 6a835783553565f239864a9da7160d9f79f692b2, 4 november.
- Postgres folktribunalen-db (dpg-dblq2fqfngtc73c0h9gg-a): suspended; suspenders=[billing]; Free-plan; expiresAt=2026-12-04T21:18:55.067Z; ipAllowList=[]. Billing måste hanteras av kontoägaren i Render Dashboard. Ingen resume, allowlist- eller DB-ändring.

## Publik route – faktiskt curl-test 17 december
- https://folktribunalen.onrender.com/: DNS-fel, curl exit 6, HTTP 000.
- https://folktribunalen.onrender.com/#/artikel/europas-ai-infrastruktur: DNS-fel, curl exit 6, HTTP 000.
- https://folktribunalen-editorial.onrender.com/api/health: DNS-fel, curl exit 6, HTTP 000.
- Alla tre gav Could not resolve host. Ingen HTTP-respons eller sidtext; ingen LIVE-kontroll.

## Publiceringsspärr
- PR #71 ska ligga kvar i Draft. Äldre Go avser endast commit 3fd648ab3ff197eb7099ff8b9149fdd70a79fa93 och gäller inte senare versioner.
- Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering har genomförts.
- Efter separat godkännande av exakt aktuell version får endast den versionen gå via ansluten adminväg. Därefter krävs HTTP-status och kontroll av korrekt rubrik, ingress och fulltext innan huvudspår 3 aktiveras.

## Övriga huvudspår
1. Palantir och offentlig makt – tidigare publicerad; uppföljningar separat.
2. Europas AI-infrastruktur – enda aktiva huvudartikel, PR #71 Draft.
3. Synkronicitetsprotokollet – PR #38 parkerad.
4. Sofia – staden under staden – research; PR #90.
5. Strategiska råvaror – research/delcase.
6. NVIDIA och aktiepant – delutkast; pantsättningskedja saknas.
7. Libanons kristna historia – delutkast.
8. Kyrkorna som överlevde imperierna – research.
9. Fennoskandien – delcase/research.

Separata serier (Skaga kapell, Storsjö kapell/Cladonia, ODJURET UR DJUPET, Böckernas väg till Athos, Från skrift till storebror, Varna/Svarta havet och Hormuz) förblir research/evidensspår, inte parallella huvudartiklar.

## Återkommande hyllningar
Varje utgåva ska ge plats åt Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; Vasil Ivanov Kunchev, 1837–1873). Levski-materialet ska hänvisa till https://vlevskimuseum-bg.org/en/documentary-heritage/ och https://www.nationallibrary.bg/levski/. Skilj arkivbelagda uppgifter från hyllning/tolkning; citera inte utan originalkontroll.

---

# Slutlig metadataavstämning – 16 december 2026

- PR #71 enligt GitHub vid denna avstämning: Open / Draft, `draft=true`, inte mergad, head `ea32484cb55f7f749d19b799de4ab80b98e377be`, 87 commits, 7 filer, mergeable=true. Artikelns daterade uppdatering och evidensnot finns i samma befintliga Draft-gren. Äldre ”Go” gäller inte denna head.
- PR #73 före denna masterplancommit: Open / Draft, `draft=true`, inte mergad, head `1bdd7ceae91c7d9bbb22d68a674bc63a1ee34ba4`, 163 commits, 28 filer, mergeable=true. Denna commit uppdaterar endast dokumentation på befintlig Draft-gren.
- Dagens huvudkontroll och desk-logg är skapade och återlästa. Inga PR-statusar ändrade. Ingen merge, rebase, deploy, databasändring, frontendändring eller publicering.

---

# Arbetskontroll – 16 december 2026, 02:23 EET

Denna kontroll är tillagd i PR #73:s befintliga Draft-gren. `main` har inte ändrats.

## Aktiv huvudartikel – spår 2
- PR [#71](https://github.com/selotisk-source/Folktribunalen/pull/71): Open / Draft; inte mergad. GitHub kontrollerat 16 december: head `ea32484cb55f7f749d19b799de4ab80b98e377be`, 87 commits, 7 ändrade filer, mergeable=false. PR-metadata bekräftar `draft=true`; inga review submissions framgår av senaste PR-kommentarflödet. Äldre versionsbundet ”Go” gäller endast commit `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93`, inte dagens head.
- Dagens artikeluppdatering och evidensnot är committade i artikelgrenen: artikeltextcommit `54fb061afb678de766d5854beefd03e4fb02204b`; evidensnot `editorial/evidence-notes/2026-12-16-eurohpc-abb-eu-lombardy.md`, commit `ea32484cb55f7f749d19b799de4ab80b98e377be`.
- Nytt underlag: EuroHPC officiellt Open; Lot 2 anbud 30 december 2026 kl. 17.00 Luxemburg, Lot 1 4 februari 2027 kl. 17.00 Luxemburg. Lot 2:s frågefrist passerade 9 december. Ingen tilldelning anges. ABB meddelade 15 december cirka USD 200m i europeisk komponenttillverkning; cirka USD 110m i Frosinone och cirka USD 90m över fabriker i Bulgarien, Tjeckien, Finland, Frankrike, Tyskland, Sverige och Schweiz. ABB:s 300/90 TWh-uppgift är en bolagslednings uppskattning återgiven av Reuters, inte ett oberoende myndighetsestimat. EU-datacenterkonsultationen stängde 14 december; inget antal svar/resultat har verifierats. Lombardiets slutliga lagtext/BURL/ikraftträdande är fortsatt öppet.
- PR #38 Synkronicitetsprotokollet förblir parkerad. Ingen parallell huvudartikel startas.

## GitHub – dokumentationsspår
- PR [#73](https://github.com/selotisk-source/Folktribunalen/pull/73): Open / Draft, inte mergad; head vid slutkontrollen `9511c5f46f545902c76b59c4ff25b29ce2074206`, 162 commits, 28 ändrade filer, mergeable=false.
- Masterplanens innehåll hämtades först från `main` före denna uppdatering. Main-versionens översta arbetskontroll är daterad 18 november och är inaktuell; denna statusuppdatering förs därför endast i PR #73:s Draft-gren.

## Render – direkt kontrollerat 16 december
- Workspace: My Workspace (`tea-dbjt81flk1mc73a82rg0`).
- Frontend `folktribunalen` (`srv-dblpumgm7kps73bv55e0`): not_suspended; auto-deploy från `main`; senaste Live-deploy `dep-dbt4qddg1s2s738p7bmg`, commit `a43f1579058824a36ccad6245d4616551505431e`, 16 november, meddelande ”Set Meta Ofcom as current lead story”. Tidigare AI-infrastrukturdeployment `dep-dbt4nouc6qcc73anq15g` är deaktiverad.
- Backend `folktribunalen-editorial` (`srv-dblq2r0n74is73cchqh0`): not_suspended; auto-deploy från `main`; senaste Live-deploy `dep-dblq3nafngtc73c0l87g`, commit `6a835783553565f239864a9da7160d9f79f692b2`, 4 november.
- Postgres `folktribunalen-db` (`dpg-dblq2fqfngtc73c0h9gg-a`): suspended; `suspenders=[billing]`; plan Free; `expiresAt=2026-12-04T21:18:55.067Z`; `ipAllowList=[]`. Billing i Render Dashboard måste åtgärdas av kontoägaren. Ingen resume, allowlist- eller databasändring gjordes.

## Publik route – faktiskt curl-test 16 december
- `https://folktribunalen.onrender.com/`: DNS-fel, curl exit 6, HTTP 000.
- `https://folktribunalen.onrender.com/#/artikel/europas-ai-infrastruktur`: DNS-fel, curl exit 6, HTTP 000.
- `https://folktribunalen-editorial.onrender.com/api/health`: DNS-fel, curl exit 6, HTTP 000.
- Alla tre gav `Could not resolve host`. Ingen HTTP-respons eller sidtext kunde hämtas; ingen LIVE-kontroll har genomförts.

## Historiska publiceringsavvikelser och spärr
- Frontendens senaste Live-commit visar ”Set Meta Ofcom as current lead story”; AI-infrastrukturdeploymenten är deaktiverad. Detta är historik, inte godkännande att återdeploya eller ändra frontend.
- PR #71 ska förbli Draft. Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering före separat chefredaktörsgodkännande av exakt aktuell commit/version.
- Efter sådant godkännande får endast exakt godkänd version gå via ansluten adminväg. Därefter krävs HTTP-status samt kontroll av rätt rubrik, ingress och fulltext innan huvudspår 3 kan aktiveras.

## Övriga huvudspår – oförändrad kö
1. Palantir och offentlig makt – tidigare publicerad; uppföljningar hanteras separat.
2. Europas AI-infrastruktur – enda aktiva huvudartikel, PR #71 Draft.
3. Synkronicitetsprotokollet – PR #38 parkerad.
4. Sofia – staden under staden – research, inklusive Serdica.
5. Strategiska råvaror – research/delcase.
6. NVIDIA och aktiepant – delutkast; pantsättningskedja saknas.
7. Libanons kristna historia – delutkast.
8. Kyrkorna som överlevde imperierna – research.
9. Fennoskandien – delcase/research.

Separata serier och projekt (Skaga kapell, Storsjö kapell/Cladonia, ODJURET UR DJUPET, Böckernas väg till Athos, Från skrift till storebror, Varna/Svarta havet och Hormuz) fortsätter som evidens- och researchspår, inte parallella huvudartiklar.

## Återkommande hyllningar
Varje utgåva ska ge plats åt Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; Vasil Ivanov Kunchev, 1837–1873). Levski-texten ska hänvisa till [National Museum Vasil Levski – Documentary Heritage](https://vlevskimuseum-bg.org/en/documentary-heritage/) och [Bulgariens nationalbibliotek – Levski's notebook](https://www.nationallibrary.bg/levski/). Arkivbelagda uppgifter ska skiljas från hyllning/tolkning; inga citat utan kontroll mot originaltext.

---

# Metadata-rättelse – PR #73, 15 december 2026

Efter föregående masterplancommit hämtades PR #73-metadata på nytt. GitHub visar PR #73 fortsatt Open / Draft, inte mergad, men `mergeable=false` (head före denna rättelse: `781791438eb96b9297a00063ebd67ebcdf5da210`). Orsaken är inte fastställd. Den tidigare uppgiften `mergeable=true` avsåg metadata före masterplanuppdateringen och ska inte användas som aktuell status. Ingen rebase, konfliktlösning eller merge har utförts.

---

# Aktuell arbetskontroll – 15 december 2026, 03:00 EET

Denna kontroll supersederar äldre statusuppgifter nedan där de skiljer sig. Alla ändringar i denna körning ligger i befintliga Draft-grenar. Ingen publiceringsåtgärd är auktoriserad.

## Aktiv huvudartikel och versionsspärr

- **Huvudspår 2 – Europas AI-infrastruktur:** [PR #71](https://github.com/selotisk-source/Folktribunalen/pull/71), Open / Draft, inte mergad.
- PR #71:s aktuella head efter dagens artikel- och evidensnotuppdatering: `354fa735978586b55feb251da24d7d29d0b544aa`; 85 commits, 6 ändrade filer, GitHub anger `mergeable=true`.
- Dagens artikeltextcommit: `3b0f8cb5c7eabccb51bb4a40d964807b1d3650dc`.
- Dagens evidensnot `editorial/evidence-notes/2026-12-15-eu-datacenter-consultation-eurohpc-lombardy.md`, commit/head: `354fa735978586b55feb251da24d7d29d0b544aa`.
- PR #71 är fortsatt Draft. Det versionsbundna ”Go” som finns dokumenterat gäller äldre commit `d7a9d7e907f6e3bccfb2a6e212402ca297d06b7a`; ingen godkännandehandling för dagens head har identifierats. Inga ändringar av PR-status.
- PR #38 – Synkronicitetsprotokollet – är fortsatt parkerad. Ingen parallell huvudartikel startas.

## Faktakontroll 15 december

- **EU:s datacenterkonsultation:** DG Energy:s konsultationsöversikt visar vid kontrollen ”Consultations (0)” och ”No results have been found” efter sista svarsdag 14 december 2026. Detta stöder att konsultationsperioden har passerat. Ingen uppgift om antal svar eller publicerad svarssammanställning har verifierats. Ett lagstiftningsförslag planeras till Q2 2027; inga minimistandarder är därmed redan gällande. Primärkällor: https://energy.ec.europa.eu/resources/consultations_en ; https://energy.ec.europa.eu/topics/energy-efficiency/energy-efficiency-targets-directive-and-rules/energy-efficiency-directive/energy-performance-data-centres_en
- **EuroHPC:** officiell utlysning fortfarande Open. Lot 2 anbud 30 december 2026 kl. 17.00 Europe/Luxembourg; frågor Lot 2 9 december, passerad. Lot 1 frågor 27 januari 2027; anbud 4 februari 2027 kl. 17.00 Europe/Luxembourg. Inget tilldelningsbeslut/vinnare anges. Äldre utkast/inlämningar måste återskapas via nya länkar. Primärkälla: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
- **Lombardiet:** ANCI Lombardia cirkulär 692/26 (3 december) uppger att ANCI då ännu inte hade fått texten till ändringarna som regionfullmäktige godkänt 30 november. Detta bevisar inte att text saknas i BURL. Slutlig lagtext, beräkningsbas, övergångsregler och ikraftträdande är fortsatt obekräftade. Källor: https://anci.lombardia.it/dettaglio-circolari/20261231032-legge-regionale-3-giugno-2026-n-11-sui-centri-dati-%E2%80%93-modifiche-approvate-dal-consiglio-regionale-iniziative-di-anci-lombardia/ ; https://www.ansa.it/lombardia/notizie/consiglio_lombardia/2026/11/30/in-consiglio-regionale-ok-a-modifiche-legge-lombardia-sui-data-center_da037291-0d80-4e7e-8202-1f10b29cbdab.html

## Render – direkt kontrollerat 15 december

Workspace My Workspace (`tea-dbjt81flk1mc73a82rg0`).
- Frontend `folktribunalen`, `srv-dblpumgm7kps73bv55e0`: `not_suspended`, auto-deploy från `main`. Senaste Live `dep-dbt4qddg1s2s738p7bmg`, commit `a43f1579058824a36ccad6245d4616551505431e`, 16 november; meddelande ”Set Meta Ofcom as current lead story”.
- Redaktionell backend `folktribunalen-editorial`, `srv-dblq2r0n74is73cchqh0`: `not_suspended`, auto-deploy från `main`. Senaste Live `dep-dblq3nafngtc73c0l87g`, commit `6a835783553565f239864a9da7160d9f79f692b2`, 4 november.
- Postgres `folktribunalen-db`, `dpg-dblq2fqfngtc73c0h9gg-a`: `suspended`, `suspenders=[billing]`, `ipAllowList=[]`, free-plan-utgång 4 december 2026 21:18:55 UTC. Read-only `SELECT 1` nekades av Render eftersom IP-allowlisten är tom. Render angav att MCP-klientens adresser måste tillåtas: `216.24.60.108/32`, `216.24.60.109/32`, `216.24.60.110/32`. Kontoägaren måste också hantera billing-suspenderingen i Dashboard. Ingen allowlist- eller databasändring gjordes.

## Publik route – direkt curl 15 december, cirka 02:57 EET

- `https://folktribunalen.onrender.com/`: DNS exit 6, HTTP 000.
- `https://folktribunalen.onrender.com/#/artikel/europas-ai-infrastruktur`: DNS exit 6, HTTP 000.
- `https://folktribunalen-editorial.onrender.com/api/health`: DNS exit 6, HTTP 000.
- Samtliga returnerade `Could not resolve host`; ingen HTTP-respons eller sidtext erhölls. Ingen LIVE-kontroll.

## Publiceringsspärr och portfölj

- PR #71 och #73 är Open / Draft. PR #73 vid kontroll före denna masterplancommit: head `0866bf93f0fc4200e9ac8f1e40574da518587035`, mergeable=true. Denna uppdatering ligger på samma Draft-gren.
- Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering har genomförts.
- Exakt blockerande steg: Render Postgres billing-suspenderad och extern anslutning nekas på grund av tom IP-allowlist; dessutom misslyckas DNS för de publika Render-domänerna. Adminvägen kan inte användas och ingen alternativ publiceringsväg får användas.
- Palantir/offentlig makt: tidigare publicerad enligt historisk dokumentation; senare route-kontroll ska särskiljas från den gamla HTTP 200-noteringen.
- Europas AI-infrastruktur: enda aktiva huvudartikel, PR #71 Draft.
- Synkronicitetsprotokollet: PR #38 parkerad.
- Sofia/Serdica: PR #90 research, inte aktiv huvudartikel.
- Strategiska råvaror: PR #83/#65 och delcase; sammanhängande huvudartikel återstår.
- NVIDIA/aktiepant: PR #14/#23/#47; faktisk pantsättningskedja saknas.
- Libanons kristna historia: PR #82/#22/#39; sammanhängande huvudartikel återstår.
- Kyrkorna som överlevde imperierna: research.
- Fennoskandien: delcase/research.
- ODJURET UR DJUPET: PR #78 Draft.
- Storsjö kapell/Cladonia: PR #4/#32 Draft; håll åtskilt från Storsjön vid Östersund/Frösön.
- Skaga kapell: PR #69/#85 Draft.
- Böckernas väg till Athos: PR #26/#76 Draft.
- Från skrift till storebror: PR #21/#41/#45/#54 Draft.

## Återkommande hyllningar i varje utgåva

Behåll Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; Vasil Ivanov Kunchev, 1837–1873). Levski-texten ska förankras i National Museum Vasil Levski – Documentary Heritage (https://vlevskimuseum-bg.org/en/documentary-heritage/) och Bulgariens nationalbiblioteks material om Levski's notebook (https://www.nationallibrary.bg/levski/). Skilj arkivbelagda uppgifter från hyllning/tolkning; citera inte Levski utan kontroll mot originaltext.

---

# Aktuell arbetskontroll – 14 december 2026, 08:55 EET

Denna kontroll kompletterar och supersederar statusuppgifterna i tidigare daterade block där de skiljer sig. Ändringar ligger endast i befintliga Draft-grenar.

## Aktiv huvudartikel och kö
- **Huvudspår 2 – Europas AI-infrastruktur:** PR [#71](https://github.com/selotisk-source/Folktribunalen/pull/71), Open / Draft, inte mergad. GitHub API head vid kontroll: `22932d94d1f45431b034bebc9dbd34649774ff8b`; mergeable=true. Review submissions: 0; inline review threads: 0.

- 14 december 2026: PR #71:s artikeltext kompletterades med uttrycklig artikeltyp och två felaktigt precisa påståenden om konsultationens stängningstid korrigerades. DG Energy-sammanfattningen anger sista svarsdag 14 december men inte klockslag/tidszon. Ny aktuell PR-head efter korrigering: `22932d94d1f45431b034bebc9dbd34649774ff8b`. Denna version är inte separat godkänd.
- Versionsbundet ”Go” finns dokumenterat endast för äldre commit `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93`. Dagens aktuella head saknar separat godkännande. Ingen statusändring, merge eller publicering.
- **Nästa huvudartikel:** PR #38 – Synkronicitetsprotokollet, fortsatt parkerad tills artikel 2 har separat versionsgodkännande, ansluten adminpublicering och faktisk LIVE-kontroll.
- **Nya separata researchleveranser:** PR #90 – Sofia/Serdica (13 december), Open / Draft; PR #84 – Hormuz, Open / Draft, kompletterad med källseparerad kontroll av IRGC:s påstående om fem tankfartyg kontra UKMTO 241-26.

## Dagens nyhets- och källkontroll
- **Hormuz:** UKMTO Warning 241-26 den 14 december kl. 00:05 UTC anger en tanker träffad av okänd projektil 11 NM nordost om Limah, Oman; brand ombord, inga rapporterade personskador vid notistillfället, miljöpåverkan okänd. Reuters 13 december återger IRGC:s separata påstående om fem minträffade tankfartyg och USA:s centralkommendos förnekande. Påståendet om fem fartyg är inte oberoende bekräftat i Reuters-artikeln och får inte räknas som fem bekräftade incidenter. Ny evidensnot i PR #84: `editorial/evidence-notes/2026-12-14-hormuz-iran-five-tankers-claim-vs-ukmto-241.md`, commit `f54f110b1d9b558be1f4205b3f1218412e180627`.
- **EuroHPC:** officiella sidan kontrollerad 14 december: Open; Lot 2 anbud 30 december 2026 kl. 17.00 Europe/Luxembourg; Lot 1 anbud 4 februari 2027 kl. 17.00. Lot 2:s frågefrist 9 december har passerat; Lot 1:s frågefrist 27 januari 2027. Ingen offentlig tilldelning/vinnare anges.
- **USA:s kongress:** AP rapporterade 14 december att avgående talman Mike Johnson överväger om han kan få större inflytande utanför kongressen; han har inte meddelat något slutligt avgångsbeslut. Demokraterna har vunnit kontroll över både representanthuset och senaten i den tillträdande 120:e kongressen, som svärs in 3 januari 2027. Detta är en uppdatering om ledarskap och maktförskjutning, inte ett formellt byte av kongressens kontroll före mandatperiodsskiftet.
- **EU:s datacenterkonsultation:** DG Energy anger sista dag 14 december 2026, men den öppnade sammanfattningssidan anger inte klockslag eller tidszon. Använd inte 23:59 CET utan att verifiera konsultationsregistrets tidsstämpel. Förslag planeras Q2 2027; konsultationen är inte gällande minimistandard.
- **Lombardiet:** slutlig antagen lagtext, BURL-publicering och ikraftträdande för PDL 219 har inte fastställts i den kontrollerade källkedjan. ANCI:s uppgift om att texten ännu inte mottagits 3 december bevisar inte att den saknas i officiell kungörelse.

## PR- och publiceringsspärr
- PR #71, #73, #84 och #90 är Open / Draft vid respektive metadatahämtning. PR #71 har inga review submissions eller inline review threads.
- Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller LIVE-publicering har utförts.
- Render Postgres är senast direkt kontrollerad som suspended av billing med tom IP-allowlist. Kontoägaren måste åtgärda billing i Render Dashboard.
- Publika tester 14 december 03:10 EET av startsida, artikelroute och backend /api/health gav DNS-fel, curl exit 6 och HTTP 000. Ingen LIVE-kontroll.
- Senaste Render- och DNS-kontrollerna är tidsstämplade ovan; de ska inte beskrivas som en ny kontroll vid 08:55.

## Portföljstatus
- Palantir/offentlig makt: tidigare publicerad enligt historisk dokumentation; NHS/NAO och Q3 är uppföljningsresearch.
- Europas AI-infrastruktur: enda aktiva huvudartikel, PR #71 Draft.
- Synkronicitetsprotokollet: PR #38 Draft, parkerad.
- Sofia – staden under staden: PR #77 researchpaket samt ny PR #90 Sofia/Serdica.
- Strategiska råvaror: PR #83 och #65 samt delcase; sammanhängande huvudartikel återstår.
- NVIDIA/aktier som lånesäkerhet: PR #14, #23 och #47; faktisk pantsättningskedja kräver ytterligare belägg.
- Libanons kristna historia: PR #82, #22 och #39; sammanhängande huvudartikel återstår.
- Kyrkorna som överlevde imperierna: Wiesbaden, Warszawa och Prag; komplett huvudartikel återstår.
- Fennoskandien: delcase/research; sammanhängande huvudartikel återstår.
- ODJURET UR DJUPET: PR #78 Draft; symbolisk parallell, ingen obelagd historisk påverkan.
- Storsjö kapell/Cladonia: PR #4 och #32 Draft; fastighetsgränser, fornlämningar och lokala rättigheter återstår. Håll åtskilt från Storsjön vid Östersund/Frösön.
- Skaga kapell: PR #69 och #85 Draft; åttadelat upplägg bevaras.
- Böckernas väg till Athos: PR #26 och #76 Draft.
- Från skrift till storebror: PR #21, #41, #45 och #54 Draft.

---

# Korrigering av versionsmetadata – 14 december 2026, 03:16 EET

- PR #71 efter dagens artikel- och evidensuppdateringar: Open / Draft, head `2eb43b3b7993cdfaca82b4c4b460480294b2879e`, 80 commits, 4 ändrade filer, mergeable=true. Artikeltextcommit `dc3cbe28222d10b2a6de233d4579200d5247356f`; evidensnotcommit och PR-head `2eb43b3b7993cdfaca82b4c4b460480294b2879e`.
- PR #73: Open / Draft, 25 ändrade filer, mergeable=false enligt metadata efter uppdateringen. Denna korrigeringscommit blir PR-grenens nya head; kontrollera PR-metadata för aktuellt SHA. Orsaken till mergeable=false är inte fastställd; ingen konfliktlösning eller rebase har gjorts.
- Båda PR:erna förblir Draft. Ingen review-status har ändrats och ingen merge/publicering/deploy har utförts.

---

# Aktuell arbetskontroll – 14 december 2026, 03:10 EET

**Denna kontroll supersederar tidigare statusrader nedan.** Dokumentations- och artikeländringar görs endast på befintliga Draft-grenar. Ingen ändring på `main`.

## Aktiv huvudartikel – Europas AI-infrastruktur

- PR [#71](https://github.com/selotisk-source/Folktribunalen/pull/71): Open / Draft, inte mergad; GitHub metadata kontrollerad 14 december.
- Head före dagens ändring: `c80bec30f3e7bd2f1aa0d8d0b7ad2514f6157763`. Efter dagens artikeluppdatering och evidensnot: kontrollera commit nedan och PR-head i GitHub.
- Dagens artikeländring: daterad faktakontroll 14 december om EuroHPC, EU:s datacenterkonsultation och Lombardiet; ny evidensnot `editorial/evidence-notes/2026-12-14-eurohpc-eu-datacenter-lombardy.md`.
- EuroHPC officiell utlysning Open: Lot 2 frågefrist 9 december passerad; Lot 2 anbud 30 december 2026 kl. 17.00 Europe/Luxembourg; Lot 1 frågor 27 januari 2027; Lot 1 anbud 4 februari 2027 kl. 17.00 Europe/Luxembourg. Ingen tilldelning/vinnare identifierad. Källa: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
- EU-kommissionens DG Energy anger konsultation om minimiprestandastandarder öppen till 14 december 2026; förslag planeras Q2 2027. Konsultationen är inte gällande standard. Sammanfattningssidan anger inte exakt klockslag/tidszon. Källa: https://energy.ec.europa.eu/topics/energy-efficiency/energy-efficiency-targets-directive-and-rules/energy-efficiency-directive/energy-performance-data-centres_en
- Lombardiet: ANSA rapporterade fullmäktigebeslut 30 november; ANCI Lombardias cirkulär 692/26 3 december sade att ANCI då ännu inte fått texten. Riktad sökning mot officiella regionala publiceringskanaler gav ingen identifierbar slutlig ändringslag/BURL-post som säkert kan kopplas till beslutet. Detta bevisar inte att publicering saknas. Lydelse, beräkningsbas, övergångsregler och ikraftträdande förblir öppna.
- Versionsbundet godkännande: endast commit `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93` har dokumenterat ”Go”. Nuvarande head är senare och saknar godkännande. Ingen artikelstatus ändras.

## GitHub

- PR #71 kontrollerad: Draft=true, Open, merged=false, mergeable=true före dagens skrivning; 78 commits/3 filer före dagens ändring. Kontrollera ny head efter dagens två commits.
- PR [#73](https://github.com/selotisk-source/Folktribunalen/pull/73): Open / Draft, inte mergad; head före denna uppdatering `c5b05ed168248e3c8d5e3a5bee0ba9efe7f3bba0`; mergeable=true enligt direkt metadata.
- Main-masterplanen lästes först och är fortfarande äldre (18 november). Denna uppdatering sker endast i PR #73:s Draft-gren.

## Render – direkt kontrollerat 14 december

Workspace My Workspace `tea-dbjt81flk1mc73a82rg0`.
- Frontend `folktribunalen`, service `srv-dblpumgm7kps73bv55e0`: not_suspended, auto-deploy från main. Senaste Live `dep-dbt4qddg1s2s738p7bmg`, commit `a43f1579058824a36ccad6245d4616551505431e`, 16 november, meddelande “Set Meta Ofcom as current lead story”. Tidigare AI-infrastrukturdeploy är deactivated.
- Backend `folktribunalen-editorial`, service `srv-dblq2r0n74is73cchqh0`: not_suspended, auto-deploy från main. Senaste Live `dep-dblq3nafngtc73c0l87g`, commit `6a835783553565f239864a9da7160d9f79f692b2`, 4 november.
- Postgres `folktribunalen-db`, id `dpg-dblq2fqfngtc73c0h9gg-a`: suspended, suspenders=[billing], Free-plan, ipAllowList=[], expiresAt `2026-12-04T21:18:55.067Z`. Kontoägaren måste åtgärda billing i Render Dashboard; vanlig resume kan inte häva billing-suspendering.

## Publik route – direkt curl 14 december 03:10 EET

- `https://folktribunalen.onrender.com/`: DNS-fel, curl exit 6, HTTP 000.
- `https://folktribunalen.onrender.com/#/artikel/europas-ai-infrastruktur`: DNS-fel, curl exit 6, HTTP 000.
- `https://folktribunalen-editorial.onrender.com/api/health`: DNS-fel, curl exit 6, HTTP 000.
- Ingen HTTP-respons eller sidtext. Ingen LIVE-kontroll. Render not_suspended betyder inte att DNS eller applikationsroute fungerar.

## Spärr och ordning

- Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering har utförts.
- Postgres billing-suspenderad och DNS-upplösning misslyckas; admin-/databasvägen är blockerad.
- PR #71 förblir Draft tills chefredaktören separat godkänner exakt aktuell head. Efter godkännande endast ansluten adminväg och faktisk kontroll av HTTP-status, korrekt rubrik, ingress och fulltext.
- PR #38 Synkronicitetsprotokollet förblir parkerad; ingen nästa huvudartikel före artikel 2:s LIVE-kontroll.

## Levande portfölj

- Palantir och offentlig makt: tidigare publicerad enligt historisk dokumentation; ingen ny route-kontroll denna körning.
- Europas AI-infrastruktur: enda aktiva huvudartikel, PR #71 Draft.
- Synkronicitetsprotokollet: PR #38 Draft, parkerad.
- Sofia – staden under staden: research.
- Strategiska råvaror: research/delcase.
- NVIDIA och aktiepant: delutkast; faktisk pantsättningskedja saknas.
- Libanons kristna historia: delutkast.
- Kyrkorna som överlevde imperierna: research.
- Fennoskandien: delcase/research.
- ODJURET UR DJUPET, Skaga kapell, Storsjö kapell/Cladonia, Böckernas väg till Athos och Från skrift till storebror: separata research-/serietrådar, inte aktiva huvudartiklar.

## Återkommande hyllning

Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; Vasil Ivanov Kunchev, 1837–1873). Levski-underlaget ska länka till https://vlevskimuseum-bg.org/en/documentary-heritage/ och https://www.nationallibrary.bg/levski/. Inga citat utan kontroll mot originaltext.

---

# Aktuell arbetskontroll – 13 december 2026, 08:40 EET

**Denna kontroll supersederar äldre statusögonblicksbilder.** Uppdateringen är endast dokumentation på PR #73:s befintliga Draft-gren. Ingen ändring på `main`.

## Aktiv huvudartikel – Europas AI-infrastruktur

- PR [#71](https://github.com/selotisk-source/Folktribunalen/pull/71): Open / Draft, inte mergad.
- Aktuell GitHub-head kontrollerad i denna körning: `c80bec30f3e7bd2f1aa0d8d0b7ad2514f6157763`; 78 commits, 3 ändrade filer; GitHub metadata anger mergeable=true.
- Äldre versionsbundet ”Go” gäller endast `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93`. Dagens head saknar separat godkännande. PR ska förbli Draft.
- Artikelns evidensnot `editorial/evidence-notes/2026-12-13-eurohpc-eu-datacenter-status.md` återlästes från exakt aktuell head.
- EuroHPC:s officiella utlysning är fortsatt Open. Lot 2:s frågefrist passerade 9 december; anbudsfrist 30 december 2026 kl. 17.00 Europe/Luxembourg. Lot 1:s frågefrist 27 januari 2027 och anbudsfrist 4 februari 2027 kl. 17.00 Europe/Luxembourg. Officiell källa: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
- Ingen vinnare/tilldelning identifierad i utlysningen. Att frågefristen passerat bevisar inte att ett konsortium lämnat anbud.
- EU-kommissionens datacenterkonsultation kontrollerades 13 december och är fortfarande Open; deadline 14 december 2026 kl. 23.59 CET. Förslag planeras Q2 2027. Detta är inte gällande minimikrav. Källor: https://energy.ec.europa.eu/resources/consultations_en och https://energy.ec.europa.eu/topics/energy-efficiency/energy-efficiency-targets-directive-and-rules/energy-efficiency-directive/energy-performance-data-centres_en
- Lombardiet: ANSA:s rapport 30 november beskriver antagna ändringar och bland annat ett 60-procentskrav; ANCI Lombardias cirkulär 692/26 den 3 december uppger att organisationen då ännu inte hade fått texten. Regionala myndighetens aktuella sida listar gällande L.R. 11/2026 och tidigare DGR-publiceringar, men den exakta ändringslagen, BURL-publiceringen och ikraftträdandet måste hämtas innan slutlig rättslig lydelse skrivs. Källor: https://www.ansa.it/lombardia/notizie/consiglio_lombardia/2026/11/30/in-consiglio-regionale-ok-a-modifiche-legge-lombardia-sui-data-center_da037291-0d80-4e7e-8202-1f10b29cbdab.html · https://anci.lombardia.it/dettaglio-circolari/20261231032-legge-regionale-3-giugno-2026-n-11-sui-centri-dati-%E2%80%93-modifiche-approvate-dal-consiglio-regionale-iniziative-di-anci-lombardia/anci.lombardia.it · https://www.regione.lombardia.it/ambiente-e-territorio/autorizzazione-ambientali/autorizzazione-integrata-ambientale-aia/procedimento-unico-centri-dati
- Öppna sakfrågor kvarstår: slutlig Lombardiet-lagtext/BURL/ikraftträdande; dokumentation om AI Gigafactory Northern faktiskt lämnat anbud; bildrättigheter; äldre kort-/slug-mismatch.

## GitHub och dokumentationsgren

- PR [#73](https://github.com/selotisk-source/Folktribunalen/pull/73): Open / Draft, inte mergad. Gren: `editorial/masterplan-status-2026-11-18-draft-gate`. Före denna skrivning var PR-head `6975c44dd3799aa11e53e4c69e6105884a6a782c`; masterplanfilens blob SHA var `33a369b46e4fb80445978b8ef9f713359d657b7e`.
- PR #71 och #73 förblir Draft. Ingen PR-status ändras.
- Masterplanen på default branch `main` är äldre (senast läst version 18 november). Denna Draft-uppdatering är inte en ändring på main och ska inte beskrivas som redan införd där.

## Render och publik route – direkt kontrollerat 13 december, 08:40 EET

- Workspace My Workspace: `tea-dbjt81flk1mc73a82rg0`.
- Frontend `folktribunalen` (`srv-dblpumgm7kps73bv55e0`): not_suspended, auto-deploy från main. Senaste registrerade deployment i tjänstens metadata är 16 november, commit `a43f1579058824a36ccad6245d4616551505431e`.
- Backend `folktribunalen-editorial` (`srv-dblq2r0n74is73cchqh0`): not_suspended, auto-deploy från main. Senaste registrerade deployment är 4 november, commit `6a835783553565f239864a9da7160d9f79f692b2`.
- Postgres `folktribunalen-db` (`dpg-dblq2fqfngtc73c0h9gg-a`): suspended; suspenders=[billing]; Free-plan; ipAllowList=[]; expiresAt 4 december 2026 21:18:55 UTC. Exakt blockerare är billing-suspendering. Kontoägaren måste åtgärda billing i Render Dashboard; vanlig service-resume häver inte denna spärr.
- Direkta curl-test i denna körning mot startsidan, AI-artikelns hash-route och backend `/api/health` gav alla DNS-fel `Could not resolve host`, curl exit 6 och HTTP 000. Ingen HTTP-respons eller sidtext erhölls. Ingen route är LIVE-kontrollerad.
- Render-tjänsternas not_suspended-status bevisar inte fungerande DNS eller applikationsroute.

## PR-spärr och ordning

- Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller LIVE-publicering har utförts.
- PR #71 ska förbli Draft tills chefredaktören separat godkänner exakt head `c80bec30f3e7bd2f1aa0d8d0b7ad2514f6157763`.
- Efter ett sådant beslut får endast den godkända versionen gå via redaktionens anslutna adminväg. Därefter krävs faktisk HTTP-status och kontroll av korrekt rubrik, ingress och fulltext.
- PR #38 Synkronicitetsprotokollet förblir parkerad. Ingen nästa huvudartikel startas före LIVE-kontroll av artikel 2.

## Levande portföljstatus

### Nio huvudspår
1. **Palantir och den offentliga makten:** tidigare publicerad artikel enligt historisk dokumentation; uppföljning om NHS/NAO och offentliga kontrakt är separat research.
2. **Vem bygger Europas AI-datacenter?:** aktiv huvudartikel, PR #71 Draft; komplett manus och dossier, versionsbundet godkännande saknas för aktuell head.
3. **Synkronicitetsprotokollet:** PR #38 Draft, parkerad tills artikel 2 är LIVE-kontrollerad.
4. **Sofia – staden under staden:** PR #77 researchpaket; sammanhängande artikel återstår.
5. **Europas strategiska råvaror:** PR #83 och #65 samt delcase; komplett huvudartikel återstår.
6. **NVIDIA – när aktier blir säkerhet för lån:** PR #14, #23 och #47; dokumenterad faktisk aktiepantsättning saknas. Skilj aktiepant från GPU-/datacenterfinansiering.
7. **Det stora och det lilla fängelset – Libanon:** PR #82, #22 och #39; sammanhängande huvudartikel återstår.
8. **Kyrkorna som överlevde imperierna:** Wiesbaden, Warszawa och Prag; komplett huvudartikel återstår.
9. **Fennoskandien – urberget, skogen och hästen:** delcase finns; sammanhängande huvudartikel återstår.

### Separata projekt och serier
- **ODJURET UR DJUPET:** PR #78 Draft; symbolisk parallell mellan Uppenbarelsebokens odjur och Storsjöodjuret, utan påstående om belagd historisk påverkan.
- **Storsjö kapell / Cladonia:** PR #4 och #32 Draft; fastighetsgränser, fornlämningar, gravar, bronsålderslämningar, depåfynd och lokala rättigheter återstår. Håll Storsjö kapell i Härjedalen åtskilt från Storsjön vid Östersund/Frösön.
- **Skaga kapell – åtta delar:** PR #69 och #85 Draft; komplett del 1 och originalarkivkontroll återstår.
- **Böckernas väg till Athos:** PR #26 och #76 Draft; arkiv- och katalogarbete återstår.
- **Från skrift till storebror:** PR #21, #41, #45 och #54 Draft; sammanhängande huvudartikel återstår.

### Nyhetsbevakning
Hormuz/sjöfart, USA:s kongress, Palantirs kvartalsrapport/NHS, Europas AI-infrastruktur och Gripen över Polen fortsätter som daterade, separata evidensspår. De får inte automatiskt tränga undan huvudartikelordningen eller blandas ihop med varandra.

## Återkommande hyllning i varje utgåva

Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; Vasil Ivanov Kunchev, 1837–1873). Levski-underlaget ska förankras i National Museum Vasil Levski – Documentary Heritage (https://vlevskimuseum-bg.org/en/documentary-heritage/) och Bulgariens nationalbiblioteks material om Levski's notebook (https://www.nationallibrary.bg/levski/). Inga citat tillskrivs utan kontroll mot originaltext.

---

# Aktuell arbetskontroll – 13 december 2026, 02:53 EET

## Aktiv huvudartikel: Europas AI-infrastruktur

- **PR #71:** Open / Draft, inte mergad. Aktuell head efter dagens artikel- och evidensuppdatering: `c80bec30f3e7bd2f1aa0d8d0b7ad2514f6157763`; 78 commits, 3 ändrade filer. GitHub anger `mergeable=true` i senaste metadatahämtningen. Ingen rebase eller synk mot main har gjorts.
- **Versionsbundet godkännande:** PR-tidslinjen har inga review submissions och inga inline review threads. Den dokumenterade äldre ”Go”-versionen är `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93`; den godkänner inte dagens head. PR #71 är fortsatt Draft.
- **Dagens artikeländring:** infogad daterad lägesnot 13 december om EuroHPC Lot 2:s passerade frågefrist, Lot 2-anbud 30 december kl. 17.00 Luxemburg, Lot 1-anbud 4 februari 2027 kl. 17.00 Luxemburg och EU-kommissionens datacenterkonsultation som stänger 14 december kl. 23.59 CET.
- **Evidensnot:** `editorial/evidence-notes/2026-12-13-eurohpc-eu-datacenter-status.md`, commit `c80bec30f3e7bd2f1aa0d8d0b7ad2514f6157763` i PR #71:s arbetsgren.
- **Öppna sakfrågor:** slutlig antagen Lombardiet-lagtext/BURL/ikraftträdande; dokumentation om AI Gigafactory Northern faktiskt lämnat in anbud; bildrättigheter; äldre kort-/slug-mismatch i frontend. Konsultationen om datacenterstandarder är ännu öppen vid kontrolltidpunkten och stänger 14 december.

## GitHub – dokumentationsgren

- **PR #73:** Open / Draft, inte mergad. Senaste head före denna korrigering: `87d8d186a8ef159541ec0e1adaea56c577501258`; GitHub anger `mergeable=false`. Dagens masterplanuppdatering görs endast på denna befintliga Draft-gren.
- PR #71 och PR #73 har båda `draft=true`. Inga PR-statusar ändras.

## Render – direkt kontrollerat 13 december

- Workspace: **My Workspace** (`tea-dbjt81flk1mc73a82rg0`).
- Statisk frontend `folktribunalen`, service `srv-dblpumgm7kps73bv55e0`: `not_suspended`, auto-deploy från `main`. Senaste Live-deploy `dep-dbt4qddg1s2s738p7bmg`, commit `a43f1579058824a36ccad6245d4616551505431e`, meddelande “Set Meta Ofcom as current lead story”. Tidigare AI-infrastrukturdeploy `dep-dbt4nouc6qcc73anq15g` är `deactivated`.
- Redaktionell backend `folktribunalen-editorial`, service `srv-dblq2r0n74is73cchqh0`: `not_suspended`, auto-deploy från `main`. Senaste Live-deploy `dep-dblq3nafngtc73c0l87g`, commit `6a835783553565f239864a9da7160d9f79f692b2`.
- Postgres `folktribunalen-db`, `dpg-dblq2fqfngtc73c0h9gg-a`: `suspended`, `suspenders=[billing]`, Free-plan, `ipAllowList=[]`, utgångstid registrerad 4 december 2026 21:18:55 UTC. Exakt blockerare: billing-suspendering. Databasen kan inte återupptas via vanlig service-resume; kontoägaren måste åtgärda billing i Render Dashboard.

## Publik route – faktiskt test 13 december

Direkta curl-test genomfördes mot:
- `https://folktribunalen.onrender.com/`
- `https://folktribunalen.onrender.com/#/artikel/europas-ai-infrastruktur`
- `https://folktribunalen-editorial.onrender.com/api/health`

Samtliga gav DNS-fel `Could not resolve host`, curl exit 6 och HTTP 000. Ingen HTTP-respons eller sidtext erhölls. Ingen route är LIVE-kontrollerad. Render-tjänsternas `not_suspended`-status bevisar inte fungerande DNS eller applikationsroute.

## Publiceringsspärr och ordning

- Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering har utförts.
- Efter artikeluppdateringen ska PR #71 förbli Draft tills chefredaktören separat godkänner exakt head `c80bec30f3e7bd2f1aa0d8d0b7ad2514f6157763`.
- När godkännande finns får endast den godkända versionen gå via redaktionens anslutna adminväg. Därefter krävs faktisk HTTP-status och kontroll av korrekt rubrik, ingress och fulltext.
- PR #38 Synkronicitetsprotokollet förblir parkerad. Ingen nästa huvudartikel startas före LIVE-kontroll av artikel 2.

## Övriga spår – oförändrad kö

Palantir/offentlig makt är tidigare publicerad; Synkronicitetsprotokollet parkerad; Sofia/staden under staden research; strategiska råvaror research/delcase; NVIDIA/aktiepant delutkast utan belagd pantsättningskedja; Libanons kristna historia delutkast; kyrkor som överlevde imperierna research; Fennoskandien delcase. Skaga, Cladonia/Storsjö kapell, ODJURET UR DJUPET, Böckernas väg till Athos, Från skrift till storebror, Cypern, Frölunda, Varna/Svarta havet och Hormuz fortsätter som separata research-/evidensspår. Inga parallella huvudartiklar aktiveras.

## Återkommande hyllning i varje utgåva

Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; Vasil Ivanov Kunchev, 1837–1873). Levski-materialet ska förankras i National Museum Vasil Levski – Documentary Heritage (https://vlevskimuseum-bg.org/en/documentary-heritage/) och Bulgariens nationalbiblioteks material om Levski's notebook (https://www.nationallibrary.bg/levski/). Arkivbelagda uppgifter skiljs från hyllning och tolkning; inga citat tillskrivs utan kontroll mot originaltext.

---

# Senaste arbetskontroll – 12 december 2026, 08:22 EET

**Denna kontroll supersederar äldre statusögonblicksbilder.** Alla ändringar görs endast på PR #73:s Draft-gren. Ingen ändring på `main`.

## Aktiv huvudartikel – Europas AI-infrastruktur
- PR [#71](https://github.com/selotisk-source/Folktribunalen/pull/71): Open / Draft, ej mergad.
- Aktuell head kontrollerad via GitHub API: `1713a8f8d7d3096c026566e41f28c6d13ab7b551`; 76 commits, 2 ändrade filer.
- Review submissions: 0. PR är Draft. Den aktuella headen saknar separat chefredaktörsgodkännande.
- Dagens artikelversion innehåller ANCI Lombardia cirkulär 692/26 från 3 december som kompletterande evidens; detta är en dokumenterad uppgift från kommunorganisationen, inte bevis för att lagtext saknas i officiell kungörelse.
- PR #38 Synkronicitetsprotokollet är fortsatt nästa huvudartikel och parkerad.

## Dagens evidensuppdatering
- Ny not: `editorial/evidence-notes/2026-12-12-hormuz-palantir-lombardy-update.md`.
- Ny desk-logg: `editorial/desk-logs/2026-12-12-daily-desk.md`.
- Hormuz: UKMTO:s veckosammanställning till 11 december redovisar 197 regionala händelser, 162 fartygsskaderapporter och 14 near misses för perioden 28 februari–9 december; IMO:s separata lista anger 157 bekräftade incidenter och 27 dödsfall per 11 december. Olika definitioner/geografier; måtten får inte adderas.
- En försenad UKMTO-rapport publicerad 12 december gäller en projektilträff mot tanker på utgående passage 11 december, cirka 15 NM nordost om Khasab. Besättningen säker, ingen miljöpåverkan rapporterad; fartygsnamn och ansvarig aktör ej offentliggjorda i tillgänglig rapportering.
- Palantir/NHS: The Guardian 11 december rapporterar £570m för NHS Federated Data Platform, jämfört med ursprunglig uppskattning £163m. NAO-originalrapport och NHS business case krävs innan slutlig granskning; £245m/£241m är förväntade nyttor/kostnader, inte bevisad kausal besparing.
- Lombardiet: ANCI Lombardia cirkulär 692/26 bekräftar fullmäktigebeslut 30 november men uppger att organisationen 3 december ännu inte fått ändringstexten och därför avstår från juridisk bedömning. Detta bevisar inte frånvaro av BURL-publicering.
- EuroHPC: Lot 2 frågefrist passerad 9 december; anbudsfrist 30 december 2026 kl. 17.00. Lot 1 anbudsfrist 4 februari 2027 kl. 17.00.
- EU:s datacenterstandardkonsultation stänger 14 december 2026 kl. 23.59 CET; förslag planeras Q2 2027. Detta är inte gällande minimikrav.
- Gripen/Polen: Försvarsmaktens 20 november-rapport om en nattlig insats efter oidentifierade objekt hålls åtskild från regeringens tidigare planbesked.

## PR- och publiceringsspärr
- Öppna PR-listan hämtad 12 december: samtliga granskade öppna PR:er, inklusive #71, #73 och #89, är Draft.
- Ingen review submission på PR #71 eller #73.
- Render-läget enligt dokumenterad kontroll i denna gren: frontend/backend ej suspenderade; Postgres billing-suspenderad, tom IP-allowlist. Billingåterställning av kontoägaren krävs.
- Publika tester 12 december gav DNS-fel `Could not resolve host`, curl exit 6 / HTTP 000 för startsida, AI-route och backend health.
- Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller LIVE-publicering.

## Huvudspår och sidoprojekt
Huvudspår 1 Palantir: tidigare publicerad artikel; nytt NHS/NAO-spår i research.  
2 Europas AI-infrastruktur: aktiv PR #71 Draft.  
3 Synkronicitetsprotokollet: PR #38 Draft, parkerad.  
4 Sofia – staden under staden: PR #77 researchpaket.  
5 Strategiska råvaror: PR #83/#65 och delcase; huvudartikel återstår.  
6 NVIDIA/aktier som säkerhet: PR #14/#23/#47; faktisk aktiepantsättning kräver belägg.  
7 Libanons kristna historia: PR #82/#22/#39; sammanhängande huvudartikel återstår.  
8 Kyrkorna som överlevde imperierna: Wiesbaden, Warszawa, Prag; komplett artikel återstår.  
9 Fennoskandien: flera delcase; sammanhängande huvudartikel återstår.

Separata projekt: ODJURET UR DJUPET PR #78; Storsjö kapell/Cladonia PR #4/#32; Skaga kapell PR #69/#85; Böckernas väg till Athos PR #26/#76; Från skrift till storebror PR #21/#41/#45/#54. Storsjö kapell i Härjedalen hålls åtskilt från Storsjön vid Östersund/Frösön. Samtliga kvar i Draft/research.

Återkommande hyllning: Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski. Levski-underlaget ska grundas på National Museum Vasil Levski – Documentary Heritage och Bulgariens nationalbibliotek; inga citat utan originalkontroll.

## Nästa arbetsordning
1. Fortsätt PR #71 som enda aktiva huvudartikel.
2. Slutför faktakontroll och bildrättigheter; följ EU-konsultationens stängning 14 december.
3. Invänta separat godkännande av exakt PR #71-head.
4. Kontoägaren återställer Render billing; testa därefter Postgres, admin och DNS/HTTP.
5. Efter godkännande: endast ansluten adminväg och faktisk kontroll av HTTP-status, rubrik, ingress och fulltext.
6. Starta PR #38 först efter lyckad LIVE-kontroll.

---

# Senaste arbetskontroll – 12 december 2026, 03:09 EET

**Denna kontroll supersederar äldre statusögonblicksbilder.** Alla dokumentationsändringar nedan görs endast på PR #73:s Draft-gren. PR #71:s artikeländring görs endast på dess befintliga Draft-gren. Ingen ändring på `main`.

## Aktiv huvudartikel – Europas AI-infrastruktur
- PR [#71](https://github.com/selotisk-source/Folktribunalen/pull/71): **Open / Draft**, ej mergad.
- Aktuell head efter dagens artikelkomplettering: `1713a8f8d7d3096c026566e41f28c6d13ab7b551`; 76 commits, 2 ändrade filer. GitHub anger vid den senaste metadatahämtningen `mergeable=true`.
- Review submissions: 0. Inline review threads: 0. PR är korrekt Draft.
- Endast äldre versioner har dokumenterade godkännanden; den aktuella headen saknar separat versionsbundet chefredaktörsgodkännande. Den får inte mergas, cherry-pickas, deployas eller publiceras.
- Artikelmanuset hämtades från exakt aktuell head. Dagens redaktionella ändring lägger till ANCI Lombardias cirkulär 692/26 från 3 december som kompletterande evidens i PDL 219-avsnittet. Det skiljer uttryckligen ANCI:s uppgift om att organisationen ännu inte fått texten från ett påstående om att BURL-publicering saknas.
- Artikelns struktur är komplett: rubrik, ingress, fulltext, primärkällor, oberoende källor, bildförslag, faktakontroll, öppna frågor och Draft-status.

## Faktakontroll 12 december
**EuroHPC:** Officiell utlysning fortfarande Open. Lot 2:s frågefrist 9 december har passerat. Lot 2:s anbudsfrist är 30 december 2026 kl. 17.00, Luxemburg. Lot 1:s anbudsfrist är 4 februari 2027 kl. 17.00, Luxemburg. Ingen vinnare/tilldelning anges. Ingen ny officiell Q&A-publicering efter Lot 2-fristen identifierades i den begränsade sökningen; portalens dokumentflöde behöver fortsatt kontrolleras. Källor: EuroHPC och Tender Specifications v3, Ares(2026)10962059; Agence Europe 27 november som oberoende komplettering.
**EU:s datacenterstandarder:** Kommissionens konsultationsregister visar fortfarande Open, sista dag 14 december 2026 kl. 23.59 CET. Förslag planerat Q2 2027. Detta är inte gällande minimikrav.
**Lombardiet:** ANSA och Reuters rapporterar godkända ändringar 30 november men använder olika sammanfattningar av 60-procentskravet. ANCI Lombardia uppgav 3 december att organisationen ännu inte fått den godkända texten. Det bevisar inte att BURL-publicering saknas. Exakt lydelse, övergångsregler, BURL-publicering och ikraftträdande är fortsatt öppna frågor.

## Render – kontrollerat 12 december
Arbetsyta: My Workspace (`tea-dbjt81flk1mc73a82rg0`).
- Frontend `folktribunalen`, service `srv-dblpumgm7kps73bv55e0`: `not_suspended`, auto-deploy från `main`. Senaste Live deployment `dep-dbt4qddg1s2s738p7bmg`, commit `a43f1579058824a36ccad6245d4616551505431e`, 16 november, meddelande ”Set Meta Ofcom as current lead story”. Tidigare AI-infrastrukturdeployment `dep-dbt4nouc6qcc73anq15g` är deaktiverad.
- Redaktionell backend `folktribunalen-editorial`, service `srv-dblq2r0n74is73cchqh0`: `not_suspended`, auto-deploy från `main`. Senaste Live deployment `dep-dblq3nafngtc73c0l87g`, commit `6a835783553565f239864a9da7160d9f79f692b2`, 4 november.
- Postgres `folktribunalen-db`, `dpg-dblq2fqfngtc73c0h9gg-a`: **suspended av billing**, Free-planens `expiresAt=2026-12-04T21:18:55.067Z`, `ipAllowList=[]`. Billingåterställning i Render Dashboard av kontoägaren krävs. Ingen resume eller DB-ändring har gjorts.

## Publik route – faktiskt test 12 december
Direkta curl-test mot:
1. `https://folktribunalen.onrender.com/`
2. `https://folktribunalen.onrender.com/#/artikel/europas-ai-infrastruktur`
3. `https://folktribunalen-editorial.onrender.com/api/health`

Alla tre gav DNS-fel `Could not resolve host`, curl exit 6 och HTTP 000. Ingen sidtext kunde hämtas. Ingen LIVE-kontroll har genomförts.

## PR #73 och dokumentation
- PR [#73](https://github.com/selotisk-source/Folktribunalen/pull/73): Open / Draft, ej mergad; GitHub anger vid den senaste metadatahämtningen `mergeable=false`. Head före denna rättelse: `b6b9f05192180e973c6660ed81ff7104ecf7cc42`. Orsaken är inte fastställd; ingen rebase eller konfliktlösning har gjorts.
- Ny evidensnot: `editorial/evidence-notes/2026-12-12-eurohpc-eu-standards-lombardy.md`.
- Masterplan uppdateras endast i PR #73:s dokumentationsgren. Ingen ändring på `main`.

## Spärr och fortsatt ordning
- PR #71 är enda aktiva huvudartikel.
- PR #38 Synkronicitetsprotokollet förblir parkerad.
- Kontoägaren behöver återställa Render billing; därefter krävs verifierad Postgres-åtkomst och fungerande ansluten adminväg.
- Efter separat godkännande av exakt aktuell PR #71-commit får endast den godkända versionen gå via ansluten adminväg. Kontrollera HTTP-status, korrekt rubrik, ingress och fulltext innan någon nästa huvudartikel startas.
- Inga merge-, cherry-pick-, deploy-, databas-, frontend- eller publiceringsåtgärder har utförts.

**Återkommande hyllningar:** Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski kvarstår som krav i varje utgåva. Levski-underlaget ska länka till National Museum Vasil Levski – Documentary Heritage och Bulgariens nationalbibliotek; inga citat utan kontroll mot originaltext.

---

# Rättelse – PR #73:s mergebarhet, 11 december 2026

Efter evidensnotens commit hämtades PR #73:s metadata på nytt. GitHub visar nu **Open / Draft, mergeable=false** och head `d697a3bc5784e0a1c5233aa146bdff519387d9df`. Detta supersederar meningen i arbetskontrollen 02:37 som angav mergeable=true. Orsaken till mergeable=false är inte fastställd. Ingen rebase, konfliktlösning eller merge har gjorts.

---

# Senaste arbetskontroll – 11 december 2026, 02:37 EET

**Denna kontroll är ny och supersederar äldre statusögonblicksbilder.** Ändringarna nedan görs endast på PR #73:s Draft-gren. Ingen artikelkod, main-branch eller publiceringsväg har ändrats.

## Aktiv huvudartikel – Europas AI-infrastruktur

- PR [#71](https://github.com/selotisk-source/Folktribunalen/pull/71): Open / Draft, ej mergad.
- Aktuell head bekräftad via GitHub: `cf40048e1d2b42220d6ab8c379545f5c06efbb4b`; 73 commits, 2 ändrade filer, GitHub anger mergeable=true.
- PR-tidslinjen innehåller ett uttryckligt ”Go” den 9 december, men det gäller **exakt äldre head `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93`**. Det är inte ett godkännande av nuvarande `cf40048...`. Inget LIVE-publiceringsbeslut för aktuell head har dokumenterats.
- Review submissions och inline review threads: 0. PR är korrekt Draft; ingen statusrättelse behövdes.
- Artikeltexten hämtades från den angivna headen. Komplett struktur finns: rubrik, ingress, fulltext, primärkällor, oberoende rapportering, bildförslag, faktastatus, öppna frågor och Draft-status.
- Ingen artikeltextändring gjordes i denna körning. De nya deadlinekontrollerna nedan är redan korrekt representerade i utkastet.

## Faktakontroll 11 december

**EuroHPC AI Gigafactories:** Den officiella utlysningssidan visar fortfarande status Open. Lot 2:s frågefrist 9 december har passerat; den är inte anbudsfristen. Lot 2:s anbudsfrist är 30 december 2026 kl. 17.00, Europe/Luxembourg. Lot 1:s anbudsfrist är 4 februari 2027 kl. 17.00, Europe/Luxembourg. Ingen tilldelning eller vinnare anges på den officiella sidan. Alla tidigare draft- och inlämnade anbud skulle återskapas via de nya länkarna. Primärkälla: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en . Tender Specifications v3, s. 64–65: https://ec.europa.eu/info/funding-tenders/opportunities/portal/screen/opportunities/tender-details/docs/bc712395-692d-41ab-aa25-8e254ae86eb2-CN/CfT%20AIGF%20-%20Tender%20Specifications%20v3_V2.pdf . Oberoende upphandlingsrapportering: Agence Europe, 27 november 2026: https://agenceurope.eu/en/bulletin/article/13991/24/ai-gigafactories-eurohpc-postpones-tender-submission-deadline-to-30-december .

**EU:s datacenterstandarder:** Europeiska kommissionens konsultationsregister visar fortfarande konsultationen ”Data centres in Europe – minimum performance standards” som Open. Sista dag är 14 december 2026 kl. 23.59 CET. Kommissionens sida anger att lagstiftningsförslag planeras till andra kvartalet 2027. Detta är en pågående konsultation och förberedelse, inte ett redan gällande nytt minimikrav. Källor: https://energy.ec.europa.eu/resources/consultations_en och https://energy.ec.europa.eu/topics/energy-efficiency/energy-efficiency-targets-directive-and-rules/energy-efficiency-directive/energy-performance-data-centres_en .

**Lombardiet:** Den slutliga ändringstexten och BURL-publiceringen som krävs för att fastställa exakt lydelse, övergångsregler och ikraftträdande har inte identifierats. Juridisk slutsats om den slutliga procentsatsen eller omfattningen ska fortsatt hållas öppen.

## Render – kontrollerat 11 december

Render-arbetsytan My Workspace (ID `tea-dbjt81flk1mc73a82rg0`) användes för läsning.

- Statisk frontend `folktribunalen`, service `srv-dblpumgm7kps73bv55e0`: ej suspenderad; auto-deploy från `main`. Senaste Live deployment `dep-dbt4qddg1s2s738p7bmg`, commit `a43f1579058824a36ccad6245d4616551505431e`, 16 november 2026, meddelande ”Set Meta Ofcom as current lead story”.
- Redaktionell backend `folktribunalen-editorial`, service `srv-dblq2r0n74is73cchqh0`: ej suspenderad; auto-deploy från `main`. Senaste Live deployment `dep-dblq3nafngtc73c0l87g`, commit `6a835783553565f239864a9da7160d9f79f692b2`, 4 november 2026.
- Postgres `folktribunalen-db`, ID `dpg-dblq2fqfngtc73c0h9gg-a`: **suspended**, suspender `billing`; Free-plan-databasen löpte ut 4 december 2026 21:18:55 UTC; `ipAllowList=[]`. Billing måste återställas av kontoägaren i Render Dashboard. Ingen resume- eller DB-write-åtgärd gjordes.

## Publik route – faktiskt test 11 december

Direkt curl mot startsidan, AI-artikelns hash-route och backend `/api/health` gav samtliga DNS-fel: `Could not resolve host`, curl exit 6, HTTP 000. Ingen HTML, rubrik, ingress eller fulltext kunde hämtas. Ingen LIVE-kontroll har genomförts.

## Spärr och fortsatt ordning

- PR #71 och #73 förblir Open / Draft.
- PR #73:s mergeability kontrollerades på nytt: Open / Draft, mergeable=true vid denna kontroll. Tidigare notering om false är supersederad.
- Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering har genomförts.
- Exakt blockerande steg: kontoägaren behöver återställa Render billing så att Postgres kan starta; därefter behöver DB-anslutning/allowlist och adminens artikelimport + commitbindning testas end-to-end. DNS måste samtidigt fungera innan publik HTTP-verifiering kan göras.
- PR #38 Synkronicitetsprotokollet förblir parkerad. Ingen nästa huvudartikel startas före separat godkännande av exakt aktuell PR #71-head, publicering via ansluten adminväg och faktisk LIVE-kontroll av HTTP-status, korrekt rubrik, ingress och fulltext.
- Övriga huvudspår, sidospår och återkommande hyllningar behåller den levande statuslistan nedan. Levski-underlaget ska fortsatt länkas till museets Documentary Heritage och nationalbibliotekets anteckningsbok; arkivfakta skiljs från hyllning och tolkning, utan okontrollerade citat.

---

## Tillägg – PR #73:s mergebarhet efter dokumentationscommit, 10 december 2026, 03:16 EET

Efter de två dokumentationscommitsen uppdaterade GitHub PR #73:s metadata till **Open / Draft, mergeable=false**. Detta supersederar värdet mergeable=true som noterades före de senaste commitsen. Ingen merge eller konfliktlösning har gjorts; orsaken är inte fastställd i denna kontroll. PR #73:s aktuella head efter dokumentationsarbetet är `c4f42de3ce00021ec7bcec0dee7858da8561de84`. PR #71 förblir Open / Draft på `cf40048e1d2b42220d6ab8c379545f5c06efbb4b`.

# Senaste arbetskontroll – 10 december 2026, 03:14 EET

**Denna kontroll supersederar tidigare statusrader.** Uppdateringen görs endast på PR #73:s Draft-gren. Ingen artikelkod eller publiceringsväg har ändrats.

## Aktiv huvudartikel – Europas AI-infrastruktur

- PR [#71](https://github.com/selotisk-source/Folktribunalen/pull/71): **Open / Draft**, ej mergad, ej godkänd för aktuell version.
- Aktuell head bekräftad via GitHub: `cf40048e1d2b42220d6ab8c379545f5c06efbb4b`; 73 commits, 2 ändrade filer, mergeable=true.
- PR-beskrivningen och versionshistoriken anger att godkännanden av äldre commits (bland annat `d7a9d7e907f6e3bccfb2a6e212402ca297d06b7a`) inte gäller denna head. PR-kommentarerna innehåller inget uttryckligt godkännande av exakt `cf40048...`.
- Inga review submissions eller inline review comments finns i den hämtade PR-tidslinjen. PR är Draft; ingen statusrättelse behövdes.
- Artikelmanuset hämtades från exakt head och har komplett rubrik, ingress, huvudtext, primärkällor, oberoende källor, bildförslag, faktakontroll, öppna frågor och Draft-status.
- Ingen saktextändring gjordes i artikeln denna körning: dagens EuroHPC-kontroll bekräftar att Lot 2:s frågefrist har passerat, men den fristen var redan korrekt återgiven i texten. Uppdateringen dokumenteras i evidensnot.

## Dagens faktakontroll

**EuroHPC AI Gigafactories:** Den officiella utlysningssidan visar fortfarande status Open. Lot 2:s sista dag för frågor var **9 december 2026** och har nu passerat. Det är inte anbudsfristen. Lot 2:s anbudsfrist är **30 december 2026 kl. 17.00, Europe/Luxembourg**. Lot 1:s anbudsfrist är **4 februari 2027 kl. 17.00, Europe/Luxembourg**. Ingen vinnare eller tilldelning anges på den officiella sidan. [EuroHPC JU](https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en) · [Tender Specifications v3, s. 65](https://ec.europa.eu/info/funding-tenders/opportunities/portal/screen/opportunities/tender-details/docs/bc712395-692d-41ab-aa25-8e254ae86eb2-CN/CfT%20AIGF%20-%20Tender%20Specifications%20v3_V2.pdf#page=65). Oberoende upphandlingsrapportering: [Agence Europe, 27 november 2026](https://agenceurope.eu/en/bulletin/article/13991/24/ai-gigafactories-eurohpc-postpones-tender-submission-deadline-to-30-december). `<Cite>`-underlag i körlogg: EuroHPC official and Tender Specifications v3; no award notice identified.

**Lombardiet:** Dagens sökning återfann fortfarande endast regionens översikt över L.R. 11/2026 och tidigare genomförandebeslut, inte den slutliga texten för ändringarna som rapporterades 30 november. Exakt lydelse, BURL-publicering och ikraftträdande för ändringen är därför fortsatt **obekräftade**. [Regione Lombardia – Procedimento Unico Centri Dati](https://www.regione.lombardia.it/ambiente-e-territorio/autorizzazione-ambientali/autorizzazione-integrata-ambientale-aia/procedimento-unico-centri-dati).

**EU:s datacenterstandarder:** tidigare dokumenterad konsultationsfrist 14 december 2026 behöver följas; ingen ny rättsakt eller antaget bindande minimikrav har fastställts i denna kontroll.

## Publik route och infrastruktur

Direkt curl-test 10 december 2026 kl. 03:14 EET mot:
- `https://folktribunalen.onrender.com/`
- `https://folktribunalen.onrender.com/#/artikel/europas-ai-infrastruktur`
- `https://folktribunalen-editorial.onrender.com/api/health`

Samtliga misslyckades med DNS-fel `Could not resolve host`, curl exit 6 och HTTP 000. Ingen sidtext eller LIVE-status kunde kontrolleras.

Render-resursernas status hämtades inte på nytt i denna körning eftersom tillgänglig arbetsyta inte hade en bekräftad workspaceId att använda. Senaste dokumenterade uppgifter om frontend, backend och billing-suspenderad Postgres är därför historiska, inte en ny Render-kontroll. Inget databasförsök eller någon ändring gjordes.

## Dokumentations- och publiceringsspärr

- PR #73 är Open / Draft, ej mergad; aktuell head före denna uppdatering: `bbb213c79538bc2e0bb2bfcedffc98087033992e`; GitHub anger mergeable=true.
- PR #71 och #73 förblir Draft.
- Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering har genomförts.
- PR #38 Synkronicitetsprotokollet förblir parkerad. Nästa huvudartikel får inte starta förrän exakt godkänd version av #71 har gått via den anslutna adminvägen och publik route har kontrollerats med korrekt HTTP-status, rubrik, ingress och fulltext.

## Övriga spår

Befintlig portföljordning och statuslista gäller oförändrad. Parallell aktivitet begränsas till källinsamling och evidensnoteringar; ingen ny huvudartikel har startats. Återkommande hyllningar i varje utgåva kvarstår: Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski. Levski-underlaget ska fortsatt knytas till museets Documentary Heritage och nationalbibliotekets digitala anteckningsbok; arkivfakta skiljs från hyllning och tolkning, och inga citat tillskrivs utan originalkontroll.

---

# Senaste arbetskontroll – 9 december 2026, 08:56 EET

**Denna notering supersederar äldre statusögonblicksbilder längre ned i dokumentet.** Masterplanen uppdateras i PR #73:s Draft-gren, inte på `main`.

## Aktiv huvudartikel och godkännandekö

- **Huvudspår 2 – Europas AI-infrastruktur:** PR [#71](https://github.com/selotisk-source/Folktribunalen/pull/71) är Open / Draft. Aktuell head: `cf40048e1d2b42220d6ab8c379545f5c06efbb4b`. Artikeltexten är ett komplett redaktionellt utkast med ingress, fulltext, primärkällor, oberoende rapportering, bildförslag, faktakontroll och öppna frågor.
- GitHub-kontroll 9 december: **0 review submissions och 0 inline review comments** på PR #71. Den aktuella headen saknar separat uttryckligt chefredaktörsgodkännande. Äldre godkännande gäller inte automatiskt denna materiellt uppdaterade version.
- PR #71 förblir Draft. Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller LIVE-publicering.
- **Huvudspår 3 – Synkronicitetsprotokollet:** PR #38 är fortsatt parkerad. Starta inte nästa huvudartikel förrän #71 har ett separat artikelbundet godkännande, har gått via redaktionens anslutna adminväg och den publika sidan har kontrollerats med faktisk HTTP-status, korrekt rubrik, ingress och fulltext.
- PR #73 (denna masterplandokumentation) är Open / Draft. PR #88 är Open / Draft och innehåller en separat desk-/researchleverans, inte en ny huvudartikel.
- Övriga öppna PR:er kontrollerades i GitHub-listan och visas som Draft. Ingen PR behövde återställas från Ready for review i denna kontroll.

## Dagens faktakontroll – EuroHPC

EuroHPC JU:s officiella utlysningssida för EUROHPC-2026-CEI-AIGF-01 visar status **Open**. Sista dag för frågor om förtydliganden för Lot 2 är **9 december 2026**. Anbudsfristen för Lot 2 är **30 december 2026 kl. 17.00, Europe/Luxembourg**. Lot 1:s anbudsfrist är **4 februari 2027 kl. 17.00, Europe/Luxembourg**. Den officiella sidan anger att Lot 2-datumet uppdaterades 25 november.
- Primärkälla: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
- Tender Specifications v3, 24 november 2026: https://ec.europa.eu/info/funding-tenders/opportunities/portal/screen/opportunities/tender-details/docs/bc712395-692d-41ab-aa25-8e254ae86eb2-CN/CfT%20AIGF%20-%20Tender%20Specifications%20v3_V2.pdf
- Oberoende rapportering: Agence Europe, 27 november 2026: https://agenceurope.eu/en/bulletin/article/13991/24/ai-gigafactories-eurohpc-postpones-tender-submission-deadline-to-30-december
- **Tolkning:** 9 december är frågefrist, inte anbudsfrist. Den säger inget om huruvida ett konsortium lämnat in anbud eller fått tilldelning. Ingen vinnare identifieras på den officiella utlysningssidan vid dagens kontroll.
- Evidensnot: `editorial/evidence-notes/2026-12-09-eurohpc-lot2-clarification-deadline.md`.

## Daglig desk och separata researchspår

PR #88:s researchpaket 9 december gäller Frölunda ortnamnshistoria och en separat kompletterande Hormuz-not. Det är en desk-leverans, inte en ny huvudartikel. PR #88 är Draft och ska förbli Draft.
- Frölunda: OGB III (1932), s. 27 och 32, kompletterar formserien; 1496-belägget och OGB:s uttryckliga reservation om 1313-formen måste återges med källkritisk precision. Isofs nuvarande tolkning ska redovisas separat från äldre forskningshistorik.
- Hormuz: UKMTO 236-26 och 237-26 (7 december) samt IMO-register per 8 december dokumenteras i en separat evidensnot. UKMTO 238 gäller Jemen och får inte blandas in i Hormuz. Saknade fartygsidentiteter och ej fastställd ansvarig aktör ska förbli öppna frågor.
- Portföljrotationen efter Cypernleveransen 7 december är Frölunda; nästa sidospår enligt deskplanen är Varna/Svarta havet. Detta ändrar inte huvudartikelordningen.

## Teknik och publiceringsblockerare

- Senaste dokumenterade tekniska kontroll: Postgres `folktribunalen-db` billing-suspenderad, tom IP-allowlist. Kontots ägare behöver återställa billing/plan i Render Dashboard; vanlig resume-åtgärd löser inte billing-suspendering.
- Senaste dokumenterade publika kontroll gav DNS-fel / curl exit 6 / HTTP 000 för startsida, AI-route och backend health (8 december). Ingen ny publik HTTP-kontroll har gjorts i denna körning.
- Backend/adminens end-to-end-inloggning och artikelstatusflöde är inte visade fungera. Databasbaserad godkännandekö kan inte användas förrän billing/anslutning återställts och testats.
- Kort-/slug-mismatch för AI-artikeln är fortfarande en dokumenterad äldre avvikelse: fel Meta/Ofcom-rubrik/ingress har tidigare visats med AI-brödtext. Ingen frontendändring får göras före artikelbundet godkännande och fungerande ansluten adminväg.
- Ingen Render-resurs har ändrats och ingen deployment har startats i denna körning.

## Levande statuslista – nio huvudspår

1. **Palantir och den offentliga makten:** PR #55 är historiskt mergad och tidigare route HTTP 200 dokumenterad 13 november. Palantir/NHS-tillägg och senare Polen/Q3-spår är separata uppdateringar; ingen ny LIVE-kontroll i denna körning.
2. **Europas AI-infrastruktur:** PR #71 Draft; komplett utkast; aktuell head ej godkänd. Enda aktiva huvudartikel.
3. **Synkronicitetsprotokollet:** PR #38 Draft; parkerad tills spår 2 är godkänt och LIVE-kontrollerat.
4. **Sofia – staden under staden:** PR #77 researchpaket; sammanhängande huvudartikel och arkeologisk/byggnadshistorisk källsyntes återstår.
5. **Europas strategiska råvaror:** PR #83 och kompletterande råvaru-PR:er Draft; egen sammanhängande huvudartikel återstår. Håll Skyline/CRMN och SuperCritical som skilda bolags-/projektsamband tills dokumentation visar annat.
6. **NVIDIA – när aktier blir säkerhet för lån:** PR #14, #23 och #47 Draft; belägg för faktisk pantsättning av NVIDIA-aktier saknas fortfarande. Skilj aktiepant från GPU-/serverfinansiering.
7. **Libanons kristna historia:** PR #82 och #22/#39 Draft-delspår; sammanhängande huvudartikel om Geagea, Gemayel-familjen, Syrien och kyrkan återstår.
8. **Kyrkorna som överlevde imperierna:** Wiesbaden, Warszawa och Prag; komplett huvudartikel saknas. Sofia/Varna är möjliga fortsättningar, inte fastställda delar.
9. **Fennoskandien – urberget, skogen och hästen:** delcase i PR #4/#32/#37/#43/#61; sammanhängande kulturhistorisk/ekonomisk artikel återstår.

## Separata projekt och serier

- **ODJURET UR DJUPET:** PR #78 Draft. Uppenbarelsebokens odjur ur havet, Storsjöodjuret, Frösöstenen och Peter Thiels egna föreläsningar om Antikrist. Den symboliska parallellen är central; ingen historisk påverkan påstås utan belägg.
- **Storsjö kapell i Härjedalen / Cladonia / Alex Karp:** PR #4 och #32 Draft. Cirka 15 000 hektar och ägaruppgiften är inte fastställda i fastighetsregister. Fastighetsgränser ska jämföras med Fornsök, gravar, bronsålderslämningar, depåfynd, samfälligheter och lokala rättigheter. Håll platsen strikt åtskild från Storsjön vid Östersund/Frösön.
- **Skaga kapell:** åttadelad serie. PR #69 och #85 Draft; researchpaket, kronologi och evidensnoter finns, men komplett del 1 och originalarkivkontroll återstår.
- **Böckernas väg till Athos:** PR #26 och #76 Draft; separata arkiv-/katalogspår. Återskapa inte saknade äldre utkast ur minnet.
- **Från skrift till storebror:** PR #21, #41, #45 och #54 Draft-delspår; en sammanhängande huvudartikel återstår.
- **Nyhetsbevakning:** Hormuz, USA:s kongress, Palantirs kvartalsrapport/AI-infrastruktur och svenska Gripen över Polen hålls i separata evidenskedjor. Partsuppgifter ska attribueras; datum, juridisk status och faktisk drift ska kontrolleras.

## Återkommande hyllning

Varje utgåva ska innehålla Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; Vasil Ivanov Kunchev, 1837–1873). Levski-underlaget ska länka till National Museum Vasil Levski – Documentary Heritage (https://vlevskimuseum-bg.org/en/documentary-heritage/) och Bulgariens nationalbiblioteks material om Levski's Notebook (https://www.nationallibrary.bg/levski/). Inga citat tillskrivs utan kontroll av originalkällan.

## Beslut och nästa steg

1. Behåll PR #71 som enda aktiva huvudartikel och Draft.
2. Följ upp om EuroHPC publicerar nya Q&A-svar efter Lot 2-frågefristen 9 december; ändra inte anbudsfristerna utan officiell uppdatering.
3. Fortsätt faktakontroll av Lombardiets slutliga lagtext/BURL, AI Gigafactory Northern faktisk anbudsinlämning, Discoverer++ tilldelningsstatus och bildrättigheter.
4. Redovisa Render billing som blockerare; ingen admin- eller DB-publicering förrän anslutningen faktiskt fungerar.
5. Invänta separat chefredaktörsgodkännande av exakt PR #71-head. Efter godkännandet endast ansluten adminväg, följt av faktisk HTTP-/innehållskontroll.
6. Först därefter öppnas PR #38 som nästa huvudartikel.

**Denna kontroll har inte godkänt, mergat eller publicerat någon artikel.**
 
---

# Senaste arbetskontroll – 9 december 2026, 02:31 EET

**Denna kontroll gäller Draft-arbetsgrenen för masterplanen. Ingen ändring har gjorts på `main`.**

## Aktiv huvudartikel – spår 2

- **Artikel:** *Vem bygger Europas AI-infrastruktur – och vem betalar elräkningen?*
- **PR #71:** [Open / Draft](https://github.com/selotisk-source/Folktribunalen/pull/71), inte mergad, `draft=true`, `mergeable=true`.
- **Aktuell PR-head:** `cf40048e1d2b42220d6ab8c379545f5c06efbb4b`; 73 commits, 2 ändrade filer.
- **Versionsbundet godkännande:** PR-kommentaren från 9 december registrerar chefredaktörens ”Go” för exakt äldre head `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93`. Den aktuella headen `cf40048e1d2b42220d6ab8c379545f5c06efbb4b` är senare och omfattas inte av det godkännandet. Den äldre godkända versionen och den nuvarande revisionen får inte blandas ihop.
- **Review-kontroll:** GitHub returnerade 0 review submissions och 0 inline review threads. PR är redan Draft; ingen statusrättelse behövdes.
- **Artikelinnehåll:** exakt aktuell artikeltext hämtades från head `cf40048e1d2b42220d6ab8c379545f5c06efbb4b`. Den innehåller rubrik, ingress, huvudtext, primärkällor, oberoende rapportering, bildförslag, faktakontroll, öppna frågor och uttrycklig Draft-status. Artikelns redaktionella faktakontroll är daterad 7 december; dagens källkontroll dokumenteras här tills en ny fullständig artikelrevision kan granskas.
- **Nästa huvudartikel:** Synkronicitetsprotokollet (PR #38) förblir parkerat. Det får inte aktiveras före korrekt artikelbundet godkännande av exakt aktuell version, publicering via ansluten adminväg och faktisk LIVE-kontroll.

## Ny primärkällekontroll – 9 december

1. **EuroHPC AI Gigafactory-upphandling:** den officiella upphandlingssidan visar fortsatt status **Open**. Frågefristen för Lot 2 är **9 december 2026**; anbudsfristen för Lot 2 är **30 december 2026 kl. 17.00 (Europe/Luxembourg)**. Lot 1 har anbudsfrist **4 februari 2027 kl. 17.00 (Europe/Luxembourg)**. Utlysningen anger även att tidigare utkast/inlämningar inte beaktas och måste återskapas via de nya länkarna. Ingen tilldelning eller vinnare framgår av den öppnade officiella sidan. Källa: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
2. **EU:s minimiprestandastandarder för datacenter:** Europeiska kommissionens konsultationsregister visar att samrådet fortfarande är **Open** och stänger **14 december 2026 kl. 23.59 CET**. Kommissionens energisida anger att ett lagstiftningsförslag planeras till andra kvartalet 2027. Detta är ett pågående samråd, inte gällande minimikrav. Källor: https://energy.ec.europa.eu/resources/consultations_en och https://energy.ec.europa.eu/topics/energy-efficiency/energy-efficiency-targets-directive-and-rules/energy-efficiency-directive/energy-performance-data-centres_en
3. **Lombardiet:** den riktade sökningen i regionens officiella material gav inte den slutliga antagna ändringstexten eller en BURL-publicering som säkert fastställer den rättsliga lydelsen och ikraftträdandet. Behåll därför reservationen i artikeln: ANSA/Reuters sammanfattningar och den tidigare kommissionsredogörelsen är inte tillräckliga för att fastställa exakt slutlig rättsverkan.

## Publik route och infrastruktur

- Nytt direkt curl-test utfördes 9 december mot startsidan, AI-artikelns hash-route och backend `/api/health`.
- Samtliga tre försök misslyckades med DNS-felet `Could not resolve host`, curl exit 6 och HTTP 000. Ingen HTTP-status, sidrubrik, ingress eller fulltext kunde hämtas. Artikeln är därför **inte LIVE-kontrollerad**.
- Senast dokumenterade Render-status från 8 december kvarstår som historisk, inte nykontrollerad: frontend och backend var då ej suspenderade och auto-deploy från `main`; Postgres var suspenderad av billing med tom `ipAllowList`. Kontoägarens billingåtgärd i Render Dashboard är fortfarande den dokumenterade blockeraren för DB-åtkomst. Ingen ny Render-åtkomstkontroll eller DB-anslutning gjordes i denna körning.
- Den dokumenterade arkitekturmismatchen kvarstår som blockerande: den statiska frontendens artikelinnehåll ligger i kodens arrayer och adminvägen binder inte fulltext och publiceringsstatus till exakt godkänd GitHub-commit. Ingen alternativ publiceringsväg får användas.

## Genomförda åtgärder och spärr

- Läste först aktuell `REDAKTIONELL_MASTERPLAN.md` på `main`, därefter Draft-arbetsversionen.
- Läste aktuell PR #71-metadata, PR-kommentarer, review submissions och inline review threads.
- Hämtade artikeltexten från exakt aktuell PR-head.
- Kontrollerade EuroHPC:s och kommissionens officiella sidor.
- Testade de tre publika/backend-URL:erna med curl.
- Uppdaterade endast denna masterplanfil på PR #73:s Draft-gren. Ingen ändring på `main`.
- **Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering.**

**Aktuell status:** PR #71 Open/Draft; aktuell head `cf40048e1d2b42220d6ab8c379545f5c06efbb4b` saknar versionsbundet chefredaktörsgodkännande. Publiceringskedjan är blockerad av DNS/HTTP-fel och den dokumenterade admin-/DB-mismatchen. Fortsätt endast med faktakontroll och evidensarbete i Draft tills ett separat godkännande omfattar exakt aktuell version och ansluten publiceringsväg fungerar.

---

# Senaste desk-kontroll – 8 december 2026, 08:16 EET

**Daglig logg:** [2026-12-08-daily-desk.md](editorial/desk-logs/2026-12-08-daily-desk.md), commit `630f4f3730f5b7ddc015736e08721ec88886c65c`.

- Rättelse av historik: huvudspår 2:s basversion godkändes 15 november (PR-kommentar 6898229000) och PR #64 mergades samma dag, merge-commit `45a9b8c2cc295b708afddcb739eb180318fd3052`. Den äldre formuleringen att artikel 2 som helhet aldrig godkänts är fel. Basversionens publika route har däremot inte LIVE-verifierats och har dokumenterad kort-/slug-mismatch. PR #71 är en senare materiellt uppdaterad revision, Open/Draft, head `cf40048e1d2b42220d6ab8c379545f5c06efbb4b`, utan eget versionsbundet godkännande.
- GitHub 8 december: PR #71 och #73 båda Open/Draft. Reviews och inline review threads: noll för båda.
- EuroHPC Tender Specifications v3: frågor Lot 2 9 december; Lot 1 27 januari 2027; anbud Lot 2 30 december kl. 17.00; Lot 1 4 februari kl. 17.00 (Luxemburg). Utlysningen Open; inga tilldelningar identifierade.
- UKMTO 7 december: #236 tanker träffad av okänt projektilföremål i Hormuz, besättning säker, ingen skada/miljöpåverkan rapporterad vid notering; #237 utgående LNG-tanker nordost om Khasab träffad, brand ej helt släckt vid notering, besättning säker; #235 separat advisory om LPG-tanker och militära styrkor. Ansvarig aktör ej fastställd.
- NPR/AP 7 december: representanthuset 260 D, 173 R, två ej avgjorda; senaten 54 D, två oberoende som grupperar sig med D, 44 R. Gäller tillträdande kongress; maktskifte 3 januari 2027.
- Palantirs newsroom: Q3 2026 från 2 november är senaste kvartalsrapport; FIS 1 december är separat partnerskapsmeddelande.
- Gripen: Försvarsmaktens 20 november-redogörelse om insats med polska F-16 och nederländskt tankflyg; regeringens Patriot-besked från 6 oktober är separat bidrag.
- Render senaste lästa status: frontend/backend ej suspenderade, senaste Live 16 nov/4 nov; Postgres billing-suspenderad, `ipAllowList=[]`. Kontoägaren behöver återställa billing. Curl 8 december gav DNS exit 6/HTTP 000 för startsida, AI-route och backend health. Ingen aktuell HTTP-status.
- PR #71:s artikel och dossier är kompletta som Draft, men slutlig Lombardiet-lagtext/BURL, bildrättigheter och faktisk EuroHPC-inlämning från AI Gigafactory Northern återstår. Ingen ny artikel aktiveras före artikel 2:s godkända version är publicerad och LIVE-kontrollerad.

Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller LIVE-publicering.

---

# Aktuell arbetskontroll – 8 december 2026, 03:21 EET

**Denna kontroll supersederar tidigare statusögonblicksbilder.** Masterplanen på `main` lästes först; därefter hämtades denna Draft-gren. Ingen ändring har gjorts på `main`.

## Aktiv huvudartikel
- **Spår 2 – Europas AI-infrastruktur:** PR [#71](https://github.com/selotisk-source/Folktribunalen/pull/71), Open / Draft, inte mergad.
- GitHubs aktuella PR-metadata: head `cf40048e1d2b42220d6ab8c379545f5c06efbb4b`; 73 commits, 2 ändrade filer, mergeable=true.
- Kanonisk artikeltext `editorial/drafts/2026-11-13-europe-ai-infrastructure.md` hämtades från exakt head. Blob SHA: `f06faf6746db8e769eb890cb9c9a34f36eed1922`. Den innehåller rubrik, ingress, komplett huvudtext, primärkällor, oberoende rapportering, faktakontroll, bildförslag, öppna frågor och Draft-status.
- PR #71 är Draft=true. Review submissions: 0. Inline review threads: 0. Endast äldre commit `d7a9d7e907f6e3bccfb2a6e212402ca297d06b7a` har tidigare dokumenterat godkännande; aktuell head saknar separat artikelbundet godkännande.
- Ett försök att återställa PR till Draft returnerade ett connectorfel. Efterföljande oberoende GitHub-metadatahämtning bekräftade dock att PR redan är Draft=true; ingen statusändring behövdes.
- Öppna sakfrågor kvarstår: Lombardiets slutliga lagtext/BURL/ikraftträdande; kontroll av EuroHPC-frågefrist Lot 2 den 9 december; faktisk inlämning från AI Gigafactory Northern; slutliga upphandlingsbeslut; bildrättigheter; korrekt kort-/slug-metadata på den publika sidan.

## Ny research 8 december
- EuroHPC:s officiella call-sida visar status Open. Tender Specifications v3: frågor Lot 2 9 december 2026; frågor Lot 1 27 januari 2027; anbud Lot 2 30 december 2026 kl. 17.00; anbud Lot 1 4 februari 2027 kl. 17.00, Luxemburg. Tidigare eSubmission-utkast/inlämningar måste återskapas genom de nya länkarna. Källor: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en och https://ec.europa.eu/info/funding-tenders/opportunities/portal/screen/opportunities/tender-details/docs/bc712395-692d-41ab-aa25-8e254ae86eb2-CN/CfT%20AIGF%20-%20Tender%20Specifications%20v3_V2.pdf
- Agence Europe rapporterade 27 november om Lot 2-förlängningen: https://agenceurope.eu/en/bulletin/article/13991/24/ai-gigafactories-eurohpc-postpones-tender-submission-deadline-to-30-december
- ANSA rapporterade 30 november att Lombardiets regionalråd godkänt datacenterändringar, bland annat en rapporterad 60-procentsandel för förnybar el. Slutlig lagtext, BURL-publicering och ikraftträdande kunde inte fastställas i denna kontroll. Behandla rättsverkan som öppen: https://www.ansa.it/lombardia/notizie/consiglio_lombardia/2026/11/30/in-consiglio-regionale-ok-a-modifiche-legge_lombardia-sui-data-center_da037291-0d80-4e7e-8202-1f10b29cbdab.html
- Evidensnot skapad i denna Draft-gren: `editorial/evidence-notes/2026-12-08-eurohpc-and-lombardy-status.md`. Commit: `9d4decd456abc9cd88d7b431c86cef32567fca2f`.

## Render – live läsning 8 december
Workspace `My Workspace` (`tea-dbjt81flk1mc73a82rg0`) identifierades via workspace-listan och resurser lästes med uttryckligt workspace-ID.
- Static site `folktribunalen` (`srv-dblpumgm7kps73bv55e0`): `not_suspended`, auto-deploy från `main`. Senaste Live deployment `dep-dbt4qddg1s2s738p7bmg`, commit `a43f1579058824a36ccad6245d4616551505431e`, 16 november, “Set Meta Ofcom as current lead story”.
- Tidigare AI-infrastrukturdeployment `dep-dbt4nouc6qcc73anq15g` är `deactivated`, commit `0df0bf37902287b6bab130d727ec1b862a7bb262`.
- Editorial backend `folktribunalen-editorial` (`srv-dblq2r0n74is73cchqh0`): `not_suspended`, auto-deploy från `main`. Senaste Live `dep-dblq3nafngtc73c0l87g`, commit `6a835783553565f239864a9da7160d9f79f692b2`, 4 november.
- Postgres `folktribunalen-db` (`dpg-dblq2fqfngtc73c0h9gg-a`): `suspended`, suspender `billing`, Free, `ipAllowList=[]`, expiresAt 4 december 2026 21:18:55 UTC. Kontoägaren måste åtgärda billing i Render Dashboard. Ingen DB-anslutning eller skrivning har gjorts.
- Render-deploylistor lästes för frontend och backend; inga nya deployments efter ovanstående Live-versioner framkom i de fem senaste posterna.

## Publik route – faktiskt test 8 december
Container-curl utfördes mot startsida, AI-artikelns hash-route och backend `/api/health`. Alla tre misslyckades med DNS-fel `Could not resolve host`, HTTP 000 / curl exit 6. Webbläsaröppning av startsidan gav URL-not-accessible. Ingen aktuell HTTP-status eller sidtext kunde erhållas; ingen LIVE-kontroll är genomförd.

## Övriga huvudspår och serier
- Spår 1 Palantir/offentlig makt: tidigare publicerad; senaste historiska route-kontroll dokumenterad HTTP 200 den 13 november. Eventuella uppdateringar hålls separata.
- Spår 3 Synkronicitetsprotokollet: PR #38 parkerad. Får inte aktiveras före spår 2:s versionsbundna godkännande, adminpublicering och LIVE-kontroll.
- Spår 4 Sofia – staden under staden: PR #77, research/delunderlag.
- Spår 5 strategiska råvaror: PR #83 och delcase, research.
- Spår 6 NVIDIA/aktiepant: PR #14/#23/#47; faktisk dokumenterad aktiepantkedja saknas.
- Spår 7 Libanons kristna historia: PR #82 och äldre delutkast.
- Spår 8 kyrkorna som överlevde imperierna: ingen komplett huvudartikel.
- Spår 9 Fennoskandien: PR #61 och delcase; sammanhållen huvudartikel återstår.
- Separata serier: ODJURET UR DJUPET PR #78; Skaga PR #69/#85; Böckernas väg till Athos PR #26/#76; Från skrift till storebror PR #21/#41/#45/#54; Cladonia/Storsjö kapell PR #4/#32. De är inte parallella huvudartiklar.
- Återkommande hyllningar i varje utgåva: Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski. Levski-underlaget ska länka till National Museum Vasil Levski och Bulgariens nationalbibliotek; arkivbelagda uppgifter skiljs från hyllning/tolkning och inga citat tillskrivs utan originalkontroll.

## Spärr och nästa steg
PR #71 och #73 förblir Open / Draft. Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering. Nästa steg är att fortsätta faktakontrollen av exakt aktuell artikelhead, hämta Lombardiets officiella sluttext/BURL, kontrollera EuroHPC:s Q&A-frist den 9 december, och invänta separat chefredaktörsgodkännande av exakt aktuell commit. Efter godkännande får endast den godkända versionen gå via ansluten adminväg; därefter krävs faktisk HTTP-status samt korrekt rubrik, ingress och fulltext innan spår 3 får starta.

---

# Aktuell arbetskontroll – 7 december 2026, 08:20 EET

**Detta avsnitt supersederar äldre statusögonblicksbilder längre ned.**

- **Aktiv huvudartikel:** spår 2, *Vem bygger Europas AI-infrastruktur – och vem betalar elräkningen?*, PR #71, Open / Draft. Aktuell PR-head efter dagens artikel- och dossierrättelse: `cf40048e1d2b42220d6ab8c379545f5c06efbb4b`. Artikeltextcommit: `b135c7a673d5ff0e37000154f80273846ad07e88`. Dossiercommit: `cf40048e1d2b42220d6ab8c379545f5c06efbb4b`. Ingen separat chefredaktörsapproval för denna version; endast äldre `d7a9d7e907f6e3bccfb2a6e212402ca297d06b7a` har dokumenterat godkännande.
- **Artikelrättelse:** en dubblerad mening om att gamla EuroHPC eSubmission-utkast/inlämningar måste återskapas har tagits bort. Artikelns faktakontrolldatum uppdaterat till 7 december. EuroHPC Tender Specifications v3 skiljer mellan frågefrister och anbudsfrister: frågor Lot 2 9 december 2026, frågor Lot 1 27 januari 2027; anbud Lot 2 30 december 2026 kl. 17.00 och Lot 1 4 februari 2027 kl. 17.00. Utlysningen visas Open; inga vinnare/tilldelningar identifierade.
- **GitHub:** PR #71 Open / Draft, 73 commits, 2 filer, senaste metadata efter rättelse mergeable=true. PR #73 Open / Draft. För #71 och #73 finns inga review submissions eller inline review threads. Ingen PR har gjorts Ready for review.
- **Render:** workspace My Workspace. Frontend `folktribunalen` och backend `folktribunalen-editorial` är ej suspenderade; båda är konfigurerade för auto-deploy från `main`. Postgres `folktribunalen-db` är `suspended`, suspender `billing`, plan Free, tom `ipAllowList`, utgångstid 4 december 2026 21:18:55 UTC. Billing måste återställas av kontoägaren i Render Dashboard innan databasen kan återställas. Inga DB-ändringar.
- **Publik åtkomst:** direktöppning av startsida och backend `/api/health` misslyckades i webbläsarkontrollen 7 december; ingen aktuell HTTP-status. Senaste dokumenterade curl 7 december 02:58 EET var DNS exit 6 / HTTP 000 för startsida, AI-route och backend health. Senaste historiska HTTP-kontroll 1 december: startsida 200, AI-route 200 med fel rubrik/ingresskombination, backend health 503. Ingen ny LIVE-verifiering.
- **Ny UKMTO-bevakning 7 december:** incidentregistret listar #231 (5 dec, tanker träffad av okänt projektilföremål, brand släckt, besättning säker), #232 (5 dec, tanker träffad vid ankare, besättning/skick ännu okänt), #233 (5 dec, tankerincident vid ankare omklassificerad till Attack; tre besättningsmedlemmar evakuerade till sjukhus), #234 (6 dec, tanker träffad vid ankare öster om Khor Fakkan; besättning säker, ingen miljöpåverkan rapporterad). #229 (2 dec, LNG-tanker träffad under utgående passage i Hormuz) och #230 (4 dec, brand öster om Fujairah senare omklassificerad till Attack) är separata händelser. UKMTO fastställer inte ansvarig aktör i dessa notiser.
- **Gripen/Polen:** skilj regeringens beslut 30 september om svenska Gripen i NATO Air Policing från beskedet 6 oktober om planerad svensk luftvärnsenhet/Patriot från december för skydd av logistikhubben. Detta är två olika bidrag.
- **Nio huvudspår – aktuell portföljstatus:** 1 Palantir/offentlig makt – tidigare huvudartikel LIVE enligt historisk route-kontroll; Polen-avtalet och Q3 är kompletterande research. 2 Europas AI-infrastruktur – enda aktiva huvudartikel, PR #71 Draft. 3 Synkronicitetsprotokollet – PR #38 parkerad tills spår 2 är godkänt och LIVE-kontrollerat. 4 Sofia – staden under staden – PR #77 research/delunderlag. 5 Strategiska råvaror – PR #83 och delcase research. 6 NVIDIA/aktiepant – PR #14, #23, #47; dokumenterad aktiepantkedja saknas, skilj aktiepant från GPU-finansiering. 7 Libanons kristna historia – PR #82 och äldre delutkast; huvudartikel återstår. 8 Kyrkorna som överlevde imperierna – huvudartikel återstår. 9 Fennoskandien – PR #61 och delcase; sammanhållen huvudartikel återstår.
- **Separata serier:** ODJURET UR DJUPET PR #78; Cladonia/Storsjö kapell PR #4/#32; Skaga kapell åtta delar PR #69/#85; Böckernas väg till Athos PR #26/#76; Från skrift till storebror PR #21/#41/#45/#54. Storsjö kapell i Härjedalen hålls strikt åtskilt från Storsjön vid Östersund/Frösön. Cladonia-areal/ägande och fornlämningsöverlapp är inte fastställda utan fastighetsakter och GIS-överlagring.
- **Återkommande hyllning:** Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski. Levski-texten ska grundas på National Museum Vasil Levski och Bulgariens nationalbibliotek; inga citat tillskrivs utan originalkontroll.

### Spärr och nästa steg
PR #71 och #73 ska förbli Draft. Ingen merge, cherry-pick till main, deploy, databasändring, frontendändring eller LIVE-publicering före separat chefredaktörsgodkännande av exakt aktuell artikelcommit. Först: kontoägaren återställer Render billing; därefter kontroll av Postgres och adminväg. Artikel 2 färdigställs och läggs i godkännandekö. Efter godkännande: använd endast ansluten adminväg och kontrollera faktisk HTTP-status, korrekt rubrik, ingress och fulltext. Först därefter aktiveras spår 3.

---

## Arbetskontroll – 7 december 2026, 02:55 EET

- Läste först aktuell `REDAKTIONELL_MASTERPLAN.md` på `main` (blob `e72c80096b9bb100745ec06ba11c6816cad25e3e`) och därefter Draft-versionen på PR #73 (blob `38ad94f1859548a66b39b85cd1ece957c3626447`).
- **Aktiv huvudartikel:** PR #71, Europas AI-infrastruktur. GitHub bekräftar Open/Draft, aktuell artikelhead efter dagens ändring `2472c8340e2626db2267b1b9084eff08434a2606`; review submissions och inline review threads tomma. Denna version saknar separat chefredaktörsgodkännande.
- Dagens artikeländring görs enbart i PR #71:s befintliga Draft-gren: EuroHPC Tender Specifications v3 anger att sista datum för frågor om förtydliganden är 9 december 2026 för Lot 2 och 27 januari 2027 för Lot 1. Detta är skilt från anbudsfristerna: Lot 2 30 december 2026 kl. 17.00 och Lot 1 4 februari 2027 kl. 17.00. Den tidigare redaktionella noteringen angav bara Lot 2-fristen för frågor och var därmed ofullständig.
- EuroHPC:s officiella upphandlingssida visar fortfarande status Open; alla tidigare utkast/inlämningar i gamla eSubmission-systemet måste återskapas via de nya länkarna. Ingen tilldelning eller vinnare har fastställts i den kontrollerade officiella sidan.
- EU-kommissionens konsultationsregister visar att samrådet om minimiprestandastandarder för datacenter fortfarande är öppet med deadline 14 december 2026 kl. 23.59 CET. Kommissionens initiativdokument anger planerad lagstiftningsframställning Q2 2027; det är planering, inte antagen rätt.
- **Render-kontroll 7 december 02:56–02:58 EET:** arbetsyta `My Workspace` (`tea-dbjt81flk1mc73a82rg0`) och tjänster hämtade live. Statisk tjänst `folktribunalen` (`srv-dblpumgm7kps73bv55e0`) är `not_suspended`, auto-deploy från `main`; senaste deployment `dep-dbt4qddg1s2s738p7bmg` är `live` på commit `a43f1579058824a36ccad6245d4616551505431e` (16 november, Meta/Ofcom som lead story). AI-infrastrukturdeploymenten `dep-dbt4nouc6qcc73anq15g` är `deactivated`. Backend `folktribunalen-editorial` (`srv-dblq2r0n74is73cchqh0`) är `not_suspended`, auto-deploy från `main`; senaste deployment `dep-dblq3nafngtc73c0l87g` är `live` på commit `6a835783553565f239864a9da7160d9f79f692b2` (4 november). Postgres `folktribunalen-db` (`dpg-dblq2fqfngtc73c0h9gg-a`) är `suspended`, `suspenders=[billing]`, free-plan `expiresAt=2026-12-04T21:18:55.067Z`, `ipAllowList=[]`. Kontots billing-/planhantering i Render Dashboard är blockerande; ingen resume eller ändring utförd. **Nytt curl-test 7 december 02:58 EET:** startsida, AI-route och backend `/api/health` samtliga DNS-fel `Could not resolve host`, exit 6 / HTTP 000. Ingen LIVE-routekontroll möjlig.
- PR #71 och #73 ska förbli Draft. PR #38 Synkronicitetsprotokollet är parkerad. Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering har genomförts.

# Arbetskontroll – 6 december 2026, 03:06 EET

## Aktiv huvudartikel – Europas AI-infrastruktur (PR #71)

- GitHub PR #71: Open / Draft; aktuell head enligt PR-beskrivningen `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93`. Två ändrade filer, 70 commits enligt senast hämtade PR-metadata. Review submissions: 0; inline review threads: 0.
- Exakt aktuell head saknar separat chefredaktörsgodkännande. Endast äldre commit `d7a9d7e907f6e3bccfb2a6e212402ca297d06b7a` har dokumenterat tidigare godkännande. Ingen statusändring, merge, cherry-pick eller artikelpublicering.
- Artikelns fullständiga text hämtades från exakt head-SHA. Den innehåller ingress, sammanhängande huvudtext, primärkällor, oberoende rapportering, bildförslag, faktakontroll, öppna frågor och Draft-status. Ingen artikeltext ändrades i denna körning.
- PR #73 (masterplan): Open / Draft. Review submissions: 0; inline review threads: 0. Denna uppdatering förs till samma dokumentationsgren.
- PR #38 Synkronicitetsprotokollet är fortsatt parkerad. Ingen parallell huvudartikel startas.

## Ny primärkontroll – EuroHPC, 6 december

EuroHPC:s officiella utlysningssida är fortsatt **Open**. Uppdateringen 25 november anger:
- Lot 2: sista anbudsdag **30 december 2026 kl. 17.00, Europe/Luxembourg**.
- Lot 2: sista dag för frågor **9 december 2026**.
- Lot 1: sista anbudsdag **4 februari 2027 kl. 17.00, Europe/Luxembourg**.
- Gamla utkast och redan inlämnade anbud i det tidigare systemet ska återskapas och skickas in via de nya länkarna; äldre inlämning får inte behandlas som giltig.
- Ingen tilldelning eller vinnare har identifierats i den officiella utlysningssidan.

Primärkälla: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
Officiella Tender Specifications v3, avsnitt 11–12: https://ec.europa.eu/info/funding-tenders/opportunities/portal/screen/opportunities/tender-details/docs/bc712395-692d-41ab-aa25-8e254ae86eb2-CN/CfT%20AIGF%20-%20Tender%20Specifications%20v3_V2.pdf
Oberoende komplettering om Lot 2-förlängningen: Agence Europe, 27 november 2026: https://agenceurope.eu/en/bulletin/article/13991/24/ai-gigafactories-eurohpc-postpones-tender-submission-deadline-to-30-december

## EU:s datacenterprestanda – kommande kontrollpunkt

EU-kommissionens offentliga konsultation om minimiprestanda för datacenter är öppen till **14 december 2026**. Kommissionen anger att inkomna synpunkter ska bidra till förberedelserna för ett lagstiftningsförslag planerat till andra kvartalet 2027. Detta är en konsultation och ett planerat förslag, inte gällande minimikrav.
Primärkälla: https://energy.ec.europa.eu/news/minimum-performance-standards-data-centres-europe-public-consultation-launched-2026-09-21_en

## Render – direkt kontrollerad 6 december

- Statisk tjänst `folktribunalen`, ID `srv-dblpumgm7kps73bv55e0`: ej suspenderad; auto-deploy från `main`. Senaste Live-deploy `dep-dbt4qddg1s2s738p7bmg`, commit `a43f1579058824a36ccad6245d4616551505431e`, 16 november 2026. Detta är fortfarande Meta/Ofcom-committen, inte AI-infrastrukturversionen.
- Redaktionell backend `folktribunalen-editorial`, ID `srv-dblq2r0n74is73cchqh0`: ej suspenderad; auto-deploy från `main`. Senaste Live-deploy `dep-dblq3nafngtc73c0l87g`, commit `6a835783553565f239864a9da7160d9f79f692b2`, 4 november 2026.
- Postgres `folktribunalen-db`, ID `dpg-dblq2fqfngtc73c0h9gg-a`: **suspended**, suspender `billing`; free-plan `expiresAt=2026-12-04T21:18:55.067Z`; `ipAllowList=[]`. Render-metadata bekräftar billing-suspendering. Exakt blockerande steg: kontots ägare måste återställa billing/plan i Render Dashboard. Resume via tjänsteåtgärd löser inte billing-suspendering. Ingen DB-anslutning eller skrivning har gjorts.
- Båda webbservicetjänsterna är kopplade till auto-deploy från `main`; därför hålls masterplan och research i Draft-PR och ingen merge till main görs.

## Publik route – direkt test 6 december 03:06 EET

Curl mot:
1. `https://folktribunalen.onrender.com/`
2. `https://folktribunalen.onrender.com/#/artikel/europas-ai-infrastruktur`
3. `https://folktribunalen-editorial.onrender.com/api/health`

Samtliga misslyckades med DNS-fel `Could not resolve host`, curl exit 6, HTTP 000. Ingen aktuell HTTP-status eller sidtext kan fastställas. Webbläsaröppning av de tre adresserna misslyckades också. Den publika artikeln är inte LIVE-kontrollerad. Senaste tidigare dokumenterade HTTP-resultat 1 december: startsida 200; AI-route 200 med fel Meta/Ofcom-rubrik kopplad till AI-ingress/brödtext; backend health 503.

## Återkommande hyllning

Varje utgåva ska ge plats åt Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och **Vasil Levski (Васил Левски; Vasil Ivanov Kunchev, 1837–1873)**. Levski-underlaget ska länka till National Museum Vasil Levski – Documentary Heritage (https://vlevskimuseum-bg.org/en/documentary-heritage/) och Bulgariens nationalbiblioteks material om Levski's Notebook (https://www.nationallibrary.bg/levski/). Arkivbelagda uppgifter ska skiljas från hyllning och tolkning; inga citat tillskrivs utan kontroll mot originaltext.

## Levande huvudspår

1. Palantir och den offentliga makten – tidigare publicerad artikel; senare NHS-/Polen-uppdateringar hålls som separata evidensspår.
2. **Europas AI-infrastruktur – enda aktiva huvudartikel, PR #71 Draft.** Komplett utkast finns; kvarstår slutlig Lombardiet-lagtext/BURL-kontroll, uppdatering av faktakontroll och separat godkännande av exakt aktuell commit.
3. Synkronicitetsprotokollet – PR #38 Draft, parkerad tills artikel 2 har godkänts, publicerats via admin och kontrollerats LIVE.
4. Sofia – staden under staden – PR #77 researchpaket; sammanhållen huvudartikel återstår.
5. Europas strategiska råvaror – PR #83 evidensnot; huvudartikel återstår.
6. NVIDIA och aktier som säkerhet – PR #14, #23 och #47; belägg för faktisk pantsättning återstår.
7. Libanons kristna historia – PR #82 kompletterande UNIFIL-research; huvudartikel återstår.
8. Kyrkorna som överlevde imperierna – huvudartikel återstår; primärmaterial för Wiesbaden, Warszawa och Prag behövs.
9. Fennoskandien – PR #61 delcase; bred huvudartikel om urberg, skog och häst återstår.

Separata researchspår, inklusive Skaga, ODJURET UR DJUPET, Varna/Svarta havet, Cypern, Frölunda, Hormuz och Religion/Folket/Tradition, förblir research/evidensnoter och ändrar inte huvudartikelordningen.

## Spärr och nästa arbetsordning

1. Fortsätt endast med faktakontroll och redigering i PR #71:s Draft-version.
2. Kontrollera Lombardiets slutliga antagna lagtext, BURL-publicering och ikraftträdande innan någon slutlig rättslig slutsats.
3. Följ EuroHPC:s frågefrist 9 december och kommissionens datacenterkonsultation 14 december.
4. Kontots ägare återställer Render billing/plan för Postgres; därefter krävs ny kontroll av databasstatus och adminåtkomst.
5. Återställ DNS/HTTP och testa backendens health/auth/article-flöde.
6. Invänta separat chefredaktörsgodkännande av exakt aktuell PR #71-head. Efter godkännandet får endast den godkända versionen gå via ansluten adminväg.
7. Kontrollera därefter faktisk HTTP-status, korrekt rubrik, ingress och fulltext innan PR #38 får aktiveras.

**Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering har genomförts.**

---

# Arbetskontroll – 5 december 2026, 08:55 EET

## Dagens verifierade status

### Aktiv huvudartikel – spår 2
- PR #71 är Open / Draft, inte mergad. Aktuell head: `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93`. GitHub metadata: 70 commits, 2 ändrade filer, mergeable=true. Review submissions: 0; inline review threads: 0.
- Komplett utkast och dossier finns i PR #71. Den aktuella versionen saknar chefredaktörens separata versionsbundna godkännande.
- Endast commit `d7a9d7e907f6e3bccfb2a6e212402ca297d06b7a` har dokumenterat tidigare godkännande. Det godkännandet gäller inte aktuell head.
- EuroHPC Tender Specifications v3 (Ares(2026)10962059, 24 november 2026) ingår, med acceleratortrösklar, EU-kontrollerad coordinator och krav på EU-baserad drift/datahantering. Officiell utlysningssida kontrollerad 5 december: Lot 2 sista anbudsdag 30 december 2026 kl. 17.00; frågor senast 9 december; Lot 1 sista anbudsdag 4 februari 2027 kl. 17.00. Status Open. Inga tilldelade konsortier identifierade.
- Lombardiet: ANSA anger minst 60 procent av nya datacenters årliga elbehov från förnybara källor. ANCI Lombardia uppgav 3 december att organisationen ännu inte fått den antagna ändringstexten. Slutlig lagtext, BURL-publicering och ikraftträdande är fortfarande öppna kontrollpunkter. Ingen slutlig rättsverkan ska påstås.

### Render och publiceringskedjan – faktisk kontroll 5 december
- Postgres `folktribunalen-db`, ID `dpg-dblq2fqfngtc73c0h9gg-a`, är nu **suspended** med suspender `billing`. Metadata: free-plan, `expiresAt=2026-12-04T21:18:55.067Z`, `ipAllowList=[]`. Databasen är inte längre available. Render anger billing som suspenderande orsak. Resume via tjänsteåtgärd kan inte lösa billing-suspendering; workspace billing måste rättas i Render Dashboard.
- Båda webbservicetjänsterna är ej suspenderade och auto-deployar från `main`: statisk `folktribunalen` (`srv-dblpumgm7kps73bv55e0`) och backend `folktribunalen-editorial` (`srv-dblq2r0n74is73cchqh0`).
- Senaste Live-deploy statisk: `dep-dbt4qddg1s2s738p7bmg`, commit `a43f1579058824a36ccad6245d4616551505431e`, 16 november 2026. Senaste Live backend: `dep-dblq3nafngtc73c0l87g`, commit `6a835783553565f239864a9da7160d9f79f692b2`, 4 november 2026.
- DNS/curl-kontroll 5 december 03:09 EET mot startsida, AI-route och backend health gav DNS-fel, HTTP 000 / curl exit 6. Ingen aktuell HTTP-status eller LIVE-innehållskontroll.
- Databasen kan inte återställas av automationen: Render har markerat den som billing-suspended. Exakt blockerande steg är kontots billing-/planhantering i Render Dashboard; därefter krävs ny kontroll av databasstatus och anslutning. Ingen SQL eller DB-write har gjorts.
- Tjänsterna är konfigurerade med auto-deploy från `main`. Dokumentation hålls därför i Draft-PR och ingen merge till main görs.

### Nyhetsbevakning – 5 december
- UKMTO:s incidentregister visar **UKMTO #230**, daterad 4 december: rapport om tankerbrand i maskinrummet 9 nautiska mil öster om Fujairah. Orsaken är obekräftad; några besättningsmedlemmar uppges skadade; lokala myndigheter bistår; ingen miljöpåverkan rapporterad vid publicering. Detta är separat från UKMTO #229 (LNG-tanker träffad av okänt projektilföremål i Hormuz 2 december). Källa: https://www.ukmto.org/recent-incidents
- AIS-aggregatorn hormuz.now visar noll AIS-synliga kommersiella passager hittills den 5 december vid 00:24 UTC; dagen är ofullständig och AIS missar fartyg som stänger av transpondern. Detta är inte bevis för att sundet är stängt. Källa: https://hormuz.now/traffic/2026-12-05
- Palantirs officiella pressmeddelandelista visar fortsatt Q3-resultatpubliceringen 2 november som senaste kvartalsrapport i den listan; nyare 1 december-release gäller FIS-samarbete, inte nytt kvartalsresultat. Källa: https://www.palantir.com/newsroom/press-releases
- Gripen över Polen: Försvarsmaktens 20 november-redogörelse anger svenska Gripen, polska F-16 och nederländskt tankflyg under en flera timmar lång insats efter upptäckt av oidentifierade objekt. Misstänkta luftrumskränkningar är inte detsamma som identifierade fientliga flygplan. Källa: https://www.mynewsdesk.com/forsvarsmakten/pressreleases/swedish-jas-gripen-in-allied-air-defence-operations-over-poland-3479554

### PR-spärr
- PR #71: Open / Draft; aktuell head `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93`; inga review submissions eller inline review threads.
- PR #73: Open / Draft; denna uppdatering förs in på samma dokumentationsgren.
- PR #38 Synkronicitetsprotokollet är fortsatt parkerad.
- Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller LIVE-publicering.

### Nästa arbetsordning
1. Kontots ägare återställer Render billing/plan för Postgres i Dashboard; därefter kontrolleras att databasen åter är available och anslutbar.
2. Återställ DNS/HTTP och kontrollera backendens health/auth.
3. Slutför artikel 2:s kvarvarande Lombardiet-kontroll och lägg aktuell head i chefredaktörens godkännandekö.
4. Invänta separat uttryckligt godkännande av exakt commit `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93`.
5. Efter godkännande används endast ansluten redaktionell adminväg; kontrollera HTTP-status, korrekt rubrik, ingress och fulltext.
6. Först därefter aktiveras PR #38.

---

# Arbetskontroll – 5 december 2026, 03:09 EET

## Aktiv huvudartikel: PR #71 – Europas AI-infrastruktur

- **GitHub:** PR #71 är Open / Draft, inte mergad. Aktuell head efter dagens artikeluppdatering: `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93`. Artikelns tidigare godkända bascommit `d7a9d7e907f6e3bccfb2a6e212402ca297d06b7a` är inte den aktuella versionen; ingen separat godkännandehandling för den nya head-versionen har identifierats. Review submissions: 0. Inline review threads: 0.
- **Dagens artikelarbete:** den kompletta artikeln har uppdaterats i Draft-grenen med EuroHPC:s officiella Tender Specifications v3 samt fullständiga bildförslag, explicit faktakontroll, öppna frågor och slutlig utkaststatus, referens Ares(2026)10962059, daterad 24 november 2026. Tillägget skiljer upphandlingsspecifikationens villkor från utlysningssidan och redovisar acceleratortrösklarna 75 000/100 000 H100-ekvivalenter, EU-kontrollerad coordinator, EU-baserad drift/datahantering samt undantagsgränsen för anchor customers. Ingen ändring har gjorts på main.
- **EuroHPC – primärkontroll 5 december:** utlysningen visar Open; Lot 2 sista anbudsdag 30 december 2026 kl. 17.00, sista frågedag 9 december 2026; Lot 1 sista anbudsdag 4 februari 2027 kl. 17.00. Tidigare utkast/inlämningar i äldre system måste återskapas via nya länkar. Källa: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
- **Lombardiet:** ANSA:s rapport 30 november anger minst 60 procent av nya datacenters årliga elbehov från förnybara källor. ANCI Lombardia uppgav 3 december att organisationen ännu inte hade fått den antagna ändringstexten. Därför kvarstår slutlig lagtext, BURL-publicering och ikraftträdande som öppna rättsliga kontrollpunkter. Källor: https://www.ansa.it/lombardia/notizie/consiglio_lombardia/2026/11/30/in-consiglio-regionale-ok-a-modifiche-legge-lombardia-sui-data-center_da037291-0d80-4e7e-8202-1f10b29cbdab.html · https://anci.lombardia.it/dettaglio-circolari/20261231032-legge-regionale-3-giugno-2026-n-11-sui-centri-dati-%E2%80%93-modifiche-approvate-dal-consiglio-regionale-iniziative-di-anci-lombardia/
- **PR-spärr:** PR #71 ska förbli Draft. Ingen Ready for review, merge, cherry-pick, deploy, databasändring, frontendändring eller publicering före separat uttryckligt chefredaktörsgodkännande av exakt aktuell head-version.

## GitHub-status för masterplanen

- **PR #73:** Open / Draft, head `c94705de619d66a97313b5058d956e26bc12fdcb` före denna uppdatering; inga review submissions registrerade. Denna arbetskontroll läggs på samma Draft-gren.
- PR #71:s status kontrollerades direkt: Draft=true. En separat konvertering till Draft försöktes men API-anropet returnerade ett internt fel; efterföljande direkt GitHub-metadata bekräftade att PR redan är Draft. Ingen statusändring behövdes.
- Ingen artikel-PR som kontrollerats i denna körning hade review submissions eller inline review threads.

## Render och publik route – direktkontroll 5 december 2026, 03:09 EET

- **Statisk tjänst:** `folktribunalen`, ID `srv-dblpumgm7kps73bv55e0`, status ej suspenderad, auto-deploy från `main`. Senaste Live-deploy i Render-listan: `dep-dbt4qddg1s2s738p7bmg`, commit `a43f1579058824a36ccad6245d4616551505431e`, 16 november 2026 00:24 UTC, meddelande “Set Meta Ofcom as current lead story”.
- **Redaktionell backend:** `folktribunalen-editorial`, ID `srv-dblq2r0n74is73cchqh0`, status ej suspenderad, auto-deploy från `main`. Senaste Live-deploy: `dep-dblq3nafngtc73c0l87g`, commit `6a835783553565f239864a9da7160d9f79f692b2`, 4 november 2026.
- **Postgres:** `folktribunalen-db`, ID `dpg-dblq2fqfngtc73c0h9gg-a`, status **suspended**, suspender `billing`, plan free, `expiresAt=2026-12-04T21:18:55Z`, `ipAllowList=[]`. Databasen är alltså inte längre `available`; faktiska Render-metadata visar suspendering efter utgångstid. Ingen DB-anslutning eller skrivning har gjorts.
- **Publik route-test:** 5 december 03:09 EET, curl mot startsidan, AI-artikelns hash-route och backend `/api/health`: alla DNS-fel “Could not resolve host”, HTTP 000, curl exit 6. Ingen aktuell HTTP-status eller sidtext kan fastställas.
- **Route-/innehållshistorik:** senaste tidigare faktiska HTTP-kontroll 1 december: startsida 200; AI-route 200 men fel Meta/Ofcom-rubrik/ingresskombination; backend health 503. Ingen ny LIVE-kontroll har kunnat genomföras.
- **Render-risk:** båda webbservicetjänsterna är kopplade till auto-deploy från `main`. En framtida dokumentationsmerge till main kan utlösa deployment; ingen sådan merge görs i denna körning.

## Arbetsordning och blockerare

1. Fortsätt faktakontroll och redigering endast i PR #71:s Draft-gren.
2. Få Postgres återställd genom kontots billing-/planhantering och därefter bekräfta DB-åtkomst via den anslutna adminvägen.
3. Återställ DNS/HTTP-upplösning och testa backendens health, autentisering och artikelstatus.
4. Invänta separat chefredaktörsgodkännande som uttryckligen anger commit `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93`.
5. Efter godkännandet: endast ansluten adminväg; därefter faktisk HTTP-kontroll av status, rubrik, ingress och fulltext.
6. Huvudspår 3 – Synkronicitetsprotokollet, PR #38 – förblir parkerat tills artikel 2:s godkända version är publicerad och dess publika route kontrollerad LIVE.

## Återkommande hyllning i varje utgåva

Behåll Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; Vasil Ivanov Kunchev, 1837–1873). Levski-underlaget ska länka till National Museum Vasil Levski – Documentary Heritage (https://vlevskimuseum-bg.org/en/documentary-heritage/) och Bulgariens nationalbiblioteks digitala material om Levski's Notebook (https://www.nationallibrary.bg/levski/). Skilj arkivbelagda uppgifter från hyllning och tolkning; inga citat utan kontroll mot originaltext.

---

# Senaste arbetskontroll – 4 december 2026, 02:29 EET

## Aktiv huvudartikel – spår 2: Europas AI-infrastruktur

- **PR #71:** Open / Draft, ej mergad. Aktuell head efter dagens uppdatering: `69aa097e38f29a4c3b797b56c6b1d9f451bb570e`; 68 commits, 2 ändrade filer. GitHub rapporterar `mergeable=true` vid den senaste PR-metadatahämtningen. Ingen rebase/synk har gjorts. Denna version saknar separat chefredaktörsgodkännande. Endast äldre commit `d7a9d7e907f6e3bccfb2a6e212402ca297d06b7a` har dokumenterat versionsbundet godkännande.
- **Artikeltextcommit:** `c0df083970458113d00448f4104dde689e42d6cf`. Endast ACER-källhänvisningen har preciserats till myndighetens rapportlandningssida och fullständiga 2026-rapport; Europeiska rådets primärmeddelande 18 november har lagts till. Ingen sakuppgift eller publiceringskod ändrades.
- **Dossiercommit:** `69aa097e38f29a4c3b797b56c6b1d9f451bb570e`. Dossieret har en ny daterad kontrollnotering med faktisk GitHub-, Render-, Postgres- och route-status.
- **Lombardiet:** ANSA 30 november beskriver minst 60 % av nya datacenters årliga elbehov från förnybara källor; Reuters beskriver upp till 60 % av el som inte produceras på plats. Den officiella II Commission-redogörelsen för PDL 219 är ett tidigare förslag, inte slutlig antagen lagtext. Slutlig lagtext/BURL-publicering/ikraftträdande har inte kunnat fastställas i denna körning. Ingen exakt slutlig procentsats eller rättsverkan ska anges.
- **EuroHPC:** officiell upphandlingssida står Open. Lot 2: 30 december 2026 kl. 17.00; frågor om Lot 2 senast 9 december; Lot 1: 4 februari 2027 kl. 17.00. Ingen tilldelning eller vinnare har identifierats. Källa: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
- **EU:s elnätsöverenskommelse:** Rådets primärmeddelande 18 november bekräftar att överenskommelsen är preliminär och kräver formellt godkännande samt nationellt införlivande inom 18 månader. Tröskeln över 7 MW avser lokalt deltagande/nyttodelning för förnybara energiprojekt, inte datacenterprioritet. Källa: https://www.consilium.europa.eu/en/press/press-releases/2026/11/18/grids-package-council-and-parliament-agree-to-streamline-permitting-for-a-faster-clean-energy-transition/
- **ACER:** 2026 års rapport anger elöverföringsinvesteringar €10,4 md (2019) respektive €30,5 md (2025), 22 % årlig försening i gränsöverskridande projekt och cirka €4 md förlorad samhällsekonomisk nytta per års försening. Kostnaderna gäller elsystemet, inte datacenter ensamma. Källa: https://www.acer.europa.eu/monitoring/energy-infrastructure-2026

## Faktisk teknik- och publiceringsstatus

- **Render-workspace:** My Workspace (`tea-dbjt81flk1mc73a82rg0`). Tjänsterna `folktribunalen` (`srv-dblpumgm7kps73bv55e0`) och `folktribunalen-editorial` (`srv-dblq2r0n74is73cchqh0`) listas aktiva/ej suspenderade och auto-deploy från `main`.
- **Statisk Live-deploy:** `dep-dbt4qddg1s2s738p7bmg`, commit `a43f1579058824a36ccad6245d4616551505431e`, avslutad 16 november 2026 00:24:32 UTC; meddelande “Set Meta Ofcom as current lead story”. AI-infrastrukturdeployen `dep-dbt4nouc6qcc73anq15g` (commit `0df0bf37902287b6bab130d727ec1b862a7bb262`) är deaktiverad.
- **Backend Live-deploy:** `dep-dblq3nafngtc73c0l87g`, commit `6a835783553565f239864a9da7160d9f79f692b2`, avslutad 4 november 2026 21:22:06 UTC.
- **Postgres:** `folktribunalen-db` (`dpg-dblq2fqfngtc73c0h9gg-a`) är `available`, men `ipAllowList=[]`; free-plan-utgång anges till 4 december 2026 21:18:55 UTC. Ingen anslutning eller skrivning har gjorts i denna kontroll.
- **Publik route:** direkt curl 4 december 02:29 EET mot startsidan, AI-artikelns hash-route och backend `/api/health` gav DNS-fel `Could not resolve host`, HTTP 000 / exit 6 för samtliga. Ingen aktuell HTTP-status eller sidtext kan fastställas. Senaste tidigare HTTP-kontroll i dossieret är 1 december: startsida 200; AI-route 200 med fel rubrik/ingresskombination; backend health 503. Detta är inte en LIVE-kontroll av den aktuella artikeln.
- **Adminväg:** frontendens artikeldata är statiska arrayer i `src/app.js`; redaktionell admin kan inte importera PR-fulltext och binda publicering till godkänd commit. Databasvägen är blockerad av tom IP-allowlist. Ingen alternativ publiceringsväg används.

## Återkommande hyllning

- Varje utgåva ska ge plats åt Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och **Vasil Levski (Васил Левски; Vasil Ivanov Kunchev, 1837–1873)**.
- National Museum Vasil Levski anger färre än 200 dokumentenheter skrivna eller undertecknade av honom, cirka 100 handskrivna brev samt ett handskrivet utkast till program/regler för befrielserörelsen. Nationalbibliotekets projekt ger digitaliserat/faksimilmaterial av hans personliga anteckningsbok från de sista två levnadsåren. Källor: https://vlevskimuseum-bg.org/en/documentary-heritage/ · https://www.nationallibrary.bg/levski/ .
- Arkivbelagda uppgifter ska skiljas från hyllning och tolkning. Inga citat tillskrivs Levski utan kontroll mot originalmanuskript. Den tidigare kontrollerade frontendavvikelsen kvarstår: Vasil Levski saknas i det publika hyllningsblocket på `main`; ingen frontendändring har gjorts.

## Köregel och spärr

PR #71 förblir Draft. PR #38 Synkronicitetsprotokollet är fortsatt parkerad och får inte aktiveras. Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering har utförts. Nästa huvudartikel får inte starta förrän exakt aktuell PR #71-commit har separat chefredaktörsgodkännande, gått via ansluten adminväg och den publika route:n därefter har kontrollerats LIVE med korrekt HTTP-status, rubrik, ingress och fulltext.

---

## Senaste arbetskontroll – 3 december 2026, 03:06 EET

### Aktiv huvudartikel – spår 2: Europas AI-infrastruktur

- **PR #71:** Open/Draft, 66 commits, två ändrade filer. Aktuell head efter dagens artikel- och dossieruppdatering: `e08fd4dca2e1874b27eac20450554d3a9c82d02c`. GitHub anger `mergeable=true` efter den senaste hämtningen; PR:n är fortsatt Draft och har inte mergats.
- **Artikeltextcommit:** `bdd6453514d0fdb2fb263493b851a3e74b0565d6`. Den nya ändringen kompletterar Lombardietavsnittet med den officiella II Commission-redogörelsen för PDL 219 och skiljer den från ANSA/Reuters sammanfattningar efter fullmäktigeomröstningen 30 november.
- **Dossiercommit:** `e08fd4dca2e1874b27eac20450554d3a9c82d02c`. Dossieret dokumenterar den nya primärkällan, rättsliga skillnaden, Render-/databasstatus och route-test.
- **Versionsbundet godkännande:** Endast den äldre committen `d7a9d7e907f6e3bccfb2a6e212402ca297d06b7a` har dokumenterat separat chefredaktörsgodkännande. Varken den tidigare 3-decemberversionen eller den nya committen omfattas. PR #71 ska förbli Draft.
- **Lombardiet – materiell källskillnad:** Den officiella II Commission-redogörelsen för PDL 219 godkändes 11 november och återlämnades till rådets presidium 19 november. Den beskriver ett förslag där hela den elförbrukning som inte täcks av lokal förnybar egenproduktion ska säkras genom avtal om förnybar el med överförda och annullerade ursprungsgarantier; redan påbörjade förfaranden föreslås undantagna. ANSA 30 november beskriver minst 60 procent av årligt elbehov; Reuters beskriver upp till 60 procent av el som inte produceras på plats. Kommissionsredogörelsen är inte den slutliga text som fullmäktige antog 30 november. Slutlig antagen lag, promulgation, BURL-publicering och ikraftträdande har inte hämtats. Artikel och dossier anger därför ingen fastställd procentsats eller rättsverkan. Officiell redogörelse: https://www.consiglio.regione.lombardia.it/wps/RLCRLServiceIntegrator/jsp/gea/AllegatoGEA.jsp?url=%2Fs%2Fcrl%2Fd%2Fd%2Fworkspace%2FSpacesStore%2F6deea0f5-4276-4e95-a93d-f84590476a6e%2FPDL_219_Relazione.pdf
- **EuroHPC:** Officiell upphandlingssida kontrollerad 3 december, status Open. Lot 2: 30 december 2026 kl. 17.00; Lot 1: 4 februari 2027 kl. 17.00; frågor om Lot 2 senast 9 december. Gamla utkast och anbud måste återskapas via de nya länkarna. Primärkälla: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en . Agence Europe 27 november bekräftar Lot 2-förlängningen: https://agenceurope.eu/en/bulletin/article/13991/24/ai-gigafactories-eurohpc-postpones-tender-submission-deadline-to-30-december .
- **Render – tjänster:** Workspace My Workspace (`tea-dbjt81flk1mc73a82rg0`) kontrollerad 3 december. Statisk `folktribunalen` och backend `folktribunalen-editorial` är aktiva/ej suspenderade och auto-deployar från `main`. Backendens tjänste-IP-allowlist är `0.0.0.0/0`; detta ska inte förväxlas med databasens separata allowlist.
- **Render – faktiska deploymentposter:** Statisk tjänst senaste Live är `dep-dbt4qddg1s2s738p7bmg`, commit `a43f1579058824a36ccad6245d4616551505431e`, färdig 16 november 2026 00:24:32 UTC; commitmeddelandet är “Set Meta Ofcom as current lead story”. Den tidigare AI-infrastrukturdeploymenten `dep-dbt4nouc6qcc73anq15g`, commit `0df0bf37902287b6bab130d727ec1b862a7bb262`, deaktiverades 16 november 00:24:32 UTC. Backendens senaste Live är `dep-dblq3nafngtc73c0l87g`, commit `6a835783553565f239864a9da7160d9f79f692b2`, färdig 4 november 21:22:06 UTC. Inga nya deployer har utlösts.
- **Postgres:** `folktribunalen-db` (`dpg-dblq2fqfngtc73c0h9gg-a`) har status `available`, men `ipAllowList=[]`; utgångstid 4 december 2026 21:18:55 UTC. Read-only `SELECT 1` nekades 3 december med explicit besked att tom allowlist blockerar den hostade Render MCP-anslutningen. Ingen DB-ändring gjordes.
- **Publik route:** Curl-test 3 december ca 03:06 EET mot startsida, AI-artikelns hash-route och backend `/api/health` gav DNS-fel `Could not resolve host`, exit code 6 för samtliga. Webbläsaröppningarna av samma tre URL:er var otillgängliga. Ingen aktuell HTTP-status eller sidtext erhölls. Senaste tidigare faktiska HTTP-resultat i dossieret är 1 december: startsida HTTP 200; AI-route HTTP 200 men Meta/Ofcom-rubrik och underrubrik över AI-infrastruktur-ingress/brödtext; backend health HTTP 503. Det är inte en godkänd LIVE-kontroll.
- **Publiceringsarkitektur:** Frontendens artikeldata ligger i statiska arrayer i `src/app.js`; admin kan inte importera PR-fulltext och binda publiceringsbeslutet till exakt godkänd commit. Databasvägen är blockerad av tom IP-allowlist. Ingen alternativ publiceringsväg ska användas.
- **Review-kontroll:** PR #71:s GitHub review-submission-lista är tom och inline review threads-listan är tom. PR #71 är Draft; ingen återställning behövdes.
- **PR #73:** Open/Draft på den befintliga dokumentationsgrenen. Aktuell head och mergeability redovisas i PR-metadata; masterplanens statusnotering ska inte användas som ersättning för en ny PR-kontroll.

### Återkommande hyllning – faktisk frontendavvikelse

- Hämtad `src/app.js` på `main` har tidigare kontrollerats: det publika hyllningsblocket innehåller fem namn (Gutenberg, Linné, Voltaire, Sankta Paraskevi och Sankt Charbel) samt en platshållare för ett sjätte namn. Vasil Levski saknas i den faktiska frontendtexten.
- Identiteten Vasil Levski (Васил Левски; Vasil Ivanov Kunchev, 1837–1873) och arkivunderlaget är dokumenterade genom National Museum Vasil Levski och Bulgariens nationalbibliotek: https://vlevskimuseum-bg.org/en/documentary-heritage/ · https://www.nationallibrary.bg/levski/ .
- Ingen frontendändring har gjorts; rättelsen kräver separat godkännande och får inte införas i artikel-PR:n.

### Publiceringsspärr och arbetsordning

Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering har utförts. PR #38 Synkronicitetsprotokollet förblir parkerad. Nästa huvudartikel får inte starta förrän artikel 2 har separat godkännande av exakt aktuell commit, publicerats via ansluten adminväg och kontrollerats LIVE med korrekt HTTP-status, rubrik, ingress och fulltext.

---

## Senaste arbetskontroll – 2 december 2026, 03:09 EET

### Aktiv huvudartikel – spår 2: Europas AI-infrastruktur
- PR #71 är Open/Draft. Efter dagens ändringar: PR-head 39e1ff56d9342651e934b8efff57e639b674a0dd, 62 commits, två ändrade filer. Artikeltextcommit 027ce7309b312f737232bf0012ba3cfae77add42; dossieret har separat uppdaterats i samma Draft-gren. Inget separat versionsbundet chefredaktörsgodkännande finns för den aktuella revisionen.
- Lombardiet: ANSA beskriver minst 60 procent av nya datacenters årliga elbehov från förnybara källor; Reuters beskriver upp till 60 procent av elen som inte produceras på plats via avtal om förnybar el. Slutlig lagtext/BURL-publicering saknas; artikeltexten återger nu båda beskrivningarna och markerar skillnaden. Inget ikraftträdandedatum anges.
- EuroHPC: Agence Europe 27 november bekräftar Lot 2 30 december 2026 och Lot 1 4 februari 2027. Officiell upphandlingssida styrande. Ingen tilldelning har identifierats.
- Publik route: dokumenterad kontroll 1 december ca 08:15 EET: startsida 200; AI-artikelroute 200 men Meta/Ofcom-rubrik och underrubrik med AI-ingress/brödtext; backend /api/health 503. Ny curl-kontroll 2 december gav DNS-upplösningsfel (exit 6) för alla tre URL:er. Ingen LIVE-verifiering.
- Render: listning 2 december visar statisk webbplats och backend aktiva/ej suspenderade, auto-deploy från main. Backend IP-allowlist 0.0.0.0/0; Postgres available men ipAllowList=[] och utgång 4 december 2026 21:18:55 UTC.
- PR-spärr: PR #71 (head 39e1ff56d9342651e934b8efff57e639b674a0dd) och #73 ska förbli Open/Draft. Inget versionsbundet godkännande av dagens revision. Ingen merge, cherry-pick, deploy, DB-ändring, frontendändring eller publicering.
- Nästa steg: hämta slutlig Lombardiet-lagtext/BURL, kontrollera ny PR-head och fortsätt projektens primärkälle- och faktakontroll. Publicering först efter separat godkännande av exakt aktuell commit och via ansluten adminväg; därefter HTTP-status, korrekt rubrik, ingress och fulltext. PR #38 förblir parkerad.

## Aktiva huvudspår

| Nr | Spår | Egen artikel / arbetstitel | Artikeltyp | Status / senaste kontroll |
|---|---|---|---|---|
| 1 | **Palantir och den offentliga makten** | Palantir och den offentliga makten – NHS som stresstest för datakontroll | Granskning | **PUBLICERAD LIVE.** PR #55 mergad; publik route HTTP 200 kontrollerad 13 nov. Daterat NHS-tillägg från 12 nov förbereds separat efter avslutad spår-2-cykel. |
| 2 | **Vem bygger Europas AI-datacenter?** | Vem bygger Europas AI-infrastruktur – och vem betalar elräkningen? | Undersökande granskning | **PR #71 Open/Draft, aktuell head `1a5b802932e3a50d755519045ed0ec970a8308fc`, 40 commits, två filer; 53 primärkällor och 27 oberoende/kompletterande rapporteringskällor.** Chefredaktören har uttryckligen godkänt endast den tidigare versionen `d7a9d7e907f6e3bccfb2a6e212402ca297d06b7a` (50 primärkällor/24 oberoende källor). Fyra senare commits, inklusive EU:s elnätsöverenskommelse och Terna 108/2 GW-avsnitt, omfattas inte av godkännandet. Ingen merge eller LIVE-publicering. DB-allowlist, DNS och den statiska frontendens uteblivna DB-koppling blockerar publicering via nuvarande adminväg. Huvudspår 3 förblir parkerat. |
| 3 | **Synkronicitetsprotokollet** | Synkronicitet i algoritmernas spegel – mellan mening och mekanism | Metod/essä | PR #38 öppen Draft. Komplett första granskningsutkast; kräver reproducerbara observationer, alternativa hypoteser, felkällor och tydlig gräns mellan sammanträffande och kausalitet. Nästa huvudartikel först efter spår 2:s LIVE-kontroll. |
| 4 | **Sofia – staden under staden** | Sofia före Sofia: stadens arkeologiska och religiösa lager | Kulturhistorisk granskning | PR #8 öppen Draft och delutkast. Huvudartikeln behöver musei-/utställningsmaterial och byggnadsarkeologi. Samuils gravtradition ska hållas vid Sankt Achilleios vid Prespasjön; flytta den inte till Sankt Sofia i Sofia utan belägg. |
| 5 | **Europas strategiska råvaror** | Urbergsskölden: Europas råvarusuveränitet, avfall och energiberoende | Granskning | PR #34 och #51 öppna Draft; PR #65 om Kazakstans tungstenprojekt öppet Draft. Skilj CRMA-status, fyndighet, resurs, reserv, tillstånd, finansiering, nätanslutning och faktisk produktion. |
| 6 | **NVIDIA – när aktier blir säkerhet för lån** | NVIDIA som säkerhet: var går gränsen mellan aktiepant och GPU-finansiering? | Finansgranskning | PR #14, #23 och #47 öppna Draft. Den specifika dokumenterade kedjan där NVIDIA-aktier faktiskt pantsätts saknas fortfarande. Skilj aktiepant från GPU-/serverfinansiering och osäkrade konvertibla instrument. |
| 7 | **Det stora och det lilla fängelset** | Libanons kristna mellan två fängelser: Geagea, Gemayel, Syrien och kyrkan | Historisk/politisk granskning | PR #22 och #39 öppna Draft. PR #36 om mordet på Fader Samir Daou är publicerad som separat rätts-/regiongranskning, inte huvudartikeln om Geagea, Gemayel, Syriens närvaro och kyrkans roll. |
| 8 | **Europa: Kyrkorna som överlevde imperierna** | Kyrkorna som överlevde imperierna: Wiesbaden, Warszawa och Prag | Kulturhistorisk serie | Ingen komplett huvudartikel. Byggnadsakter, restaureringsdokument och församlingarnas primärhistorik behöver samlas separat för varje stad; Sofia och Varna är möjliga fortsättningar. |
| 9 | **Fennoskandien – urberget, skogen och hästen** | Fennoskandien: urberg, skog och häst som landskapets infrastruktur | Kulturhistorisk/ekonomisk essä | PR #4, #32, #37 och #43 innehåller delcase; PR #61 om markrätt är separat öppet Draft. Ingen bred huvudartikel ännu; geologi, skogsbruk, markrätt, arkeologi och hästkultur ska hållas samman med separata källserier. |

## Separata projekt och serier

| Projekt | Planerad leverans | Status 17 nov 2026 |
|---|---|---|
| **ODJURET UR DJUPET** | Uppenbarelsebokens odjur ur havet, Storsjöodjuret, Frösöstenen och Peter Thiels egna föreläsningar om Antikrist | PR #28 öppet Draft. Den symboliska parallellen mellan odjuren är central; historisk påverkan får inte påstås utan belägg. Kräver primärtextbaserad kontroll av Thiels föreläsningar, runologisk kontroll av Frösöstenen och källor till Storsjöodjurets folkliga tradition. |
| **Storsjö kapell, Härjedalen – Cladonia/Alex Karp** | Undersök rapporterade cirka 15 000 hektar, fastighetsgränser, fornlämningar, gravar, bronsålderslämningar, depåfynd, samfälligheter och lokala rättigheter | PR #4 och #32 öppna Draft. Ägare och areal är inte fastställda i lagfart/fastighetsregister. Håll helt åtskilt från Storsjön vid Östersund/Frösön. |
| **Skaga kapell** | Åtta delar: ursprung; Johannes Döparens huvud; björnfällarna; silverlöjan; jätten Skagas dotter/Ramunder; offerplatsen; rivningen; återuppbyggnad, brand och återinvigning | **PR #69 Open/Draft:** researchpaket för del 1 samt fem separata Skaga-evidensnoter. Dateringskonflikten 1137/1210 och rivningskonflikten 1825/1826 är dokumenterade; komplett artikelmanus och originalarkivkontroll återstår. |
| **Böckernas väg till Athos** | Sofia, klostren, bokhandel, Zograf och ortodox bildningstradition | PR #26 är separat utkast om 30 000 osmanska dokument och digitalisering. Fyra tidigare utkast som uppgavs ha skapats 5 nov har inte återfunnits med exakta titlar/fulltexter; återskapa dem inte från minnet. Äldre placering: huvudspår SVART HAV, korsreferens RÖD JORD. |
| **Från skrift till storebror** | Skrift, register, statistik, databaser och övervakning som maktens minne | Delutkast PR #21 (realtidsansiktsigenkänning), #41 (Arbetsförmedlingens AI-profilering), #45 (Kelas arbetsplatsövervakning) och #54 (eu-LISA/EES). En sammanhängande huvudartikel krävs; skilj lagstöd, pilot, faktisk drift och tillsyn. |

## Redaktionell portföljstyrning

FOLKTRIBUNALEN är en flerområdesredaktion, inte en breaking-news-feed. Hormuz är en separat bevakningsström och får inte automatiskt tränga undan kultur, historia, framtid, ekonomi, regionala reportage eller de nio huvudspåren.

- Håll en aktiv huvudartikel åt gången i formell gransknings- och publiceringskö.
- Parallell källinsamling får ske som evidensnotering, inte som en andra aktiv huvudartikel.
- Varje dagskörning ska föra minst ett icke-Hormuz-spår framåt när artikelordningen tillåter det.
- Välj portföljspår genom rotation och tid sedan senaste konkreta leverans, inte genom nyhetsvolym.
- Små nyhetssignaler blir daterade, källänkade notiser eller tilläggsförslag; de startar inte automatiskt en full omskrivning.
- Alla leveranser förblir utkast tills chefredaktören uttryckligen godkänner just den artikeln.

### Övriga portföljspår och parkerade ärenden

- **Frölunda – ortnamnshistoria:** PR #74 Open/Draft (researchpaket 19 nov, 10 filer, 425 tillägg; 3 Frölunda-evidensnoter, 4 Hormuz-noter, 1 GAS HUSKY-not och daglig logg). Paketet skiljer Västra Frölunda/Frølanda 1436 från Östra Frölunda/Frølvnda songh 1402; originalbrev, 1550 års jordebok och de två 1313-hänvisningarna återstår att kontrollera. Kandidat för senare artikel, inte aktiv huvudartikel. Börja i originalbelägget **Frølanda 1436** och följ formerna genom 1500-talet, 1550 års Frölunda och 1886 års Västra-tillägg. Isofs tolkning är standardutgångspunkt: frö i betydelsen fruktbar/frodig + land, med senare -lunda-utveckling. Jämför Frösön, Fröslunda, Frösåker och Fröseke. Håll Västra och Östra Frölunda åtskilda; Frølvnda 1402 är ett separat belägg. 1313 får bara nämnas som möjlig parallell om identifikationen kan styrkas. Gudad namnshypotes får inte användas som slutsats utan originalkällestöd.
- **Cypern:** egen kulturhistorisk serie med Palaipafos och övergången från lokala fruktbarhetskulter till Afroditekulten; Geroskipou/Hieros Kipos; Asklepieion i Nea Pafos; Kungagravarna; och Commandaria. Pröva varje samband mot arkeologiska och textuella belägg; förutsätt inte obruten kultkontinuitet.
- **Varna och Svartahavsområdet:** separat regional bevakning om historia, kulturarv, stadsmiljö, kyrkor och regional utveckling. Koppla till Sofia och Svartahavsserien utan att slå ihop separata artiklar.
- **Framtid och teknik:** AI, infrastruktur, samhällsförändring, framtidsscenarier och teknikens konsekvenser ska vara ett eget återkommande spår, inte bara reaktioner på dagsnyheter.
- **Parkerade draft-ärenden:** PR #61 (SOU 2026:58/markrätt), #59 (Norrsundet/SMR), #58 (JEF:s nordliga flottor), #57 (retrospektiv ansiktsigenkänning), #53 (Hormuz-incidentuppföljning) och #52 (Siemens Energy/AI-elnät) är öppna granskningsärenden. De får inte tränga sig före den aktiva huvudartikelordningen. PR #65 om Kazakstans tungstenprojekt hör till huvudspår 5 och ligger som Draft. PR #10 om USA:s kongress och PR #7 om Palantirs kvartalsrapport ligger i nyhetsbevakningen som Draft-underlag. PR #12 är inte ett Gripen-utkast.
- **Hyllningskontroll:** Identiteten är fastställd som **Vasil Levski (Васил Левски; Vasil Ivanov Kunchev, 1837–1873)**. National Museum Vasil Levski dokumenterar hans cirka 100 handskrivna brev och hans handskrivna program-/regelutkast för befrielserörelsen; Bulgariens nationalbibliotek bevarar och digitaliserar hans anteckningsbok. Hyllningen ska knytas till nationell frigörelse, medborgerligt och kulturellt arv. Använd inga tillskrivna citat utan kontroll mot originaltext. Källor: https://vlevskimuseum-bg.org/en/documentary-heritage/ · https://www.nationallibrary.bg/levski/


- **Religion, folk och tradition – researchbank:** PR #69 innehåller Skaga-kapellpaketet och separata evidensnoter. Dessa är källunderlag, inte en andra aktiv huvudartikel. Skaga del 1 kräver fortsatt originalarkivkontroll innan komplett artikel kan läggas i godkännandekön.
## Nyhetsuppdatering – 23 november 2026

### Hormuz och sjöfarten
UKMTO Advisory 217-26, daterad 22 november kl. 14:25 UTC, beskriver en rapporterad incident mellan en tanker och militära styrkor i Omanbukten. Den är klassificerad som **Advisory**, inte Attack, och innehåller ingen uppgift om träff, projektil, skada, personskada eller miljöpåverkan. Håll den separat från UKMTO 214–216 nära Khasab den 20–21 november; 215/216 kan avse samma tanker och ska inte räknas som två säkert identifierade fartyg.  
Källa: https://www.ukmto.org/-/media/ukmto/products/20261122_ukmto_-advisory_217-26.pdf

### Maktförskjutningen i USA:s kongress
Efter Chuck Hubbards seger över Virginia Foxx i North Carolinas femte distrikt har demokraterna säkrat minst **258 av 435 platser** i representanthuset; fyra valkretsar återstår att kalla. Den inkommande senatsmajoriteten är **56–44**. Den 120:e kongressen tillträder 3 januari 2027; den sittande 119:e kongressen behåller sina nuvarande mandat fram till dess. H.R. 2347, as amended med BAAJA/SA 6883, passerade senaten 62–33 den 19 november men är ännu inte lag och väntar på representanthusets behandling.  
Källor: https://apnews.com/article/721096a4d9ba2cd68683692361798cdb · https://www.reuters.com/world/us/north-carolina-win-gives-democrats-biggest-us-house-majority-since-early-1990s-2026-11-22/ · https://www.senate.gov/legislative/LIS/roll_call_votes/vote1192/vote_119_2_00270.htm

### Palantir – Q3, DOJ och Karps Form 144
Q3 2026 redovisade 2,313 miljarder USD i intäkter, 984 miljoner USD i USA:s kommersiella intäkter, 953 miljoner USD från amerikanska myndighetskunder och 4,9 miljarder USD i RPO. DOJ:s åtal mot Igor D’iu är en separat säkerhetshändelse; DOJ namnger inte Palantir i pressmeddelandet, medan Reuters identifierar bolaget. Den 20 november lämnade Alexander Karp dessutom in en Form 144 om en **föreslagen** försäljning av 585 000 aktier, med ett angivet sammanlagt marknadsvärde på 85 900 756,50 USD. Form 144 visar en föreslagen försäljning, inte att affären genomförts.  
Källor: https://www.sec.gov/Archives/edgar/data/1321655/000195004726011411/xsl144X01/primary_doc.xml · https://www.reuters.com/legal/litigation/us-department-of-justice-charges-russian-targeting-palantir-foreign-agent-2026-11-18/ · https://investors.palantir.com/files/2026%20Q3%20PLTR%2010-Q.pdf

### Svenska Gripen över Polen
Försvarsmakten bekräftar en flera timmar lång insats natten till 20 november med svenska Gripen, polska F-16 och nederländskt tankflyg. Polens försvarsministerium redovisar tre nedfallsplatser och att en Ch-101 identifierats vid Nowy Lipowiec. Polens operativa befälhavare uppger i Rzeczpospolita att CAOC Uedem utfärdat ett villkorat eldtillstånd; en svensk pilot försökte följa ett objekt som preliminärt bedömdes vara en Kh-101 men avlossade inget skott eftersom positiv identifiering inte kunde göras i det svåra vädret. Det senare är en attribuerad uppgift från befälhavaren genom sekundär rapportering, inte en detalj i Försvarsmaktens svenska pressmeddelande.  
Källor: https://www.mynewsdesk.com/forsvarsmakten/pressreleases/swedish-jas-gripen-in-allied-air-defence-operations-over-poland-3479554 · https://www.gov.pl/web/obrona-narodowa/wicepremier-w-kosiniak-kamysz-o-naruszeniu-polskiej-przestrzeni-powietrznej · https://www.rp.pl/konflikty-zbrojne/art45521881-pilot-mial-zgode-nato-na-zestrzelenie-rosyjskiego-pocisku-wiadomo-dlaczego-nie-strzelil

**Samlad status:** uppgifterna ovan är daterade bevakningsuppdateringar och evidensnoter. De är inte nya huvudartiklar och ändrar inte den fastställda huvudartikelordningen.

## Aktuella nyhetsspår

| Spår | Artikelvinkel | Status 17 nov 2026 (historisk ögonblicksbild) |
|---|---|---|
| **Hormuz och sjöfarten** | Hormuz: två UKMTO-varningar, separata minepåståenden och en växande energirisk | IMO:s officiella pressbriefing 11 nov anger **mer än 130 verifierade attacker** och minst 25 döda sjömän sedan 28 feb. En FN-briefing 14 nov, återgiven av Al Jazeera, anger att IMO följde **136 säkerhetsincidenter** 1 mar–11 nov, varav 35 i oktober och 10 i november; behåll skillnaden mellan IMO:s offentliga formulering “attacker” och den senare rapporterade incidenträkningen “incidenter”. UKMTO Warning 207-26 (16 nov 05:58 UTC): utgående tanker rapporterad träffad av okänd projektil, maskinrumsbrand, besättningen redovisad. Warning 208-26 (16 nov 19:00 UTC): separat tredjepartsrapport om tanker 7 nautiska mil norr om Khasab, obrukbart fartyg och maskinrumsbrand, besättningen uppgavs säker. Iranska flottans separata minepåståenden är inte oberoende bekräftade och får inte kopplas till UKMTO-varningarna utan belägg. Al Jazeera 17 nov rapporterar även drönarlarm vid Khor Mor i irakiska Kurdistan; ingen omedelbar träff eller skada rapporterades från den senaste överflygningen. PR #69 innehåller tre separata Hormuz-evidensnoter. Källor: https://www.imo.org/en/mediacentre/pressbriefings/pages/imo-secretary-general-calls-for-enforcement-of-maritime-rules.aspx · https://www.ukmto.org/-/media/ukmto/products/20261116-ukmto_warning_207-26.pdf · https://www.ukmto.org/-/media/ukmto/products/20261116-ukmto_warning_208-26.pdf · https://www.aljazeera.com/news/2026/11/17/tankers-hit-in-strait-of-hormuz-as-drone-raises-alarm-at-iraq-gas-field |
| **Svarta havet / Varna** | BETUL 8 sjönk i Bulgariens ekonomiska zon | 16 nov kapsejsade/sjönk BETUL 8 cirka 40 nautiska mil från Kap Kaliakra med 3 000 ton vete ombord. Bulgariens transportministerium uppgav att samtliga 12 turkiska besättningsmedlemmar räddades. Reuters hänvisar till maritima säkerhetskällor för uppgiften om sjödrönare; ansvarig aktör och exakt angreppsmetod är inte fastställda i den officiella bulgariska information som kontrollerats. PR #69 har separat evidensnot. Håll händelsen åtskild från Sulina-incidenterna 13–14 nov. Källa: https://www.reuters.com/world/cargo-ship-sinking-black-sea-off-bulgaria-says-transport-ministry-2026-11-16/ |
| **Maktförskjutningen i USA:s kongress** | Demokraterna tar båda kamrarna – men maktskiftet sker först i januari | AP har kallat Demokraternas seger i både representanthuset och senaten i mellanårsvalet 3 nov. Reuters återgav 11 nov en preliminär fördelning på 55–44 i senaten med en plats olöst och 254–168 i representanthuset med 13 lopp ännu ej avgjorda. Den sittande 119:e kongressen arbetar fortfarande: Reuters rapporterade 17 nov att den republikanskt ledda senaten bekräftade Daniel Domenico till 10th Circuit med 51–46. Senatens H.R. 2347-omröstningar 9–10 nov (73–25 och 62–21) var procedursteg, inte slutligt antagande av BAAJA. Källor: https://apnews.com/article/f126e12e05b579a327b98481c0ae2226 · https://www.reuters.com/world/us/democrat-scott-colom-defeats-incumbent-cindy-hyde-smith-cnn-projects-2026-11-11/ · https://www.reuters.com/legal/government/us-senate-elevates-judge-appointed-in-trumps-first-term-to-appeals-court-2026-11-17/ · https://www.senate.gov/legislative/LIS/roll_call_votes/vote1192/vote_119_2_00258.htm |
| **Palantirs kvartalsrapport** | Q3: snabb tillväxt, USA-koncentration och offentliga kontrakt | SEC:s Form 10-Q för kvartalet till 30 sep lämnades in 3 nov. Intäkterna var 2,313 md USD mot 1,181 md USD motsvarande kvartal 2025 (+96 %). USA stod för 1,937 md USD (cirka 84 %) och övriga marknader 376 MUSD. Bolagets Q3-kommunikation anger USA:s kommersiella intäkter 984 MUSD och USA:s myndighetsintäkter 953 MUSD. Siffrorna är bolagsrapporterade; bevaka kundkoncentration, kontraktens faktiska leverans och offentlig sektors beroende. Källor: https://www.sec.gov/Archives/edgar/data/1321655/000132165526000048/pltr-20260930.htm · https://www.reuters.com/technology/palantir-tops-third-quarter-revenue-estimates-strong-ai-software-demand-2026-11-02/ |
| **Europas AI-infrastruktur** | Vem bygger Europas AI-infrastruktur – och vem betalar elräkningen? | PR #71 är Open/Draft, aktuell commit `ef997a8361fecdaf14af63972f2813f1a0a6a2ea`. 19 nov-kontrollen har lagt till Sveriges bemyndigande om upp till 50 miljoner euro och skiljt den statliga noden från AI Gigafactory Northerns ännu ej valda svenska plats. Norgeavsnittet skiljer regeringens 800 MW från E24:s 868 MW och noterar E24:s avrundning av Lefdal 63/63,8 MW. EuroHPC är fortsatt Open; NVE:s senaste offentliga status är ännu inte slutligt avgjord. Ingen tilldelning eller svensk plats är fastställd. PR #71 kräver separat godkännande av exakt commit. Källor: https://www.uniper.energy/system/files/2026-11/Uniper_Capital%20Markets%20Day%20Presentation_November_2026.pdf · https://www.ebrd.com/home/news-and-events/publications/economics/transition-reports/transition-report-2026-27/chapters.html · https://e24.no/naeringsliv/i/0vE68o/nscale-prosjekt-slipper-stroemfrys · https://www.nve.no/nytt-fra-nve/nyheter-energi/nve-gir-nscale-varsel-om-tvangsmulkt/ · https://press.telia.se/news/telia-och-europeiska-teknikledare-bildar-ai-gigafactory-northern-med-sikte-paa-en-ny-saeker-ai-infrastruktur-515055 |
| **Svenska Gripen över Polen** | Fyra timmar över Polen – Gripens uppdrag, tankflyget och Natos luftförsvar | Senaste enskilda patrulluppgift är 3 nov: Polska generalstaben uppgav över fyra timmars patrull-/skyddsuppdrag med tankflyg AA-332 MMF19; antal Gripen offentliggjordes inte. Sveriges regeringsbesked 30 sep anger att insatsen startade i oktober och att flygplanen huvudsakligen baseras i Sverige med en mindre framskjuten närvaro i Polen. Patriotinsatsen från december är separat. Ingen ny specifik patrullhändelse har identifierats 17 nov. Källor: https://www.government.se/press-releases/2026/09/sweden-to-provide-combat-aircraft-for-nato-operation-in-poland/ · https://defence24.pl/sily-zbrojne/tej-nocy-szwedzi-chronili-polskie-niebo-wspieral-je-tankowiec-nato |
| **Meta/Ofcom och Genève/autonoma vapen** | Två separata publiceringsavvikelser | PR #56 och PR #66 är mergade, men ingen separat artikelbunden LIVE-godkännandehandling har påträffats. Meta/Ofcom finns i senaste Render-deployens förstasida; Genève finns i senare main-commits men inte i senaste kontrollerade live-deploy. Båda kräver chefredaktörens uttryckliga beslut om fortsatt publicering eller tillbakadragande. |
## Återkommande hyllning i varje utgåva

- **Johannes Gutenberg** – tryckkonst och spridning av skrift.
- **Carl von Linné** – vetenskaplig klassifikation och naturkunskap.
- **Voltaire** – filosofi, kritik och bildning.
- **Sankta Paraskevi** – andligt och kulturellt arv.
- **Sankt Charbel** – andligt och kulturellt arv.
- **Vasil Levski (Васил Левски; Vasil Ivanov Kunchev, 1837–1873)** – Bulgariens “Apostel för frihet”, revolutionär organisatör och bärare av ett dokumenterat nationellt och medborgerligt arv. National Museum Vasil Levski beskriver hans handskrivna brev och hans program-/regelutkast för befrielserörelsen; National Library of Bulgaria bevarar hans anteckningsbok. Använd inga tillskrivna citat utan kontroll av originaltext. Identiteten är fastställd; namnet skrivs **Vasil Levski**, inte “Vasilevski”. Källor: https://vlevskimuseum-bg.org/en/documentary-heritage/ · https://www.nationallibrary.bg/levski/

## Nästa arbetsordning

1. **Huvudspår 2 fortsätter som enda aktiva huvudartikel.** PR #71 har en komplett, rensad artikeltext och separat dossier med faktaläge 19 november: Sverige/EuroHPC, Norge/E24, NVE/Nscale, AI Gigafactory Northern, BNEF, Uniper och EBRD. Exakt commit `ef997a8361fecdaf14af63972f2813f1a0a6a2ea` väntar på separat uttryckligt chefredaktörsgodkännande.
2. **Publiceringsvägen:** Render-arbetsytan är identifierad och tjänsterna/deployhistoriken är lästa. Databasen är `available` men `ipAllowList=[]`; read-only `SELECT 1` nekas av den hostade Render MCP-anslutningen. Fortsätt med lokal Render MCP eller en uttryckligen betrodd klient-IP. Adminens health/login/article-status är ännu inte testad end-to-end.
3. **Frontendavvikelsen:** rätta kort-/slug-mismatchen för AI-artikeln via kontrollerad redaktionell ändring. Meta/Ofcom och Genève/autonoma vapen förblir separata publiceringsärenden tills chefredaktören avgör deras status.
4. **Efter godkännande:** publicera den godkända PR #71-versionen via redaktionens admin, invänta Render och kontrollera faktisk publik route med HTTP-status samt korrekt rubrik, ingress, fulltext och källor. Ingen nästa huvudartikel före denna kontroll.
5. **Nästa huvudartikel:** först när huvudspår 2 visas korrekt LIVE öppnas huvudspår 3 – Synkronicitetsprotokollet, PR #38. Därefter följer huvudspår 4–9 i fastställd ordning.
6. **Sidospår:** PR #69:s Skaga- och evidenspaket får användas som researchbank, men Skaga blir inte en andra aktiv huvudartikel. Cypern, Frölunda och Varna/Svarta havet fortsätter som källnoter när de inte stör huvudartikelordningen.

## Redaktionell standard

- Primärkällor först: myndighetsbeslut, lagtext, domar, avtal, bolagsregister, upphandlingar, årsredovisningar, prospekt och originaldata.
- Oberoende källor ska pröva primärkällornas uppgifter; pressmeddelanden är avsändarens uppgifter, inte automatiskt oberoende bevis.
- Märk varje central uppgift som **belagt faktum**, **partsuppgift**, **analys** eller **obekräftad hypotes**.
- Ange datum, metod, källans begränsningar, öppna frågor och rättelser.
- Ge berörda parter möjlighet att bemöta konkreta uppgifter.
- Skilj Storsjö kapell i Härjedalen från Storsjön vid Östersund/Frösön.
- Varje artikel ska innehålla artikeltyp, rubrik, ingress, komplett text, primärkällor, oberoende källor, bildförslag, faktakontroll, öppna frågor och status.
- Ingen automatisk publicering. Varje artikel måste uttryckligen godkännas av chefredaktören och kontrolleras på faktisk publik route efter publicering innan nästa artikel påbörjas.

## Historisk redaktionsinventering – 12 november 2026 (statusen nedan är supersederad av uppdateringen ovan)

- **PR #55:** huvudspår 1, Palantir och den offentliga makten. Komplett utkast med ingress, huvudtext, primärkällor, oberoende rapportering, bildförslag, faktakontroll och öppna frågor. Draft, inte godkänt och inte publicerat.
- **PR #33:** äldre Palantir/NHS-version stängd som supersederad av PR #55.
- **PR #7:** separat aktuellt nyhetsspår om Palantirs Q3, molnåtagande, kundfordringar och offentliga kontrakt. Draft.
- **PR #42:** separat granskningsutkast om Palantirs kontakter kring GP-journaler. Draft; håll lobbying åtskild från faktisk dataintegration.
- **PR #36:** Fader Samir Daou-artikeln är mergad till `main` och finns i Render-live-versionens bundle `f52a144...` med publiceringsdatum 11 november 2026. Route: `#/artikel/samir-daou-jbeil`. Den är separat från huvudspår 7:s historiska artikel.
- **PR #10:** USA:s kongress och maktförskjutningen. Draft.
- **PR #16:** Breaking Watch-täckningsmatris uppdaterad 12 november. Draft.
- **PR #38:** Synkronicitetsprotokollet. Draft.
- **PR #34:** Urbergsskölden/CRMA. Draft.
- **PR #47:** NVIDIA:s bolagsstyrning och exportkontroller. Draft; aktiepantkedjan saknas fortfarande.
- **PR #4 och #32:** Storsjö kapell/Cladonia, separata utkast som kräver fortsatt fastighets- och fornlämningskontroll.
- **PR #53:** Hormuz-uppföljning med fyra rapporter och skilda bevislägen. Draft.
- **PR #1:** arkiv/dokumentbank med 26 äldre utkast; får inte batch-mergas.
- Fullständigt artikelpaket krävs för varje artikel: artikeltyp, rubrik, ingress, komplett sammanhängande text, primärkällor, oberoende källor, bildförslag, faktakontroll, öppna frågor och tydlig status.

## Hormuz – teknisk publiceringsstatus 13 november 2026

- PR #62 (JMIC 113 och UKMTO 201–204) och PR #63 (koppla uppdateringen till publicerad artikeltext) är mergade till `main`.
- Render statisk tjänst visar deployment `dep-dbr6iilg1s2s73fiq0v0`, commit `f873ebfa9fbe637ad74dd7db662496c714090004`, status `live`, avslutad 13 november kl. 01.35.25 UTC.
- `src/app.js` på `main` innehåller den fullständiga Hormuz-texten, JMIC Advisory Note 113 och fyra separata UKMTO-poster 201–204. Detta bekräftar att källkoden för den aktuella versionen innehåller uppdateringen.
- Direkt route-/HTTP-kontroll av `https://folktribunalen.onrender.com/#/artikel/hormuz-sjofart` kunde inte slutföras i denna körning: webbläsarhämtningen rapporterade att hosten inte var åtkomlig. Status är därför deployment LIVE och kodinnehåll kontrollerat, men den faktiska publika route-visningen är ännu inte direkt kontrollerad.
- Databasens ID är `dpg-dblq2fqfngtc73c0h9gg-a`, status `available`, men `ipAllowList=[]`. En ny read-only `SELECT 1` nekades med det exakta felet att databasen blockerar alla externa anslutningar eftersom IP-allowlisten är tom. Render anger lokal Render MCP eller en uttryckligen betrodd klient-IP under Networking; ingen öppen `0.0.0.0/0`-regel används.
- Redaktionell backend `folktribunalen-editorial` kör fortfarande deployment från 4 november, commit `6a835783553565f239864a9da7160d9f79f692b2`. Admin/API-flödet och `DATABASE_URL` är inte testade end-to-end. Ingen databaspost för Hormuz-fullversionen har skrivits.

## Faktaläge och arbetslogg – 9 november 2026, 09.05 Europe/Sofia

- **IMO:** den aktuella officiella incidentlistan anger 130 bekräftade incidenter och 25 dödsfall per 6 november. Den listar ett fartyg som VIEILA (IMO 9234654), men VesselFinder och Rynda anger samma IMO-nummer som VIEIRA, råoljetankfartyg under Vanuatus flagg. Detta är en olöst namn-/registeravvikelse; texten använder IMO-numret tills flaggstatskontroll är möjlig.
- **VIEIRA/VIEILA och UKMTO 197-26:** IMO:s datum och position 5 november, 16 NM öster om Khasab, matchar UKMTO 197-26 starkt. UKMTO namngav inte fartyget och IMO-sidan anger inte varningsnumret.
- **Huda:** ClassNK bekräftar registerposten HUDA, IMO 9197088, bulkfartyg under St Kitts och Nevis. CENTCOM:s uppgift om iranskt hamnbesök och blockadbrott är fortsatt en partsuppgift. AIS-ögonblicksbilden visar Sohar som senaste registrerade hamnanlöp före positionen den 5 november, men är inte en fullständig färdjournal.
- **Irak:** Reuters 8 november återger utrikesminister Fuad Husseins uppgift om en förståelse med USA för irakisk export via en sjöfartsled nära Oman. Ingen offentlig avtalstext eller verifierad operativ korridor har identifierats.
- **Iran:** Reuters 9 november återger en anonym IRGC-flottkälla om förstörda navigationshjälpmedel och inga obehöriga passager under natten. Ansvarig aktör, tidpunkt och effekt är inte oberoende fastställda.
- **LNG:** Edison uppger 38 laster, cirka 5 bcm, under force majeure till 31 december och 27 ersatta per 27 oktober. Edisons webbsida är daterad 27 oktober, men pressmeddelandets brödtext har dateline 28 september; datumskillnaden redovisas.
- **JMIC Update 112:** en sekundär återgivning uppger 177 incidenter och Huda kopplad till 198-26. Den ursprungliga PDF-filen på UKMTO:s webbplats har inte kunnat granskas direkt i denna körning; dessa detaljer används inte som självständigt bekräftad primärfakta.
- **Publik webbplats:** Render statiska tjänst folktribunalen visar deployment dep-dbo6g9rrjlhs73ai5500 som live, commit 8e46f91e643be55cce6afed9ed6d05d5c9aae707, avslutad 8 november 12.16.54 UTC. Den publika huvudversionen är kort (fyra huvudstycken). Den nya fullständiga texten finns i PR #48 och är inte publicerad.
- **Nästa steg:** chefredaktören granskar fullversionen i PR #3. Efter uttryckligt godkännande kan den ersätta kortversionen på den publika sajten. Därefter kontrolleras den faktiska sidan; först därefter går redaktionen vidare till Gripen över Polen.

- **Källredigering 09.12:** UKMTO:s Weekly Overview No. 14 är nu integrerad i artikelns brödtext med tydlig skillnad mellan veckotalet (11 rapporterade attacker under perioden till 4 november) och IMO:s kumulativa 130 bekräftade incidenter. Reuters om Task Force Iron Gate är flyttad till kompletterande källor; primärkällor och oberoende källor är nu separerade.

- **Källkomplettering 09.18:** WAM:s officiella nyhetsbyråsida om räddningen av 22 personer och den officiella JMIC Update 112-PDF:en har lagts in i primärkällförteckningen med tydlig notering om att sidorna inte kunde hämtas direkt i denna kontroll. AP och en sekundär återgivning används endast som komplettering; JMIC:s 177-tal och Huda-koppling behandlas inte som självständigt bekräftade fakta.

- **UKMTO Overview No. 14, primärkontrollerad 09.24:** rapporten anger 96 incidenter rapporterade till UKMTO i Hormuzsundet sedan 28 februari, 155 Iran–USA-konfliktrelaterade incidenter YTD i hela VRA, 11 attacker under rapportveckan (8 i sundet, 3 i Persiska viken), 3 fartyg som fortsatte, 5 som behövde assistans och 3 som sjönk. Den anger 170 utgående och 155 inkommande passager för de senaste sju dagarna, inklusive AIS-baserade och USA-uppgivna faciliterade passager; omkring 65 procent under förkonfliktnivån. Dessa UKMTO-mått hålls isär från IMO:s 130 bekräftade incidenter och JMIC:s sekundärt återgivna 177.


## Arbetslogg – 10 november 2026

- **Hormuz fullversion:** uppdaterad i PR #3, commit `b91bcba0111c32cc62dbbcba2bfb24dc12b05946`. Tillagt Reuters 10 november om 31 utgående lastade LNG-tankfartyg i oktober (23 Qatar, åtta UAE) och separat Kpler-mått om 42 lastningar mot 27 i september. Detta märks som partiell LNG-återhämtning, inte generell återöppning.
- **JMIC Update 112:** original-PDF direkt granskad. Faktakontrollen korrigerad så att HUDA/UKMTO 198-26 anges som JMIC:s regionala korsreferens baserad på CENTCOM:s identifiering, inte som oberoende teknisk verifiering. Öppen fråga kvarstår om flaggstat/rederi kan bekräfta identitet och färd.
- **IMO:** texten använder den senaste publicerade incidentlistan per 9 november: 131 bekräftade incidenter och 25 dödsfall. IMO-rådets tidigare 130 verifierade attacker hålls som ett separat mått.
- **Saudi East-West-pipeline:** uppgiften om träff 9 november är fortfarande en saudisk partsuppgift som återgivits av Reuters/Financial Times; ingen oberoende teknisk skadeverifiering har identifierats.
- **Arkiv:** PR #1:s 26 artikelutkast har inventerats i `editorial/research/2026-11-10-archive-draft-inventory.md`. Den 27:e filen i PR #1 är en täckningsmatris, inte ett artikelutkast. PR #1 förblir draft och får inte batch-mergas.
- **Godkännandestatus:** PR #3 är fortsatt open/draft/unmerged. Ingen fullversion har godkänts eller publicerats. Den separat godkända kortversionen ligger kvar på den statiska webbplatsen.


## Arbetslogg – 11 november 2026

- **Hormuz – versionsordning rättad:** kanonisk artikeltext är editorial/drafts/2026-11-05-hormuz.md. Filen 2026-11-06-hormuz.md är uttryckligen märkt som arkiverad arbetsversion med bevarade käll-/arbetsnoteringar, inte som den kanoniska artikeln. PR #3:s beskrivning ska följa samma filordning.
- **Chefredaktörsbeslut:** grundversionen av fulltexten godkändes uttryckligen 10 november. Tilläggen om UKMTO 201-26 och ADNOC den 10 november samt IMO 133/25, Reuters 11 november och ORLEN-avtalet har tillkommit efter det beslutet och är därför inte godkända. PR #3 ska ligga kvar som draft tills den uppdaterade helheten fått ett separat beslut.
- **IMO primärkontrollerad:** IMO:s officiella sida anger 133 bekräftade incidenter och 25 döda sjömän med lägesdatum 10 november; föregående ögonblicksbild 9 november angav 131. Den aktuella listan visar bland annat NAVIG8 MACALLISTER (7 nov, 8 NM nordväst om Khasab), HUDA (7 nov, 17 NM från Omans kust) och GRIT (3 nov, 14 NM nordost om Lima). IMO-sidan kopplar inte uttryckligen dessa poster till UKMTO-varningsnummer. Källa: https://www.imo.org/en/mediacentre/hottopics/pages/middle-east-highlighted-incidents.aspx
- **Reuters 11 november:** Brent $92,53 och WTI $86,71 kl. 04.20 GMT; Washington Institute:s räkning 37 fartygsangrepp i oktober. Håll detta institut-/Reuters-mått åtskilt från IMO:s 133 bekräftade incidenter. Källa: https://www.reuters.com/business/energy/oil-rises-two-month-low-hormuz-shipping-attacks-offset-iran-truce-hopes-2026-11-11/
- **ORLEN primärkälla:** Regulatory Announcement No. 39/2026, 10 november, bekräftar uppsägning av ett av två QatarEnergy-avtal: 1 mtpa, cirka 15,3 TWh, uppskattat värde 570 miljoner euro för 2026, 60 dagars fortsatt avtalsverkan. Det andra avtalet med upp till 1 mtpa till 2034 fortsätter. Reuters ger oberoende rapportering. Källor: https://www.orlen.pl/en/investor-relations/reports-and-publications/regulatory-announcements/2026/03/Regulatory-announcement-no-39-2026 · https://www.reuters.com/business/energy/polands-orlen-ends-long-term-qatarenergy-lng-contract-over-delivery-failure-2026-11-10/
- **UKMTO 201-26:** Reuters återger UKMTO:s uppgift om tankerträff nordost om Lima den 10 november. UKMTO:s dynamiska Recent Incidents-sida visade 0 rapporter vid kontroll 11 november; den ursprungliga posten gick inte att hämta direkt. ADNOC:s separata fartygsskada är direkt bekräftad via WAM/bolagsuttalande. De två händelserna får inte slås ihop.
- **Nytt Östersjö-/energisäkerhetsspår:** Reuters rapporterade 11 november brand i Ust-Luga efter drönarattack, tre skadade enligt regionguvernören; Reuters kunde inte omedelbart verifiera guvernörens uppgifter. Separat uppger branschkällor att rysk raffinaderikapacitet minskat omkring 30 procent sedan slutet av oktober. Loggas som framtida researchsignal för Fennoskandien/energi, inte som Hormuz-incident. Källor: https://www.reuters.com/world/drone-attack-causes-fire-russias-baltic-sea-port-ust-luga-governor-says-2026-11-11/ · https://www.reuters.com/business/energy/recent-ukrainian-attacks-have-reduced-russias-oil-processing-capacity-by-30-2026-11-10/
- **GitHub/PR #3:** branch approval/hormuz-2026-11-06 är 75 commits före och 17 bakom main; compare-status diverged, GitHub anger mergeable: false. PR #3 ligger draft och är inte mergad. Branchen måste synkas/reconcileras innan merge, utan att någon ej godkänd artikeltext förs till LIVE.
- **Render:** databasen available, men ipAllowList: []; read-only SELECT 1 nekas av extern hosted connection. Backendens senaste live deployment är 4 november; publik statisk tjänsts senaste live deployment är 8 november. Ingen databaspost för fullversionen har skrivits.


## Teknisk redaktionsuppdatering – 11 november 2026

- PR #3 stängdes som supersederad efter att dess branch visat 80 commits före och 17 bakom main samt mergeable=false.
- En ny, synkad granskningsgren skapades från aktuell main: editorial/hormuz-2026-11-11-reconciled. PR #48 innehåller endast tre fokuserade filändringar: masterplanen, kanonisk Hormuz-fulltext och arkivfilen.
- PR #48 jämförs med main som ahead by 3, behind by 0; GitHub rapporterar mergeable=true. PR #48 är fortsatt draft eftersom tilläggen 10–11 november inte har godkänts.
- Den ursprungliga chefredaktörskommentaren i PR #3 finns kvar och länkas i PR #48. Ingen merge, publicering eller LIVE-ändring har gjorts.


## Prioritetskorrigering – 11 november 2026

Chefredaktörens korrigering: **Hormuz är prioritet 6.** Tidigare formuleringar i denna masterplan som placerade Hormuz först eller som nästa artikel var felaktiga och ersätts av denna prioritetsordning. Prioritet 1–5 ska genomföras före Hormuz i den tidigare beslutade inbördes ordningen. Hormuz grundversionens godkännande kvarstår, men det ändrar inte artikelns köplats; tillägg daterade 10–11 november är fortfarande inte godkända. Ingen artikel efter Hormuz påbörjas före faktisk LIVE-kontroll när Hormuz väl når sin tur.


## Publiceringsbeslut och uppföljning – 11 november 2026

- Chefredaktören godkände uttryckligen den samlade Hormuz-fullversionen efter att ha fått se den uppdaterade helheten och därefter gett klartecken: “Klart kör”.
- Den kanoniska artikelfilen uppdaterades på `main` i commit `f9e8b79389822b1895eedc7c5794d754e60c2abb`.
- Den publika artikelvyn i `src/app.js` uppdaterades på `main` i commit `8905e404ce621418d114991cdb99bbb093e1a7ea`. Kortversionens metadata ersattes med fulltextens rubrikbeskrivning och datum 11 november. Den fullständiga artikeln omfattar ingress, huvudtext, källor samt uppdateringar om Gem No.2, ADNOC Gas, UKMTO 201/202, ADNOC Logistics & Services, ORLEN, Irans uttalanden och Didamar. Didamar-texten redovisar både Reuters rapportering och Omans motuppgift.
- Render static service `srv-dblpumgm7kps73bv55e0` är konfigurerad för auto-deploy från `main`. Vid senaste kontrollen hade Render ännu inte listat en deployment för commit `8905e404...`; därför är LIVE-publicering ännu inte bekräftad.
- Nästa operativa steg: kontrollera Render tills commit `8905e404...` är `live`, öppna `https://folktribunalen.onrender.com/#/artikel/hormuz-sjofart` och kontrollera att fulltext och länkar visas. Först efter den kontrollen återgår redaktionen till nästa artikel i den ursprungligen beslutade ordningen efter prioritet 6.


## Deployment-uppföljning – 11 november 2026, 21:xx UTC

- Kontroll efter publiceringscommit `8905e404ce621418d114991cdb99bbb093e1a7ea`: Render hade ännu ingen deployment för den committen trots auto-deploy från `main`.
- En ny dokumentationscommit skickas till `main` för att ge den konfigurerade commit-triggern en ny ändringssignal. Ingen manuell Render-deployment används.
- Hormuz-fullversionen får status LIVE först när Render visar deployment för aktuell `main` som `live` och den publika artikelsidan har öppnats och kontrollerats.


## Historisk statusuppdatering – 12 november 2026

- GitHub `main` innehåller fullversionens Hormuz-kod, men Render static service kör fortfarande commit `f52a144173118b00200657fcabb0bfd2de19abae`. Den nya fullversionen är inte LIVE.
- Render Postgres `folktribunalen-db` är `available`, men `ipAllowList=[]`; en ny `SELECT 1` nekades med beskedet att alla externa anslutningar blockeras. Gratisinstansen löper ut 4 december 2026.
- Redaktionell backend kör fortfarande deployment från 4 november, commit `6a835783553565f239864a9da7160d9f79f692b2`.
- PR #55 är öppen, draft och inte mergad; den innehåller huvudspår 1:s kompletta granskningsutkast. PR #33 har stängts som supersederad. PR #7 har tydliggjorts som det separata Q3-/molnåtagandespåret. Den befintliga Palantir-sidan på publika sajten är märkt `PÅGÅENDE GRANSKNING`, inte som den färdiga huvudartikeln.
- PR #36:s Fader Samir Daou-text finns i Render-live-versionens bundle med artikelkort, artikeltext och publiceringsdatum 11 november 2026. Den är publicerad som separat regional/rättslig artikel; den ersätter inte huvudspår 7:s historiska granskning.
- Inga artiklar publicerades i denna uppdatering. Nästa redaktionella steg är chefredaktörens granskning av PR #55.


## Publiceringslogg – 13 november 2026

- Chefredaktören gav uttryckligt klartecken för Palantir-huvudartikeln 13 november 2026.
- PR #55 avmarkerades som draft och mergades till `main` i commit `ab0a7f3e7e4dfa3739dc6889dc2f7775e01097b4`.
- Den godkända artikeln kopplades in i `src/app.js` med rubrik, ingress, full huvudtext, primärkällor, oberoende rapportering och källuppdateringen från 12 november. Förstasidans huvudruta pekar nu på artikeln.
- Render statiska webbplatsen `folktribunalen` (service `srv-dblpumgm7kps73bv55e0`) har deployment `dep-dbr6iilg1s2s73fiq0v0` med status `live`, byggd från commit `f873ebfa9fbe637ad74dd7db662496c714090004` den 13 november kl. 01.35.25 UTC.
- Publicerad route: https://folktribunalen.onrender.com/#/artikel/palantir-offentlig-makt. Kontroll den 13 november: HTTP 200; korrekt rubrik och ingress; NHS-kontraktsuppgiften; huvudtexten; listan över primärkällor; oberoende källor; uppdateringen 12 november.
- PR #55:s GitHub-status är merged/closed. Den publicerade versionen ligger i `src/app.js`; redaktionell mastertext finns kvar i `editorial/drafts/2026-11-12-palantir-offentlig-datamakt.md` som käll- och versionsunderlag.
- Nästa huvudartikel enligt beslutad ordning är **nr 2 – Europas AI-datacenter**. Inget annat huvudspår ska gå före.


## Redaktionslogg – huvudspår 2, 13 november 2026

- Efter att huvudspår 1 (PR #55) publicerats LIVE har relevanta AI-infrastrukturdelutkast granskats och sammanställts till ett eget huvudutkast.
- **PR #64:** https://github.com/selotisk-source/Folktribunalen/pull/64
- **Kanonisk sammanhållen text:** `editorial/drafts/2026-11-13-europe-ai-infrastructure.md`
- Innehåll: ACER/IEA:s systembakgrund; Amsterdam/Plimsollweg; Norges anslutningskö och licensplan; Finlands LVV-åtgärd vid Muhos och Kajaani; DataVita/Lanarkshire och National Wealth Funds garanti; BRAIN++/Discoverer++ i Sofia; EdgeConneX/Skellefteå; samt Bull/Schwarz Digits.
- Faktakontrollen skiljer mellan prognos, installerad kapacitet, anslutning, reserverad kapacitet, kö, anslutningsförfrågan och faktisk elförbrukning. Den norska tabellen summeras inte. 1 GW i Skellefteå behandlas som potentiell framtida campuskapacitet. Discoverer++-upphandlingens värde behandlas inte som ett extra projekt utöver BRAIN++-budgeten. DataVitas garanti beskrivs inte som kontantbidrag.
- **Status:** PR #64 är öppen och markerad Draft. PR #64 är fortsatt öppen Draft; aktuell mergeability ska kontrolleras igen före eventuell merge. Ingen merge har gjorts. Huvudspår 2 har inte publicerats eller lagts in på den publika webbplatsen.
- Huvudtexten har kompletterats med Statnetts NO3-underlag, protestvågen/EU:s föreslagna transparensram och Nscale:s SEC S-1/A: Kvandal i Norge, Loughton i Storbritannien och Monarch i USA. Monarch räknas inte som europeisk kapacitet. Bildförslag, källor, faktastatus och öppna frågor ingår.
- PR #13, #17, #24, #25, #31, #40 och #43 ligger kvar som källunderlag/delutkast. PR #40:s globala Anthropic-computegranskning hålls separat från den europeiska huvudartikeln där den inte behövs.
- **Nästa tillåtna steg:** chefredaktörens granskning och separat godkännande av PR #64. Först därefter kan publicering och LIVE-kontroll genomföras. Huvudspår 3 får inte påbörjas före det.


## Aktuell redaktionskontroll – 13 november 2026, 08:03 EET

### Huvudspår 2 – PR #64
- Kanonisk artikel: `editorial/drafts/2026-11-13-europe-ai-infrastructure.md`.
- PR #64 är öppen, Draft, ej mergad och ej publicerad. GitHub rapporterar `mergeable: true`; PR-grenen är en separat granskningsgren och har inte uppdaterats med den senaste fristående masterplan-commiten.
- Reviderat paket innehåller full artikel, bildförslag, primärkällor, oberoende rapportering, faktastatus och öppna frågor.
- Nya sakdelar har integrerats i huvudtexten: protestvågen och EU:s föreslagna rating/minimistandardprocess; Statnetts NO3-underlag; Nscale:s SEC S-1/A om Loughton, Kvandal och Monarch. Nscale:s Microsoft-belopp anges som ursprungligt aggregerat värde före avslutat SOW; prospektet ger inte ett nytt nettovärde. Monarch i West Virginia är uttryckligen ett amerikanskt jämförelsefall.
- Faktakontrollerade primärpunkter: ACER 2026 Monitoring Report; Statnetts beslut 9 november och NO3-redogörelse; EuroHPC:s Discoverer++-upphandling; Nscale:s S-1/A inlämnad 12 november. Norska MW-kategorier, IT-last, anslutning, reservation och faktisk förbrukning hålls åtskilda.
- PR #64 väntar på chefredaktörens separata granskning och godkännande. Huvudspår 3 ska inte startas före godkännande, publicering och LIVE-kontroll av huvudspår 2.

### Nio huvudspår – levande status
1. **Palantir och den offentliga makten:** PR #55 mergad och LIVE. Publik artikelväg kontrollerad 13 november; PR #33 supersederad. PR #7 (Q3) och #42 (GP-data/lobbying) är separata draftärenden.
2. **Europas AI-datacenter:** PR #64 komplett reviderat granskningsutkast; väntar på chefredaktören.
3. **Synkronicitetsprotokollet:** PR #38 komplett första draft; metod, reproducerbarhet och alternativförklaringar ska kontrolleras före godkännande.
4. **Sofia – staden under staden:** PR #8 Samuil/Prespa är delcase; huvudartikel med musei-, utgrävnings- och byggnadskällor återstår.
5. **Strategiska råvaror:** PR #34 Urbergsskölden och PR #51 Hautalampi/Eurobattery är draft; fyndighet, tillstånd, finansiering och produktion måste hållas isär.
6. **NVIDIA som lånesäkerhet:** PR #47 gäller styrelse/exportkontroll; PR #14 och #23 gäller AI-finansiering. Nscale:s SEC S-1/A visar NVIDIA:s deltagande i osäkrade konvertibla finansieringsinstrument, men inte aktiepant. En dokumenterad aktiepantkedja saknas fortfarande. Nscale:s S-1/A redovisar NVIDIA som investerare/part i osäkrade konvertibla instrument; det är inte belägg för att NVIDIA-aktier pantsatts som säkerhet.
7. **Libanons kristna historia:** PR #22 UNIFIL och #39 presidentarkiv är delspår. PR #36 Fader Samir Daou är publicerad separat; Geagea/Gemayel/Syrien/kyrkans sammanhängande huvudartikel återstår.
8. **Kyrkorna som överlevde imperierna:** ingen komplett huvudartikel ännu; Wiesbaden, Warszawa och Prag kräver byggnadsspecifika primärkällor. Sofia/Varna är möjliga fortsättningar.
9. **Fennoskandien:** PR #4/#32 Storsjö kapell/mark, #37 Rottensjön och #43 Skellefteå/Northvolt är delcase; den breda syntesartikeln återstår.

### Separata projekt och serier
- **ODJURET UR DJUPET:** PR #28 om Peter Thiel; Storsjöodjuret, Frösöstenen och primärtextbaserad kontroll av föreläsningarna återstår. Symbolisk parallell ja; historisk påverkan får inte påstås utan belägg.
- **Storsjö kapell/Cladonia:** PR #4 och #32. Cirka 15 000 hektar och ägaruppgiften är inte fastställda i fastighetsregister. Fastighetsgränser ska jämföras med Fornsök, gravar, bronsålderslämningar, depåfynd och lokala rättigheter. Håll åtskilt från Storsjön vid Östersund/Frösön.
- **Skaga kapell:** åttadelad struktur definierad; komplett del 1 och arkivbelägg återstår.
- **Böckernas väg till Athos:** PR #26 om 30 000 osmanska dokument är ett delutkast; fyra tidigare utkast har inte återfunnits i fulltext.
- **Från skrift till storebror:** PR #21, #41, #45, #54 och #57 är delspår; sammanhängande huvudartikel återstår.

### Aktuella nyhetsspår
- **Hormuz:** PR #62/#63 mergade; statisk deployment `f873ebfa...` är LIVE. Koden i `src/app.js` innehåller JMIC 113 och UKMTO 201–204. Direkt route-test återstår; ingen databaspost har skrivits.
- **USA:s kongress:** PR #10 Draft. Senate Vote 257 (73–25) är ett procedurbeslut om cloture, inte slutlig passage; ny kongress tillträder 3 januari 2027.
- **Palantir Q3:** PR #7 Draft, separat från huvudartikel PR #55.
- **AI-infrastruktur:** huvudspår 2 PR #64 samlar europeiska fall; PR #14/17/20/24/25/31/40/43 är kompletterande delspår.
- **Gripen över Polen:** primärunderlaget är nu identifierat: [Försvarsmakten 30 september](https://www.forsvarsmakten.se/aktuellt/nyheter/svenska-stridsflyg-i-ny-nato-insats/), [Polens försvarsministerium 30 september](https://www.gov.pl/web/obrona-narodowa/szwedzkie-mysliwce-gripen-wzmocnia-ochrone-polskiego-nieba) och [Polska generalstabens X-post 3 november](https://x.com/SztabGenWP/status/2117630867426144278). Posten anger över fyra timmars patrol-/skyddsuppdrag med tanker AA-332 MMF19; direkt X-hämtning gav 403, men Defence24 återger uttalandet 4 november. Antalet Gripen är inte offentliggjort. PR #12 handlar om AI-agenter/industri/Kanada och hålls separat. Eget artikelutkast väntar tills PR #64 har fått chefredaktörsbeslut.

### Breaking Watch och publiceringssystem
- PR #16 (täckningsmatris) och PR #60 (intern researchlogg) är öppna Drafts. Senaste journalen 13 november 07:51 anger att samtliga 19 A–S-spår screenats; viktiga deltan omfattar NVIDIA/Singapore, UKMTO 201–204, Cladonia-mötet, Norrsundet-samråd och SOU 2026:58.
- PR #16:s äldre Rendernotering om 8 november är supersederad av den aktuella Renderkontrollen ovan.
- Redaktionell backend kör fortfarande 4 november-deploymenten. Postgres är `available`, men `ipAllowList=[]`; read-only `SELECT 1` nekas eftersom alla externa anslutningar blockeras. Admin/API och `DATABASE_URL` är inte testade end-to-end. Databasbaserad godkännandekö kan därför inte användas.
- **Hyllning i varje utgåva:** Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi och Sankt Charbel kvarstår. Vasilevskis identitet måste fastställas innan namn eller hyllning publiceras.


### Gripen över Polen – källstatus 13 november 2026
- **Svensk primärkälla:** Försvarsmakten 30 september 2026 anger att F 17 påbörjade en tvåmånaders NATO-insats 1 oktober; flygoperationerna skulle huvudsakligen utgå från Sverige, med mindre framskjuten bas i Polen, under CAOC Uedem. Uppgiften beskriver uppdragets ram, inte en enskild incident.
- **Polsk primärkälla:** Polens försvarsministerium 30 september bekräftar att svenska Gripen ska delta i NATO Air Policing från oktober.
- **Händelse 3 november:** Polska generalstabens officiella X-post anger att svenska JAS 39 Gripen i över fyra timmar utförde patrull- och skyddsuppgifter över Polen med tanker AA-332 MMF19. Den officiella X-sidan gav HTTP 403 vid direkt hämtning; Defence24:s artikel 4 november återger inläggets text och länk, medan Aviation24 publicerade en separat rapport samma dag. Antalet flygplan är inte angivet. Defence24:s hänvisning till Alpha Scramble är sekundär tolkning, inte uttryckligen bekräftad i den återgivna generalstabsformuleringen.
- **Avgränsning:** Detta är inte samma sak som Saabs AI-agentprov i Gripen E, inte ett nytt flygplansköp och inte automatiskt bevis för luftstrid eller nedskjutning. Ingen sådan händelse rapporteras i de granskade källorna.
- **Artikelstatus:** researchbasen är etablerad; separat artikelutkast startas efter chefredaktörens beslut om PR #64, i enlighet med en-artikel-i-taget-regeln.

Källor: https://www.forsvarsmakten.se/aktuellt/nyheter/svenska-stridsflyg-i-ny-nato-insats/ · https://www.gov.pl/web/obrona-narodowa/szwedzkie-mysliwce-gripen-wzmocnia-ochrone-polskiego-nieba · https://x.com/SztabGenWP/status/2117630867426144278 · https://defence24.pl/sily-zbrojne/tej-nocy-szwedzi-chronili-polskie-niebo-wspieral-je-tankowiec-nato · https://www.aviation24.be/manufacturers/saab/swedish-gripens-patrol-polish-skies-with-multinational-nato-tanker-support/


## Kontrollrunda – 14 november 2026, 08:13 EET

### Aktuell arbetskö och artikelkvalitet
- **Huvudspår 1 – Palantir:** PR #55 är stängd som mergad. PR-beskrivningen anger chefredaktörsgodkännande 13 november, merge till `main` i `ab0a7f3e7e4dfa3739dc6889dc2f7775e01097b4`, statisk Render-deployment `f873ebfa9fbe637ad74dd7db662496c714090004` med status `live`, och en publik HTTP 200-kontroll 13 november. En ny direkt hämtning av sajten lyckades inte i denna kontroll; senast dokumenterade sidkontroll är därför fortfarande 13 november.
- **Huvudspår 2 – Europas AI-infrastruktur:** PR #64 är fortsatt öppen och Draft, utan review submissions. Kanonisk fil `editorial/drafts/2026-11-13-europe-ai-infrastructure.md` är 501 rader/55 689 tecken. Den innehåller ingress, nio sammanhängande huvudavsnitt, slutsats, bildförslag, faktaruta, primärkällor, oberoende rapportering, faktastatus och öppna frågor. Branchjämförelse före denna masterplanuppdatering: 4 commits före `main`, 0 bakom, status ahead. Denna masterplanuppdatering flyttar `main`; PR-grenen ska jämföras och synkas före eventuell merge. Ingen godkännande- eller publiceringsåtgärd är gjord.
- **En-artikel-i-taget:** PR #64 är fortfarande den aktiva granskningsposten. Nästa huvudartikel, Synkronicitetsprotokollet, startas inte före chefredaktörsbeslut, eventuell publicering och faktisk LIVE-kontroll av PR #64.
- **Render:** publik statisk tjänst `srv-dblpumgm7kps73bv55e0` har senaste `live`-deployment `dep-dbr6iilg1s2s73fiq0v0`, commit `f873ebfa9fbe637ad74dd7db662496c714090004`, avslutad 13 november 01:35:25 UTC. Redaktionell backend `srv-dblq2r0n74is73cchqh0` kör fortfarande 4 november-commit `6a835783553565f239864a9da7160d9f79f692b2`.
- **Postgres:** `folktribunalen-db` (`dpg-dblq2fqfngtc73c0h9gg-a`) är `available`, free, Frankfurt, utgång 4 december 2026, men `ipAllowList=[]`. Nytt read-only `SELECT 1` avvisades med Render-felet: “This database blocks all external connections because its IP allowlist is empty”. Render anger lokal Render MCP eller en uttryckligen betrodd klient-IP som väg framåt. Ingen databaspost har skrivits och admin/API är inte testat end-to-end.

### Breaking Watch – nya sakuppgifter och rättelser
- **Palantir/NHS, 12 november:** The Guardian rapporterar att NHS England tog ned sin webbsida med påståendet att 137 hospital trusts var live och realising benefits med FDP efter att 29 truster uppgett att de inte använde alla eller de flesta verktygen. Guardian anger att OSR granskar NHS-påståendena och att NHS tidigare varnats om att det saknades evidens för påståendet om mer än 100 000 extra operationer. Detta är en materiell efterföljande uppgift till den publicerade PR #55-texten; den live-publicerade artikeln ska få ett separat daterat uppdateringstillägg efter att PR #64 har fått redaktionellt beslut. Källor: Guardian 12 nov 2026, https://www.theguardian.com/technology/2026/nov/12/nhs-england-deletes-misleading-claim-137-trusts-benefiting-from-palantir-ai-tools ; tidigare undersökning 9 nov, https://www.theguardian.com/technology/2026/nov/09/revealed-palantir-lobbied-minister-to-stretch-ai-tools-reach-to-nhs-gp-records .
- **Hormuz, 13–14 november:** Reuters publicerade 13 november 21:01 UTC att IRGC Navy sade att två oljetankfartyg exploderat och brunnit efter att ha träffat minor. Reuters uppger att inga fartygsnamn eller ytterligare detaljer lämnades. Uppgiften är en iransk myndighets-/partsuppgift återgiven av Reuters; den är inte oberoende bekräftad i den kontrollerade källmängden. IMO:s senaste öppnade uttalande 11 november anger mer än 130 verifierade attacker sedan 28 februari och minst 25 döda sjömän; räkna inte in de två påstådda händelserna i IMO:s totalsiffra utan ny IMO-post. Källor: https://www.reuters.com/world/middle-east/irans-irgc-says-two-tankers-hit-sea-mines-hormuz-2026-11-13/ ; https://www.imo.org/en/mediacentre/pressbriefings/pages/imo-secretary-general-calls-for-enforcement-of-maritime-rules.aspx .
- **NVIDIA/Megaspeed/Singapore, 12–13 november:** Singapores Ministry of Home Affairs klargjorde 12 november att Alice Huang/Huang Le inte utreddes för spioneri. MHA säger att polisen i februari 2026 bedömde att bevisen inte räckte för att fastställa att hon begått de misstänkta deklarationsbrotten, men att hon bedömdes ha lämnat information som hon visste var felaktig för att tona ned sin roll; hon fick en stern warning och förbjöds att återvända. Utredningen av Megaspeed och sex andra personer fortsätter. Reuters 12 november rapporterar att Singapore upplevt begränsad amerikansk hjälp; Reuters 13 november återger finansminister Scott Bessents kritik mot Commerce Department om exportkontrollbeslutet. Skilj myndighetsfakta, politiska påståenden och ej fastställda spionanklagelser; skriv inte att Huang var spion. Källor: https://www.mha.gov.sg/media-room/newsroom/singapore-investigations-into-alice-huang-huang-le-and-megaspeed-international-pte-ltd/ ; https://www.reuters.com/world/asia-pacific/singapore-barred-alice-huang-re-entry-following-investigation-2026-11-12/ ; https://www.reuters.com/business/retail-consumer/bessent-says-treasury-favored-limits-megaspeed-2026-11-13/ .
- **USA:s senat/BAAJA, 9–12 november:** Officiell Senate LIS visar Vote 257: 73–25 för cloture på motionen att gå vidare till H.R. 2347 den 9 november; Vote 258: 62–21 för motionen att gå vidare den 10 november. Senate Floor Activity 10 november listar Capitos substitute amendment SA 6883 och efterföljande amendments; Press Gallery-loggen 11 november anger att cloture lämnades in på SA 6883 och grundförslaget. Loggen för 12 november anger en annan omröstning om domarnominering, inte slutlig passage av BAAJA. H.R. 2347:s ursprungliga titel/text är ett skatteförslag om vissa skadestånd; BAAJA är den senatsbehandlade ersättningstexten/lagstiftningsfordonet. Källor: https://www.senate.gov/legislative/LIS/roll_call_votes/vote1192/vote_119_2_00257.htm ; https://www.senate.gov/legislative/LIS/roll_call_votes/vote1192/vote_119_2_00258.htm ; https://www.senate.gov/legislative/LIS/floor_activity/11_10_2026_Senate_Floor.htm ; https://www.periodicalpress.senate.gov/on-the-floor/floor-logs-archive/ .
- **Europas AI-infrastruktur:** PR #64:s faktaläge är 13 november och dess primärkällor kontrollerades igen 14 november. EuroHPC:s AI-gigafabrikupphandling är fortsatt öppen med Lot 2-frist 3 december 2026 och Lot 1-frist 4 februari 2027; inga vinnare eller slutliga platser är beslutade. Skellefteå kommuns FAQ beskriver Bergsbyn/EdgeConneX som tidigt utvecklingsskede och 1 GW som möjlig framtida campuskapacitet, inte befintlig drift eller offentlig nätanslutningsgaranti. Källor: https://eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en ; https://skelleftea.se/extraordinara-handelser/bergsbyns-industriomrade/utvecklingen-pa-bergsbyns-industriomrade-i-skelleftea/fragor-och-svar .
- **Gripen över Polen:** ingen ny officiell händelseuppgift identifierades i 14-novemberkontrollen. Behåll 3 november som den senaste dokumenterade enskilda patrulluppgiften från polska generalstaben; antal Gripen är inte offentliggjort. Svenska/Polska försvarsdepartementens 30-septemberbesked beskriver uppdragets ram, inte enskild incident.
- **Vasilevski:** identiteten är fortfarande inte fastställd. Ingen hyllningstext får tillskriva namnet en person innan full identitet och relevant historiskt bidrag har dokumenterats.

### Arbetsbeslut för nästa cykel
1. Behåll PR #64 som enda aktiva huvudartikel i granskningskön; ingen ny huvudartikel startas före chefredaktörens beslut och LIVE-kontroll.
2. Efter beslut om PR #64: genomför eventuell merge/publicering via redaktionella systemet när åtkomst fungerar; kontrollera faktisk publik sida innan huvudspår 3.
3. Lägg Palantir/NHS-uppgiften från 12 november som daterat uppdateringsförslag till redan publicerad artikel när den aktiva PR #64-cykeln är avslutad.
4. Fortsätt bevaka Hormuz; de två IRGC-uppgifterna hålls som obekräftad partsuppgift tills IMO/UKMTO eller annan oberoende dokumentation identifierar fartygen/händelserna.
5. Fortsätt NVIDIA/Megaspeed-spåret med MHA:s rättelse som primär källa; inga spionanklagelser mot Alice Huang utan bevis.


---

## Redaktionell utvidgning – Religion, Folket och Tradition (17 november 2026)

Tre självständiga redaktionella områden har lagts till i portföljen. Fullständigt program, serier, bildstandard och källregler finns i `editorial/portfolio/religion-folket-tradition.md`.

### RELIGION
Bevakning av religiösa traditioner, institutioner, trosgemenskaper, liturgi, kloster, kyrkohistoria, heliga platser, religiösa minoriteter, skrifttraditioner och idéhistoria. Omfattar bland annat ortodoxa, koptiska, etiopisk-ortodoxa Tewahedo, syriska, armeniska och maronitiska traditioner samt andra religioner med samma krav på saklighet och intern mångfald.

Serier: **Tron och imperiet; De levande traditionerna; Skrifternas historia; Heliga geografier; Mystikens idévärldar; De försvinnande kyrkorna.**

### FOLKET
Människor, arbete, familjer, generationer, lokalsamhällen, migration, yrkesliv, stad och landsbygd, språk, identitet, vittnesmål och framtidsvillkor. Reportage ska ge människor egna röster och skydda utsatta källor.

Serier: **Människorna bakom arbetet; Röster från platsen; Generationerna; Stadens och bygdens folk; Ett yrkesliv; Framtidens människor.**

### TRADITION
Levande och materiellt kulturarv: folktro, högtider, årscykler, folkdräkter, musik, dans, hantverk, mat, byggnadskultur, dialekter, muntligt berättande och regionala symboler. Nordiska, slaviska, balkanska och övriga europeiska traditioner behandlas med regional precision.

Serier: **Traditionernas atlas; De gamla mästarna; Årets kretslopp; Folkets minne; Symbolernas språk; Det heliga året.**

### Gemensam redaktionell standard
- Skilj dokumenterad historia, muntlig tradition, religiös lära, partsuppgift, analys och spekulation.
- Redovisa regionala skillnader, källornas begränsningar och alternativa tolkningar.
- För intervjuer och personporträtt: samtycke, korrekt attribution och skydd av utsatta källor.
- Bilder ska ha relevant bildtext, källa/upphovsperson och dokumenterad rättighetsstatus. Arkivbild, rekonstruktion och AI-genererad illustration ska märkas tydligt; AI-bilder får inte framställas som dokumentära fotografier eller historiska original.
- Dessa tre områden får bidra med perspektiv och källnoteringar till övriga ämnen, men ändrar inte den beslutade huvudartikelordningen.

### Startstatus och köregel
Detta är en portföljutvidgning, inte en ny huvudartikel eller ett publiceringsbeslut. Researchidéer får samlas parallellt som källnoteringar. En ny huvudartikel går in i formell produktion först när den aktiva huvudartikelcykeln för Europas AI-infrastruktur har avslutats enligt ordinarie gransknings-, godkännande- och LIVE-kontroll.


## Researchleverans – Religion, Folket och Tradition (17 november 2026)

Tre parallella researchbankar har nu påbörjats utan att öppna en andra aktiv huvudartikel. Underlaget finns i `editorial/research/2026-11-17-religion-folket-tradition-image-research.md`.

- **Religion:** Boyanakyrkan i Sofia – UNESCO:s byggnadsfaser och freskerna från 1259. En bildkandidat från Wikimedia Commons har identifierad upphovsperson Interact-Bulgaria och licens CC BY-SA 4.0.
- **Folket:** British Library Endangered Archives Programme, projekt EAP500, om fotografiska samlingar från Bulgariens minoritetsgemenskaper. Enskilda arkivbilders återanvändningsrätt är ännu inte fastställd; ingen publicering före rättighetskontroll.
- **Tradition:** Kukeri/Surva – UNESCO:s bulgariska immateriella kulturarv och lokal ritual/hantverkstradition. En bild av Vivian Krayslavova från 28 januari 2022 är identifierad med CC BY-SA 4.0.
- **Tvärgående folkperspektiv:** OECD:s Bulgaria Labour Market and Social Policies 2025 ger nationell arbetsmarknadskontext; lokala reportage kräver egna intervjuer och regional data.

**Status:** Källor, möjliga reportagevinklar, bildkandidater, bildtexter och rättighetsstatusar dokumenterade. Detta är research, inte färdiga artiklar eller publiceringsgodkännanden. Huvudspår 2 – Europas AI-infrastruktur – förblir den enda aktiva huvudartikeln tills dess route- och publiceringskontroll är avslutad.


## Kontrollnotering – 18 november 2026, 02:44 EET

- PR #71 är uppdaterad till faktaläge 18 november 2026. GitHub visar PR:n som öppen och redo för granskning, inte Draft, inte mergad. Inga review submissions eller review threads fanns vid kontrollen.
- Granskningsgrenen `editorial/europe-ai-infrastructure-review-2026-11-17` är baserad på main och innehåller endast `editorial/drafts/2026-11-13-europe-ai-infrastructure.md`. Senaste artikelcommit före denna masterplan-uppdatering: `5865523bde6b021861e4eff48921a02f275ce615`. Jämförelsen mot main visar en commit före och noll bakom; en ändrad fil.
- Nya evidenspunkter: E24:s dokumentbaserade redogörelse 17 november om åtta norska projekt och 623,8 MW; NVE:s föreläggande 29 september plus NTB:s 9 novemberrapport om Nscales överklagande och mottagen Sweco-analys; Telias primärmeddelande 16 november om AI Gigafactory Northern.
- Render-arbetsytelistan visar My Workspace. Ingen arbetsyta valdes eftersom användarbekräftelse krävs innan Render-resurser kan läsas eller ändras. Därför är tjänste-, deployment-, backend- och databasstatusen ovan endast senast dokumenterade status, inte nykontrollerad.
- Direktöppning av den publika AI-artikelrouten misslyckades i webbläsarkontrollen; containerförsöket kunde inte slå upp värdnamnet. Ingen HTTP-status eller sidtext har erhållits och ingen LIVE-kontroll har genomförts.
- Frontendens kort-/slug-mismatch kvarstår i `src/app.js`: `europas-ai-infrastruktur` visar fortfarande Meta/Ofcom-rubrik och ingress medan artikelkroppen under sluggen är AI-infrastrukturtexten. Ingen frontendkod har ändrats.
- Denna uppdatering gäller masterplan och redaktionell status. Ingen artikel har mergats, publicerats eller manuellt driftsatts. En dokumentationscommit på main kan utlösa den tidigare identifierade statiska auto-deployen; Render-resultatet är inte kontrollerat.
- Nästa steg är att få Render-arbetsytan bekräftad, fortsätta faktakontrollen av PR #71 och invänta separat chefredaktörsgodkännande av just den aktuella versionen. Ingen nästa huvudartikel före faktisk LIVE-kontroll.



## Nyhetskontroll – 19 november 2026

### Hormuz och sjöfarten – två separata fartygshändelser

- **UKMTO Warning 211-26, incidentdatum 17 november:** UKMTO anger en tanker 13 nautiska mil norr om Khasab som träffad av en okänd projektil. Brand ombord hade släckts; sökandet efter en saknad besättningsmedlem pågick. Fartygsskador och miljöpåverkan var ännu inte bedömda. UKMTO namnger inte fartyget. Primärkälla: https://www.ukmto.org/-/media/ukmto/products/20261118-ukmto_warning_211.pdf
- **ADNOC L&S, 17 november:** bolaget uppgav 18 november att ett av dess fartyg angripits, med en saknad och elva skadade besättningsmedlemmar; övriga hade evakuerats. Reuters återger bolagets besked och UKMTO:s separata varning. Seatrade och Riviera, med hänvisning till Vanguard, identifierar fartyget som Navig8 Messi; den identifieringen ska tillskrivas dessa källor, inte UKMTO eller ADNOC, som inte namngav fartyget i de kontrollerade beskeden. Källor: https://www.reuters.com/world/middle-east/uaes-adnoc-ls-says-one-crew-member-missing-after-attack-on-its-vessel-hormuz-2026-11-18/ · https://www.seatrade-maritime.com/security/one-missing-11-injured-in-attack-on-adnoc-tanker-in-hormuz · https://www.rivieramm.com/news-content-hub/11-injured-one-missing-from-adnoc-tanker-following-strike-in-strait-of-hormuz-90615
- **Tara Gas är en separat händelse:** LPG-tankern träffades den 16 november och övergavs efter upprepade angrepp. Reuters rapporterade 18 november att Oman hade räddat 24 personer och sökte efter en saknad; brandbekämpning pågick. Indien uppgav att två besättningsmedlemmar vårdades på sjukhus. Blanda inte samman Tara Gas med ADNOC-fartyget/Navig8 Messi eller räkna en händelse två gånger. Källa: https://www.reuters.com/world/middle-east/uaes-adnoc-l-s-says-one-crew-member-missing-after-attack-on-its-vessel-hormuz-2026-11-18/
- **Senaste kontroll:** sökning efter en ny UKMTO-varning daterad 19 november gav ingen ny officiell träff. Detta betyder inte att ingen incident inträffat; bevakningen fortsätter. Iranska partsuppgifter om minor eller andra fartygsbränder ska hållas åtskilda från UKMTO:s rapporterade incidenter tills oberoende identifiering finns.

### USA:s kongress – mandatförskjutning, inte omedelbart maktskifte

- Reuters rapporterade 18 november att Mary Peltola vunnit Alaskas senatsval, vilket gav Demokraterna nio vunna republikanska senatsplatser och en kommande majoritet på 56–44. Reuters anger att detta kombinerat med segern i representanthuset bäddar för två år av möjlig låsning mot president Donald Trump. Källa: https://www.reuters.com/world/us/democrat-peltola-wins-alaska-securing-56-44-us-senate-majority-2026-11-18/
- AP anger att Demokraterna återtagit representanthuset och hade plockat 42 mandat vid artikelns publicering. AP anger också att senatens 56–44-fördelning gäller när den nya kongressen börjar i januari. Källa: https://apnews.com/article/senate-democrat-flip-alaska-aa623c1c32cb493c21633a1a6a140578
- Redaktionell precision: skilj valresultat och kommande majoritet från den sittande 119:e kongressens mandatfördelning före den nya kongressens tillträde. Använd inte 56–44 som om det redan vore den sittande senatens aktuella mandatfördelning.

### Palantir Q3 2026 – SEC-rapporten ger en mer nyanserad bild

- Palantirs Form 10-Q för kvartalet till 30 september 2026 finns i bolagets investerarportal. Q3-intäkter: 2,313 miljarder USD, +96 procent år/år. Niomånadersintäkter: 5,881 miljarder USD, +92 procent.
- Geografi: USA 1,937 miljarder USD (84 procent) av Q3-intäkterna; övriga världen 376,2 miljoner USD (16 procent). Segment: Q3 government revenue 1,1455 miljarder USD och commercial revenue 1,1679 miljarder USD. U.S. government revenue var 953 miljoner USD och U.S. commercial revenue 984 miljoner USD. Var tydlig med skillnaden mellan totala segment och USA-delarna.
- Q3 GAAP-nettoresultat hänförligt till stamaktieägare var 1,128 miljarder USD; bruttomarginalen var 83 procent. Kvarvarande prestationsåtaganden (RPO) var 4,9 miljarder USD, varav bolaget väntade sig redovisa cirka 44 procent inom 12 månader och 37 procent under de följande 13–36 månaderna.
- Under de första nio månaderna kom 51 procent av intäkterna från myndighetskunder och 49 procent från kommersiella kunder. Bolaget uppger att många kontrakt kan sägas upp av kunden med mindre än tolv månaders varsel; RPO ska därför inte beskrivas som en ovillkorlig garanti för framtida intäkter.
- Bolaget redovisar i genomsnitt 146 miljoner USD i intäkter från sina 20 största kunder under rullande tolv månader, upp 76 procent år/år. Detta är ett genomsnitt, inte en redovisad andel av total omsättning.
- Primärkälla: Palantir Form 10-Q, kvartalet avslutat 30 september 2026: https://investors.palantir.com/files/2026%20Q3%20PLTR%2010-Q.pdf. Kvartalsresultat och bolagets presentation finns även på https://investors.palantir.com/financials/quarterly-results. Använd SEC-rapporten för rapporterade siffror och märk bolagets egna definitioner.

### Europas AI-infrastruktur – status efter 18 november

- DataCenter Norway uppdaterade sitt register 18 november och sammanfattar Statnetts beslut från 9 november: tillfälligt stopp för nya kapacitetsreservationer till datacenter till senast 1 augusti 2027 samt paus i vissa tekniska godkännanden. Detta är en daterad återgivning av beslutet, inte ett nytt beslut den 18 november. Källa: https://www.datacenternorway.no/news/energy-power/statnett-pauses-new-grid-reservations-for-data-centres-until-august-2027/
- E24:s granskning anger åtta projekt med sammanlagt 623,8 MW som får fortsätta genom tekniska steg; Nscale Narvik uppges få gå vidare med 115 MW av önskade 230 MW. Detta är inte driftsatt kapacitet. Källa: https://e24.no/naeringsliv/i/0vE68o/nscale-prosjekt-slipper-stroemfrys
- Financial Times rapporterade 16 november att Uniper närmar sig ett första platsavtal och har samtal om två ytterligare platser; bolaget anger cirka 700 MW säkrad nätkapacitet i tio identifierade projektområden. Inget undertecknat avtal har hämtats i denna kontroll. Källa: https://www.ft.com/content/74756c50-cedb-4ff9-9cad-43abd5b0646d
- Ingen ny EuroHPC-tilldelning eller fastställd svensk plats för AI Gigafactory Northern har identifierats i denna kontroll. PR #71:s faktaläge 19 november kvarstår; dessa nyhetspunkter ändrar inte artikelns status eller den aktiva artikelordningen.

### Svenska Gripen över Polen

- Polens försvarsministerium bekräftade 30 september att svenska Gripen skulle delta i NATO Air Policing över Polen från oktober: https://www.gov.pl/web/obrona-narodowa/szwedzkie-mysliwce-gripen-wzmocnia-ochrone-polskiego-nieba
- Den senaste identifierade enskilda patrulluppgiften är fortfarande polska generalstabens uppgift 3 november om mer än fyra timmars patrull-/skyddsuppdrag med tankflyg AA-332 MMF19. Antalet Gripen offentliggjordes inte. Återgivning: https://defence24.pl/sily-zbrojne/tej-nocy-szwedzi-chronili-polskie-niebo-wspieral-je-tankowiec-nato
- Regeringens besked 6 oktober om att Sverige från december avser att bidra med ett Patriot-luftvärnsförband till skyddet av Natos logistiknav i Polen är ett separat bidrag och får inte beskrivas som en Gripen-händelse: https://www.government.se/press-releases/2026/10/swedish-air-defence-unit-to-nato-operations-in-poland/
- Ingen ny specifik Gripen-patrullhändelse har identifierats i denna kontroll.

### Redaktionell följd

- Nyhetsbevakningen är kompletterande och startar ingen ny huvudartikel.
- Huvudspår 2 – Europas AI-infrastruktur – är fortsatt enda aktiva huvudartikel i godkännandekön. PR #71:s aktuella version är ef997a8361fecdaf14af63972f2813f1a0a6a2ea och ska ligga i Draft.
- Huvudspår 3 – Synkronicitetsprotokollet – förblir parkerat tills huvudspår 2 har fått artikelbundet godkännande, gått genom redaktionens adminväg och klarat faktisk LIVE-kontroll.
- Samtliga nyhetsuppgifter ovan är research-/masterplanstillägg, inte godkända publiceringsartiklar.




## Daily Desk – researchleverans 19 november 2026

### Frölunda – källkedjan bakom två skilda ortnamn

- **PR #74 – Frölunda: källkedja och evidensnoter:** Open/Draft, 10 filer, 425 tillägg, 10 commits före main och 0 bakom vid jämförelsen. Researchpaketet ligger på grenen research/2026-11-19-frolunda-source-chain-run4. Main är oförändrad; ingen merge eller publicering.
- **Västra Frölunda:** Isof anger Frølanda 1436, med förleden sannolikt dialektordet frö (fruktbar/frodig) och efterleden land; anslutning till -lunda anges redan på 1500-talet. 1550 års fem hemman återges via Göteborgs Stadsmuseums rapport 13 (1999), som hänvisar till Lars Nyström 1967, s. 56. Jordeboken är ännu inte hämtad.
- **Östra Frölunda:** separat belägg Frølvnda songh 1402 i Kinds härad, med efterleden lund. Detta är inte ett äldre belägg för Västra Frölunda.
- **1313:** rapporten återger två olika hänvisningar – ”de Frö lundom” som möjligen avser trakten och en separat diplomhandling som möjligen avser en kyrka. De får inte slås ihop eller användas som säker ortnamnsdatering.
- **Öppna källsteg:** SDHK-nummer och originalbild för 1436; fullständig referens bakom DiplSv.I.125 för 1402; Nyström 1967 s. 32/56/72; 1550 års jordebok; två separata 1313-handlingar; administrativa beslut bakom särskiljningen 1886.
- **Källor:** Isof:s ortnamnslexikon (https://www.isof.se/namn/ortnamn/sol/ortnamnslexikon/vad-vaxjo; https://www.isof.se/namn/ortnamn/sol/ortnamnslexikon/ockero-oxnevalla; https://www.isof.se/namn/ortnamn/sol/ortnamnslexikon/fagered-forslov), Göteborgs Stadsmuseum/Göteborgs Kyrkogårdsförvaltning rapport 13 (https://carlotta.goteborgsstadsmuseum.se/carlotta/web/image/blob/1154083/Kyrkog%C3%A5rdsrapport%2B13.pdf), Svenskt Diplomatariums huvudkartotek (https://sok.riksarkivet.se/sdhk) och Gammeldansk Seddelsamling (https://gammeldanskseddelsamling.dk/).

### Hormuz – ny UKMTO 212-26, separat från 211-26

- PR #74 innehåller en separat evidensnotering för **UKMTO 212-26**. Den återgivna varningstexten anger en utgående tanker träffad av okänd projektil i maskinrummet cirka 6 nautiska mil norr om Khasab den 18 november, 16:45 UTC; besättningen uppgavs säker, skador och miljöpåverkan okända. UKMTO:s officiella X-konto publicerade varningen 22:30 UTC. PDF-versionen kunde inte hämtas i denna kontroll; uppgifterna ska därför attribueras till UKMTO:s post och markeras som återgivna, inte som självständigt PDF-kontrollerade. Källa: https://x.com/UK_MTO/status/2123182021308559506
- UKMTO 212-26 ska hållas separat från 211-26 (incidentdatum 17 november, en saknad besättningsmedlem, brand släckt) och 208-26. Fartygsnamn, IMO-nummer, projektiltyp och ansvarig aktör är inte fastställda.
- **ADNOC L&S:** Reuters 18 november återger bolagets uppgift om ett onamngivet fartyg, en saknad och elva skadade. Seatrade/Riviera tillskriver Vanguard identifieringen Navig8 Messi; skriv inte detta som UKMTO:s eller ADNOC:s egen identifiering.
- **Tara Gas:** Reuters uppger separat att Oman räddat 24 personer och sökte efter en saknad; två uppges ha behövt sjukhusvård enligt indisk myndighetsuppgift. Möjlig koppling mellan Tara Gas och UKMTO 211 är inte fastställd eftersom UKMTO inte namnger fartyget och positionsuppgifterna inte är identiska.
- **Iranska minepåståenden:** uppgift om tre tankfartyg som träffats av minor är en partsuppgift utan identifierade fartyg, verifierade positioner eller oberoende bekräftelse. Koppla inte påståendet till UKMTO 211/212.
- Källnoteringar i PR #74: editorial/evidence-notes/2026-11-19-hormuz-ukmto212.md; editorial/evidence-notes/2026-11-19-hormuz-ukmto211-tanker-crosscheck.md; editorial/evidence-notes/2026-11-19-hormuz-adnoc-unnamed-vessel.md; editorial/evidence-notes/2026-11-19-hormuz-iran-mine-claims.md.

### Varna/Svarta havet – GAS HUSKY

- PR #74:s uppdatering skiljer Bulgariens NAVWARN 854/26 den 17 november 10:50 UTC (GAS HUSKY med 45 graders slagsida, drivande och navigationsfara) från Reuters senare rapport den 18 november om att fartyget sjunkit.
- Transportministeriet uppgav att samtliga 19 besättningsmedlemmar räddats. Reuters återgav guvernörens uppgift om fyra träffar; vapentyp, operatör och ansvarig aktör är inte fastställda i de granskade myndighetsuppgifterna.
- Detta är ett daterat tillägg till samma GAS HUSKY-händelse, inte en ny olycka. Källor: https://www.vtmis.bg/wx/wx_eng.htm · https://www.mtc.government.bg/bg/category/1/spasen-e-celiyat-ekipazh-na-mk-gas-husky · https://www.reuters.com/world/lpg-tanker-that-sank-off-bulgaria-tuesday-was-hit-by-projectiles-official-says-2026-11-18/

**Portföljbeslut:** Frölunda-paketet är separat research och får inte ersätta huvudspår 2 i den formella artikelkön. Hormuz- och GAS HUSKY-uppgifterna är daterade tillägg. Huvudspår 3 förblir parkerat.


## Kontrollrunda – 21 november 2026, 02:45 EET

- **PR #71:** artikeltext och dossier uppdaterade i samma Draft-gren. Aktuell head 8fe41388e4ba46ecc3d1c88b8902fe4a120c0e3b. PR har 0 review submissions, 0 inline review threads och en äldre issue-kommentar från 17 november som inte utgör godkännande.
- **Spanien:** ministerrådet godkände datacenterdekretet 20 november. MITECO och La Moncloa redovisar 80 procent timvis korrelerad förnybar el med additionalitet för stora datacenter över 10 MW, vatten-/energieffektivitetskrav, rapportering, kompensationer och en avgränsad digital suveränitetsdel för offentliga system i högsta säkerhetskategori. BOE-publicering och ikraftträdande har inte fastställts i kontrollen 21 november. La Moncloa redovisar samtidigt en bindande elnätsplan till 2030 med investeringar över 17 miljarder euro och 47 GW ny efterfrågan; detta är en nationell plan, inte reserverad datacenterkapacitet.
- **Oberoende motbilder:** Reuters 20 november återger PP:s löfte att riva upp reglerna, Spain DC:s kritik och utvecklares uppgifter om att vissa projekt kan bli olönsamma; AWS och Microsoft uppger att deras planer är oförändrade. Inga faktiska projektflyttar är fastställda.
- **GitHub:** API-kontroll av samtliga öppna PR:er gav 63 resultat och 0 PR:er utanför Draft.
- **Render:** statisk tjänst är live på dep-dbt4qddg1s2s738p7bmg / commit a43f1579058824a36ccad6245d4616551505431e; backend är live på dep-dblq3nafngtc73c0l87g / commit 6a835783553565f239864a9da7160d9f79f692b2. Båda är autoDeploy=yes från main.
- **Postgres:** available men ipAllowList tom. Read-only SELECT 1 nekades med Render-meddelandet att externa anslutningar blockeras eftersom IP-allowlisten är tom. Ingen skrivning.
- **Route:** curl gav DNS-resolution failure; webbläsarhämtning gav URL ej tillgänglig. Ingen HTTP-status eller sidinnehåll har verifierats.
- **Frontend:** src/app.js på main behåller trevägsmismatch för europas-ai-infrastruktur: Meta/Ofcom-kort, Google Wyoming/Crusoe/AEP-body och PR #71:s europeiska AI-text. Ingen kodändring.
- **Status:** inga merges, cherry-picks, deployer, DB-ändringar, frontendändringar eller publiceringar i denna kontroll. PR #71 är enda aktiva huvudartikel; PR #38 förblir parkerad.



## Uppföljning – 21 november 2026, 02:52 EET

PR #71:s faktaruta kompletterades med Spanien: tröskeln över 10 MW, 80 procents timvis korrelerad förnybar el och uttrycklig not om att ministerrådets godkännande 20 november ännu inte har kunnat knytas till en publicerad BOE-text eller ikraftträdandedag. Aktuell PR-head är 87e78d8f569e8e5e5b9d1c2ea2d0dbe726be2b4e; 17 commits före main, 0 bakom, 2 filer. PR #71 förblir Open/Draft.


## Uppföljning – Spanien, 21 november 2026

El País 20 november har kontrollerats i fulltext. Artikelutkastet och dossieret har preciserats: energiministerns uppgift är 15 GW datacenterprojekt med beviljade nätåtkomsttillstånd (6 GW transmissionsnät, 9 GW distributionsnät) och 20 GW i kö. Spain DC:s uppgifter om 66,9 miljarder euro i potentiella investeringar till 2030 och 0,8 procent av elförbrukningen är märkta som branschens egna uppskattningar. Spain DC:s aviserade domstolsutmaning och begäran om interimistisk suspension återges som avsikt, inte som verifierat inlämnat mål. Uppgiften om över 600 samrådsinvändningar har tagits bort ur dossieret eftersom den inte stöds av den kontrollerade El País-artikeln.

PR #71:s nya head är 87e78d8f569e8e5e5b9d1c2ea2d0dbe726be2b4e; 19 commits före main, 0 bakom, 2 ändrade filer. PR #71 förblir Open/Draft.


Efter den kompletterande El País-kontrollen uppdaterades även dossierfilen. PR #71:s aktuella head är därmed 87e78d8f569e8e5e5b9d1c2ea2d0dbe726be2b4e, 19 commits före main och 0 bakom. PR #71 förblir Open/Draft; ingen artikelbunden approval finns för denna head.


## Nyhetskontroll – 24 november 2026

### Hormuz och sjöfarten
- The Jerusalem Post återger 24 november ett IRGC/IRNA-påstående om tre tankfartyg som ska ha träffats av minor och börjat brinna under passage genom Hormuz. Fartygen är inte namngivna; positioner, IMO-nummer och oberoende skadebekräftelse saknas. JPost uppger att CENTCOM inte hade svarat. Ingen matchande ny UKMTO-varning/advisory identifierades i kontrollen. Behandla detta som en partsuppgift, inte som tre verifierade fartygsattacker.
- Evidensnot: https://github.com/selotisk-source/Folktribunalen/blob/research/2026-11-22-news-watch/editorial/evidence-notes/2026-11-24-hormuz-irgc-three-tanker-claim.md
- Källa: https://www.jpost.com/middle-east/iran-news/article-915899

### USA:s kongress och BAAJA
- Senaten antog H.R. 2347, i den ändrade form som senatens floor log identifierar som BAAJA, 62–33 den 19 november. Den ursprungliga H.R. 2347-titeln i roll-call-listan ska hållas åtskild från ersättningstexten SA 6883. BAAJA är inte lag. Mike Levin och Sean Casten meddelade 23 november att de inte stöder nuvarande text utan ändringar; de lyfter bland annat miljöskydd, Tribal sovereignty och rättslig prövning. Ingen bekräftad House-omröstning har identifierats i kontrollen.
- Evidensnot: https://github.com/selotisk-source/Folktribunalen/blob/research/2026-11-22-news-watch/editorial/evidence-notes/2026-11-24-baaja-house-negotiation.md
- Källor: https://www.senate.gov/legislative/LIS/floor_activity/11_19_2026_Senate_Floor.htm · https://levin.house.gov/media/press-releases/rep-levin-calls-for-changes-to-senate-passed-energy-permitting-bill · https://casten.house.gov/media/press-releases/casten-statement-on-senate-permitting-reform

### Palantir – Alex Karp och Form 144
- Två separata Form 144-notiser daterade 20 november anger 90 000 respektive 585 000 föreslagna aktier. Tillsammans: 675 000 aktier och cirka 99,7 MUSD enligt notiserna. 90 000-notisen anger en Rule 10b5-1-plan antagen 12 mars 2026; 585 000-notisen har en annan kommentar om flerdagarsförsäljning/förhandsanmälan och anger inget planadoptionsdatum. Form 144 bevisar inte att aktierna sålts. Form 4-kontroll återstår.
- Evidensnot: https://github.com/selotisk-source/Folktribunalen/blob/research/2026-11-22-news-watch/editorial/evidence-notes/2026-11-24-palantir-karp-form144-double-notice.md
- Primärfiling 90 000: https://www.sec.gov/Archives/edgar/data/1321655/000195004726011389/0001950047-26-011389-index.htm. SEC-katalogen listar accession 0001950047-26-011411 för 585 000-notisen; värdena är även transkriberade av StockTitan.

### Gripen över Polen
- Polens BBN bekräftar tre nedfallsplatser den 20 november och identifierar en Kh-101 vid Nowy Lipowiec; två andra objekt är preliminärt en ytterligare robot och en jetdriven drönare. Uppgiften om ett villkorat eldtillstånd till svensk Gripen-pilot och utebliven avfyrning på grund av väder återges av Kyiv Independent med hänvisning till den polske operativa befälhavaren; separat svensk myndighetsbekräftelse har inte hittats. Inget påstående om att Gripen sköt ned ett mål.
- Evidensnot: https://github.com/selotisk-source/Folktribunalen/blob/research/2026-11-22-news-watch/editorial/evidence-notes/2026-11-24-gripen-poland-incident-followup.md
- Källor: https://www.bbn.gov.pl/pl/wydarzenia/10584%2CNaruszenie-polskiej-przestrzeni-powietrznej-Komentarz-Szefa-BBN.html · https://kyivindependent.com/swedish-gripen-pilot-unable-to-shoot-down-suspected-russian-missile-over-poland-due-to-poor-weather-commander-says/

### PR- och artikelstatus
- PR #79:s researchgren research/2026-11-22-news-watch är 17 commits före main, 0 bakom och innehåller 10 evidensnoter; fyra nya noter daterade 24 november har lagts till. PR #79 förblir research/Draft och är inte en publiceringsartikel.
- PR #71 är fortsatt enda aktiva huvudartikel. Chefredaktören har godkänt exakt d7a9d7e907f6e3bccfb2a6e212402ca297d06b7a; nuvarande PR-head 1a5b802932e3a50d755519045ed0ec970a8308fc ligger fyra commits senare och omfattas inte av godkännandet. Publicering är blockerad av tom Postgres-IP-allowlist, DNS-fel till båda Render-domänerna och avsaknad av DB-koppling i statisk frontend. PR #38 förblir parkerad.
- Ingen merge, deploy, databasändring, frontendändring eller LIVE-publicering har genomförts.

## Daglig kontroll – 25 november 2026, 03:15 EET

### Aktiv huvudartikel och versionsbundet beslut
- **PR #71 – Europas AI-infrastruktur:** Open/Draft, aktuell head `1a5b802932e3a50d755519045ed0ec970a8308fc`, bas `main` på `04e00e97b35bb984d783bab652011a3d7441a0cd`, 53 commits och två ändrade filer enligt GitHub PR-metadata.
- GitHub PR-kommentarerna innehåller ett dokumenterat chefredaktörsbeslut den 24 november för exakt äldre commit `d7a9d7e907f6e3bccfb2a6e212402ca297d06b7a`. Den nuvarande headen är senare och omfattas inte. PR #71 förblir Draft. Aktuell review-kontroll: 0 review submissions och 0 inline review threads. Den senare PR-kommentaren dokumenterar versionsgränsen och är inte ett nytt godkännande av head `1a5b802...`.
- **PR #73 – masterplan/hyllningsmodul:** Open/Draft, head `6cffb091ba4d406a9d968c11eeef45d5b9afc560`. Denna statusuppdatering görs endast på PR #73:s dokumentationsgren; main ändras inte.
- PR #38 – Synkronicitetsprotokollet – ligger fortsatt parkerad tills huvudspår 2 har en giltig versionsgodkänd publiceringsväg och faktisk LIVE-kontroll.

### Render – ny läsning i My Workspace
- Workspace: My Workspace, `tea-dbjt81flk1mc73a82rg0`.
- Statisk tjänst `folktribunalen` (`srv-dblpumgm7kps73bv55e0`): ej suspenderad, auto-deploy från `main`. Senaste listade deployment är fortsatt `dep-dbt4qddg1s2s738p7bmg`, status `live`, commit `a43f1579058824a36ccad6245d4616551505431e`, färdig 16 november 2026 00:24:32 UTC.
- Redaktionell backend `folktribunalen-editorial` (`srv-dblq2r0n74is73cchqh0`): ej suspenderad, auto-deploy från `main`. Senaste listade deployment är fortsatt `dep-dblq3nafngtc73c0l87g`, status `live`, commit `6a835783553565f239864a9da7160d9f79f692b2`, färdig 4 november 2026 21:22:06 UTC.
- Render-listningen bekräftar tjänsternas nuvarande metadata och historiska senaste live-deployer; den bevisar inte att deras HTTP-endpoints svarar.
- Postgres: tidigare läst metadata i PR #71 anger `available`, `ipAllowList=[]` och expiry 4 december 2026 21:18:55 UTC. Ingen ny SQL-fråga kördes i denna kontroll; tidigare `SELECT 1` nekades av den tomma allowlisten. Ingen databasändring.
- Publik route `https://folktribunalen.onrender.com/` och backend `https://folktribunalen-editorial.onrender.com/api/health` kunde inte hämtas via webbläsarkontrollen (URL not accessible). Ingen HTTP-status, rubrik, ingress eller fulltext har erhållits. Route är inte LIVE-kontrollerad.

### Sidospår – Storsjö/Cladonia, utan ny huvudartikel
- PR #4 är Open/Draft. PR #32 är ett separat utkastspår; ingen av dem aktiveras som huvudartikel.
- SVT-sidan ”Debatt och upprop efter Palantir-vd:ns köp i Härjedalen” hämtades i fulltext. Sidans publiceringsdatum är **9 november 2026**, trots att sökindexets kortutdrag gav intryck av en nyare publicering. Den ska därför inte registreras som en nyhet från 25 november.
- Fulltexten återger ett upprop med över 30 000 underskrifter, kommunalrådets uppgift att ett möte med Cladonia skjutits upp, samt ett mejlsvar från bolaget om allemansrätt, samebyarnas renbete, servitut/ledningsrätter, jaktupplåtelser, skogsbruksplan, ingen planerad vinteravverkning och upprustning av befintliga stugor/vägar. Alla bolagsuttalanden är partsuppgifter återgivna av SVT, inte kontrollerade avtalsvillkor eller myndighetsbeslut.
- Källan tillför ingen daterad ny utveckling jämfört med redan dokumenterade SVT-uppgifter. Den kan användas som primär publiceringskälla för vad SVT rapporterade den 9 november, men inte som ny evidens om vad som hänt den 25 november.
- Källa: https://www.svt.se/nyheter/lokalt/jamtland/debatt-och-upprop-efter-palantir-vdns-kop-i-harjedalen

### Arbetsbeslut
- PR #71 förblir enda aktiva huvudartikel och Draft. Inget godkännande av nuvarande head har dokumenterats.
- Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering har gjorts.
- Nästa sidospår i rotationslistan kvarstår Storsjö/Cladonia; nästa huvudartikel kvarstår PR #38 efter avslutad huvudspår-2-cykel.


## Daily Desk – 25 november 2026

### Dagens rotation: Storsjö kapell / Cladonia

Föregående sidospår var Frölunda (PR #74, 24 november). Dagens minst nyligen avancerade dokumenterade kultur-/markspår är Storsjö/Cladonia, med senaste konkreta uppdateringar i PR #4 och #32 den 12–13 november. PR #4 och #32 är båda Open/Draft; PR #32 är dagens arbetsgren.

**Ny evidensnot:** `editorial/evidence/2026-11-25-storsjo-v-markforvarv-politisk-reaktion.md` på PR #32.
- Aftonbladet publicerade 20 november en debattartikel av Vänsterpartiets Birger Lahti och Elin Hoffner om skärpt granskning av stora markförvärv.
- Klassificering: daterad uppdatering till befintligt artikelutkast.
- Källan dokumenterar en politisk ståndpunkt, inte ett myndighetsbeslut, ett lagförslag eller ett konstaterande om olaglighet/säkerhetsrisk i det aktuella förvärvet.
- Omni återger debattartikeln 21 november. Tidigare SVT/SR-uppgifter om ISP, Länsstyrelsen och kommunmötet hålls separata från debattörernas argument.
- Nästa bevisluckor: originalbeslut från ISP (27 augusti) och Länsstyrelsen (9 september), kommunens mötesanteckningar samt eventuella efterföljande riksdags-/regeringshandlingar.

**Föreslagen artikelvinkel för ett avgränsat tillägg:** ”Markaffären blir också en fråga om politisk kontroll”. Ingen full omskrivning.

### Huvudartikelkö och projektstatus
- Aktiv huvudartikel: PR #71, Europas AI-infrastruktur, Open/Draft, head `1a5b802932e3a50d755519045ed0ec970a8308fc`. Separat godkännande av exakt aktuell commit saknas.
- Nästa huvudartikel: PR #38, Synkronicitetsprotokollet, fortsatt parkerad tills huvudspår 2 har korrekt publicerats via admin och publik route har kontrollerats.
- Frölunda PR #74: föregående leverans, Draft.
- Cypern PR #81: föregående dessförinnan, Draft.
- Varna/Svarta havet PR #80: senaste WFP-noten kvarstår; ingen ny Varna-specifik utveckling har lagts till i dagens leverans.
- Skaga kapell PR #69, Sofia PR #77/#78, Böckernas väg till Athos PR #76, strategiska råvaror, finans, kyrkor, Libanon, Fennoskandien/Storsjö och övriga dokumenterade serier ligger kvar enligt tabellerna ovan. Ingen parkerad huvudartikel har aktiverats.

### Hormuz
Endast separat bevakningsström. Ingen ny, källkontrollerad signal som motiverar en kompletterande evidensnot har lagts till i denna körning. Hormuz har inte påverkat rotationsordningen.

### Teknik, åtkomst och publiceringsspärr
- GitHub: PR #32 kontrollerad Open/Draft före och efter ny evidenscommit; PR #71 och #73 kontrollerade Open/Draft. Inga review submissions på PR #32 eller #71 i denna kontroll.
- Hermes: senaste dokumenterade tjänsteinventering visade ingen Hermes-tjänst. Ingen ny Hermes-endpoint har kunnat bekräftas i denna körning; tillgänglighet kvarstår som blockerad/oklar.
- Källåtkomst: Aftonbladets debattartikel, Omni, Sveriges Radio och SVT kunde hämtas. ISP:s och Länsstyrelsens originalbeslut samt kommunens mötesanteckningar saknas fortfarande.
- Redaktionell backend/databas: ingen ny end-to-end-kontroll genomfördes. Senast dokumenterade blockerare kvarstår: Render-arbetsyta/endpointkontroll ej fullföljd och Postgres allowlist/anslutning blockerade.
- Publik artikelroute: ingen ny HTTP-status eller kontroll av rubrik, ingress och fulltext genomfördes. PR #71 är inte LIVE-kontrollerad.

**PR-spärr:** Alla artikel- och research-PR:er ska förbli Draft. Ingen PR-statusändring, merge, cherry-pick, deploy, DB-/frontendändring eller publicering har gjorts. Historiska avvikelser PR #56 och #66 kvarstår endast som dokumenterade avvikelser; inga nya deployer.

### Nästa rotation
Nästa sidospår efter dagens Storsjö/Cladonia-leverans väljs på nytt efter minst nyligen avancerade status och dokumenterad projektbrief. Den formella huvudartikelkön är oförändrad: PR #71 aktiv, PR #38 nästa men parkerad.

### Återkommande hyllning
Denna utgåva ska behålla de sex återkommande namnen: Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; Vasil Ivanov Kunchev, 1837–1873). Levski-avsnittet ska länka till National Museum Vasil Levski – Documentary Heritage (https://vlevskimuseum-bg.org/en/documentary-heritage/) och Bulgariens nationalbiblioteks material om Levski's Notebook (https://www.nationallibrary.bg/levski/). Arkivbelagda uppgifter ska hållas åtskilda från hyllning och tolkning; inga citat utan originalkontroll.


### Supplemental Hormuz-not – 25 november 2026
- PR #79 har fått en separat evidensnot: `editorial/evidence-notes/2026-11-25-hormuz-ukmto-219-imo-141.md`, commit `9d5383b65463cd65a6be482ee3ae78eea06ed2a4`.
- UKMTO Warning 219-26 är daterad 24 november och avser en verifierad, tidsfördröjt rapporterad händelse 23 november 20:25 UTC: tre österutgående fartyg träffade av okända projektiler, samtliga besättningar redovisade och fartygen fortsatte; skador/miljöpåverkan okända.
- IMO:s bekräftade översikt anger 141 incidenter och 25 dödsfall bland sjöfolk per 23 november. Detta är en regional aggregatpost, inte en räkning enbart av incidenter i själva sundet.
- Klassificering: daterad uppdatering till befintlig Hormuz-bevakning. Supplementalnot endast; ingen ändring av portföljrotation eller huvudartikelkö.

### Nästa sidospår efter Storsjö
PR-metadata visar att Libanonspåret senast uppdaterades 11 november (PR #39) och 13 november (PR #22), äldre än Skaga (17 nov), Böckernas väg till Athos (20 nov), Sofia/ODJURET (21 nov), Varna (22–24 nov), Cypern (23 nov) och Frölunda (24 nov). Därför är **Libanon** nästa sidospår enligt minst nyligen avancerad status. Använd de befintliga PR #22/#39-briefarna; skapa inte en ny vinkel innan deras dokumenterade scope har lästs. Finans PR #49 (12 nov) och strategiska råvaror PR #65 (13 nov) ligger därefter bland de äldre portföljspåren.


## Daily Desk – 26 november 2026

### Aktiv huvudartikel – PR #71
- **Status:** Open / Draft. Endast huvudartikel i formell kö; PR #38 – Synkronicitetsprotokollet – fortsatt parkerad.
- **Exakt aktuell head efter dagens uppdatering:** `e604b54471a563b019251a2ae6fe567b84e73364`. PR #71 har 42 commits och två ändrade filer. GitHub returnerade först `mergeable=false`; efter uppdatering av PR-metadata returnerade slutkontrollen `mergeable=true`. Ingen merge har genomförts.
- **Godkännande:** PR #71:s GitHub-tidslinje innehåller ett dokumenterat chefredaktörsbeslut av äldre commit `d7a9d7e907f6e3bccfb2a6e212402ca297d06b7a`. Beslutet omfattar inte dagens uppdaterade head. Inga GitHub review submissions eller inline review threads finns; PR-kommentarerna är faktakontroll och versionsavgränsning, inte ett godkännande av aktuell head.
- **Dagens artikeluppdatering:** nytt avsnitt om CRA:s Prague Gateway baserat på Corilis Digital Infrastructure delårsrapport till 30 september, publicerad 24 november. Artikeln har nu 54 primärkällor och fortsatt 27 oberoende/kompletterande rapporteringskällor. Bolagets uppgifter om 50 MW nätkraft, 22 MW 2N-redundans/17,3 MW redundant IT, 45 MW avsiktsförklaringar och första modul omkring mitten av 2028 märks som bolagsuppgifter. Ingen Gigafactory-tilldelning eller formell anbudsinlämning hävdas.
- **Artikelgren:** `editorial/europe-ai-infrastructure-review-2026-11-17`. Artikel och dossier är uppdaterade och inlästa från GitHub efter skrivning.

### Sidospår – Storsjö/Cladonia
- PR #32 kontrollerades: Open/Draft, 20 commits, tre ändrade filer. Ingen ny evidensnot lades till i denna körning; 25 november-noteringen om SVT:s publiceringsdatum och partsuppgifterna ligger kvar.
- Nästa sidospår enligt senaste dokumenterade rotation är Libanon (PR #22/#39), men detta är endast bevakningsordning. Ingen ny huvudartikel eller sidospårs-PR skapades i denna körning.

### GitHub och PR-spärr
- PR #71: Open/Draft; exakt head ovan.
- PR #73: Open/Draft; masterplanen uppdateras endast på dess befintliga dokumentationsgren.
- PR #32: Open/Draft.
- PR #71:s kommentarhistorik kontrollerades. Det finns ett äldre versionsbundet godkännande för `d7a9d7e...`, men inte för aktuell head. Ingen PR-status ändrades. Ingen merge, cherry-pick, databasändring, frontendändring eller publicering.

### Render – faktisk metadata- och deploymentkontroll 26 november
Render-arbetsytan My Workspace (`tea-dbjt81flk1mc73a82rg0`) valdes och tjänster/deployer lästes:
- **Statisk webbplats:** `folktribunalen`, service `srv-dblpumgm7kps73bv55e0`, branch `main`, auto-deploy vid commit, inte suspenderad. Senaste listade live-deploy `dep-dbt4qddg1s2s738p7bmg`, commit `a43f1579058824a36ccad6245d4616551505431e`, 16 november 2026 00:24:32 UTC.
- **Redaktionell backend:** `folktribunalen-editorial`, service `srv-dblq2r0n74is73cchqh0`, branch `main`, auto-deploy vid commit, inte suspenderad. Senaste listade live-deploy `dep-dblq3nafngtc73c0l87g`, commit `6a835783553565f239864a9da7160d9f79f692b2`, 4 november 2026 21:22:06 UTC.
- **Postgres:** separat `list_postgres_instances` och `get_postgres` 26 november bekräftade `available`, Free-plan, `ipAllowList=[]`, expiry `2026-12-04T21:18:55.067Z`. En ny read-only `SELECT 1 AS connection_test` nekades eftersom externa anslutningar blockeras av tom allowlist; hosted Render MCP saknar en allowlistbar klient-IP. Ingen allowliständring eller databasändring.
- Render-listan visar att båda tjänsterna auto-deploy från `main`. Dagens ändringar ligger endast på PR-grenar, inte på main; ingen deploy har utlösts av dagens GitHub-skrivningar.

### Publik route – kontroll 26 november
Webbläsarhämtning försöktes för:
- `https://folktribunalen.onrender.com/`
- `https://folktribunalen.onrender.com/#/artikel/europas-ai-infrastruktur`
- `https://folktribunalen-editorial.onrender.com/api/health`

Alla tre returnerade URL-not-accessible i webbläsarverktyget. Det ger ingen HTTP-status eller sidtext. Publik route är inte LIVE-kontrollerad; ingen rubrik, ingress eller fulltext kan därför bekräftas.

### Publiceringsarkitektur och blockerare
- Senaste dokumenterade kodgranskning visar att publika frontend hämtar artikelkort och brödtext från statiska arrayer i `src/app.js`, inte från redaktionella DB-API:t.
- Admin-UI och backend binder inte en publicering till exakt godkänd GitHub-commit och admin-UI:t importerar inte PR-fulltexten. Ingen godkänd, testad publiceringskedja från PR #71 till publika sidan är etablerad.
- Extern DB-anslutning har tidigare blockerats av tom IP-allowlist. Ingen allowlist har öppnats.
- Fortsätt i utkast och dokumentera blockeraren; använd inte statisk frontendändring eller annan publiceringsväg som genväg.

### Återkommande hyllning
Varje utgåva behåller Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski. Levski-källorna ska fortsatt länkas i varje utgåva:
- https://vlevskimuseum-bg.org/en/documentary-heritage/
- https://www.nationallibrary.bg/levski/
Arkivbelagda uppgifter hålls åtskilda från hyllning och tolkning; inga citat utan originalkontroll.

### Arbetsbeslut
- PR #71 är fortsatt enda aktiva huvudartikel.
- PR #38 får inte startas före separat godkännande, fungerande ansluten publiceringsväg och faktisk LIVE-kontroll av huvudspår 2.
- Inga PR:er har konverterats från Draft. Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering har utförts.


---

## Daglig arbetskontroll – 26 november 2026, 08:18 EET

### Versions- och publiceringsspärr – huvudspår 2

- Artikel: *Vem bygger Europas AI-infrastruktur – och vem betalar elräkningen?*
- Senast dokumenterat versionsbundet chefredaktörsgodkännande: commit `d7a9d7e907f6e3bccfb2a6e212402ca297d06b7a`. Godkännandet gäller endast denna commit.
- Senast dokumenterade PR-head i masterplanen: `1a5b802932e3a50d755519045ed0ec970a8308fc`, senare än godkänd commit. Den headen är inte godkänd.
- GitHub-verktygets issuesökning gav ingen PR-lista i denna körning; därför kan aktuell PR-state/head inte nybekräftas via den sökningen. Senast verifierade repositorynotering 25 november var PR #71 Open/Draft, utan review submissions. Behandla detta som senast dokumenterad status, inte en ny kontroll.
- Ingen merge, deploy, databasändring, frontendändring eller LIVE-publicering har gjorts. Ingen HTTP-status eller publik fulltext har erhållits.
- Nästa huvudartikel PR #38 förblir parkerad tills den godkända versionen av artikel 2 har publicerats via redaktionens adminväg och publik route har kontrollerats.

### Nyhetskontroll – 26 november

**Hormuz och sjöfarten**
- UKMTO Warning 220-26 är en verifierad, tidsfördröjd rapport om en tanker som träffades av okänd projektil i Hormuzsundet den 22 november kl. 20:32 UTC. Fartyget fortsatte sin färd; besättningen var redovisad; skador och miljöpåverkan var okända. UKMTO:s incidentlista gav 0 rapporter när sidan öppnades i denna kontroll, så PDF-varningen används som primär källa.
- Reuters rapporterade 25 november att Irans revolutionsgardes flotta hävdade att två tankfartyg träffat minor, exploderat och brunnit. Det är en iransk partsuppgift. Ingen koppling till UKMTO 220-26 eller oberoende fartygsidentifiering är fastställd.
- Källor: https://www.ukmto.org/-/media/ukmto/products/20261124-ukmto_warning_220-26.pdf ; https://www.reuters.com/world/iran-says-ships-hit-mines-hormuz-warns-vessels-coordinate-passage-2026-11-25/

**Palantir – Form 4, korrigering av insiderbevakningen**
- SEC:s Form 4 för Alex Karp, inlämnad 24 november med rapportperiod 23 november, visar att RSU-rättigheter vestades och att aktier konverterades och såldes automatiskt för att täcka skatteinnehållning enligt Rule 10b5-1-plan. Formuläret anger bland annat försäljningstransaktioner den 23 november; det ska inte beskrivas som ett fritt, diskretionärt marknadssälj utan att fotnoterna redovisas.
- SEC:s Form 4 för Sankar Shyam, inlämnad 24 november, beskriver automatiska försäljningar för skatteinnehållning i samband med RSU-vesting och enligt Rule 10b5-1-plan.
- SEC:s Form 4 för David Glazer, inlämnad 24 november, anger motsvarande automatisk försäljning för skatteinnehållning.
- Viktig rättelse: äldre nyhetsnoter som summerade Form 144-förslag som om de vore genomförda försäljningar ska hållas åtskilda från Form 4-transaktioner. Form 144 är en avsikts-/förhandsnotis; Form 4 redovisar transaktioner. Även Form 4-fotnoter måste läsas innan transaktionens ekonomiska innebörd beskrivs.
- Källor: https://www.sec.gov/Archives/edgar/data/1321655/000182395126000013/xslF345X06/wk-form4_1795568742.xml ; https://www.sec.gov/Archives/edgar/data/1321655/000182415926000021/xslF345X06/wk-form4_1795568778.xml ; https://www.sec.gov/Archives/edgar/data/1321655/000182394026000014/xslF345X06/wk-form4_1795568616.xml

**USA:s kongress – BAAJA**
- Senatens ändrade H.R. 2347 passerade senaten 62–33 den 19 november. Den 24 november skickades meddelandet om senatens åtgärd till representanthuset.
- House Rules Committee har annonserat möte måndag 30 november kl. 16.00 ET om senatens amendment till H.R. 2347. Förslaget är inte lag. Beskriv det som senatens ändrade text på väg för behandling i representanthuset, inte som antagen lag.
- Källor: https://www.civicgate.org/bill/hr-2347-119 ; https://rules.house.gov/media/announcement/meeting-announcement-november-30-2026 ; https://rules.house.gov/bill/119/hr-2347

**Europeisk AI-infrastruktur**
- Reuters rapporterade 25 november om kommissionens förslag till Quantum Act och ett riktat kapitalinstrument på 50 miljarder euro. Detta är ett förslag inom kvantteknik, inte en beviljad datacenterbudget eller ett beslut om AI-gigafabriker. Det kan användas som separat framtidstekniknot, inte blandas in i artikel 2:s datacenterkapacitetsmått.
- Reuters 19 november uppgav att OVHcloud lanserat 55 europeiskt hostade moln-/AI-produkter och att bolaget anger 110 MW tillgänglig datacenterkapacitet. Det är bolagets uppgift om tillgänglig kapacitet, inte oberoende mätt IT-last.
- Källor: https://www.reuters.com/world/china/europe-plans-50-billion-sovereign-tech-equity-fund-boost-quantum-technology-2026-11-25/ ; https://www.reuters.com/business/ovhcloud-launches-ai-cloud-products-hosted-europe-2026-11-19/

**Gripen över Polen**
- Senaste kontrollerade svenska primärkälla är Försvarsmaktens meddelande 20 november om en flera timmar lång luftförsvarsinsats med svenska Gripen, polska F-16 och nederländskt tankflyg. Ingen ny svensk primäruppgift om en ny separat insats identifierades i denna kontroll.
- Källa: https://www.forsvarsmakten.se/kontakt/press-och-media/svenska-jas-gripen-i-luftforsvarsinsats-over/

### Sidospårsleverans – Storsjö kapell i Härjedalen / Cladonia

**Ny researchstatus, ej färdig artikel:**
- Flera publicerade uppgifter har behandlat 15 000 hektar som en enda affär. En ny dokumentledtråd från en offentlig genomgång av länsstyrelsehandlingar pekar på två köpekontrakt undertecknade 4 augusti 2026: ett större förvärv om 14 504 hektar för 235 miljoner kronor och ett mindre om 302,9 hektar för 5 miljoner kronor. Sammanlagd areal enligt den redovisningen blir 14 806,9 hektar och sammanlagd köpeskilling 240 miljoner kronor.
- Denna uppdelning och hänvisningarna till Länsstyrelsens diarienummer 5618-2026 och 5617-2026 samt lantmäteriförrättning Z26371 är ännu en dokumentledtråd, inte primärverifierad av redaktionen: originalbesluten, köpekontrakten, förrättningsakten och lagfartsuppgifterna måste hämtas in innan siffrorna skrivs som slutligt fastställda.
- Fastighetsvärlden rapporterade 19 oktober att den större transaktionen avser Berg Storsjö 12:9 samt delar av ytterligare 14 fastigheter och att de två mindre fastigheterna är Berg Storsjö 18:3 och 18:5. Detta ger en oberoende journalistisk kontroll av fastighetsbeteckningarna, men inte ersättning för förrättningsakten.
- Länsstyrelsens tillståndsdatum förekommer som 7 respektive 9 september i olika sekundära redogörelser. Datumkonflikten lämnas öppen tills de två besluten har hämtats.
- ISP:s beslut om anmälan enligt lagen om granskning av utländska direktinvesteringar uppges ha fattats 27 augusti och lämnats utan åtgärd; Göteborgs universitet återger SVT:s rapportering. Beslutets fulltext ska hämtas och läsas innan artikelns säkerhetsanalys formuleras.
- Lokal användning: kommunen uppgav efter möte med bolagsföreträdare 11 november att inga stora planer presenterades; kommundirektören uppgav att datacenter eller mineralutvinning inte presenterades. Detta är kommunföreträdares återgivning av mötet, inte bindande framtida användningsvillkor.
- Jakträtt: sekundärrapportering anger att två jaktlag förlorat upplåtelser och att ett tredje påverkas senare. Avtal, uppsägningar, datum och berörda jaktområden måste kontrolleras mot upplåtelsehandlingar och berörda jaktlag.
- Fornsök har inte ännu körts som en geografisk overlay mot en juridiskt säker fastighetsgeometri. Inga specifika gravar, bronsålderslämningar eller depåfynd får tillskrivas markområdet innan koordinater och registerposter har matchats.
- Lantmäteriet framhåller att registerkartans gränser inte har rättsverkan och att förrättningsakten med förrättningskarta gäller vid konflikt. Det styr den fortsatta kartmetoden.
- Platsavgränsning: Storsjö kapell i Härjedalen hålls strikt åtskilt från Storsjön vid Östersund/Frösön.

**Källor och kontrollpunkter**
- SVT Jämtland, 28 september, uppdaterad 12 oktober: https://www.svt.se/nyheter/lokalt/jamtland/techmiljardar-koper-skog-i-storsjo-kapell-i-bergs-kommun
- Fastighetsvärlden, 19 oktober: https://www.fastighetsvarlden.se/notiser/palantirs-vd-kopt-ytterligare-i-harjedalen/
- Skogsaktuellt, 28 september: https://www.skogsaktuellt.se/artikel/2240722/techmiljardr-kper-15-000-hektar-skog-i-hrjedalen.html
- Bergs kommunmöte, återgivet 11 november: https://dagensbarometer.se/ekonomi/15-000-hektar-skog-i-harjedalen-karps-bolag-traffade-bergs-kommun
- Lantmäteriet om fastighetsregistret och förrättningsakten: https://www.lantmateriet.se/sv/fastighet-och-mark/information-om-fastigheter//Fastighetsregistret
- Riksantikvarieämbetets Fornsök: https://app.raa.se/
- Göteborgs universitet om lagstiftning och ISP-prövningen, 2026: https://www.gu.se/nyheter/hur-mycket-av-sverige-kan-en-utlandsk-miljardar-kopa-det-har-sager-svensk-lag

### Arbetsstatus och ordning

- Huvudspår 2 är fortfarande enda aktiva huvudartikel. Endast commit `d7a9d7e907f6e3bccfb2a6e212402ca297d06b7a` har dokumenterat versionsbundet godkännande; senare versioner får inte föras vidare.
- Publiceringsvägen är fortsatt blockerad enligt senast dokumenterade status: ingen bekräftad import av GitHub-text till redaktionell admin, Postgres extern åtkomst med tom allowlist och tidigare DNS-fel för publik route. Dessa hinder har inte nytestats i denna körning.
- PR #38/Synkronicitetsprotokollet förblir nästa huvudartikel men får inte aktiveras före artikel 2:s faktiska LIVE-kontroll.
- Dagens sidospår har fört Cladonia/Storsjö kapell framåt med en dokumentbaserad kontrollplan och identifierade datum-/arealkonflikter. Det är inte en komplett artikel och inte i godkännandekön.
- Återkommande hyllning kvarstår: Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; 1837–1873). Levski-notisen ska fortsatt baseras på National Museum Vasil Levski och Bulgariens nationalbibliotek; inga okontrollerade citat.


## Daglig redaktionskontroll – 27 november 2026, EuroHPC-korrigering

**Viktig rättelse i huvudspår 2:** EuroHPC JU:s officiella upphandlingssida har en ny uppdatering daterad **25 november 2026**. Lot 2 (storskaliga AI-gigafabriker) har förlängts från 3 december till **30 december 2026 kl. 17.00 Europe/Luxembourg**. Lot 1 kvarstår till **4 februari 2027 kl. 17.00**. Sista dag för frågor om Lot 2 är **9 december 2026**. Status visas som Open. Primärkälla: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en

Tidigare uppgifter i denna masterplan och äldre daterade dossiernoter om Lot 2 den 3 december är historiska och supersederade. De får inte återanvändas som aktuell frist. Artikelutkastet och dossiern i PR #71 har korrigerats; den ändringen skapar en ny version och kräver nytt separat chefredaktörsgodkännande. PR #71 förblir Draft. Ingen merge, deploy, DB-ändring, frontendändring eller publicering.

**Versionsläge:** PR #71 hade head `7c4c9efc43cd75fb2911c28f5b05a2846d25ec14` före denna korrigering. PR #73 hade head `bc70b65574d8c31818fe28b02f46d1b715a3be4e`. Nya commit-SHA:n ska hämtas efter filuppdatering och redovisas som nya Draft-versioner.

**Övrig portföljkontroll:** PR #71, #73, #77 och #69 rapporteras Open/Draft. Review submissions kontrollerade för #71, #73 och #77: inga. PR #38 förblir parkerad eftersom artikel 2 saknar godkännande för aktuell version och LIVE-kontroll. Sofia-spåret (#77) har ett researchpaket med nio evidensnoter; det är sidospårsresearch, inte en andra aktiv huvudartikel.

**Publiceringsspärr:** PR #71:s tidigare godkännande omfattade endast commit `e604b54471a563b019251a2ae6fe567b84e73364`. Det gäller inte tidigare head `7c4c9efc43cd75fb2911c28f5b05a2846d25ec14` och inte heller den korrigerade version som nu skapas. Endast uttryckligt godkännande av exakt ny commit kan föra den vidare. PR förblir Draft.


**Slutlig head-kontroll 27 november 2026, 08:45 EET:** efter en ytterligare precisering av artikelns EuroHPC-stycke är PR #71:s aktuella Draft-head `e61491b9241997cdb28da757d37401f766b90096` (47 commits, två filer). Denna head ersätter tidigare noterade `71fc990a51a7a218919db00c75817787a89d73b1`. PR #73:s masterplan-head efter dagens dokumentationsuppdatering är `590839f426a83c90739c2813ed98bd2a9c816977`. Båda PR:erna är Open/Draft. Ingen review submission finns för #71. Det tidigare chefredaktörsgodkännandet gäller inte den nya headen.


---

## Daglig arbetskontroll – 28 november 2026, 03:16 EET

### Aktiv huvudartikel – PR #71
- **Artikel:** *Vem bygger Europas AI-infrastruktur – och vem betalar elräkningen?*
- **Aktuell artikelversion:** commit `ad021df5dbb2f2db4f3ce29a62e2fc9e1cf1cfb6`; PR-head efter dossieruppdateringen `9e31b5ce85c7fb765d3c633afb6f79a39d168386`.
- **Nytt case:** Belgien/Aiseau-Presles. Artikeltexten redogör för Valloniens stopporder 26 november, med tydlig skillnad mellan ursprungligt bygglov och återkallad ändring, partsuppgifter från Greenpeace, rapportering från Belga/AFP/The Guardian samt att misstanke inte är dom. Dossiern listar de fem centrala originalhandlingar som fortfarande saknas.
- **EuroHPC:** officiell sida direktkontrollerad 28 november. Status Open; Lot 2 30 december 2026 kl. 17.00, Lot 1 4 februari 2027 kl. 17.00, frågor Lot 2 senast 9 december. Äldre 3-decemberdatum är supersederade.
- **PR-state:** Open/Draft, 49 commits, två ändrade filer. Inga review submissions eller review threads. Aktuell version saknar versionsbundet chefredaktörsgodkännande; tidigare godkännande täckte endast äldre commit `e604b54471a563b019251a2ae6fe567b84e73364`.
- **Artikelstruktur:** tolv huvudavsnitt, slutsats, faktaruta, primärkällor/partsuppgifter och oberoende rapportering; fulltext, faktakontroll, bildförslag och öppna frågor finns i dossiern. Ingen publiceringsåtgärd.

### GitHub, Render och faktisk route
- **PR #71:** https://github.com/selotisk-source/Folktribunalen/pull/71 – Open/Draft, head `9e31b5ce85c7fb765d3c633afb6f79a39d168386`.
- **PR #73:** denna masterplanändring ligger kvar i separat Draft-PR; ingen merge.
- **Statisk Render-tjänst:** `folktribunalen`, service `srv-dblpumgm7kps73bv55e0`, inte suspenderad, auto-deploy från main. Senaste listade Live-deploy: `dep-dbt4qddg1s2s738p7bmg`, commit `a43f1579058824a36ccad6245d4616551505431e`, färdig 16 november 2026 00:24:32 UTC.
- **Redaktionell backend:** `folktribunalen-editorial`, service `srv-dblq2r0n74is73cchqh0`, inte suspenderad, auto-deploy från main. Senaste listade Live-deploy: `dep-dblq3nafngtc73c0l87g`, commit `6a835783553565f239864a9da7160d9f79f692b2`, färdig 4 november 2026 21:22:06 UTC.
- **Postgres:** status `available`, Free-plan, `ipAllowList=[]`, expiry `2026-12-04T21:18:55Z`. Ingen databasfråga eller ändring gjord.
- **Route-test 28 november:** `curl` mot startsidan, artikelrouten och backend `/api/health` gav DNS-fel `Could not resolve host`, HTTP `000`. Ingen HTTP-status, rubrik, ingress eller fulltext kunde hämtas. LIVE-kontroll saknas.
- **Arkitekturspärr:** publika frontend läser statiska arrayer i `src/app.js`; admin kan inte importera PR-fulltext eller binda publicering till exakt commit. Databasstatus och adminväg utgör inte en fungerande publiceringskedja till den publika frontenden.

### Redaktionella beslut och övriga spår
- PR #71 förblir Draft. Ingen merge, cherry-pick, deploy, DB-ändring, frontendändring eller publicering.
- PR #38 – Synkronicitetsprotokollet – fortsatt parkerad. Ingen nästa huvudartikel startas före versionsbundet godkännande, fungerande ansluten publiceringsväg och faktisk LIVE-kontroll av artikel 2.
- PR #69 (Skaga/Hormuz research), PR #77 (Sofia-evidensnoter) och övriga sidospår hålls som research/Draft; inga parallella huvudartiklar.
- Övriga huvudspår behåller tidigare ordning och status. Cladonia/Storsjö, Religion/Folket/Tradition, Hormuz, Skaga och Sofia är fortsatt research- eller sidospår, inte aktiv huvudartikel.
- Återkommande hyllning i varje utgåva: Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski. Levski-underlag: https://vlevskimuseum-bg.org/en/documentary-heritage/ och https://www.nationallibrary.bg/levski/. Arkivuppgifter skiljs från hyllning/tolkning; inga citat utan originalkontroll.

**Status:** Artikel 2 är fortsatt enda aktiva huvudartikel och komplett utkast i Draft. Faktauppdatering 28 november införd. Godkännande av aktuell commit saknas. Publicering och LIVE-kontroll ej utförda.


### Redaktionell korrigering – källklassificering, 28 november 2026
- I PR #71 flyttades Greenpeace Belgiums pressmeddelande till primär-/partsuppgiftsdelen; det ligger inte längre under oberoende rapportering. Greenpeace är part i ärendet och används inte som oberoende bevis för tillståndsöverträdelse.
- PR #71:s nya aktuella head efter denna korrigering är `4a49d4d1ab8e740aeaa76e7fb0d08dd07c43eec8`. Ingen versionsbunden chefredaktörsbekräftelse finns för denna head.
- PR #71 och PR #73 förblir Open/Draft. Inga review submissions/threads på PR #71. Ingen merge, deploy, DB-ändring, frontendändring eller publicering.


### Slutlig versionskontroll – 28 november 2026
- Efter dossierns källklassificeringsnotering är PR #71:s aktuella head `c493f86a04392440797bd8ec24c43cdf5ca3e65d` (51 commits, två ändrade filer). Senaste artikeltextcommit är `4a49d4d1ab8e740aeaa76e7fb0d08dd07c43eec8`; efterföljande commit uppdaterade dossiern.
- PR #71 är Open/Draft, inga review submissions eller review threads. Det finns inget separat godkännande av denna head.
- Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering.


### Källförteckning – numrering korrigerad, 28 november 2026
- De tre nya oberoende rapporterna om Aiseau-Presles är numrerade 31–33; tidigare poster 28–30 för Uniper/EBRD behålls. Greenpeace är fortsatt separat klassificerad som partsuppgift.
- PR #71 efter artikel- och dossierkorrigering: head `00da6a75045ddf696740512f8bb4f3ee89a644ae` (53 commits, två ändrade filer). Senaste artikeltextcommit `e7f5d5c9a74f48c8b31e79ca8e42974754972cb2`.
- PR #71 Open/Draft; inget nytt versionsbundet chefredaktörsgodkännande. Ingen merge eller publiceringsåtgärd.


## Daily desk – 29 november 2026, 08:47 EET

### Ny huvudnyhet: Polen tecknar femårigt Palantir-avtal

**Primärkälla:** Polens försvarsministerium publicerade 27 november att ett avtal undertecknats med Palantir Technologies Poland om programvara för ett AI-baserat beslutsstödsystem till de polska väpnade styrkorna. Systemet ska sammanföra och analysera data från flera källor, skapa en lägesbild och presentera handlingsalternativ för befälhavare. Ministeriets pressmeddelande anger inte kontraktsvärdet eller avtalets löptid.  
Källa: https://www.gov.pl/web/obrona-narodowa/wojsko-polskie-siega-po-nowoczesne-i-sprawdzone-technologie-wykorzystujace-sztuczna-inteligencje

**Oberoende rapportering:** Reuters rapporterade 27 november att försvarsminister Władysław Kosiniak-Kamysz uppgav ett värde om cirka 300 miljoner USD över fem år. Polskie Radio återger ministeriets och försvarsmaktens uttalanden och uppger att avtalet gäller Maven AI-programvara, med utrullning över försvarsgrenarna.  
Källor: https://www.reuters.com/technology/poland-signs-contract-with-palantir-worth-300-mln-over-5-years-2026-11-27/  
https://www.polskieradio.pl/395/7784/artykul/3757898%2Cpoland-signs-300m-deal-with-palantir-over-5-years-vows-army-keeps-the-keys

**Redaktionell faktadisciplin:**
- Skilj mellan vad det polska försvarsministeriets skriftliga pressmeddelande bekräftar och vad ministern uppgav om pris och löptid.
- Ministeriets företrädare säger att centrala servrar, nycklar och information ska förbli under polska väpnade styrkors exklusiva kontroll. Detta är ett offentligt myndighetsuttalande, inte en oberoende teknisk revision av arkitektur, åtkomst, underleverantörer, telemetri, support eller uppdateringskedjor.
- Systemet beskrivs som beslutsstöd och analys. Skriv inte att det själv fattar eller verkställer militära beslut.
- Exakt kontraktstext, bilagor, datalokaliseringskrav, exit-/portabilitetsvillkor, revisionsrätt, modell- och mjukvaruuppdateringar, ansvar vid fel, interoperabilitet och användningsbegränsningar är ännu inte offentligt granskade i detta researchpaket.
- Avtalet ska följas i huvudspår 1 (Palantir och offentlig makt), inte öppna en parallell huvudartikel. Det berör även europeisk försvarsteknisk suveränitet och bör länkas till huvudspår 2 först när analysen skiljer militär beslutsstödsprogramvara från datacenterkapacitet.

**Föreslagen artikelvinkel:** *Vem håller i nycklarna? Polen tecknar femårigt AI-avtal med Palantir*  
**Artikeltyp:** Nyhetsanalys / dokumentgranskning.  
**Ingress:** Polen har tecknat ett femårigt avtal med Palantir om AI-baserat beslutsstöd för försvarsmakten. Regeringen säger att servrar, nycklar och information ska förbli under polsk kontroll. Den avgörande frågan är vad kontroll betyder i praktiken – från dataåtkomst och programuppdateringar till revision, avtalets upphörande och möjligheten att byta leverantör.  
**Bildförslag:** Foto från den officiella signeringsceremonin hos Polens försvarsministerium; alternativt neutral bild av polska försvarsmaktens ledningsmiljö. Kontrollera fotografens kreditering och återanvändningsvillkor.  
**Öppna frågor:** Hämta avtalet och bilagor; identifiera exakt produkt-/modulomfattning; fastställ vilka myndigheter/förband som blir användare; granska datakategorier och säkerhetsklassning; kontrollera upphandlingsförfarande, kontraktsvärde och betalningsprofil; få oberoende teknisk bedömning av kontroll- och exitvillkor.  
**Status:** Researchnot färdig; komplett artikelutkast och faktakontroll återstår. Ingen separat artikel-PR skapad i denna körning. Ingen godkännandekö ännu.

### Aktiv huvudartikel – PR #71

- PR #71 är Open/Draft. Den senaste PR-body anger head `7af1283e12294f7dfbad8fd4a922da974cec72f9`; äldre godkännanden omfattar inte denna version. Ingen review submission har registrerats. PR:n förblir Draft.
- EuroHPC Lot 2-deadline är 30 december 2026 kl. 17.00; Lot 1 4 februari 2027 kl. 17.00; frågor om Lot 2 senast 9 december. Officiell upphandlingssida: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
- Portugalbeslutet 26 november om strategisk status och nätanslutning upp till 260 MVA är en nationell kandidaturåtgärd, inte bevis på formell anbudsinlämning, EuroHPC-tilldelning eller driftsatt kapacitet.
- Belgien/Aiseau-Presles: skilj myndigheternas stoppinstruktion från Googles partsuppgift om auktoriserat arbete; ingen brottslighet är fastställd.

### GitHub – öppna PR:er kontrollerade 29 november

- PR #71 – Europas AI-infrastruktur: Open/Draft.
- PR #73 – masterplan: Open/Draft.
- PR #85 – Skaga kronologi: Open/Draft.
- PR #77 – Sofia: Open/Draft.
- PR #84 – Hormuz: Open/Draft.
- PR #87 – Cypern/Larnaca arkeologiska platser: ny Open/Draft-researchnot, inte huvudartikel.
- PR #38 – Synkronicitetsprotokollet: Open/Draft och parkerad.
- Inga av dessa har godkänts för merge genom denna körning. Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller LIVE-publicering har utförts.

### Publiceringsspärr – senaste kända läge

Render-metadata i den senaste dokumenterade kontrollen: frontend och backend har äldre LIVE-deployments, men DNS/HTTP-route gav tidigare DNS-fel och Postgres hade tom IP-allowlist. Dessa är historiska mätvärden från kontrollen 29 november 02:23 EET; ingen ny HTTP- eller databasanslutning har genomförts i denna körning. Publicering får inte ske förrän adminvägen fungerar och den exakt godkända committen kan importeras och verifieras på den publika sidan.

### Portföljstatus – huvudordning

1. Palantir och offentlig makt – LIVE enligt tidigare route-test; ny Polen-affär tillför viktig uppföljning.
2. Europas AI-datacenter – enda aktiva huvudartikel, PR #71 Draft.
3. Synkronicitetsprotokollet – PR #38 parkerad tills artikel 2 är LIVE-kontrollerad.
4. Sofia – staden under staden – PR #77 research.
5. Europas strategiska råvaror – PR #83 research.
6. NVIDIA och aktiepant – research; faktisk pantsättning måste beläggas separat från GPU-finansiering.
7. Libanons kristna historia – PR #82 och relaterade Draft-delar.
8. Kyrkorna som överlevde imperierna – huvudartikel återstår.
9. Fennoskandien – huvudartikel återstår.

Separata serier: ODJURET UR DJUPET, Cladonia/Storsjö kapell i Härjedalen, Skaga kapell, Böckernas väg till Athos och Från skrift till storebror fortsätter som sidospår. Storsjö kapell i Härjedalen får inte sammanblandas med Storsjön vid Östersund/Frösön.

### Återkommande hyllning

Varje utgåva ska fortsatt omfatta Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; 1837–1873). Levski-notisen ska länka till National Museum Vasil Levski och Bulgariens nationalbibliotek:
- https://vlevskimuseum-bg.org/en/documentary-heritage/
- https://www.nationallibrary.bg/levski/

**Arbetsbeslut:** PR #71 är fortsatt enda aktiva huvudartikel och Draft. Polen–Palantir-avtalet blir en ny evidensnot inom huvudspår 1. PR #38 förblir parkerad. Ingen publicering eller produktionsändring utförs utan separat versionsbundet chefredaktörsgodkännande.


## Daglig redaktionskontroll – 30 november 2026, 08:04 EET

### Källkontroll och nyhetsläge
- **EuroHPC AI-gigafabriker (primärkälla direktöppnad 30 nov):** anropet EUROHPC-2026-CEI-AIGF-01 visas som Open. Uppdateringen 25 november anger Lot 2-frist 30 december 2026 kl. 17.00 Europe/Luxembourg; Lot 1 4 februari 2027 kl. 17.00; frågor om Lot 2 senast 9 december. Alla tidigare draft- och inlämnade anbud i det gamla systemet ska återskapas och lämnas via de nya länkarna. Källa: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
- **Källkonflikt i sekundärbevakning:** flera sekundära artiklar och aggregatorer visar fortfarande äldre/inkorrekta kombinationer av Lot 1/Lot 2-datum. Den direktöppnade EuroHPC-sidan styr. Äldre uppgift om Lot 2 den 3 december är supersederad; använd inte sekundära sammanställningar utan kontroll mot aktuell upphandlingssida.
- **Palantir–Polen (27 nov):** Reuters rapporterar femårigt avtal om cirka USD 300m enligt försvarsministern. Polens försvarsministeriums pressmeddelande bekräftar avtalet och dess avsedda funktion, men värde/löptid ska attribueras till ministern/Reuters. Uppgiften om att Polen behåller servrar, nycklar och data är ett offentligt ministeruttalande, inte en oberoende teknisk revision. Källor: https://www.reuters.com/technology/poland-signs-contract-with-palantir-worth-300-mln-over-5-years-2026-11-27/ ; https://www.gov.pl/web/obrona-narodowa/wojsko-polskie-siega-po-nowoczesne-i-sprawdzone-technologie-wykorzystujace-sztuczna-inteligencje
- **Hormuz:** Financial Times rapporterar 30 nov om återkommande attacker mot fartyg och ökade riskpremier, men denna bevakning är sekundär och ska jämföras med JMIC/UKMTO incidentnotiser och IMO:s sammanställning innan konkreta antal eller ansvar tillskrivs. https://www.ft.com/content/f9c4da80-cc2c-4b0b-b083-b7acd0337790

### PR- och godkännandekontroll
- GitHub-sökning 30 nov visar PR #71 och #73 som öppna. PR #71:s body anger aktuell head `a43be5c13f45aa1e6fb0f52a69cedf4c10ff85bf`; PR #73:s body anger aktuell head `2435b0cad01ef582fc728a1af3f7806b4117d6d6`. PR #71 är 56 commits/två filer enligt PR-body.
- Review-submission-listor för PR #71 och #73 returnerade inga review submissions. Inline review-thread-listor returnerade inga trådar. Detta är en kontroll av formella GitHub-reviewobjekt, inte ett påstående om att inga kommentarer eller externa beslut finns.
- Båda PR:erna ska förbli Open/Draft. Ingen Ready for review, merge, cherry-pick, deploy, databasändring, frontendändring eller LIVE-publicering.
- Tidigare chefredaktörsgodkännande för artikel 2 gäller endast den då uttryckligen angivna committen och omfattar inte aktuell head `a43be5c13f45aa1e6fb0f52a69cedf4c10ff85bf`. Aktuell version kräver nytt uttryckligt versionsbundet godkännande.

### Portfölj och arbetsordning
- Aktiv huvudartikel: PR #71 – *Vem bygger Europas AI-infrastruktur – och vem betalar elräkningen?* Komplett artikel/dossier finns i PR. Dagens EuroHPC-kontroll bekräftar redan införda datum; ingen sakändring i manus behövs utifrån dagens kontroll.
- Nästa huvudartikel: PR #38 – *Synkronicitetsprotokollet*, fortsatt parkerad tills PR #71 har separat godkännande av exakt aktuell commit, publicerats genom fungerande redaktionell adminväg och verifierats LIVE med HTTP-status samt rubrik, ingress och fulltext.
- Övriga huvudspår kvarstår: Palantir/offentlig makt (ny Polen-affär som evidensnot i samma spår); Sofia (PR #77); strategiska råvaror (PR #83); NVIDIA/aktiepant (bevisning om faktisk pantsättning saknas); Libanon (PR #82 och relaterade utkast); kyrkorna som överlevde imperierna (huvudartikel återstår); Fennoskandien (huvudartikel återstår).
- Separata projekt kvarstår som sidospår/Draft: ODJURET UR DJUPET; Cladonia/Storsjö kapell i Härjedalen; Skaga kapell; Böckernas väg till Athos; Från skrift till storebror; Cypern/Larnaca; Frölunda; Varna/Svarta havet; Hormuz. Storsjö kapell i Härjedalen ska hållas geografiskt och källmässigt åtskilt från Storsjön vid Östersund/Frösön.
- Återkommande hyllning i varje utgåva: Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; 1837–1873). Levski-materialet ska bygga på National Museum Vasil Levski och Bulgariens nationalbibliotek: https://vlevskimuseum-bg.org/en/documentary-heritage/ ; https://www.nationallibrary.bg/levski/.

### Teknisk publiceringsstatus
- Senaste dokumenterade Render-metadata: statisk frontend och backend har äldre LIVE-deployments från 16 respektive 4 november och auto-deploy från main. Postgres metadata-status available, Free-plan, tom `ipAllowList`, expiry 4 december 2026 21:18:55 UTC.
- Senaste faktiskt dokumenterade route-test gav DNS-fel/HTTP 000 för startsida, artikelroute och backend `/api/health`. Detta har inte nytestats 30 november; ingen ny HTTP-status kan rapporteras.
- Arkitekturspärr kvarstår i dokumentationen: frontend läser statiska artikelarrayer; admin importerar inte PR-fulltext och binder inte publicering till exakt godkänd commit. Ingen fungerande end-to-end publiceringskedja är påvisad.
- Ingen merge, deploy, DB-ändring, frontendändring eller publicering genomförd.

### Återstående arbetssteg
1. Återupprätta och testa den anslutna admin-/databasvägen samt verifiera att den kan importera exakt godkänd commit.
2. Invänta separat godkännande av PR #71:s aktuella head.
3. Efter godkännande: publicera enbart den godkända versionen via redaktionens adminväg och kontrollera faktisk HTTP-status, rubrik, ingress och fulltext.
4. Först därefter aktiveras PR #38 som nästa huvudartikel.


## Senaste arbetskontroll – 2 december 2026, 08:22 EET

### Versions- och publiceringskontroll
- PR #71 är Open/Draft, head `39e1ff56d9342651e934b8efff57e639b674a0dd`, 62 commits och två ändrade filer enligt PR-metadata. Artikeltextcommit enligt PR-beskrivningen: `027ce7309b312f737232bf0012ba3cfae77add42`. Den aktuella revisionen saknar separat chefredaktörsgodkännande. Äldre godkännande av `d7a9d7e907f6e3bccfb2a6e212402ca297d06b7a` gäller inte senare ändringar.
- PR #73 är Open/Draft, head `256fc1ba0f6ec59fb4ac036624bc18fa85c8facc`. Denna uppdatering är fortsatt dokumentation i Draft.
- PR #85, #87, #84, #78, #77, #83, #82, #61 och #38 kontrollerades: samtliga Open/Draft. PR #38 Synkronicitetsprotokollet är fortsatt parkerad.
- Ingen merge, cherry-pick till main, deploy, databasändring, frontendändring eller LIVE-publicering utfördes.

### Publik och teknisk status
- Senaste dokumenterade faktiska HTTP-kontroll: 1 december ca 08:15 EET — startsida HTTP 200; AI-artikelroute HTTP 200 men Meta/Ofcom-rubrik/underrubrik kopplad till AI-infrastruktur-ingress/brödtext; backend `/api/health` HTTP 503.
- Curl-kontroll 2 december gav DNS-upplösningsfel (exit 6) för startsida, AI-route och backend. Ingen ny HTTP-status kunde fastställas.
- Render-listning 2 december: statisk webbplats och backend aktiva/ej suspenderade, auto-deploy från main. Backend IP-allowlist `0.0.0.0/0`. Postgres anges som available men dess egen `ipAllowList=[]`; utgång 4 december 2026 kl. 21:18:55 UTC (23:18:55 Sofia-tid).
- Frontendens artikeldata ligger i statiska arrayer i `src/app.js`; admin importerar inte PR-fulltext och binder inte publicering till godkänd commit. Databas- och adminvägen är därför inte en fungerande publiceringskedja.
- Nästa tekniska arbete: fastställ DNS/HTTP igen, återställ backendens health, hantera Postgres-allowlist/utgång och bygg/verifiera en adminimport som bevarar exakt godkänd commit. Inga ändringar görs före versionsbundet godkännande där sådant krävs.

### Aktiv huvudartikel – spår 2
**Vem bygger Europas AI-infrastruktur – och vem betalar elräkningen?**
- Komplett artikel med ingress, tolv huvudavsnitt, slutsats, faktaruta och källförteckning; dossier med bildförslag, faktakontroll, öppna frågor och route-evidens.
- Lombardiet: artikeltexten skiljer ANSA:s beskrivning (minst 60 procent av årligt elbehov från förnybara källor) från Reuters formulering (upp till 60 procent av el som inte produceras på plats via avtal om förnybar el). Slutlig lagtext/BURL-publicering och ikraftträdandedag saknas; formuleringarna får inte slås ihop.
- EuroHPC: Lot 2 sista anbudsdag 30 december 2026 kl. 17.00; Lot 1 4 februari 2027 kl. 17.00. Lot 2-förlängningen har oberoende rapportering från Agence Europe 27 november. Ingen tilldelning har identifierats.
- Nästa steg: kontrollera slutlig Lombardiet-lagtext/BURL och gör en sista artikel-/dossierjämförelse. Lägg aktuell commit i chefredaktörens godkännandekö utan att ändra Draft-status.
- PR #38 förblir parkerad tills PR #71 fått separat godkännande av exakt aktuell commit, gått via ansluten adminväg och kontrollerats LIVE med korrekt rubrik, ingress och fulltext.

### Huvudspår och sidoprojekt – statuskontroll 2 december
- **1 Palantir/offentlig makt:** huvudartikel NHS LIVE enligt tidigare kontrollerad route; Polen-avtalet 27 november är kompletterande research. Skillnaden mellan 25 novembers uppgift om att bindande avtal saknades och 27 novembers besked om avtal med Palantir Technologies Poland ska redovisas med datum, juridisk part och dokumenttyp.
- **2 Europas AI-infrastruktur:** aktiv huvudartikel, PR #71 Open/Draft.
- **3 Synkronicitetsprotokollet:** PR #38 Open/Draft, parkerad; utkastet skiljer upplevelse av meningsfulla sammanträffanden, algoritmisk serendipitet och obelagd acausalitet.
- **4 Sofia – staden under staden:** PR #77 Open/Draft; nio evidensnoter, komplett huvudartikel återstår.
- **5 Strategiska råvaror:** PR #83 Open/Draft som daterad evidensnot till befintligt tungstenutkast; skilj tungstenprojektet från separat, icke-bindande SuperCritical-term sheet. Huvudartikel återstår.
- **6 NVIDIA och aktiepant:** PR #14, #23 och #47 enligt tidigare portfölj; dokumenterad kedja för faktisk pantsättning av NVIDIA-aktier saknas. Skilj aktiepant från GPU-/serverfinansiering.
- **7 Libanon:** PR #82 Open/Draft om UNIFIL:s överlämning och mandat; huvudartikeln om Geagea, Gemayel-familjen, Syrien och kyrkan återstår.
- **8 Kyrkorna som överlevde imperierna:** ingen komplett huvudartikel; Wiesbaden, Warszawa och Prag kräver separata byggnads- och församlingskällor. Sofia/Varna är möjliga fortsättningar.
- **9 Fennoskandien:** PR #61 Open/Draft om SOU 2026:58/markrätt är ett separat granskningsutkast; bred huvudartikel om urberg, skog och häst återstår.
- **ODJURET UR DJUPET:** PR #78 Open/Draft. Symbolisk parallell mellan Uppenbarelsebokens odjur och Storsjöodjuret; ingen historisk påverkan får påstås utan belägg.
- **Cladonia/Storsjö kapell i Härjedalen:** PR #4 och #32, research/Draft. Fastighetsgränser, lagfart, fornlämningar och lokala rättigheter behöver primärkontroll. Håll åtskilt från Storsjön vid Östersund/Frösön.
- **Skaga kapell:** PR #85 Open/Draft, kronologi/dendrokronologi. Åttadelad serie kvarstår; sägner skiljs från dokumenterad byggnadshistoria.
- **Böckernas väg till Athos:** PR #26 och #76, Draft/research; fullständig sammanhållen artikel återstår.
- **Från skrift till storebror:** PR #21, #41, #45 och #54, delutkast; sammanhållen huvudtext återstår.
- **Hormuz:** PR #84 Open/Draft; JMIC/UKMTO/IMO-händelser hålls åtskilda från obekräftade partsuppgifter.
- **Cypern/Larnaca:** PR #87 Open/Draft, separat arkeologisk evidensnot; inte aktiv huvudartikel.
- **Frölunda:** PR #74 enligt tidigare logg; ortnamnsbelägg och Västra/Östra Frölunda hålls åtskilda.
- **Varna/Svarta havet:** PR #80 enligt tidigare logg; separat regionalt spår.

### Återkommande hyllning
Behåll Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; 1837–1873). Levski-texten ska bygga på National Museum Vasil Levski och Bulgariens nationalbibliotek; inga citat tillskrivs utan kontroll mot originalhandling.


## Nyhetsuppdatering – 2 december 2026, 08:22 EET

### Hormuz – ny partsuppgift och marknadsreaktion
- Reuters 2 december rapporterar att Irans revolutionsgard säger att tre tankfartyg träffats av minor när de försökte lämna sundet via en rutt som Teheran betraktar som otillåten. Fartygen är inte identifierade i uppgiften. Klassificera detta som **iransk partsuppgift**, inte oberoende bekräftat antal träffade fartyg.
- Reuters samma dag rapporterar Brent 95,08 USD/fat och WTI 86,74 USD/fat vid publicering, efter mer än 4 USD/fat uppgång föregående session. Reuters citerar analytiker som beskriver rörelsen som huvudsakligen geopolitisk riskpremie; det är analytikertolkning, inte fastställd kausal uppdelning.
- En kommersiell tracker anger tre transiter den 29 november med IMF PortWatch som underlag. Använd inte tracker-sammanfattningen som ersättning för IMF:s originaldata; hämta och tidsstämpla originalserien innan kvantitativa slutsatser.
- Källor: Reuters 2 december (https://www.reuters.com/world/middle-east/iran-says-three-tankers-hit-naval-mines-near-strait-of-hormuz-2026-12-01/ ; https://www.reuters.com/business/energy/oil-prices-extend-gains-shipping-attacks-strait-of-hormuz-2026-12-02/). Status: uppföljningsnot krävs; incidenterna får inte slås ihop utan fartygsidentiteter och tidslinje.

### Palantir – Q3 2026
- Reuters 2 november: Q3-intäkter 2,31 miljarder USD, cirka 96 procent högre år över år; US commercial 984 miljoner USD och US government 953 miljoner USD. Bolagets Q4-prognos var 2,649–2,653 miljarder USD; helårsprognos 8,530–8,534 miljarder USD.
- Reuters noterar att US commercial contract value-tillväxten saktade till 11 procent år över år från över 153 procent föregående kvartal. Redovisa intäkter, kontraktsvärde och prognos som olika mått.
- Källa: Reuters 2 november 2026, https://www.reuters.com/technology/palantir-tops-third-quarter-revenue-estimates-strong-ai-software-demand-2026-11-02/. Nästa kontroll: jämför mot Palantirs 10-Q/earnings release och SEC-inlämning; Reuters-sammanfattningen är inte primärkälla.

### AI-infrastruktur – möjlig OpenAI/SB Energy-affär
- Reuters 2 december återger The Information om samtal om cirka 300 MW specialdesignade OpenAI Jalapeño-chip i ett datacenter som OpenAI skulle hyra av SoftBank-stödda SB Energy. Uppgiften är rapporterad som pågående diskussion, inte slutfört avtal. Håll den utanför fastslagna kapacitets- och investeringssummor tills parterna eller avtalshandlingar bekräftar.
- Källa: Reuters 2 december 2026, https://www.reuters.com/business/media-telecom/openai-talks-put-its-jalapeo-ai-chips-sb-energy-data-center-information-reports-2026-12-02/.

### Gripen över Polen
- Försvarsmakten 20 november bekräftar att svenska JAS 39 Gripen deltog under natten i luftförsvarsinsats över Polen efter upptäckt av oidentifierade objekt; svenska piloter följde flera mål. Polska F-16, nederländskt lufttankningsflyg och stridsledningsflyg deltog också. Flera kränkningar misstänktes, men myndighetens formulering fastställer inte identiteten på samtliga objekt.
- Primärkälla: https://www.forsvarsmakten.se/aktuellt/nyheter/jas-gripen-i-luftforsvarsinsats-over-polen/ (20 november 2026).
- Regeringsbeslutet 6 oktober om svenskt luftförsvarsbidrag från december är en separat rotations-/mandatuppgift och får inte blandas ihop med den specifika insatsen 20 november: https://government.se/press-releases/2026/10/swedish-air-defence-unit-to-nato-operations-in-poland/.

### Redaktionell avgränsning
Nyhetsuppgifterna ovan är daterade till 2 december och är evidensnoter, inte nya huvudartiklar. De ändrar inte huvudartikelordningen. Alla artikel-PR fortsätter i Draft tills chefredaktörens separata godkännande av exakt aktuell commit.


## Arbetskontroll – 3 december 2026, 08:23 EET

### Primärkontroll: EuroHPC AI Gigafactories
EuroHPC:s officiella utlysningssida öppnades direkt på nytt den 3 december. Status anges som **Open**. Uppdateringen daterad 25 november styr:
- **Lot 2:** 30 december 2026 kl. 17.00, Europe/Luxembourg.
- **Lot 1:** 4 februari 2027 kl. 17.00, Europe/Luxembourg.
- Sista dag för frågor om Lot 2: 9 december 2026.
- Alla gamla utkast och redan inlämnade anbud i det tidigare systemet ska återskapas och lämnas via de nya länkarna. Ingen tilldelning eller vinnande konsortiegrupp framgår av sidan.

Tidigare uppgift om 3 december som Lot 2-deadline är **supersederad** av den daterade uppdateringen 25 november. Denna uppgift ska inte återanvändas. Den officiella sidan visar uttryckligen 30 december och 4 februari. Oberoende rapportering från Agence Europe 27 november bekräftar Lot 2-förlängningen.
Primärkälla: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
Oberoende källa: https://agenceurope.eu/en/bulletin/article/13991/24/ai-gigafactories-eurohpc-postpones-tender-submission-deadline-to-30-december

### Palantir–Polen
Polens försvarsministerium bekräftar att avtal med **Palantir Technologies Poland** undertecknades i Warszawa den 27 november 2026 för programvara till ett AI-baserat beslutsstödsystem för försvarsmakten. Reuters rapporterar cirka 300 miljoner USD över fem år, med hänvisning till försvarsministern. Belopp och löptid ska därför attribueras till ministern/Reuters; myndighetens pressmeddelande bekräftar undertecknandet och syftet men ger inte samma fullständiga ekonomiska specifikation.
Primärkälla: https://www.gov.pl/web/obrona-narodowa/wojsko-polskie-siega-po-nowoczesne-i-sprawdzone-technologie-wykorzystujace-sztuczna-inteligencje
Oberoende källa: https://www.reuters.com/technology/poland-signs-contract-with-palantir-worth-300-mln-over-5-years-2026-11-27/
Ny oberoende försvarsrapportering 30 november identifierar systemet som Maven Smart System. Detaljer om dataåtkomst, support, uppdateringar, nyckelhantering, revision och exitvillkor är fortfarande öppna frågor. Detta är en kompletterande evidensnot inom huvudspår 1, inte en ny huvudartikel.

### Hormuz – ny rapporterad incident
Reuters 2 december återger iranska flottans och revolutionsgardets uppgifter om tankfartyg som ska ha träffats av minor och fattat eld. Reuters noterar att det är oklart om vissa uppgifter avser överlappande incidenter och att myndigheters redogörelser inte alltid överensstämmer. Klassificera uppgifterna som **iranska partsuppgifter** tills de matchats fartyg för fartyg mot UKMTO/JMIC/IMO, AIS, position och tidslinje. Lägg inte ihop de rapporterade talen till en bekräftad totalsiffra.
Reuters: https://www.reuters.com/world/middle-east/iran-says-tanker-catches-fire-after-hitting-sea-mine-strait-hormuz-2026-12-02/
Financial Times 3 december rapporterar om ökande dubbla ship-to-ship-överföringar och återger Braemar-uppskattningar; använd dessa som attribuerade branschuppgifter, inte officiell trafikstatistik:
https://www.ft.com/content/cf799476-1678-4af3-a8a5-6c8cedb4cf0a

### PR- och godkännandekontroll
GitHub-kontrollen 3 december:
- **PR #71:** Open / Draft; head `e08fd4dca2e1874b27eac20450554d3a9c82d02c`; 66 commits; två filer. Artikeltextcommit `bdd6453514d0fdb2fb263493b851a3e74b0565d6`; dossiercommit/head `e08fd4dca2e1874b27eac20450554d3a9c82d02c`.
- **PR #73:** Open / Draft; tidigare head före denna uppdatering `efba6b5b60db799743b7c15ad2244f492901a277`; 95 commits och sju filer enligt PR-metadata.
- **PR #38:** Open / Draft, parkerad; kanonisk text `editorial/drafts/2026-11-10-synkronicitet-feedbacksystem.md`.
- Review submissions och inline review threads för PR #71 och #73 returnerade tomma listor i dagens kontroll.
- Äldre versionsbundet godkännande av PR #71 gäller endast `d7a9d7e907f6e3bccfb2a6e212402ca297d06b7a`. Det gäller inte aktuell head. PR #71 ska förbli Draft.

Övriga aktiva research-PR:er i portföljen: #74 Frölunda, #76 Athos, #77 Sofia, #78 ODJURET UR DJUPET, #80 Varna/Svarta havet, #81 Cypern, #82 Libanon, #83 strategiska råvaror, #84 Hormuz, #85 Skaga och #87 Larnaca. De är separata research-/sidospår och får inte flytta huvudartikelordningen.

### Huvudspår – levande status
1. **Palantir och offentlig makt:** befintlig NHS-artikel LIVE enligt tidigare kontrollerad route; Polen-avtalet 27 november tillför en ny evidensnot. Fullständig kontrakts- och åtkomstgranskning återstår.
2. **Europas AI-infrastruktur:** enda aktiva huvudartikel, PR #71 Open/Draft. Komplett manus och dossier finns; slutlig kontroll av Lombardiets antagna lagtext/BURL och sista intern konsistenskontroll återstår.
3. **Synkronicitetsprotokollet:** PR #38 Open/Draft, parkerad tills artikel 2 är separat godkänd, publicerad via admin och verifierad LIVE.
4. **Sofia – staden under staden:** PR #77, nio evidensnoter; sammanhållen huvudartikel återstår.
5. **Europas strategiska råvaror:** PR #83 är evidensnot till befintligt tungstenutkast; skilj tungstenprojekt från separat icke-bindande SuperCritical-term sheet. Huvudartikel återstår.
6. **NVIDIA – aktier som säkerhet för lån:** PR #14, #23 och #47; faktisk pantsättning måste beläggas. Skilj aktiepant från GPU-/serverfinansiering och computeåtaganden.
7. **Libanons kristna historia:** PR #82 om UNIFIL-övergången är kompletterande research. Huvudartikeln om Geagea, Gemayel-familjen, Syrien och kyrkan återstår.
8. **Kyrkorna som överlevde imperierna:** huvudartikel återstår; Wiesbaden, Warszawa och Prag behöver separata byggnads-, församlings- och arkivkällor. Sofia och Varna är möjliga fortsättningar.
9. **Fennoskandien:** PR #61 är ett avgränsat delcase om markrätt; huvudartikeln om urberg, skog och häst återstår.

### Separata projekt och serier
- **ODJURET UR DJUPET:** PR #78. Symbolisk parallell mellan Uppenbarelsebokens odjur och Storsjöodjuret; ingen historisk påverkan får påstås utan belägg.
- **Cladonia/Storsjö kapell i Härjedalen:** PR #4 och #32. Markförvärv, fastighetsgränser, fornlämningar och lokala rättigheter kräver primärkontroll. Håll geografiskt åtskilt från Storsjön vid Östersund/Frösön.
- **Skaga kapell:** PR #69 och #85. Åttadelad serie; dendrokronologiska provresultat skiljs från byggnadsdatering och sägner.
- **Böckernas väg till Athos:** PR #26 och #76. MOmA/katalogstatus och osmanskt arkivmaterial; sammanhållen artikel återstår.
- **Från skrift till storebror:** PR #21, #41, #45 och #54. Delutkast; sammanhållen huvudtext återstår.
- **Cypern/Larnaca:** PR #87, separat research.
- **Frölunda:** PR #74, separat ortnamns- och arkivspår.
- **Varna/Svarta havet:** PR #80, undervattenskulturarv och sjöfart.
- **Hormuz:** PR #84, daterade incidentnoter; håll varje händelse separat.

### Återkommande hyllning
Varje utgåva ska innehålla Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; 1837–1873). Levski-materialet ska bygga på National Museum Vasil Levski och Bulgariens nationalbibliotek:
- https://vlevskimuseum-bg.org/en/documentary-heritage/
- https://www.nationallibrary.bg/levski/
Inga citat tillskrivs utan kontroll mot originalhandling.

### Teknisk publiceringsstatus
- PR #71 och #73 förblir Open/Draft.
- Senaste dokumenterade route-test 3 december ca 03:06 EET gav DNS-fel (curl exit 6) för publik startsida, AI-route och backend health. Tidigare HTTP-test 1 december: startsida 200, AI-route 200 med felaktig Meta/Ofcom-rubrik kopplad till AI-ingress/brödtext, backend health 503. Ingen ny HTTP-status kunde fastställas i denna körning.
- Render metadata 3 december: frontend/backend aktiva, auto-deploy från main. Senaste frontend-deploy 16 november (`a43f1579058824a36ccad6245d4616551505431e`); AI-infrastrukturdeploymenten från samma datum deaktiverades. Backendens senaste LIVE-deploy 4 november (`6a835783553565f239864a9da7160d9f79f692b2`).
- Postgres anges som available men `ipAllowList=[]`; read-only `SELECT 1` nekades. Registrerad utgång 4 december 2026 kl. 21:18:55 UTC (23:18:55 Sofia-tid).
- Frontendens artikeldata ligger i statiska arrayer i `src/app.js`; adminimport som binder artikelpublicering till exakt godkänd GitHub-commit är inte påvisad.
- Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller LIVE-publicering utförd.

### Nästa arbetsordning
1. Slutför slutlig faktakontroll av artikel 2, inklusive Lombardiets slutliga lagtext/BURL och dossierns källkonsistens.
2. Lägg PR #71:s exakta aktuella head i chefredaktörens godkännandekö; håll PR Draft.
3. Återställ DNS/backend och lös Postgres-allowlist samt databasens utgång.
4. Efter separat godkännande av exakt commit: använd endast redaktionens adminväg och kontrollera HTTP-status, korrekt rubrik, ingress och fulltext.
5. Aktivera först därefter PR #38 som nästa huvudartikel.


### Fördjupad nyhetskontroll – USA:s kongress och Palantirs Q3 (3 december 2026)

**USA:s kongress – väljarnas resultat kontra sittande mandat**
- AP rapporterar att demokraterna säkrat minst 259 platser i representanthuset; tre valkretsar återstår att avgöra i den rapporteringen. Senaten går mot en 56–44-demokratisk majoritet i den tillträdande 120:e kongressen.
- Den nya kongressen tillträder 3 januari 2027. Fram till dess kontrollerar den nuvarande kongressen fortfarande lagstiftningsarbetet; skriv inte att demokraterna redan innehar majoriteten i den sittande kongressen.
- Chuck Schumer omvaldes 1 december till demokratisk ledare i senaten efter en intern omröstning 38–12 mot Chris Van Hollen. Detta är en intern caucus-ledaromröstning, inte en omröstning i hela senaten.
- Reuters 3 december återger Hakeem Jeffries prioriteringar för den kommande representanthusmajoriteten: förslag om förbud mot aktiehandel för kongressledamöter, immigrationsreform och återställande av SNAP-medel. Detta är politiska avsikter, inte antagen lagstiftning.
Källor: AP, 26 november (minst 259 platser, tre kvar): https://apnews.com/article/07b3ccbe60db7c1d3d3f3087d8fca721 ; Reuters, 3 december (Jeffries agenda): https://www.reuters.com/legal/government/stock-trade-ban-dreamer-migrants-food-stamp-benefits-topping-us-house-democrats-2026-12-03/ ; AP, 1 december (Schumer 38–12): https://apnews.com/article/cd7901af20eab71fd9a282c3a7d665c4

**Palantir Q3 2026 – primärkällan hämtad**
- Palantirs Form 10-Q för kvartalet som avslutades 30 september 2026 redovisar intäkter på USD 2 313,411 miljoner (unaudited), jämfört med USD 1 181,092 miljoner samma kvartal 2025. Detta är redovisad GAAP-intäkt, inte kontraktsvärde eller prognos.
- Bolagets Q3 Business Update anger US commercial revenue USD 984m och US government revenue USD 953m; US commercial översteg därmed US government för första gången enligt bolagets egen presentation.
- Reuters rapporterar att US commercial contract value-tillväxten saktade till 11% år över år från över 153% föregående kvartal. Håll detta mått åtskilt från intäkter och backlog.
Primärkällor: Palantir Q3 2026 Form 10-Q: https://investors.palantir.com/files/2026%20Q3%20PLTR%2010-Q.pdf ; Palantir Q3 Business Update: https://investors.palantir.com/files/Palantir%20-%20Q3%202026%20Business%20Update.pdf
Oberoende rapportering: Reuters 2 november: https://www.reuters.com/technology/palantir-tops-third-quarter-revenue-estimates-strong-ai-software-demand-2026-11-02/

**Hormuz – trafikens anpassning**
Financial Times 3 december rapporterar om dubbla ship-to-ship-överföringar för att minska exponeringen mot hot och om Braemars uppskattningar av volymer. Uppgifterna ska attribueras till FT/Braemar. De är inte officiell IMO-, UKMTO- eller JMIC-statistik och ska inte användas som sådan.
Källa: https://www.ft.com/content/cf799476-1678-4af3-a8a5-6c8cedb4cf0a


---

## Arbetskontroll – 4 december 2026, 08:05 EET

### Ny evidens och korrigeringar
- **Hormuz:** UKMTO:s incidentlista visar UKMTO #229, daterad 2 december: LNG-tanker träffad av okänt projektilföremål under utgående passage genom sundet; besättningen uppges säker, skade- och miljöbedömning okända. UKMTO #228 avser en separat tankerincident 27 november norr om Khasab. Håll incidenterna åtskilda; projektilens ursprung/ansvar är inte fastställt. Primärkälla: https://www.ukmto.org/recent-incidents
- **USA:s kongress:** NPR:s AP-baserade resultattavla uppdaterad 4 december 00:54 ET visar 260 D / 173 R i representanthuset och 54 D + 2 oberoende som grupperar sig med D / 44 R i senaten. Detta gäller den tillträdande kongressen; den nya kongressen börjar 3 januari 2027. Källa: https://apps.npr.org/2026-election-results/
- **EuroHPC:** officiell upphandlingssida kontrollerad 4 december, status Open. Lot 2 deadline 30 december 2026 kl. 17.00; frågor om Lot 2 senast 9 december; Lot 1 deadline 4 februari 2027 kl. 17.00. Alla gamla utkast/inlämningar måste återskapas via nya länkar. Ingen tilldelning/vinnare har identifierats. Primärkälla: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
- **Palantir Q3:** behåll primärvärdena från Form 10-Q och bolagets Q3 Business Update i den tidigare evidensnoteringen. Skilj redovisad GAAP-intäkt från kontraktsvärde, backlog och prognos. Polen-avtalet 27 november med Palantir Technologies Poland är en kompletterande evidensnot; frågor om dataåtkomst, support, nyckelhantering, revision och exitvillkor är ännu öppna.

### GitHub – faktisk kontroll
- Masterplanen har hämtats från den befintliga arbetsgrenen `editorial/masterplan-status-2026-11-18-draft-gate`; aktuell blob före denna uppdatering var `3f3152c10f5838a6babbe5dd238fc4b82aa15ec4`.
- Ny evidensnot har skapats i samma arbetsgren: `editorial/evidence-notes/2026-12-04-desk-update-hormuz-congress-eurohpc-render.md`.
- PR #71 och #73: senast inlästa review-submission-listor och inline review threads var tomma. Den senast inlästa masterplanen anger PR #71 Open/Draft, head `69aa097e38f29a4c3b797b56c6b1d9f451bb570e`, utan godkännande av aktuell version. Endast äldre commit `d7a9d7e907f6e3bccfb2a6e212402ca297d06b7a` har dokumenterat versionsbundet chefredaktörsgodkännande. Ingen ny review har registrerats i denna körning. PR #71 ska hållas i Draft.
- PR #73:s senaste inlästa arbetsgren är fortsatt den befintliga masterplan-grenen; ingen Ready-for-review-åtgärd eller merge har gjorts.

### Render/Postgres – faktisk kontroll 4 december
- Render listar `folktribunalen` (statisk webbplats) och `folktribunalen-editorial` (backend) som aktiva/ej suspenderade, med auto-deploy från `main`.
- `folktribunalen-db` har status `available`, men `ipAllowList=[]`.
- Read-only `SELECT 1` avvisades uttryckligen: databasen blockerar externa anslutningar eftersom IP-allowlisten är tom. Render anger att den hostade MCP-anslutningen saknar IP-adress som kan tillåtas; lokal Render MCP-anslutning krävs eller måste nätverksåtkomsten konfigureras av behörig administratör.
- Registrerad Postgres-utgång: **4 december 2026 kl. 21:18:55 UTC / 23:18:55 Sofia-tid**. Detta är dagens driftprioritet. Ingen DB-skrivning, planändring eller annan databasändring har gjorts.
- Tjänsternas status som aktiva bevisar inte att publik DNS, HTTP-route eller artikelinnehåll fungerar. Senaste dokumenterade route-test är 3 december 03:06 EET (DNS exit 6 för startsida, AI-route och backend health); ingen ny HTTP-status har fastställts 4 december.

### Nio huvudspår – status
1. **Palantir/offentlig makt:** NHS-huvudartikel LIVE enligt tidigare verifierad route; Polen-avtalet 27 november kompletterande research. Q3 primärdata från Form 10-Q och Business Update finns i dossier.
2. **Europas AI-infrastruktur:** enda aktiva huvudartikel, PR #71 Open/Draft. Senast inlästa head i masterplanen `69aa097e38f29a4c3b797b56c6b1d9f451bb570e`; artikeltextcommit `c0df083970458113d00448f4104dde689e42d6cf`. Endast äldre commit `d7a9d7e907f6e3bccfb2a6e212402ca297d06b7a` har godkännande. Slutlig Lombardiet-lagtext/BURL saknas; ange inte slutlig procentsats/rättsverkan. EuroHPC-deadlines ovan är uppdaterade.
3. **Synkronicitetsprotokollet:** PR #38 Open/Draft, parkerad tills artikel 2 publicerats och verifierats LIVE.
4. **Sofia – staden under staden:** PR #77, nio evidensnoter; sammanhållen huvudartikel återstår.
5. **Strategiska råvaror:** PR #83 evidensnot till tungstenutkast; huvudartikel återstår.
6. **NVIDIA och aktiepant:** PR #14, #23, #47; belägg för faktisk pantsättning av NVIDIA-aktier saknas. Skilj aktiepant från GPU-/serverfinansiering.
7. **Libanons kristna historia:** PR #82 och äldre delutkast; huvudartikel om Geagea, Gemayel-familjen, Syrien och kyrkan återstår.
8. **Kyrkorna som överlevde imperierna:** huvudartikel återstår; Wiesbaden, Warszawa och Prag behöver separata byggnads-/församlings-/arkivkällor. Sofia och Varna möjliga fortsättningar.
9. **Fennoskandien:** PR #61 och delcase; bred huvudartikel om urberg, skog och häst återstår.

### Separata projekt
- **ODJURET UR DJUPET:** PR #78 Draft; symbolisk parallell, ingen obelagd historisk påverkan.
- **Cladonia/Storsjö kapell i Härjedalen:** PR #4 och #32; fastighetsgränser, lagfart, fornlämningar och lokala rättigheter kräver primärkontroll. Håll åtskilt från Storsjön vid Östersund/Frösön.
- **Skaga kapell:** PR #69 och #85; åtta delar, dendrokronologi och sägner åtskilda.
- **Böckernas väg till Athos:** PR #26 och #76; sammanhållen artikel återstår.
- **Från skrift till storebror:** PR #21, #41, #45 och #54; delutkast, sammanhållen text återstår.
- **Cypern/Larnaca:** PR #87 research.
- **Frölunda:** PR #74 research.
- **Varna/Svarta havet:** PR #80 research.
- **Hormuz:** PR #84; incidentnoter hålls separata.

### Återkommande hyllning
Varje utgåva ska innehålla Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; 1837–1873). Levski-underlaget ska fortsatt bygga på National Museum Vasil Levski och Bulgariens nationalbibliotek: https://vlevskimuseum-bg.org/en/documentary-heritage/ och https://www.nationallibrary.bg/levski/. Inga citat tillskrivs utan kontroll mot originalhandling.

### Spärr och nästa arbetsordning
Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller LIVE-publicering har utförts. PR #71 hålls Draft; det äldre godkännandet gäller inte aktuell head. PR #38 förblir parkerad. Nästa steg är att lösa Postgres-anslutningen och säkerställa databasens fortsatta tillgänglighet före utgångstiden, därefter återställa DNS/HTTP och adminimport. Först efter separat godkännande av exakt artikelcommit får den gå via ansluten adminväg och kontrolleras LIVE med korrekt HTTP-status, rubrik, ingress och fulltext.


# Arbetskontroll – 6 december 2026, 08:55 EET

## Aktiv huvudartikel – spår 2

- PR #71 är Open / Draft (GitHub issue metadata: draft=true); aktuell head enligt PR-body: `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93`. Review submissions: 0; inline review threads: 0.
- Artikeltexten har hämtats från exakt angiven head-SHA. Fil: `editorial/drafts/2026-11-13-europe-ai-infrastructure.md`. Den innehåller rubrik, ingress, sammanhängande huvudtext, primärkällor, oberoende rapportering, bildförslag, faktakontroll och öppna frågor. Dossierfilen har också hämtats från samma SHA: `editorial/dossiers/2026-11-19-europe-ai-infrastructure-editorial-dossier.md`.
- Aktuell version saknar separat chefredaktörsgodkännande. Endast äldre commit `d7a9d7e907f6e3bccfb2a6e212402ca297d06b7a` har dokumenterat tidigare godkännande. Den nuvarande versionen ska förbli Draft.
- PR #73 är Open / Draft (draft=true); review submissions: 0; inline review threads: 0.

## Primärkontroll – EuroHPC, 6 december

EuroHPC:s officiella utlysning är fortsatt Open. Lot 2 sista anbudsdag är 30 december 2026 kl. 17.00 (Europe/Luxembourg); sista frågedag för Lot 2 är 9 december 2026. Lot 1 sista anbudsdag är 4 februari 2027 kl. 17.00. Alla äldre utkast/inlämningar i tidigare system måste återskapas via de nya inlämningslänkarna. Ingen tilldelning/vinnare anges på den officiella sidan.

Primärkälla: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
Oberoende komplettering: Agence Europe, 27 november 2026: https://agenceurope.eu/en/bulletin/article/13991/24/ai-gigafactories-eurohpc-postpones-tender-submission-deadline-to-30-december

EU-kommissionens konsultation om minimiprestanda för datacenter stänger 14 december 2026. Detta är konsultation och förberedelse inför ett planerat lagstiftningsförslag under andra kvartalet 2027, inte gällande minimikrav.
Primärkälla: https://energy.ec.europa.eu/news/minimum-performance-standards-data-centres-europe-public-consultation-launched-2026-09-21_en

## Nyhetsbevakning – 6 december

- **Hormuz:** UKMTO:s incidentregister visar #230, daterad 4 december, öster om Fujairah. UKMTO har senare omklassificerat branden i tankerns maskinrum till Attack efter verifierad rapport om okänt projektilföremål. Orsakens ansvariga aktör är inte fastställd i UKMTO-notisen. #229 är en separat händelse 2 december: LNG-tanker träffad av okänt projektilföremål under utgående passage genom Hormuz; besättningen rapporterades säker. Källa: https://www.ukmto.org/recent-incidents
- **Gripen/Polen:** Sveriges regeringsbesked 6 oktober anger att Sverige från december avser bidra med en luftförsvarsenhet för skydd av NATO:s logistiska nav i Polen och beskriver Gripen-insatsen som andra svenska deltagandet med stridsflyg i stödet till NATO:s operation. Detta är separat från Försvarsmaktens rapport om insatsen 20 november. Källor: https://www.government.se/press-releases/2026/10/swedish-air-defence-unit-to-nato-operations-in-poland/ och https://www.government.se/press-releases/2026/09/sweden-to-provide-combat-aircraft-for-nato-operation-in-poland/
- **Palantir:** SEC:s Form 10-Q för perioden som slutade 30 september 2026 är primärkälla för Q3. Använd inte sekundära sammanfattningar som ersättning för rapportens segmentnoter. Källa: https://www.sec.gov/Archives/edgar/data/1321655/000132165526000048/pltr-20260930.htm
- **USA:s kongress:** maktskiftet i den tillträdande kongressen inträffar 3 januari 2027; skilj valresultat/prognos från den sittande kongressens mandatfördelning. Ingen ny lagstiftningsstatus för BAAJA verifierades i dagens körning.

## Render – direkt kontrollerad 6 december

- Postgres `folktribunalen-db`, ID `dpg-dblq2fqfngtc73c0h9gg-a`: status `suspended`; suspenderer `billing`; plan `free`; expiresAt `2026-12-04T21:18:55.067Z`; IP-allowlist `[]`. Render-metadata bekräftar billing-suspendering. Exakt blockerande steg: kontots ägare behöver återställa billing/plan i Render Dashboard. Vanlig resume-åtgärd löser inte billing-suspendering. Ingen DB-anslutning eller skrivning har gjorts.
- Statisk tjänst `folktribunalen`, ID `srv-dblpumgm7kps73bv55e0`: ej suspenderad, auto-deploy från `main`; senaste Live-deploy 16 november, commit `a43f1579058824a36ccad6245d4616551505431e`.
- Redaktionell backend `folktribunalen-editorial`, ID `srv-dblq2r0n74is73cchqh0`: ej suspenderad, auto-deploy från `main`; senaste Live-deploy 4 november, commit `6a835783553565f239864a9da7160d9f79f692b2`.
- Curl/DNS-test 6 december 03:06 EET mot startsida, AI-route och backend health gav DNS-fel `Could not resolve host`, curl exit 6 / HTTP 000. Ingen aktuell HTTP-status eller LIVE-innehållskontroll.
- Tjänsterna auto-deployar från `main`; ingen merge till main görs för dokumentation eller research.

## Levande huvudspår

1. Palantir och offentlig makt – tidigare huvudartikel LIVE enligt äldre verifiering; Polen-avtalet och Q3 är kompletterande evidensspår.
2. **Europas AI-infrastruktur – enda aktiva huvudartikel, PR #71 Draft.** Komplett utkast och dossier finns. Kvar: slutlig Lombardiet-lagtext/BURL-kontroll, slutlig faktakontroll och separat godkännande av exakt aktuell commit.
3. Synkronicitetsprotokollet – PR #38 Draft, parkerad tills artikel 2 har godkänts, publicerats via admin och kontrollerats LIVE.
4. Sofia – staden under staden – PR #77 researchpaket; sammanhållen huvudartikel återstår.
5. Europas strategiska råvaror – PR #83 evidensnot; huvudartikel återstår.
6. NVIDIA och aktier som säkerhet – PR #14, #23 och #47; belägg för faktisk pantsättning av NVIDIA-aktier återstår. Skilj aktiepant från GPU-/serverfinansiering.
7. Libanons kristna historia – PR #82 och kompletterande delresearch; huvudartikel om Geagea, Gemayel-familjen, Syrien och kyrkan återstår.
8. Kyrkorna som överlevde imperierna – huvudartikel återstår; primärmaterial för Wiesbaden, Warszawa och Prag behövs.
9. Fennoskandien – PR #61 delcase; sammanhållen huvudartikel om urberg, skog och häst återstår.

Separata projekt: ODJURET UR DJUPET PR #78; Cladonia/Storsjö kapell PR #4 och #32; Skaga kapell PR #69 och #85; Böckernas väg till Athos PR #26 och #76; Från skrift till storebror PR #21, #41, #45 och #54; Hormuz PR #84; Cypern/Larnaca PR #87; Frölunda PR #74; Varna/Svarta havet PR #80. Storsjö kapell i Härjedalen hålls strikt åtskilt från Storsjön vid Östersund/Frösön. Odjuren i ODJURET UR DJUPET behandlas som symbolisk parallell, inte belagd historisk påverkan.

## Återkommande hyllning

Varje utgåva ska innehålla Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; Vasil Ivanov Kunchev, 1837–1873). Levski-underlaget ska länka till National Museum Vasil Levski – Documentary Heritage (https://vlevskimuseum-bg.org/en/documentary-heritage/) och Bulgariens nationalbiblioteks material om Levski's Notebook (https://www.nationallibrary.bg/levski/). Arkivbelagda uppgifter skiljs från hyllning och tolkning; inga citat tillskrivs utan originalkontroll.

## Spärr och nästa arbetsordning

1. Kontots ägare återställer Render billing/plan för Postgres i Dashboard; därefter kontrolleras att databasen åter är available och anslutbar.
2. Återställ DNS/HTTP och kontrollera backendens health/auth/article-flöde.
3. Fortsätt endast faktakontroll och redigering i PR #71:s Draft-version.
4. Kontrollera Lombardiets slutliga antagna lagtext, BURL-publicering och ikraftträdande innan juridiska slutsatser.
5. Invänta separat chefredaktörsgodkännande av exakt aktuell PR #71-head. Efter godkännandet får endast godkänd version gå via ansluten adminväg.
6. Kontrollera därefter faktisk HTTP-status, korrekt rubrik, ingress och fulltext innan PR #38 får aktiveras.

**Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller LIVE-publicering har genomförts.**


---

## Arbetskontroll – 11 december 2026, 08:49 EET

### Aktiv huvudartikel – PR #71
- PR #71 är fortsatt **Open / Draft**, inte mergad. Aktuell head efter dagens faktauppdatering: `526309fafa032a0962c893b41e18e86625210754`.
- Dagens redaktionella ändring: daterad uppdatering i artikelutkastet och dossieret om EuroHPC:s passerade Lot 2-frågefrist (9 december), oförändrade anbudsfrister (Lot 2 30 december 2026 kl. 17.00; Lot 1 4 februari 2027 kl. 17.00) samt EU-kommissionens datacenterstandardkonsultation som stänger 14 december 2026 kl. 23.59 CET.
- Endast commit `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93` har dokumenterat versionsbundet chefredaktörsbeslut ”Go”. Denna och senare ändringar omfattas inte av det beslutet. Dagens head är därför **inte godkänd**.
- Inga review submissions eller inline review comments finns i den senast hämtade kontrollen av PR #71. PR ska förbli Draft.
- Öppna sakfrågor: slutlig Lombardiet-lagtext/BURL/ikraftträdande; bekräftelse om AI Gigafactory Northern faktiskt lämnat anbud; bildrättigheter; kontroll av den tidigare kort-/slug-mismatchen.

### Nyhetsbevakning – färska kontroller 11 december
- **Hormuz/sjöfart:** IMO:s sida över bekräftade incidenter anger 156 incidenter och 26 dödsfall bland sjöfolk per 10 december 2026. Listan omfattar bland annat UMM SLAL (7 dec), FOGAS (6 dec), DESH VIRAAT (5 dec), VISTA III och GAS ELIOT (4 dec). Detta är IMO:s bekräftade sammanställning, inte en uppgift om att samtliga incidenter inträffat i själva Hormuzsundet. UKMTO:s senaste register visar separata notiser #231–#233 daterade 5 december; dessa ska inte slås ihop till en enda händelse.
- **USA:s kongress:** NPR:s AP-resultattavla uppdaterad 10 december visar tillträdande representanthus 260 D / 173 R och senat 54 D plus två oberoende som grupperar sig med D / 44 R. Det gäller 120:e kongressen som tillträder 3 januari 2027; den sittande kongressen har fortfarande republikanska majoriteter. Reuters rapporterade 10 december att representanthuset röstade 213–208 för en resolution som söker avsluta Iran-kriget utan fortsatt kongressauktorisation. Detta är en omröstning i den avgående kongressen och ska hållas isär från den kommande maktfördelningen.
- **Palantir Q3 2026:** bolagets egen rapportering anger Q3-intäkter på 2,313 miljarder USD, +96 % år över år. Detta är bolagets rapporterade resultat; skilj GAAP-mått från justerade mått och amerikansk kommersiell vägledning från offentlig sektor. Ingen ny uppgift om faktisk aktiepantsättning har fastställts i denna desk.
- **Gripen över Polen:** Försvarsmakten publicerade 20 november en redogörelse för en nattlig insats med svenska JAS 39 Gripen efter upptäckt av oidentifierade objekt. Texten beskriver flera följda mål och misstänkta luftrumskränkningar; den fastställer inte att samtliga objekt var fientliga eller att en specifik nedskjutning skedde. Detta är en konkret operativ uppgift, separat från regeringens tidigare besked om den två månader långa NATO-insatsen.
- **EuroHPC:** upphandlingen är fortsatt Open; Lot 2:s frågefrist har passerat men anbudsfristen kvarstår 30 december. Ingen tilldelning identifierad.

### Teknik och publiceringsspärr
- Render kontrollerades 11 december i bekräftad arbetsyta My Workspace. Frontend `folktribunalen` och backend `folktribunalen-editorial` är `not_suspended`, båda auto-deploy från `main`. Postgres `folktribunalen-db` är fortfarande `suspended`, `suspenders=[billing]`, `ipAllowList=[]`, `expiresAt=2026-12-04T21:18:55.067Z`. Kontots billing är den exakta blockeraren för DB/admin-publiceringskedjan.
- Publik startsida och backend `/api/health` kunde inte öppnas via aktuell webbkällkontroll; ingen HTTP-status har fastställts. Render-serviceaktivitet är inte bevis för att applikationens HTTP-endpoints fungerar.
- Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller LIVE-publicering har genomförts.
- PR #38 Synkronicitetsprotokollet förblir parkerad tills PR #71 har separat godkännande av exakt aktuell version, publicerats via ansluten adminväg och kontrollerats LIVE med rätt HTTP-status, rubrik, ingress och fulltext.

### Portföljstatus
De nio huvudspåren och separata serierna kvarstår enligt masterplanen. Inga nya huvudartiklar aktiveras parallellt. Varna/Svarta havet, Frölunda, Skaga och Hormuz fortsätter som daterade research-/evidensspår. Storsjö kapell i Härjedalen hålls åtskilt från Storsjön vid Östersund/Frösön. ODJURET UR DJUPET behåller den symboliska parallellen utan påstående om historisk påverkan.

### Primärkällor kontrollerade idag
- EuroHPC JU: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
- EU-kommissionens konsultationsregister: https://energy.ec.europa.eu/resources/consultations_en
- IMO:s bekräftade incidentregister: https://www.imo.org/en/mediacentre/hottopics/pages/middle-east-highlighted-incidents.aspx
- UKMTO: https://www.ukmto.org/recent-incidents
- Palantir Investor Relations: https://investors.palantir.com/news-details/2026/Palantir-Reports
- NPR/AP-valresultat: https://apps.npr.org/2026-election-results/
- Reuters, 10 december, kongressens krigsbefogenhetsomröstning: https://www.reuters.com/world/us/us-house-backs-resolution-seeking-end-iran-war-2026-12-10/
- Försvarsmakten, 20 november: https://www.forsvarsmakten.se/en/contact/press-and-media/swedish-jas-gripen-in-allied-air-defence-oper/

**Status: PR #71 uppdaterad i Draft; inget LIVE-godkännande av dagens version.**


---

# Arbetskontroll – 15 december 2026, 08:33 EET

Denna notering är tillagd i PR #73:s Draft-gren. Den ändrar inte `main`, publiceringsstatus eller artikelgodkännanden.

## Aktiv huvudartikel – spår 2
- PR [#71](https://github.com/selotisk-source/Folktribunalen/pull/71): Open / Draft, inte mergad; aktuell GitHub-head vid kontroll `354fa735978586b55feb251da24d7d29d0b544aa`; 85 commits, 6 filer ändrade. Inga review submissions. Äldre versionsbundna godkännanden gäller inte denna head.
- Ändrade filer omfattar huvudutkastet `editorial/drafts/2026-11-13-europe-ai-infrastructure.md`, dossier samt daterade EuroHPC/EU/Lombardiet-evidensnoter, inklusive 15 december-noten. Utkastet är ännu inte separat godkänt av chefredaktören.
- PR #38 (Synkronicitetsprotokollet) förblir parkerad. Ingen andra huvudartikel startas.

## Ny faktakontroll – Europas AI-infrastruktur
- **ABB, 15 december (Reuters):** bolaget meddelade en investering på 200 miljoner USD för att utöka europeisk tillverkningskapacitet för elektrifieringskomponenter, inklusive datacenterutrustning. Cirka 110 miljoner USD avser brytarverket i Frosinone; övrig expansion omfattar bland annat Bulgarien, Frankrike, Finland, Tyskland, Schweiz och Tjeckien. Reuters återger ABB:s uppskattning att Europa behöver ytterligare 300 TWh el till 2035, varav omkring 90 TWh hänförs till datacenter. Dessa är bolagets/Reuters återgivna uppskattningar, inte en oberoende prognos som ska tillskrivas EU. Källa: https://www.reuters.com/technology/abb-spend-200-million-expanding-factories-data-centres-electrification-components-2026-12-15/
- **EU:s datacenterkonsultation:** den 14 december var sista svarsdag. Kommissionens temasida anger ett planerat lagstiftningsförslag Q2 2027. Konsultationen är inte ett antaget minimikrav. Inga uppgifter om antal svar eller sammanställning har verifierats.
- **EuroHPC:** utlysningen kontrollerad i går i masterplanens notering; Lot 2 anbud 30 december 2026 kl. 17.00 Luxemburg, Lot 1 anbud 4 februari 2027 kl. 17.00 Luxemburg. Ingen offentlig tilldelning i den kontrollerade utlysningen.
- **Lombardiet:** slutlig lagtext, BURL-publicering, beräkningsbas och ikraftträdande är fortfarande öppna frågor. Ingen juridisk slutsats om 60-procentsregeln får göras innan slutlig kungörelse har lästs.

## Hormuz – nya UKMTO-notiser
- UKMTO Warning 242-26: tidsförsenad rapport om tankerincident under inbound passage i Hormuz, incident daterad 13 december 19:50 UTC; inga rapporterade personskador eller miljöpåverkan vid notisen. Källa: https://www.ukmto.org/-/media/ukmto/products/20261214-ukmto_warning_attack_242-26.pdf
- UKMTO:s nya varningsflöde och sekundär sammanställning listar även #243 och #244 den 14 december. #244 beskriver en tanker träffad av okänd projektil; #243 gäller en dhow nära Khasab. Kontrollera respektive original-PDF innan detaljer publiceras. Källa till index/sekundär tidslinje: https://hormuz.data-tracking.net/guides/shipping-timeline
- Separat kommersiell AIS-monitor uppger 35 passager under föregående 24 timmar fram till 05:01 UTC 15 december och uppskattar 2,73 miljoner fat oljeexport. Detta är modell-/AIS-baserade uppskattningar från en tredjepart, inte officiell tull- eller hamnstatistik. Källa/metod: https://hormuz.data-tracking.net/live-map
- Håll fortsatt isär UKMTO-verifierade incidentnotiser, nationella partsanklagelser, IMO-bekräftade incidenter och AIS-baserade trafikestimat.

## Palantir – Q3 och aktuell bolagskommunikation
- Palantirs IR-sida anger Q3 2026 intäkter 2,313 miljarder USD, +96 % år/år; amerikanska kommersiella intäkter enligt bolagets 2 november-meddelande +148 % år/år. Q3-resultatet är bolagets rapporterade finansiella data, inte oberoende verifiering av produktnytta eller myndighetsutfall.
- Bolagets pressmeddelandesida listar 10 december-partnerskap med Quicknode och Thinking Machines Lab samt AIPCon 12. Behandla dessa som bolagets egna meddelanden tills kund-/avtalsdetaljer bekräftats oberoende.
- Källor: https://investors.palantir.com/news-details/2026/Palantir-Reports ; https://www.palantir.com/newsroom/press-releases

## Gripen över Polen
- Regeringskansliets 30 september-besked anger att Sverige från oktober skulle bidra med Gripen till NATO:s luftövervakning/försvar i Polen för att skydda stödflödet till Ukraina. Ett separat besked 6 oktober anger planerad svensk luftvärnsenhet från december. Detta belägger beslut/avsikt, inte i sig dagens flygtimmar, antal flygplan eller pågående uppdrag. Källa: https://www.government.se/press-releases/2026/09/sweden-to-provide-combat-aircraft-for-nato-operation-in-poland/

## PR- och publiceringsspärr – ny kontroll
- PR #71: Open / Draft, head `354fa735978586b55feb251da24d7d29d0b544aa`, ej godkänd på exakt denna version.
- PR #73: Open / Draft, head `a146be48690af127f2145afb0b10d4489c995d75` före denna filuppdatering; GitHub metadata anger `mergeable=false`. Orsak inte fastställd. Ingen rebase eller konfliktlösning utförd.
- PR #84: Open / Draft, head `f54f110b1d9b558be1f4205b3f1218412e180627`.
- PR #90: Open / Draft, head `6df9c9836a946ec80fe40c5c07b013656346d13b`.
- Ingen av dessa har konverterats till Ready for review. Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller LIVE-publicering.

## Render – status 15 december 08:33
- Backend `folktribunalen-editorial`: `not_suspended`, auto-deploy från `main`.
- Frontend `folktribunalen`: `not_suspended`, auto-deploy från `main`.
- Postgres `folktribunalen-db`: `suspended`, `suspenders=[billing]`, tom `ipAllowList`, free-plan-utgång 4 december 2026 21:18:55 UTC.
- Exakt blockerande steg: kontoägaren behöver åtgärda Render billing i Dashboard. Databasanslutning kräver dessutom att IP-allowlistfrågan hanteras i Render; ingen allowliständring gjordes.
- Dagens körning gjorde ingen ny curl/HTTP-kontroll. Senaste dokumenterade publika kontroll i masterplanen är 15 december cirka 02:57 EET: DNS exit 6 / HTTP 000 för startsida, artikelroute och backend health. Detta återges som senaste registrerade test, inte som nytt test 08:33.

## Portföljstatus – oförändrad huvudordning
1. Palantir/offentlig makt – historiskt publicerad enligt tidigare dokumentation; Q3/NHS/NAO uppföljning.
2. Europas AI-infrastruktur – enda aktiva huvudartikel, PR #71 Draft.
3. Synkronicitetsprotokollet – PR #38 parkerad.
4. Sofia – staden under staden – PR #77 och Serdica-research PR #90.
5. Strategiska råvaror – PR #83/#65 och delcase; sammanhängande huvudartikel återstår.
6. NVIDIA/aktier som lånesäkerhet – PR #14/#23/#47; faktisk pantsättningskedja kräver belägg.
7. Libanons kristna historia – PR #82/#22/#39; sammanhängande huvudartikel återstår.
8. Kyrkorna som överlevde imperierna – Wiesbaden, Warszawa, Prag; komplett huvudartikel återstår.
9. Fennoskandien – delcase/research; sammanhängande huvudartikel återstår.

Separata projekt: ODJURET UR DJUPET PR #78; Storsjö kapell/Cladonia PR #4/#32; Skaga kapell PR #69/#85; Böckernas väg till Athos PR #26/#76; Från skrift till storebror PR #21/#41/#45/#54. Storsjö kapell i Härjedalen ska inte blandas ihop med Storsjön vid Östersund/Frösön.

## Återkommande hyllningar
Behåll Gutenberg, Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; 1837–1873). Levski-texten ska förankras i National Museum Vasil Levski – Documentary Heritage och Bulgariens nationalbibliotek; inga citat utan kontroll mot originalmaterial.

**Nästa arbetssteg:** fortsätt endast faktakontroll/redigering av PR #71; invänta separat godkännande av exakt aktuell head. PR #38 förblir parkerad. Återuppta publiceringskedjan först efter att kontoägaren åtgärdat Render billing och admin-/databasåtkomst samt faktisk publik HTTP-kontroll fungerar.


## Arbetskontroll – 15 december 2026, 08:59 EET

- Läste först `REDAKTIONELL_MASTERPLAN.md` på `main` (översta arbetskontroll daterad 18 november 2026), därefter Draft-arbetsversionen på dokumentationsgrenen. Denna uppdatering förs endast in i PR #73:s Draft-gren; main ändras inte.
- Föregående desk 14 december: EU:s datacenterstandardkonsultation dokumenterades som input till aktiv PR #71; UKMTO 241-26 och omstridda mine claims hölls i supplemental PR #84. Ingen huvudartikelordning ändrades.
- Dagens sidospår: Fennoskandien/markrätt, genom befintlig PR #61. Ny evidensnot `editorial/evidence-notes/2026-12-15-fennoscandia-forest-mining-hydropower-sou-2026-58.md` (commit `aad5b76f92818368fd985fb41c29610a747d62ed`). Noten behandlar skogsbrukets expansion, historisk gruvlagstiftning och vattenkraftens påverkan på landskap; skiljer rapportens slutsatser från gällande lag och enskilda fastighetsrättigheter.
- PR #61 är Open/Draft, aktuell head `aad5b76f92818368fd985fb41c29610a747d62ed`, 2 filer, 2 commits; review submissions 0 och review threads 0. GitHub anger `mergeable=false`; ingen mergeförberedelse eller rebase har gjorts.
- PR #71 – aktiv huvudartikel Europas AI-infrastruktur – Open/Draft, aktuell head `354fa735978586b55feb251da24d7d29d0b544aa`, 85 commits, 6 filer; review submissions 0 och review threads 0. Endast äldre version har dokumenterat versionsbundet godkännande; aktuell head saknar separat godkännande.
- PR #38 – Synkronicitetsprotokollet – förblir nästa huvudartikel i fastställd ordning och parkerad tills PR #71 har separat godkännande av exakt aktuell version, ansluten adminpublicering och LIVE-kontroll av publik route.
- PR #73:s dagliga logg `editorial/desk-logs/2026-12-15-daily-desk.md` har skapats (commit `08ec31a727a94cfcac88772c71f909e91725178d`). PR #73 är Open/Draft, aktuell head efter masterplanuppdateringen ska kontrolleras; GitHub hade tidigare angett `mergeable=false`.
- GitHub-listning: 76 öppna PR; 0 öppna PR utanför Draft. PR #61, #71 och #73 saknar review submissions och review threads i dagens kontroll.
- Hormuz: UKMTO:s offentliga index gav ingen ny identifierbar UKMTO-not efter #241. Reuters 14 december återger iranskt påstående om fem tankfartyg träffade av minor och amerikanskt förnekande; det är inte oberoende bekräftat och dedupliceras mot befintlig supplemental PR #84. Ingen ny evidensnot skapades.
- Railway: inventerade projektet `lively-nurturing`; inga tjänster med namnet Hermes finns i den listade produktionen. Detta säger inget om eventuell extern/separat Hermes-drift.
- Render: arbetsytan `My Workspace` finns i kontot, men ingen ny service-/Postgres-anslutning eller HTTP-kontroll genomfördes i denna desk-körning. Senaste dokumenterade blockerare i masterplanhistoriken är Postgres billing-suspenderad och publik DNS/route-problem; historisk status, inte nytt test.
- Källåtkomst: regeringens SOU-sida, Riksdagens dokumentportal och Institutet för mänskliga rättigheter var åtkomliga via webbsökning. Originalförfattningar och primärstatistik bakom de historiska skogs- och gruvuppgifterna återstår.
- Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering. Ingen publik artikelroute eller HTTP-status kontrollerades.


---

# Arbetskontroll – 16 december 2026, 08:06 EET

Denna kontroll är dokumenterad i PR #73:s befintliga Draft-gren. main har inte ändrats.

## Aktiv huvudartikel – spår 2
- PR #71: Open / Draft, inte mergad. GitHub-metadata hämtad 16 december visar head ea32484cb55f7f749d19b799de4ab80b98e377be (87 commits, 7 filer; metadatafältet mergeable=true i denna hämtning). PR-body innehåller äldre versionsuppgifter och är inte auktoritativ för aktuell head.
- Review submissions: 0. Inline review threads: 0. Inga separat versionsbundna godkännanden för aktuell head har identifierats. Tidigare dokumenterat Go gäller äldre commit 3fd648ab3ff197eb7099ff8b9149fdd70a79fa93 och gäller inte dagens version.
- PR #71 har sju ändrade filer, däribland huvudartikel, dossier och evidensnoter. Huvudartikel och dossier har nu uppdaterats i samma befintliga Draft-gren med ABB:s 15 december-investering, EuroHPC:s 16 december-status och EU-konsultationens passerade frist. Artikeluppdateringens commit: 0330c2fd12f8aaed4e4223823a384cae69b96ab8; dossiercommit: 8ba87d34d2f8a8ad414517fc50d6701902e30b36.
- ABB:s cirka USD 200m gäller europeisk komponenttillverkning/elektrifiering: cirka USD 110m Frosinone och cirka USD 90m fördelat över Bulgarien, Tjeckien, Finland, Frankrike, Tyskland, Sverige och Schweiz. ABB har inte redovisat land-för-land-fördelning av de senare USD 90m. ABB:s 300/90 TWh-uppgift är en bolagslednings uppskattning återgiven av Reuters, inte en oberoende myndighetsprognos.
- EuroHPC fortsatt Open: Lot 2 anbud 30 december 2026 kl. 17.00 Luxemburg; Lot 1 anbud 4 februari 2027 kl. 17.00 Luxemburg; Lot 2-frågefrist passerad 9 december. Ingen tilldelning anges.
- EU-kommissionens datacenterkonsultation stängde 14 december. Inget antal svar eller publicerad resultatsammanställning verifierad. Förslag till lagstiftning planeras Q2 2027.
- Lombardiets slutliga lagtext, BURL-publicering, beräkningsbas och ikraftträdande är fortsatt öppna.

## Aktuell nyhetsbevakning
- IMO:s regionala lista anger 163 bekräftade incidenter och 27 dödsfall bland sjöfolk per 15 december 2026. Detta är en regional Middle East/Hormuz-sammanställning och inte en totalsiffra för Hormuzsundet ensamt. IMO listar bland annat ACERS och AL KHARSAAH som skadade 14 december samt AL SIDDEEQ 13 december. Källa: https://www.imo.org/en/mediacentre/hottopics/pages/middle-east-highlighted-incidents.aspx.
- UKMTO Warning 244-26, daterad 14 december, anger att en tanker träffades av okänd projektil i Hormuz kl. 17:07 UTC; besättningen redovisad, inga betydande skador, fartyget fortsatte under egen kraft; miljöpåverkan okänd. Källa: https://www.ukmto.org/-/media/ukmto/products/20261214-ukmto_warning_244-26.pdf?rev=3b8ccf1e45124b499361f77fd4cdbfcf#page=1.
- Reuters rapporterade 15 december att LNG-tankern AL KHARSAAH träffades av ett oidentifierat föremål 14 december; Nakilat bekräftade att dess fartyg skadades och att ingen besättningsmedlem skadades. Reuters återger separat iranska uppgifter om två minträffade tankfartyg; dessa uppgifter ska hållas som partsuppgifter, inte bekräftade incidenter utan oberoende matchning. Källa: https://www.reuters.com/world/middle-east/lng-tanker-hit-strait-hormuz-iran-says-two-tankers-struck-naval-mines-2026-12-15/.
- Palantirs pressmeddelandelista visar 15 december en utvidgning av samarbetet med Zeta Global/Tealium. Bolagsmeddelande, inte oberoende belägg för offentlig effekt. Källa: https://www.palantir.com/newsroom/press-releases.
- Gripen över Polen: Sveriges regeringsbesked 30 september och Polens försvarsdepartements besked samma dag styrker beslut om Gripen från oktober i NATO Air Policing. De belägger inte en specifik insats den 16 december. Källor: https://www.government.se/press-releases/2026/09/sweden-to-provide-combat-aircraft-for-nato-operation-in-poland/ ; https://www.gov.pl/web/obrona-narodowa/szwedzkie-mysliwce-wzmocnia-ochrone-polskiego-nieba.

## GitHub-status
- PR #71: Open / Draft; aktuell metadata-head ea32484cb55f7f749d19b799de4ab80b98e377be. Inga review submissions eller inline threads.
- PR #73: Open / Draft; head före denna masterplanuppdatering aabc1ec617c10e9144b0fd1728d6a1f0cba0aeae. GitHub metadata i denna hämtning anger mergeable=true.
- PR #84 Hormuz: Open / Draft, head f54f110b1d9b558be1f4205b3f1218412e180627. PR #38 Synkronicitetsprotokollet: Open / Draft, parkerad.
- Öppen PR-lista returnerade 76 poster; samtliga poster i listan har draft=true och merged=false. Detta avser de 76 öppna PR:er som listfunktionen returnerade.

## Render – direkt kontrollerat 16 december
- Frontend folktribunalen (srv-dblpumgm7kps73bv55e0): not_suspended, auto-deploy från main; senaste Live-deploy commit a43f1579058824a36ccad6245d4616551505431e från 16 november.
- Redaktionell backend folktribunalen-editorial (srv-dblq2r0n74is73cchqh0): not_suspended, auto-deploy från main; senaste Live-deploy commit 6a835783553565f239864a9da7160d9f79f692b2 från 4 november.
- Postgres folktribunalen-db (dpg-dblq2fqfngtc73c0h9gg-a): suspended, suspenders=[billing], Free-plan, expiresAt=2026-12-04T21:18:55.067Z, ipAllowList=[]. Kontoägaren måste åtgärda billing i Render Dashboard. Ingen resume, allowlist- eller databasändring gjord.

## Publik route – faktiskt test 16 december
- https://folktribunalen.onrender.com/: DNS-fel, curl exit 6, HTTP 000.
- https://folktribunalen.onrender.com/#/artikel/europas-ai-infrastruktur: DNS-fel, curl exit 6, HTTP 000.
- https://folktribunalen-editorial.onrender.com/api/health: DNS-fel, curl exit 6, HTTP 000.
- Samtliga: Could not resolve host; ingen HTTP-respons eller sidtext. Ingen LIVE-kontroll.

## Portfölj och spärr
- PR #71 är enda aktiva huvudartikel. PR #38 förblir parkerad tills artikel 2 har separat versionsbundet godkännande, gått via ansluten adminväg och kontrollerats LIVE.
- Huvudspår 1: Palantir/offentlig makt – tidigare publicerad enligt historisk dokumentation; senare Q3/NHS/kontraktsuppföljning separat.
- Huvudspår 4: Sofia/Serdica – PR #77 och #90 research; komplett sammanhängande artikel återstår.
- Huvudspår 5: strategiska råvaror – PR #83/#65 och delcase; sammanhängande huvudartikel återstår.
- Huvudspår 6: NVIDIA/aktiepant – PR #14/#23/#47; faktisk pantsättningskedja kräver belägg.
- Huvudspår 7: Libanons kristna historia – PR #82/#22/#39; sammanhängande huvudartikel återstår.
- Huvudspår 8: kyrkorna som överlevde imperierna – Wiesbaden, Warszawa, Prag; komplett huvudartikel återstår.
- Huvudspår 9: Fennoskandien – delcase/research; sammanhängande huvudartikel återstår.
- Separata projekt: ODJURET UR DJUPET PR #78; Storsjö kapell/Cladonia PR #4/#32; Skaga kapell PR #69/#85; Böckernas väg till Athos PR #26/#76; Från skrift till storebror PR #21/#41/#45/#54. Storsjö kapell i Härjedalen hålls åtskilt från Storsjön vid Östersund/Frösön.

Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller LIVE-publicering har genomförts. Alla artikel-PR:er förblir Draft. Render-databasen är billing-suspenderad och publik DNS misslyckades; exakt blockerande steg är kontoägarens billingåtgärd och därefter ny DNS/HTTP-kontroll.

## Återkommande hyllningar
Varje utgåva ska omfatta Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; 1837–1873). Levski-underlag: https://vlevskimuseum-bg.org/en/documentary-heritage/ och https://www.nationallibrary.bg/levski/. Inga citat utan originalkontroll.


## Slutlig GitHub-metadataavstämning – 17 december 2026

- PR #71 efter dagens artikeltext- och evidensnotuppdatering: Open / Draft, inte mergad, head f9f35cf3ac9ee27deb4fee8d65887b35670baae0, 91 commits, 8 ändrade filer, mergeable=false. Inget separat godkännande av denna head finns. Äldre Go gäller endast 3fd648ab3ff197eb7099ff8b9149fdd70a79fa93.
- PR #73 efter masterplan- och desk-loggcommits: Open / Draft, inte mergad, head 6a6a9f8170b3418aef84b7add15dd3a1d7e639a4, 169 commits, 29 ändrade filer, mergeable=false. Orsaken till mergeable=false är inte fastställd; ingen rebase, konfliktlösning eller merge har gjorts.
- Artikeltexten, evidensnoten, masterplanen och desk-loggen har hämtats tillbaka efter skrivning. PR #71 och #73 är fortsatt Draft.
- Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering.


## Daily Desk – 20 december 2026, 08:47 EET

**Denna uppdatering gäller endast PR #73:s Draft-gren. main är oförändrad.**

- Föregående konkreta sidospår var Skaga kapell (19 december, PR #69). Dagens rotation har avancerat Cypern i befintlig PR #72; ingen ny huvudartikel har startats.
- Ny primärkällebaserad evidensnot i PR #72: `editorial/evidence/2026-12-20-cyprus-rome-declaration-primary-text-crosscheck.md`. Italiens utrikesministerium publicerar slutlig Rome Declaration från ACF:s tionde ministermöte 9–10 december. Texten hänvisar till Nicosiakonventionen, uppmanar till samarbete om proveniens och återförande, mot illegal handel/förfalskning och om ansvarsfull AI-användning med respekt för nationell lag, immaterialrätt och dataskydd. Deklarationen är ett politiskt samarbetsdokument, inte en ändring av konventionen eller bevis för genomförda återföranden.
- PR #72:s nya daterade desk-logg: `editorial/desk-log/2026-12-20-daily-desk.md`. PR #72 förblir Open/Draft.
- Hormuz: UKMTO 254-26 (17 december) är redan dokumenterad och deduplicerad. Ny supplemental signal: iranska myndigheter meddelade 19 december en väderrelaterad trafikpaus från lördag kväll till söndag morgon med röd/orange varningar, vind upp till cirka 60 km/h och vågor över 2,5 m. Tidsfönstret löper ut under söndagsmorgonen; faktisk återöppning är inte oberoende bekräftad. IRGC:s separata mine claim om två tankfartyg är fortsatt obekräftat enligt Reuters. Ingen ny huvudartikel eller ändrad rotation.
- Aktiv huvudartikel PR #71: Open/Draft, head `98d8745890cd000430db212a88da405a14ed1c2e`, 97 commits/11 filer; review submissions 0, review threads 0. Endast äldre commit `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93` har versionsbundet ”Go”; det godkännandet gäller inte aktuell head.
- Nästa huvudartikel PR #38 Synkronicitetsprotokollet är fortsatt parkerad tills PR #71 har separat godkännande av exakt aktuell version, ansluten adminpublicering och publik HTTP-/innehållskontroll.
- Bevarade portföljspår: Palantir/offentlig makt; AI-infrastruktur; Synkronicitetsprotokollet; Sofia/Serdica; strategiska råvaror/Urbergsskölden; NVIDIA/finans; Libanon; kyrkserien; Fennoskandien; Skaga; Storsjö kapell/Cladonia; Frölunda; Cypern; Varna/Svarta havet; ODJURET UR DJUPET; Böckernas väg till Athos; Från skrift till storebror; Religion, Folket och Tradition.
- Nästa sidospår enligt rotation: Sofia/Serdica. Detta ändrar inte huvudartikelordningen.
- Senaste Render-notering i denna Draft-gren (20 december 08:38): Postgres-resursen `folktribunalen-editorial-db` listas som available/not_suspended men relationen till tidigare databas är okänd; ingen schema-, innehålls-, migrerings- eller anslutningskontroll har gjorts och IP-allowlist är tom. Frontend/backend listas not_suspended. Publik startsida, AI-route och backend health gav DNS-fel/HTTP 000 i senaste dokumenterade kontrollen. Ingen ny Render- eller HTTP-kontroll har gjorts i denna desk-körning.
- Hermes: ingen tjänst med det namnet finns i senast inventerade Railway-produktion; extern/separat drift är okänd.
- Återkommande hyllning kvarstår: Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; 1837–1873). Källor: https://vlevskimuseum-bg.org/en/documentary-heritage/ och https://www.nationallibrary.bg/levski/. Inga Levski-citat utan kontroll mot originaltext.
- Ingen merge, rebase/synk, cherry-pick, deploy, databasändring, frontendändring eller LIVE-publicering. Samtliga berörda PR:er ska förbli Draft.


## Slutkontroll – 20 december 2026, 08:50 EET

Denna kontroll gäller endast Draft-grenar. main är oförändrad.

- PR #72 Cypern: Open/Draft, inte mergad; aktuell head `1f6c72b3244bdbf26c2a83c06d54e887c40f84a0`, 19 commits, 17 filer, GitHub mergeable=false. Review submissions 0; review threads 0. Dagens Romdeklarationsnot och desk-logg är återlästa från PR-grenen.
- PR #84 Hormuz: Open/Draft, inte mergad; aktuell head `d66b6c463c0ddbd40679765c0d1cbcf8864deec6`, 13 commits, 13 filer, mergeable=true. Den nya väderrestriktionsnoten har hämtats tillbaka från grenen och återlästs.
- PR #71 AI-infrastruktur: Open/Draft, aktuell head `98d8745890cd000430db212a88da405a14ed1c2e`; reviews 0, threads 0. Äldre versionsbundet Go gäller endast `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93`.
- PR #38 Synkronicitetsprotokollet: Open/Draft, fortsatt parkerad.
- PR #73 masterplan: Open/Draft, aktuell head före denna slutnotering `2d9d00b8526f3ac1b5fc3dd1f0bcb2381fb9d1f6`, GitHub mergeable=false. Ingen konfliktlösning eller rebase har gjorts.
- Render My Workspace kontrollerades: frontend `folktribunalen` och backend `folktribunalen-editorial` är not_suspended och auto-deploy från main. Senaste Live-frontend är fortfarande 16 november, commit `a43f1579058824a36ccad6245d4616551505431e`; backendens senaste Live är 4 november, commit `6a835783553565f239864a9da7160d9f79f692b2`.
- Render listar en Postgres `folktribunalen-editorial-db`, ID `dpg-dcjj65l6e07s73d630eg-a`, status available/not_suspended, plan Free, Frankfurt, PostgreSQL 18, skapad 20 december 01:44:54 UTC och utgång 19 januari 2027 01:44:54 UTC. Detta är en ny resurs vars relation till tidigare databas och datainnehåll inte är fastställd. Read-only SELECT 1 misslyckades eftersom IP-allowlist är tom; Render angav att externa anslutningar blockeras. Ingen allowliständring, databasändring eller migrering har gjorts.
- Publik startsida, AI-artikelroute och backend /api/health testades med curl 20 december; samtliga gav DNS-fel, exit 6 / HTTP 000. Webbläsaröppning gav också URL not accessible. Ingen publik HTTP-status eller LIVE-innehåll verifierad.
- Railway-projektet `lively-nurturing` har tjänsterna browser-chromium, browser-use-runner, mindcloud-osiris, Cognee Memory och Osiris-mindcloud-ui. Ingen Hermes-tjänst finns i den aktuella listningen; extern/separat drift är okänd.
- Hormuz: UKMTO 254-26 är redan dokumenterad. Väderrelaterad trafikpaus 19–20 december har separat evidensnot i PR #84; faktisk återöppning har inte oberoende bekräftats. Irans separata mine claims hålls som obekräftade partsuppgifter.
- Nästa sidospår i rotationen är Sofia/Serdica. Huvudartikelordningen är oförändrad: PR #71 aktiv, PR #38 nästa men parkerad.

Ingen PR har konverterats till Ready for review. Ingen merge, rebase/synk, cherry-pick, deploy, databasändring, frontendändring eller LIVE-publicering har genomförts.


## Daily Desk – 21 december 2026, 08:08 EET

- Aktiv huvudartikel är fortsatt PR #71, Europas AI-infrastruktur. PR #71 har 0 review submissions och 0 inline review threads i dagens kontroll; inget aktuellt versionsbundet godkännande finns.
- Ny evidensnot i `editorial/evidence/2026-12-21-svk-grid-and-eurohpc.md`: Svenska kraftnäts beslut gäller vissa besked och väsentliga avtalsändringar för enskilda elanvändare på minst 50 MW till 30 juni 2027; pågående utredningar fortsätter, signerade avtal påverkas inte och undantag kan gälla vid geografiskt matchad ny elproduktion. Den tidigare svepande formuleringen om pausade datacenteranslutningar ska korrigeras.
- EuroHPC:s officiella AI-gigafabrikupphandling är fortfarande Open: Lot 2 30 december 2026 kl. 17.00 CET, Lot 1 4 februari 2027 kl. 17.00 CET. Ingen tilldelning har identifierats.
- Aktuella nyhetssignaler: två separata fartygsträffar i Hormuz rapporterade av Reuters 20 december, samtidigt som en JMIC-baserad rapport redovisar inget bekräftat angrepp i sin föregående 72-timmarsperiod; incidenttider och originalnotiser behöver försonas. Kongressens demokratiska majoritet tillträder 3 januari 2027; senaten avslutade 2026 utan NDAA. Palantirs Q3 2026 SEC-release anger 2,313 md USD i intäkter (+96 % år/år). Svenska Gripen-insatsen över Polen är bekräftad av Försvarsmakten 20 november och är inte ny idag.
- Render DB är fortsatt available/not_suspended men har tom IP-allowlist. Read-only SELECT 1 blockeras; Render anger tre IP-adresser som måste läggas till manuellt. Ingen allowlist- eller DB-ändring har gjorts. Backendtjänsten är not_suspended; offentlig frontend och backend health-route är inte tillgängliga via webbkällkontroll, HTTP-status ej fastställd.
- PR #71 och PR #73 hålls Draft. Ingen merge, deploy, DB-/frontendändring eller LIVE-publicering. Nästa huvudartikel PR #38 förblir parkerad tills artikel 2 är uttryckligen godkänd, publicerad via admin och LIVE-kontrollerad.
- Portföljspåren och separata serier är oförändrade; rotationen fortsätter utan att starta en andra aktiv huvudartikel. Hyllningen till Gutenberg, Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski kvarstår.

**Teknisk kontroll 21 december 2026, 08:08 EET:** Postgres ID `dpg-dcjj65l6e07s73d630eg-a`, service `srv-dblq2r0n74is73cchqh0`. DB-anslutning blockerad av tom allowlist. Ingen anslutningsändring har gjorts.


## Daily Desk – 22 december 2026, 08:07 EET

**Endast dokumentation i Draft-grenen. main är oförändrad.**

### Aktiv huvudartikel och GitHub
- PR #71, Europas AI-infrastruktur: Open / Draft, inte mergad. Aktuell head i livehämtningen: `eb66f9b92709079bf64c4270b0da25f5ae47ce21`; 99 commits, 11 ändrade filer. Review submissions: 0; inline review threads: 0. Det tidigare versionsbundna godkännandet gäller endast `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93`, inte aktuell head.
- Huvudartikelns fulltext innehåller redan en redaktionell lägesnot daterad 22 december om EuroHPC, EU:s datacenterkonsultation och Svenska kraftnäts förtydligande. Denna körning ändrar inte artikeltexten; ny spansk konsortieuppgift saknar ännu primärkällebekräftelse och förs därför endast som researchsignal.
- PR #73: Open / Draft, inte mergad. Den aktuella PR-metadatahämtningen visar head `2c847db7ac7a8f8d2a2841e49c77186f01002999` före denna masterplanuppdatering. Denna not läggs i samma Draft-gren. Inga review-statusändringar, merge, rebase, cherry-pick eller deploy.

### Nya offentliga signaler – 22 december
- **EuroHPC/Spanien:** Cinco Días rapporterar 22 december att den spanska kandidaturen för en AI-gigafabrik planerar en huvudplats i Móra la Nova (cirka 40 MW) och en möjlig senare Merlin Properties-anläggning i Tres Cantos (20 MW). Rapporten nämner ett konsortium med SETT, Telefónica, ACS, Santander, Multiverse Computing och Generalitat samt 720 miljoner euro offentliga medel och 300 miljoner euro i bidrag till EuroHPC. Detta är sekundärrapportering om en planerad kandidatur; primär dokumentation om konsortiets slutliga sammansättning, finansiering, anbudsinlämning och teknisk kapacitet måste inhämtas. Det är inte en EuroHPC-tilldelning eller driftsatt kapacitet. Källa: https://cincodias.elpais.com/companias/2026-12-22/recta-final-para-la-candidatura-espanola-de-la-gigafactoria-de-ia-con-la-incorporacion-de-un-centro-de-merlin.html
- **Hormuz:** IMO:s officiella register anger 175 bekräftade incidenter i det bredare Mellanösternområdet och 30 bekräftade dödsfall bland sjöfolk per 21 december. Listan tar upp skadade fartyg den 20 december både norr om Khasab och söder om Al Faw; skriv inte att alla 175 incidenter inträffat i själva Hormuzsundet. Reuters rapporterade 21 december att två fartyg i separata incidenter i sundet träffats av okända projektiler och att bränder uppstod; ingen ansvarig aktör är fastställd i den rapporteringen. Källor: https://www.imo.org/en/mediacentre/hottopics/pages/middle-east-highlighted-incidents.aspx ; https://www.reuters.com/world/middle-east/bulk-carrier-struck-by-projectile-strait-hormuz-ukmto-says-2026-12-20/ .
- **USA:s kongress/AI-exportkontroll:** Representanthuset antog 21 december S.6088 med 331–0 efter senatens enhälliga godkännande. Förslaget kräver licens för export, återexport eller överföring av vissa avancerade integrerade kretsar; Reuters beskriver även skärpta krav på allierade och att presidentens avsikt att underteckna då var oklar. Det är ännu inte gällande lag i denna kontroll. Primärkälla: https://clerk.house.gov/Static/ ; oberoende rapportering: https://www.reuters.com/world/china/global-markets-view-europe-2026-12-22/ .
- **Kongressens maktskifte:** Representanthuset avslutade sina schemalagda omröstningar 21 december; den 120:e kongressen börjar 3 januari 2027 med demokraterna i kontroll över båda kamrarna enligt aktuell rapportering. Senaten misslyckades 20 december med att föra NDAA vidare. Skilj den avgående 119:e kongressen från den tillträdande 120:e. Källor: https://clerk.house.gov/Static/ ; https://www.reuters.com/world/us/us-senate-blocks-defense-policy-bill-approves-fisa-renewal-2026-12-20/ ; https://www.washingtonpost.com/politics/2026/12/21/gop-controlled-congress-comes-to-an-uneven-close/ .
- **Palantir:** Senaste primärkällebelagda kvartalsresultat som identifierats är Q3 2026, SEC-arkiverat 2 november: intäkter 2,313 miljarder USD (+96 % år/år), amerikansk kommersiell intäkt 984 miljoner USD och amerikansk myndighetsintäkt 953 miljoner USD. Ingen ny kvartalsrapport har identifierats i dagens sökning; använd inte siffrorna som en ny decemberrapport. Källa: https://www.sec.gov/Archives/edgar/data/1321655/000132165526000045/a2026q3ex991pressrelease.htm .
- **Gripen/Polen:** Försvarsmaktens pressmeddelande 20 november bekräftar en faktisk Gripen-insats över Polen den natten. Regeringens besked 6 oktober avser den bredare planerade svenska insatsen från december. Inget nytt Gripen-uppdrag daterat 22 december har identifierats. Källor: https://www.forsvarsmakten.se/aktuellt/nyheter/jas-gripen-i-luftforsvarsinsats-over-polen/ ; https://www.government.se/press-releases/2026/10/swedish-air-defence-unit-to-nato-operations-in-poland/ .

### Teknisk spärr – aktuell kontroll
- Render Postgres `folktribunalen-editorial-db` (`dpg-dcjj65l6e07s73d630eg-a`) listas `available` / `not_suspended`, PostgreSQL 18, Frankfurt, Free, IP-allowlist tom.
- Ny read-only SQL-förfrågan `SELECT 1` blockerades av Render på grund av tom IP-allowlist. Render anger `216.24.60.108/32`, `216.24.60.109/32`, `216.24.60.110/32`. Ingen allowliständring, schemaändring eller databasoperation har gjorts.
- Ingen ny HTTP-status för publik route har fastställts i denna körning. Föregående dokumenterade DNS-fel/HTTP 000 kvarstår som senaste faktiska route-test; LIVE-status är ej fastställd.

### Redaktionell ordning och portfölj
- PR #71 är fortsatt enda aktiva huvudartikel. PR #38 Synkronicitetsprotokollet är parkerad tills PR #71 har separat godkännande av exakt aktuell commit, publicering via ansluten adminväg och faktisk LIVE-kontroll av HTTP-status, rubrik, ingress och fulltext.
- Huvudspår 1–9, separata serier och projekt kvarstår enligt föregående portföljlista. Inga nya huvudartiklar startas i denna körning. ODJURET UR DJUPET behåller symbolisk jämförelse utan påstående om historisk påverkan; Storsjö kapell i Härjedalen hålls åtskilt från Storsjön vid Östersund/Frösön.
- Återkommande hyllning kvarstår: Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski. Levski-materialet ska fortsatt grundas på National Museum Vasil Levski och Bulgariens nationalbibliotek, utan obekräftade citat.

**Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller LIVE-publicering. Alla artikel-PR:er förblir Draft.**


## Aktuell arbetskontroll – 23 december 2026, 08:10 EET

### Huvudartikel 2 – ny research

- Danmark: Ritzau rapporterade 22 december att nationella datacenter-riktlinjer försenas till början/mitten av januari 2027. Lolland kommun har enligt rapporteringen lagt ett stort projekt nära Rødby på is tills riktlinjerna kommer. Detta är inte ett nationellt moratorium. Folketingets B 39 är förstabehandlat och hänvisat till utskott, inte antaget som lag: https://www.ft.dk/samling/20261/beslutningsforslag/b39/beh1/forhandling.htm . Sekundärkällor: https://cphpost.dk/2026-12-22/news/round-up/greenland-gains-access-to-new-financing-opportunities-under-deal-with-eu-investment-bank/ ; https://haberintelifi.aa.com.tr/en/europe/denmark-delays-data-center-strategy-amid-power-grid-concerns/4167434 .
- USA: S.6088 / Export Controls Modernization Act passerade representanthuset 331–0 den 21 december efter senatens enhälliga godkännande. Reuters 22 december rapporterar att president Trump ännu inte lovat underteckna; beskrev läget som ”we’ll see”. Vid denna kontroll är den kongressantagen men inväntar presidentens beslut; beskriv den inte som gällande lag. Reuters: https://www.reuters.com/world/trump-says-well-see-when-asked-if-he-will-sign-ai-chip-export-control-bill-2026-12-22/ ; AP: https://apnews.com/article/c9e2cf6aa5d50855eb8328f43faa74f7 .
- Palantir: senaste identifierade bolags-/SEC-källa är Q3 2026, publicerad 2 november; ingen ny kvartalsrapport har identifierats. Q4-guidance är prognos, inte utfall: https://www.sec.gov/Archives/edgar/data/1321655/000132165526000045/a2026q3ex991pressrelease.htm .
- Gripen: Försvarsmaktens senaste identifierade officiella bekräftelse gäller insatsen över Polen 20 november; ingen ny insats daterad 23 december identifierad: https://www.forsvarsmakten.se/en/contact/press-and-media/swedish-jas-gripen-in-allied-air-defence-oper/ .
- Hormuz: aktuella AIS-trackerdata visar kraftigt reducerad synlig kommersiell trafik, men är inte officiell totalräkning och missar fartyg utan AIS. Ska trianguleras mot IMO/UKMTO/JMIC innan siffra används. https://hormuz.now/traffic/2026-12 .

### GitHub och publiceringsspärr

- PR #71, huvudartikel 2: Open / Draft, inte mergad. Head före denna komplettering c5ff88e5396e2832b3fca65c332ae3b586430d72, 100 commits, 11 filer, mergeable=true. Review submissions 0; inline review threads 0. Denna uppdatering ska ligga kvar i befintlig Draft-branch editorial/europe-ai-infrastructure-review-2026-11-17 och kräver nytt versionsbundet chefredaktörsgodkännande.
- PR #73, masterplan: Open / Draft, inte mergad. Dagens statusnotering förs in enbart i branch editorial/masterplan-status-2026-11-18-draft-gate.
- Ingen merge, cherry-pick till main, deploy, databasändring, frontendändring eller LIVE-publicering.

### Render / publicering

- Frontend folktribunalen och backend folktribunalen-editorial är not_suspended, auto-deploy från main. Detta bekräftar inte publik åtkomst eller att publiceringskedjan fungerar.
- Postgres folktribunalen-editorial-db är available, men ipAllowList är tom; ingen SQL-anslutning eller schema-/databasändring har genomförts.
- Den senaste dokumenterade curl-kontrollen i masterplanen (03:12 EET) gav DNS-fel, exit 6 och HTTP 000 för startsida, artikelroute och backend health. Dagens körning har inte etablerat en ny faktisk HTTP-status. Ingen LIVE-kontroll av artikelinnehåll.

### Övriga spår och ordning

Huvudspår 2 är fortsatt enda aktiva huvudartikel. Spår 3–9 samt separata projekt förblir i research/evidensläge; ingen ny huvudartikel startas innan spår 2 har separat versionsbundet godkännande, publicerats via adminvägen och LIVE-kontrollerats. Storsjö kapell i Härjedalen ska hållas åtskilt från Storsjön vid Östersund/Frösön. Symboliska paralleller i ODJURET UR DJUPET får inte framställas som belagd historisk påverkan.

**Status:** Dagens researchnotering dokumenterad. Artikel- och masterplan-PR förblir Draft. Ingen publicering.


## Daily Desk – 24 december 2026, 08:49 EET

**Denna notering gäller endast Draft-grenar. main är oförändrad.**

### GitHub – faktisk aktuell metadata
- PR #71, Europas AI-infrastruktur: Open / Draft / inte mergad; aktuell head `7803560cc7841cd5807f33abe91db30d9ed17ccd`, branch `editorial/europe-ai-infrastructure-review-2026-11-17`, 101 commits och 11 ändrade filer enligt PR-metadata. GitHub rapporterar mergeable=true. Review submissions: 0; inline review threads: 0. PR-titeln anger faktakontrollerad version 24 december 2026. Äldre versionsbundet godkännande gäller inte aktuell head.
- PR #73, masterplan: Open / Draft / inte mergad; aktuell head `5b93205449578cc61c9023d7a08964fdcbc9f799`. GitHub rapporterar mergeable=false. Review submissions: 0; inline review threads: 0. Ingen konfliktlösning/rebase har utförts.
- PR #38, Synkronicitetsprotokollet: Open / Draft / inte mergad; head `2bfba56e9cad9e14d80654c6af5c16d15922fa45`; mergeable=true. Fortsatt parkerad.
- Ingen PR har konverterats till Ready for review. Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller LIVE-publicering.

### Render – ny kontroll
- Frontend `folktribunalen`, service `srv-dblpumgm7kps73bv55e0`: not_suspended, auto-deploy från `main`, URL `https://folktribunalen.onrender.com`.
- Backend `folktribunalen-editorial`, service `srv-dblq2r0n74is73cchqh0`: not_suspended, auto-deploy från `main`, URL `https://folktribunalen-editorial.onrender.com`.
- Postgres `folktribunalen-editorial-db`, ID `dpg-dcjj65l6e07s73d630eg-a`: available/not_suspended, PostgreSQL 18, Frankfurt, Free, IP-allowlist tom; expires 19 januari 2027 01:44:54 UTC.
- Ny read-only SQL-förfrågan `SELECT 1 AS connectivity_test` nekades uttryckligen: externa anslutningar blockeras eftersom allowlisten är tom. Render anger `216.24.60.108/32`, `216.24.60.109/32`, `216.24.60.110/32`. Ingen allowliständring eller databasändring har gjorts.
- Direkt curl 24 december 08:49 EET mot startsida, AI-artikelroute och backend `/api/health`: DNS-fel, curl exit 6, HTTP 000 för samtliga. Ingen publik LIVE-kontroll kan göras.

### Ny offentlig research – 24 december
- Palantirs pressrum listar nya decembermeddelanden: 15 december utökat Zeta Global-samarbete; 10 december partnerskap med Quicknode och Thinking Machines Lab samt AIPCon 12. Q3 2026 (2 november) är fortfarande senaste identifierade kvartalsrapport. Källa: https://www.palantir.com/newsroom/press-releases
- Palantir/NVIDIA presenterade 12 mars 2026 en sovereign AI OS reference architecture; Palantir/Nebius offentliggjorde 8 september 2026 ett sovereign AI-stack-partnerskap. Detta är företagsmeddelanden om erbjudanden/partnerskap, inte oberoende bevis på kunders faktiska driftsättning eller suveränitet i praktiken. Källor: https://investors.palantir.com/news-details/2026/Palantir-and-NVIDIA-Team-to-Deliver-Sovereign-AI-Operating-System-Reference-Architecture ; https://investors.palantir.com/news-details/2026/Palantir-and-Nebius-Partner-to-Deliver-a-Complete-Sovereign-A
- Reuters 17 december analyserar hur oljeexporten i regionen delvis återställts via skyddade konvojer och ship-to-ship-transfer, samtidigt som Hormuzflödet fortsatt är sårbart. Separat daglig tracker 24 december anger endast 3 AIS-registrerade transiter 20 december och varnar för underräkning; iranska myndigheters varierande tankfartygspåståenden är inte oberoende bekräftade. Skilj AIS-transiter, exportvolymer, incidenter och partsuppgifter. Källor: https://www.reuters.com/commentary/reuters-open-interest/has-oil-industry-cracked-hormuz-chokepoint-2026-12-17/ ; https://straits.live/briefs/2026-12-24
- Financial Times 23 december återger IEA-chefens bedömning att Hormuzstörningarna kan få långvariga följder för energisäkerhet och investeringar; notera att artikeln är en intervju/analys och inte en ny IEA-prognostabell. Källa: https://www.ft.com/content/26a14a5e-391c-460f-9630-49f12b07bd8d
- Palantir Europa: en rapport från 23 december hävdar växande europeiskt motstånd och möjliga ersättningsbeslut i vissa länder, men underlaget i den identifierade sammanställningen bygger delvis på anonyma källor. Behandla som uppslag, inte fastslagna policybeslut; sök nationella upphandlings- och myndighetsprimärkällor innan publicering. Källa: https://theinference.org/article/germany-netherlands-and-france-move-off-palantir-s-military-software-its-foreign-book-376-million-a-quarter
- Ingen ny Gripen-insats över Polen daterad 24 december har identifierats i denna sökning; den tidigare bekräftade insatsen 20 november ska fortsatt dateras korrekt.
- För dagens riktade sökning framkom inga tillräckligt primärkällebelagda nya uppgifter som ändrar artikel 2:s centrala EuroHPC-/Svenska kraftnätsfakta. Fortsätt skilja utlysning/anbud, tilldelning, planerad effekt, nätreservation och faktisk drift.

### Redaktionell ordning och status
- PR #71 är fortsatt enda aktiva huvudartikel. PR #38 är parkerad tills PR #71 fått separat godkännande av exakt aktuell commit, publicerats via ansluten adminväg och kontrollerats LIVE med faktisk HTTP-status, korrekt rubrik, ingress och fulltext.
- Huvudspår 1–9 och samtliga separata projekt/serier kvarstår i portföljen enligt masterplanen. Denna körning startar ingen andra huvudartikel.
- Storsjö kapell i Härjedalen hålls strikt åtskilt från Storsjön vid Östersund/Frösön. ODJURET UR DJUPET behåller symbolisk parallell utan påstående om historisk påverkan.
- Återkommande hyllning kvarstår: Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; 1837–1873). Levski-underlaget ska bygga på National Museum Vasil Levski och Bulgariens nationalbibliotek; inga obekräftade citat.

**Slutstatus:** Publiceringskedjan är blockerad vid DNS-resolution (HTTP 000/exit 6) och extern databasanslutning (tom IP-allowlist). Alla PR:er förblir Draft. Ingen ändring av Render-nätverk eller databas har gjorts.


### Tillägg efter källjämförelse – Hormuz, 24 december 2026
- UKMTO Warning 257-26 anger en rapport från tankerns befälhavare om träff av okänd projektil i Hormuz den 20 december kl. 23:15 UTC; branden släcktes, inga personskador eller miljöpåverkan rapporterades. Primärkälla: https://www.ukmto.org/-/media/ukmto/products/20261220-ukmto_warning_257_26.pdf
- JMIC Update 124 är daterad 20 december med informationsstopp 13:00 UTC. Dess uppgift om inga bekräftade incidenter under föregående 72 timmar motsäger därför inte UKMTO 257-26, som avser en senare händelse samma dag. JMIC anger samtidigt tolv fartyg träffade i sundet sedan 1 december. Primärkälla: https://www.ukmto.org/-/media/ukmto/products/jmic_advisory_update_124_final_20-dec-2026.pdf
- Reuters 20 december rapporterar två separata fartygsincidenter baserade på UKMTO-notiser. Skriv inte att JMIC:s tidigare 72-timmarsfönster omfattar händelser efter dess informationsstopp. Källa: https://www.reuters.com/world/middle-east/bulk-carrier-struck-by-projectile-strait-hormuz-ukmto-says-2026-12-20/
- Iranska uppgifter om minträffar förblir obekräftade i UKMTO/JMIC:s offentliga material. Håll statliga partsuppgifter åtskilda från bekräftade UKMTO-incidenter.


## Publik route-kontroll – 25 december 2026, 03:07 EET

En livehämtning via Firecrawl med maxAge=0 gav följande faktiska HTTP-resultat:

- Frontend startsida https://folktribunalen.onrender.com/ — HTTP 200. Sidhuvudet visar huvudrubriken “Vem bygger Europas AI-infrastruktur – och vem betalar elräkningen?” och ingressen om datacenter, elnät, offentliga garantier och finansieringsrisker.
- Hash-route https://folktribunalen.onrender.com/#/artikel/europas-ai-infrastruktur — HTTP 200, men fel innehållsidentitet: sidans H1 är “Meta lämnade fel WhatsApp Business-data till Ofcom”, medan artikelkroppens ingress och avsnitt handlar om Europas AI-infrastruktur. Detta bekräftar den tidigare dokumenterade kort-/slug-mismatchen i den publika frontendversionen. Artikeln kan inte betraktas som korrekt LIVE-publicerad under sin egen route.
- Backend https://folktribunalen-editorial.onrender.com/api/health — HTTP 503 Service Unavailable; Render-sidan svarar “Application loading”. Backendens API health är inte frisk.

**Konsekvens:** En faktisk route har nu svarat HTTP 200, men innehållet är felmappat. Rubrik och brödtext tillhör olika artiklar. Fulltextens AI-innehåll finns i route-responsen, men route-H1 är Meta/Ofcom. Backend health är 503. Därmed är publiceringskedjan inte fungerande och artikel 2 är inte korrekt LIVE-verifierad. Ingen frontendändring, backendändring, databasändring eller deployment görs före separat chefredaktörsgodkännande av exakt artikelcommit och därefter via den anslutna adminvägen.

**GitHub:** PR #71:s artikelcommit efter dagens uppdatering är e228dbb79123c4d7e47960ef66e63024f780454d; PR Open / Draft, inte mergad, compare mot main diverged 103 ahead / 3 behind, merge base 04e00e97b35bb984d783bab652011a3d7441a0cd. PR #73 är Open / Draft, inte mergad, mergeable=false. Ingen gren har synkats eller rebased.

**Nästa tekniska åtgärd efter versionsbundet godkännande:** rätta route-/artikelidentiteten via den anslutna admin- och publiceringsvägen, återställ backendens hälsa och testa sedan samma publika route igen med HTTP-status, H1, ingress och fulltext. Huvudspår 3 förblir parkerat.


---

## Daily Desk – 25 december 2026, 08:49 EET – faktisk GitHub- och källkontroll

### Huvudartikel 2 – Europas AI-infrastruktur

- PR #71 hämtad direkt från GitHub API: Open, Draft=true, merged=false, mergeable=true; aktuell head `e228dbb79123c4d7e47960ef66e63024f780454d`; branch `editorial/europe-ai-infrastructure-review-2026-11-17`; 103 commits och 11 ändrade filer.
- PR-tidslinjens review-endpoints gav 0 review submissions och 0 inline review comments. Ingen separat chefredaktörsapproval för denna exakta head har identifierats. Äldre godkännande täcker inte aktuell version.
- Artikelutkastet hämtades från samma branch och innehåller redan en daterad lägesnot 25 december om Reuters rapportering 22 december av osäkerhet kring Italiens möjliga AI-gigafactory-kandidatur. Noten skiljer anonyma källuppgifter från officiellt beslut och från faktiskt inlämnat anbud. Ingen ytterligare saktextändring görs i denna körning.
- EuroHPC:s officiella upphandlingssida kontrollerades på nytt: status Open; Lot 2 sista anbudsdag 30 december 2026 kl. 17.00 (Europe/Luxembourg); Lot 1 sista anbudsdag 4 februari 2027 kl. 17.00. Ingen tilldelning visas. Källa: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
- Reuters, 22 december 2026: https://www.reuters.com/world/europe/italys-bid-eu-backed-ai-gigafactory-risk-state-backed-firms-balk-sources-say-2026-12-22/ . TIM:s och Poste Italianes tvekan återges som Reuters-uppgifter från anonyma källor, inte som officiellt tillbakadragande.
- PR #71 lämnas Open/Draft. Ingen review-statusändring, merge, cherry-pick, rebase, deploy, databasändring, frontendändring eller publicering.

### Masterplan PR #73

- Direkt GitHub API-kontroll: Open, Draft=true, merged=false, mergeable=false; aktuell head före denna notering `01cdf5a65a20ad0aefa259ea9fa876cbdc4a1d51`; branch `editorial/masterplan-status-2026-11-18-draft-gate`; 210 commits och 39 ändrade filer.
- PR #73 är divergerad från main enligt GitHubs mergeability-fält. Ingen rebase, synkronisering eller konfliktlösning utförs; PR-grenen bevaras som dokumentationsgren.
- Masterplanens huvudfil hämtades från PR #73-grenen och lästes före uppdatering. Denna not läggs till på samma Draft-gren.

### Publicerings- och teknikstatus

- Den senaste dokumenterade Render-kontrollen i masterplanen är 23 december: frontend och backend not_suspended; Postgres `folktribunalen-editorial-db` available, PostgreSQL 18, Frankfurt, Free, utgång 19 januari 2027, `ipAllowList=[]`. Ingen ny Render- eller direkt HTTP-kontroll genomförs i denna körning; tidigare DNS-fel/HTTP 000 kvarstår som senaste dokumenterade route-resultat, inte som ny kontroll idag.
- Ingen databasanslutning, allowliständring, miljövariabeländring eller SQL-åtgärd görs. Extern SQL-åtkomst förblir blockerad tills kontoägaren separat beslutar om nätverksåtkomst.
- Ingen merge, deploy, frontendändring eller LIVE-publicering. Inget påstående om LIVE-verifiering.

### Portföljordning och spärr

Huvudspår 2 är fortsatt enda aktiva huvudartikel. Huvudspår 3 – Synkronicitetsprotokollet – förblir parkerat. Huvudspår 1–9 och separata serier behåller tidigare dokumenterad ordning; denna körning startar ingen parallell huvudartikel. Storsjö kapell i Härjedalen hålls åtskilt från Storsjön vid Östersund/Frösön. ODJURET UR DJUPET behandlar symbolisk parallell, inte belagd historisk påverkan.

Återkommande hyllningar till Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski kvarstår. Levski-underlag ska hämtas från National Museum Vasil Levski och Bulgariens nationalbibliotek; inga citat utan originalkontroll.

**Nästa arbetssteg:** följ TIM:s styrelsebehandling 29 december och EuroHPC:s Lot 2-frist 30 december. Därefter uppdateras artikel 2 endast med primär- eller tydligt attribuerade källor. Behåll PR #71 Draft tills exakt aktuell commit godkänts. PR #73:s divergens hanteras separat utan rebase före godkännande. Huvudspår 3 startar först efter artikel 2:s versionsbundna godkännande, publicering via ansluten adminväg och faktisk LIVE-kontroll av HTTP-status, rubrik, ingress och fulltext.


## Nyhetsbevakning – kontroll 25 december 2026, 08:55 EET

### Hormuz och Oman

- IMO:s sida över bekräftade regionala incidenter anger per 23 december 2026 totalt 180 bekräftade incidenter och 30 bekräftade dödsfall bland sjöfolk. Detta är Mellanösternregionens sammanställning, inte enbart Hormuzsundet. IMO:s lista inkluderar bland annat tre fartygsskador 22 december (AL SHAMAL, CHARLOTTE MAERSK och GASLOG GREECE), två separata skador 20 december och en incident 21 december. Källa: https://www.imo.org/en/mediacentre/hottopics/pages/middle-east-highlighted-incidents.aspx
- UKMTO-269, 24 december: rapport om incident ombord på tanker 19 NM nordost om Khasab under utgående passage; besättningen säker, ingen miljöpåverkan rapporterad i notisen. Källa/återgivning: https://hormuz.stevenstills.com/ (UKMTO-notis återgiven där).
- UKMTO-268, 24 december: myndigheter rapporterade att tanker för ankar cirka 22 NM norr om Sohar träffats av okänd projektil; flera personskador rapporterades. Indiska myndighetsuppgifter publicerade 25 december anger tre skadade indiska besättningsmedlemmar och två saknade. Den uppgiften är separat från UKMTO:s korta incidentnotis och ska attribueras till indiska myndigheter/medier. Källa: https://timesofindia.indiatimes.com/india/oil-tanker-hit-by-projectile-off-oman-coast-2-indian-seafarers-missing-mea-condemns-attack/articleshow/137016832.cms
- UKMTO-267, 24 december: senare uppdatering anger att tankern inte träffades; påverkan gällde en bogserbåt kopplad till fartyget. Korrigera rubriker eller sammanställningar som felaktigt räknar tankern som träffad. Källa: https://hormuz.stevenstills.com/
- Händelserna 24 december ska hållas som tre separata UKMTO-notiser, inte summeras till tre bekräftade träffar på tankfartyg. Ansvarig aktör är inte fastställd i de nämnda notiserna.

### USA:s kongress

- Office of the Clerk visar att 119:e kongressen fortfarande är den sittande kongressen. Representanthuset ajournerade 24 december och nästa session är planerad till 28 december 2026 kl. 10.30. House at a Glance 24 december: Republikaner 218, Demokrater 213, en oberoende ledamot och tre vakanta platser. Källa: https://clerk.house.gov/
- Den nya 120:e kongressen väntas tillträda 3 januari 2027. C-SPAN:s sammanställning 22 december anger demokratisk majoritet 260–175 i representanthuset och 56–44 i senaten. Dessa siffror avser den tillträdande kongressen, inte den ännu sittande 119:e. Källa: https://www.c-span.org/ (120th Congress briefing, 22 december 2026).

### Palantir

SEC-arkiverade Q3 2026-resultat 2 november är fortfarande den senaste identifierade kvartalsrapporten. Bolaget rapporterade 96 procent intäktstillväxt år över år och höjde helårsprognosen för 2026. Detta är bolagets Q3-rapport och guidance, inte ett Q4-utfall eller en decemberrapport. Källa: https://www.sec.gov/Archives/edgar/data/1321655/000132165526000045/a2026q3ex991pressrelease.htm

### Svenska Gripen över Polen

Regeringens pressmeddelande 6 oktober säger att Sverige avser att från december bidra med en luftförsvarsenhet till skyddet av NATO:s logistikhubb i Polen och beskriver Gripen som tidigare svensk insats för samma uppgift. Denna källa styrker avsikten och den övergripande uppgiften, men inte en specifik flygning eller sortie den 25 december. Källa: https://www.government.se/press-releases/2026/10/swedish-air-defence-unit-to-nato-operations-in-poland/


## Daily Desk – 27 december 2026, 08:46 EET

- Ny fullständig dagnotering: [editorial/desk-logs/2026-12-27-daily-desk.md](editorial/desk-logs/2026-12-27-daily-desk.md). Filen har skapats och lästs tillbaka från GitHub.
- PR #71 har fått en redaktionell kommentar med nya faktakontrollpunkter för Finland (Muhos/Kajaani), Frankrike (Alixan), Norge (Tonstad), Danmark (B 39), Sverige (Torsboda/Almåsen) och EuroHPC Lot 2.
- EuroHPC:s officiella sida är fortsatt Open; Lot 2 stänger 30 december 2026 kl. 17.00 Europe/Luxembourg. Lot 1 stänger 4 februari 2027 kl. 17.00. Ingen tilldelning visas.
- UKMTO Weekly VRA Overview 25 december anger 176 AIS-/rapportbaserade transiter under föregående sju dagar och trafik cirka 80 procent under nivåerna före konflikten. UKMTO understryker att detta är miniminivåer, inte full trafikvolym.
- Palantirs senaste identifierade kvartalsrapport är fortsatt Q3 2026 (SEC 2 november); inget Q4-resultat identifierat.
- Huvudartikel 2 är fortsatt enda aktiva artikel. PR #71 ska hållas Draft tills exakt aktuell commit godkänts. PR #73 är dokumentationsgren. Ingen merge, rebase, cherry-pick, deploy, databasändring, frontendändring eller LIVE-publicering.
- Storsjö kapell i Härjedalen hålls åtskilt från Storsjön vid Östersund/Frösön. ODJURET UR DJUPET behåller symbolisk parallell utan påstående om historisk påverkan.
- Återkommande hyllning kvarstår till Gutenberg, Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski; Levski-uppgifter ska styrkas med National Museum Vasil Levski och Bulgariens nationalbibliotek.


## Arbetskontroll – 28 december 2026, 03:05 EET

### Aktiv huvudartikel och GitHub

**Huvudspår 2 – Europas AI-infrastruktur** är fortsatt enda aktiva huvudartikel.

- PR #71: Open / Draft, inte mergad; aktuell head `ac14bdbff08849cd02c69cfeb5e74da4ddb38e07`; 108 commits, 12 ändrade filer; GitHub anger `mergeable=false`.
- Dagens artikeländring: daterad sektion om Finland (LVV:s uppmaning om avbrott i specificerade förberedelsearbeten under pågående YVA), Norge (Tonstads kommunala planbeslut ogiltigförklarat), Danmark (B 39 förstabehandlat/hänvisat till utskott) och Frankrike (Alixans bygglov interimistiskt suspenderat). Full text har lästs tillbaka från PR-grenen.
- PR #71 saknar separat chefredaktörsgodkännande för exakt aktuell head. PR ska förbli Draft. Ingen rebase, merge, cherry-pick, deploy, databasändring, frontendändring eller publicering.
- PR #73: Open / Draft, inte mergad; head före denna masterplanuppdatering `134e29950b7a9d31d8edb5c93c80b356569fa159`; 223 commits, 41 ändrade filer; `mergeable=false`. Dagens masterplanuppdatering görs enbart i denna Draft-gren.
- Main-filens senast lästa arbetskontroll är daterad 23 december 2026; denna notering i PR #73 ersätter inte main och är inte publicerad.

### EuroHPC – kontroll 28 december

- Officiell utlysning EUROHPC-2026-CEI-AIGF-01 är fortsatt markerad **Open**.
- Senaste daterade upphandlingsmeddelande på EuroHPC-sidan är 21 december och gäller frågor om Phase 2 och villkoren/tillgången till offentlig finansiering.
- Lot 2:s anbudsfrist är 30 december 2026 kl. 17.00 Europe/Luxembourg; Lot 1:s frist är 4 februari 2027 kl. 17.00 Europe/Luxembourg.
- EuroHPC:s offentliga utlysningssida visar inget tilldelningsbeslut. Eftersom anbud hanteras konfidentiellt kan Open-status inte användas som bevis för vilka konsortier som lämnat in anbud.
- Primärkälla: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
- Tender Specifications v3, avsnitt 12: https://ec.europa.eu/info/funding-tenders/opportunities/portal/screen/opportunities/tender-details/docs/bc712395-692d-41ab-aa25-8e254ae86eb2-CN/CfT%20AIGF%20-%20Tender%20Specifications%20v3_V2.pdf

### Nya europeiska tillståndsfall – källklassificering

- **Finland:** LVV:s uppmaning 6 oktober till Tuike Finland gäller specificerade miljömässigt betydande förberedelsearbeten i Muhos och Kajaani-Otanmäki medan MKB-processerna pågår. Myndighetens svar 24 november bekräftar att processerna fortfarande är under behandling. Kajaani kommun säger att planprocessens naturinventeringar inte ersätter projektets MKB. Detta är inte ett generellt stopp för planering eller slutligt avslag. Källor: https://www.sttinfo.fi/tiedote/72390663/lupa-ja-valvontavirasto-kehottaa-tuike-finland-oyta-keskeyttamaan-muhoksen-ja-kajaanin-datakeskushankkeiden-valmistelutoimet?lang=fi&publisherId=69821631 ; https://www.sttinfo.fi/files/69821631/72532971/565348/fi ; https://kajaani.fi/tiedotteet/kajaanin-kaupunki-selventaa-googlen-datakeskushankkeen-etenemista-kajaanissa/
- **Norge:** Statsförvaltaren ogiltigförklarade kommunens planbeslut för Tonstad 10 november; DCD:s rapportering 7 december anger brist i aktuell miljöbedömning och att berguvsobservationen inte var den angivna orsaken. Källa: https://www.datacenterdynamics.com/en/news/norwegian-state-administrator-voids-environmental-permit-for-greenscales-24bn-tonstad-data-center/
- **Danmark:** Folketingets B 39 är fortsatt `1. beh./Henvist til udvalg`. Förslaget har inte blivit ett nationellt moratorium. Källa: https://www.ft.dk/samling/20261/beslutningsforslag/b39/index.htm
- **Frankrike:** Tribunal administratif de Grenoble suspenderade 10 juli 2026 verkställigheten av bygglovet för Sesterce i Alixan i avvaktan på miljöbedömning. Det är ett interimistiskt beslut om detta bygglov, inte ett generellt franskt förbud. Källa: https://grenoble.tribunal-administratif.fr/decisions-de-justice/dernieres-decisions/suspension-du-projet-de-datacenter-a-alixan

### Render – direkt kontrollerad 28 december

- Frontend `folktribunalen`, service `srv-dblpumgm7kps73bv55e0`: `not_suspended`, auto-deploy från `main`. Senaste Live deployment `dep-dbt4qddg1s2s738p7bmg`, commit `a43f1579058824a36ccad6245d4616551505431e`, 16 november 2026; meddelande “Set Meta Ofcom as current lead story”. AI-infrastrukturdeployment `0df0bf37902287b6bab130d727ec1b862a7bb262` är deaktiverad.
- Backend `folktribunalen-editorial`, service `srv-dblq2r0n74is73cchqh0`: `not_suspended`, auto-deploy från `main`. Senaste Live deployment `dep-dblq3nafngtc73c0l87g`, commit `6a835783553565f239864a9da7160d9f79f692b2`, 4 november 2026.
- Postgres `folktribunalen-editorial-db`, ID `dpg-dcjj65l6e07s73d630eg-a`: `available`, `not_suspended`, Free, Frankfurt, PostgreSQL 18, utgångsdatum 19 januari 2027. `ipAllowList=[]`; ingen extern SQL-anslutning eller schema-/databasändring har genomförts.
- Ingen deployment har startats i denna arbetsrunda.

### Publik route – test 28 december

- `https://folktribunalen.onrender.com/`: curl DNS-fel, exit 6, HTTP 000.
- `https://folktribunalen.onrender.com/#/artikel/europas-ai-infrastruktur`: samma DNS-fel, exit 6, HTTP 000.
- `https://folktribunalen-editorial.onrender.com/api/health`: samma DNS-fel, exit 6, HTTP 000.
- Webbläsaröppning av alla tre adresser misslyckades också. Ingen aktuell HTTP-status eller sidtext kan fastställas.
- Senaste tidigare lyckade HTTP-kontroll är 25 december: startsida och AI-route HTTP 200, men route-H1 var felaktigt Meta/Ofcom medan ingress och artikelkropp var AI-infrastruktur; backend health HTTP 503. Den observationen är historisk och kunde inte upprepas 28 december.

### Redaktionell kö och spärr

- PR #71 är fortsatt enda aktiva huvudartikel.
- PR #38 Synkronicitetsprotokollet är parkerad.
- Huvudspår 4–9 och serierna ODJURET UR DJUPET, Skaga kapell, Religion, Folket och Tradition fortsätter som research/evidensnoteringar, inte parallella huvudartiklar.
- Återkommande hyllningar i varje utgåva: Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski. Levski-underlaget ska länka National Museum Vasil Levski – Documentary Heritage och Bulgariens nationalbiblioteks digitala anteckningsbok; arkivfakta skiljs från hyllning/tolkning och citat kontrolleras mot original.
- Nästa arbetskontroll: följ EuroHPC:s Funding & Tenders Portal före och efter Lot 2-fristen 30 december; kontrollera TIM:s offentliga styrelsebesked efter det rapporterade mötet 29 december; fortsätt faktakontroll och redigering utan att ändra PR-status.
- Inget artikelbundet godkännande av aktuell PR #71-head finns dokumenterat. Ingen merge, cherry-pick, deploy, DB-/frontendändring eller publicering. Nästa huvudartikel får inte startas före separat godkännande, ansluten adminpublicering och korrekt faktisk LIVE-kontroll av artikel 2.


---

# Daily Desk – 28 december 2026, 08:47 EET

## Aktiv huvudartikel 2 – Europas AI-infrastruktur

- PR #71 direktkontrollerad via GitHub: Open / Draft, merged=false. Head efter dagens evidensnot: `356a4119c55623eabbdf9a4545ee503d3974fa32`; 109 commits; 13 ändrade filer; mergeable=false.
- Ny evidensnot `editorial/evidence-notes/2026-12-28-eurohpc-ai-factories-vs-gigafactories.md` skapad och återläst. Commit `356a4119c55623eabbdf9a4545ee503d3974fa32`; blob `0bad74d5696cb485d177fdcffd2d18d170197d9c`.
- EU-kommissionens AI Factories-sida (uppdaterad 25 november) anger 19 AI Factories och 13 Antennas. Dessa hör till AI Factory-programmet och ska inte blandas ihop med den separata 2026-upphandlingen om upp till sju AI Gigafactories.
- EuroHPC:s officiella utlysning är fortsatt Open. Lot 2: 30 december 2026 kl. 17.00 Europe/Luxembourg. Lot 1: 4 februari 2027 kl. 17.00. Ingen tilldelning visas. Anbud hanteras konfidentiellt; Open-status visar inte vilka konsortier som lämnat in anbud.
- Primärkällor: https://digital-strategy.ec.europa.eu/en/policies/ai-factories ; https://www.eurohpc-ju.europa.eu/ai-factories_en ; https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en ; Tender Specifications v3 https://ec.europa.eu/info/funding-tenders/opportunities/portal/screen/opportunities/tender-details/docs/bc712395-692d-41ab-aa25-8e254ae86eb2-CN/CfT%20AIGF%20-%20Tender%20Specifications%20v3_V2.pdf .
- Oberoende kontext: Reuters 31 augusti 2026 om LUMI-AI/Bull: https://www.reuters.com/world/europe/europe-expands-ai-computing-network-with-390-million-order-frances-bull-2026-08-31/ ; Agence Europe 27 november om Lot 2-fristens förlängning: https://agenceurope.eu/en/bulletin/article/13991/24/ai-gigafactories-eurohpc-postpones-tender-submission-deadline-to-30-december .
- Artikelns fulltext på PR-grenen hämtades och omfattar artikeltyp, rubrik, ingress, komplett huvudtext, källor, faktakontroll, öppna frågor och bildförslag. Dagens evidensnot kompletterar källunderlaget; den innebär inte chefredaktörsgodkännande.
- Ingen separat chefredaktörsapproval för aktuell head. PR #71 ska förbli Draft.

## Masterplan PR #73

- Direktkontrollerad: Open / Draft, merged=false, head före dagens logg `1ee6efde0a9c238b685e3fffcdcedd59091c37f6`; 224 commits; 41 ändrade filer; mergeable=false.
- Dagens logg läggs till på befintlig Draft-gren. Ingen rebase, synkronisering eller konfliktlösning.

## Render och publik route

- Render frontend `folktribunalen` och backend `folktribunalen-editorial` hämtades via anslutet Render-konto; båda `not_suspended`, auto-deploy från `main`.
- Direkt curl 28 december: startsida, AI-route och backend `/api/health` gav DNS exit 6 / HTTP 000. Ingen aktuell HTTP-status eller sidtext kan verifieras.
- Senaste tidigare lyckade HTTP-kontroll 25 december: startsida 200; AI-route 200 men fel H1 (Meta/Ofcom) över AI-ingress/brödtext; backend health 503.
- Postgres senaste dokumenterade status: available, tom `ipAllowList`; ingen SQL-anslutning eller DB-ändring i denna körning.

## Redaktionell ordning

- Huvudspår 2 är fortsatt enda aktiva huvudartikel. Huvudspår 3 – Synkronicitetsprotokollet – förblir parkerat.
- Övriga huvudspår 1–9 och separata serier behåller ordningen i masterplanen. Inga parallella huvudartiklar startas.
- Storsjö kapell i Härjedalen hålls åtskilt från Storsjön vid Östersund/Frösön. ODJURET UR DJUPET behandlar en symbolisk parallell, inte belagd historisk påverkan.
- Återkommande hyllning kvarstår till Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski. Levski-underlag ska grundas på National Museum Vasil Levski och Bulgariens nationalbibliotek; inga obekräftade citat.

## Spärr och nästa kontrollpunkt

- PR #71 och #73 förblir Draft. Ingen merge, rebase, cherry-pick, deploy, databasändring, frontendändring eller LIVE-publicering.
- Följ TIM:s rapporterade styrelsebehandling 29 december och EuroHPC Lot 2-fristen 30 december. Kontrollera efter fristen endast offentliga officiella besked; bidderidentiteter och innehåll är konfidentiella enligt upphandlingsvillkoren.
- Efter separat uttryckligt godkännande av exakt aktuell artikelcommit: endast ansluten adminväg, följt av faktisk HTTP-status och kontroll av korrekt rubrik, ingress och fulltext. Först därefter får nästa huvudartikel starta.


## Arbetskontroll – 30 december 2026, 08:29 EET

- PR #71 kontrollerad via GitHub: Open / Draft, merged=false, mergeable=true, head före dagens ändringar `6da068bed16b83a2181e3c6127b944c63d36e643`, 114 commits och 15 ändrade filer. Dagens artikeluppdatering och evidensnot har lagts till på samma Draft-branch. Ingen separat chefredaktörsapproval för aktuell head.
- PR #73: Open / Draft, merged=false, mergeable=false, head före dagens logg `69fb8c657eb4c65cb77f0e5cd9464ede077e2251`, 232 commits och 43 ändrade filer. Ingen rebase eller konfliktlösning.
- EuroHPC:s officiella sida visar Lot 2 sista anbudsdag 30 december 2026 kl. 17.00 Europe/Luxembourg och Lot 1 den 4 februari 2027 kl. 17.00. Sidan är fortfarande markerad Open vid morgonkontrollen; inget tilldelningsbeslut visas. Open-status bekräftar inte vilka konsortier som lämnat in anbud.
- Finlands statsråd 16 december: villkorat åtagande upp till €80m för köp av beräkningskapacitet från ännu ej utvalt projekt, endast Phase 1, med krav att fabriken placeras i Finland. Regeringen säger att åtagandet inte garanterar etablering; avtal väntas preliminärt tidigast våren 2027. Primärkälla https://valtioneuvosto.fi/en/-/10623/investments-in-european-ai-gigafactories-move-forward?languageId=en_US.
- Sveriges separata åtagande upp till €50m över fem år enligt riksdagens beslut 21 oktober och regeringens besked 22 oktober. Beloppen ska inte behandlas som identiska bidrag; jämför villkor, fas och mekanism.
- Reuters 28 december om TIM:s inställda styrelsemöte bygger på två anonyma källor; det är inte ett formellt italienskt tillbakadragande.
- Render-listan innehåller frontend och backend som aktiva/ej suspenderade, auto-deploy från main. Postgres som tidigare benämndes `folktribunalen-editorial-db` saknas i aktuell listning av fyra tjänster. Databasstatus/resurs-ID/billing är därmed inte fastställda i denna kontroll; ingen DB-ändring.
- Ingen direkt HTTP-kontroll genomförd i denna körning. Senaste dokumenterade test 28 december gav DNS exit 6 / HTTP 000 för startsida, AI-route och backend health; historiskt resultat, inte dagens test.
- Huvudartikel 2 fortsatt enda aktiva artikel; PR #38 Synkronicitetsprotokollet parkerad. Separata projekt och hyllningskrav kvarstår.
- Ingen merge, rebase, cherry-pick, deploy, databasändring, frontendändring eller LIVE-publicering. PR #71 och #73 förblir Draft.


## Rättelse – Render Postgres-inventering 30 december 2026

Den första Daily Desk-versionen drog felaktigt slutsatsen att Postgres-resursen saknades eftersom den inte förekom i `list_services`. Separat och korrekt Render-anrop `list_postgres_instances` bekräftar att databasen fortfarande finns:
- Namn: `folktribunalen-editorial-db`
- ID: `dpg-dcjj65l6e07s73d630eg-a`
- Status: `available`, `not_suspended`
- PostgreSQL 18, Frankfurt, Free
- Utgång: 19 januari 2027
- IP-allowlist: tom

Databaser returneras av separat Postgres-listningsverktyg, inte av den vanliga tjänstelistan. Den tidigare formuleringen om att resursen saknades/inte kunde fastställas är återkallad. Ingen anslutning, SQL-fråga eller konfigurationsändring har gjorts.


## Aktuell arbetskontroll – 31 december 2026, 03:07 EET

### Aktiv huvudartikel

Huvudspår 2 – Europas AI-infrastruktur är fortsatt enda aktiva huvudartikel. PR #71 är Open / Draft, inte mergad. Aktuell PR-head vid kontroll: `2ed1390749a882b9774367392b75e2ba3e5c1113`; 117 commits, 15 ändrade filer, mergeable=true. Dagens nya artikelcommit på dess branch är `4a373102e6c298b4c00fe49f94dd165e2ffa5900`; PR-metadata ska hämtas på nytt efter commit innan någon senare versionsreferens används. PR #71 har noll registrerade review submissions. Äldre godkännande täcker inte dagens version.

### Nytt faktaläge – EuroHPC

- Officiell EuroHPC-sida kontrollerad 31 december 03:07 EET: statusfältet visar fortfarande Open; publicerade frister är Lot 2 30 december 2026 kl. 17.00 Europe/Luxembourg och Lot 1 4 februari 2027 kl. 17.00. Lot 2-fristen har passerat vid kontrollen. Sidan visar inget tilldelningsbeslut.
- Reuters 30 december rapporterar att Domyn lämnat Italiens kandidatur och att fem anbud inkommit från fyra länder: Tyskland, Italien, Spanien och Portugal. Detta är sekundär rapportering; formell primär bekräftelse och fullständig konsortielista saknas.
- El País 30 december rapporterar Spaniens kandidatur med Móra la Nova som huvudsaklig plats och uppgifter om konsortium/finansiering. Primär myndighetsdokumentation återstår.
- Reuters 28 december om att TIM:s inställda styrelsemöte gjorde italienskt anbud mindre sannolikt är historisk prognos, supersederad av Reuters 30 december om Domyns inlämning. Behåll datum- och källskillnaden tydlig.
- Dagens artikelcommit: `4a373102e6c298b4c00fe49f94dd165e2ffa5900`. Dagens tillägg skiljer officiella frister från Reuters/El País-uppgifter och markerar kvarvarande primärkälleluckor.

### PR #73 och masterplan

PR #73 är Open / Draft, inte mergad. Branch: `editorial/masterplan-status-2026-11-18-draft-gate`. Head före dagens dokumentationsuppdatering: `93e3f533da3e5e2b11de9d79de5eb8dd66a97a22`. Dagens uppdatering ska läsas tillbaka och PR-metadata hämtas på nytt. Main har inte ändrats.

### Publik route och Render

Denna körning har inte genomfört ny direkt HTTP/curl- eller Render-API-kontroll. Senaste dokumenterade route-kontroll i masterplanens historik är DNS-fel/HTTP 000; den tidigare HTTP 200-observationen hade fel H1 över AI-ingress/brödtext. Ingen ny LIVE-status påstås. Senaste dokumenterade Render-status i aktuell arbetskontroll är frontend Live 16 november på commit `a43f1579058824a36ccad6245d4616551505431e`, backend Live 4 november på `6a835783553565f239864a9da7160d9f79f692b2`, Postgres available med tom IP-allowlist och utgångsdatum 19 januari 2027. Dessa är historiska senast dokumenterade värden, inte nykontrollerade i denna körning.

### Spärr och nästa steg

PR #71 och #73 ska förbli Draft. Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering har genomförts. Inget separat chefredaktörsgodkännande av dagens artikelcommit finns. Nästa huvudartikel får inte startas före separat godkännande av exakt artikelversion, publicering via ansluten adminväg och faktisk LIVE-kontroll av HTTP-status, korrekt rubrik, ingress och fulltext. Levski-hyllningen och återkommande hyllningar till Gutenberg, Linné, Voltaire, Sankta Paraskevi och Sankt Charbel kvarstår som krav för varje utgåva.

---

## Arbetskontroll – 31 december 2026, 08:07 EET

### Aktiv huvudartikel och GitHub

- Huvudspår 2 – Europas AI-infrastruktur är fortsatt enda aktiva huvudartikel.
- PR #71 hämtad från GitHub före dagens ändring: Open / Draft, merged=false, mergeable=true, head `4a373102e6c298b4c00fe49f94dd165e2ffa5900`, 118 commits, 15 ändrade filer. Dagens artikelkomplettering är sparad i samma Draft-branch.
- Dagens artikeltextcommit: `767496862cccd04864ae79a52ef78c16dc4e9a79`.
- PR #73 före dagens ändring: Open / Draft, merged=false, mergeable=false, head `42cdff433b80731a56c82d00adc46a4a8f08d36f`, 237 commits, 44 ändrade filer. Ingen rebase eller konfliktlösning.
- Den aktuella artikelversionen saknar separat chefredaktörsgodkännande.

### EuroHPC – Lot 2-fristen har passerat

- Officiell utlysning EUROHPC-2026-CEI-AIGF-01 kontrollerad 31 december; sidan visar fortfarande Open. Lot 2-fristen 30 december kl. 17.00 Europe/Luxembourg har passerat. Lot 1-fristen är 4 februari 2027 kl. 17.00.
- Open-status efter Lot 2-fristen ska inte tolkas som förlängning; inget nytt officiellt förlängningsbesked identifierades. Ingen tilldelning visas.
- Reuters 30 december rapporterar fem anbud från industrikonsortier i Tyskland, Italien, Spanien och Portugal, med Domyn som italiensk anbudsgivare. Detta är sekundär rapportering med ett uttalande från EU-kommissionens talesperson; fullständig primär konsortielista och formell mottagningsbekräftelse per bud återstår.
- El País/EFE 30 december rapporterar Spaniens formella kandidatur med Móra la Nova som huvudsaklig plats och möjlig senare utvidgning till Madrid. Konsortieandelar och 719 miljoner euro offentligt åtagande ska fortsatt märkas som sekundäruppgifter tills spanska primärhandlingar har kontrollerats.
- Reuters 28 december om TIM:s inställda styrelsemöte är historisk prognos, supersederad av Reuters 30 december om Domyns inlämning.

### Hormuz och sjöfarten

- IMO:s bekräftade incidentregister, uppdaterat 29 december, anger 191 regionala incidenter och 33 dödsfall bland sjöfolk. Omfattningen är Persiska viken, Hormuzsundet och Omanbukten; inte enbart Hormuz.
- Reuters 30 december rapporterar en vehicle carrier träffad av okänd projektil i Omanbukten nära Fujairah med brand ombord och en separat tankerincident vid infarten till Hormuz 29 december. Lägg inte till dessa i IMO:s total innan IMO-validering.

### USA:s kongress, Palantir och Gripen

- Senatens officiella kalender anger pro forma-session 31 december och att 120:e kongressen sammanträder 3 januari 2027 kl. 12.00. C-SPAN:s 22 december-översikt anger kommande majoriteter 260–175 i representanthuset och 56–44 i senaten. Skilj dessa från 119:e kongressens officiella valdagssiffror.
- Palantirs Q3 2026 är senaste identifierade kvartalsrapport; Q4-guidance är prognos, inte redovisat resultat.
- Försvarsmakten bekräftar Gripen-insatsen över Polen natten till 20 november 2026 och separat Patriot-insats i Rzeszów från december. Ingen ny Gripen-insats 31 december har identifierats.

### Portfölj och spärr

Huvudspår 1–9 kvarstår enligt senaste status: 1 Palantir tidigare huvudartikel dokumenterad/uppföljning; 2 Europas AI-infrastruktur aktiv PR #71; 3 Synkronicitetsprotokollet PR #38 parkerad; 4 Sofia PR #77/#90 research; 5 strategiska råvaror PR #83/#65/#91 research; 6 NVIDIA PR #14/#23/#47, beviskedja om faktisk aktiepant återstår; 7 Libanons kristna historia PR #82/#22/#39 research; 8 kyrkorna som överlevde imperierna, sammanhängande artikel återstår; 9 Fennoskandien, researchfragment. Separata projekt: ODJURET UR DJUPET; Storsjö kapell/Cladonia; Skaga kapell (åtta delar); Böckernas väg till Athos; Från skrift till storebror. Storsjö kapell i Härjedalen hålls åtskilt från Storsjön vid Östersund/Frösön. Odjursparallellen är symbolisk, inte belagd historisk påverkan.

PR #71 och PR #73 ska förbli Draft. Ingen Ready for review, merge, cherry-pick till main, deploy, databasändring, frontendändring eller LIVE-publicering före separat uttryckligt chefredaktörsgodkännande av exakt aktuell artikelcommit. Efter godkännande endast ansluten adminväg och faktisk kontroll av HTTP-status, rubrik, ingress och fulltext. Nästa huvudartikel får inte starta före korrekt LIVE-verifiering av artikel 2.

## Arbetskontroll – 1 januari 2027, 02:44 EET

### Aktiv huvudartikel och GitHub
- Huvudspår 2 – Europas AI-infrastruktur är fortsatt enda aktiva huvudartikel.
- PR #71 hämtad direkt från GitHub före denna uppdatering: Open / Draft, merged=false, mergeable=true, head 767496862cccd04864ae79a52ef78c16dc4e9a79, titel: Europas AI-infrastruktur – faktakontrollerad version 28 december 2026 (Draft), uppdaterad 31 december 2026 06:08:22 UTC. Inga review submissions eller inline review threads har registrerats. Inget separat chefredaktörsgodkännande för aktuell head har identifierats.
- Artikeltexten har fått ett daterat faktakontrollstillägg 1 januari om EuroHPC:s statusetikett Open efter passerad Lot 2-frist. Artikeluppdateringens commit: f02c785813104f039822d6b7ade12b6fc5951706; blob: 227733fd7b417ed87e62c260eb69c33aac9bb303. PR #71 ska förbli Draft.
- PR #73 före denna dokumentationsuppdatering: Open / Draft, merged=false, mergeable=false, head 23f1817299659422e03d9a5980357c20f1bec756. Denna uppdatering skrivs endast till PR #73:s Draft-branch. main ändras inte.

### EuroHPC – kontroll 1 januari
- EuroHPC:s officiella utlysningssida kontrollerades 1 januari 2027. Den visar fortfarande statusfältet Open.
- Lot 2:s publicerade anbudsfrist var 30 december 2026 kl. 17.00 Europe/Luxembourg och har passerat. Ingen ny officiell förlängning identifierades i den aktuella utlysningstexten.
- Lot 1:s publicerade anbudsfrist är 4 februari 2027 kl. 17.00 Europe/Luxembourg.
- Ingen tilldelning visas på den officiella sidan. Open-status efter Lot 2-fristen ska inte tolkas som bevis för förlängd anbudstid eller fortsatt mottagning av Lot 2-anbud.
- Reuters 30 december om fem anbud och Domyns italienska kandidatur är sekundär rapportering. Fullständig officiell konsortielista och formell mottagningsbekräftelse per anbud är inte identifierade.
- Primärkälla: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
- Oberoende rapportering: https://www.reuters.com/legal/litigation/domyn-leads-italys-bid-host-eu-ai-gigafactory-2026-12-30/

### Render – direkt kontrollerat 1 januari
- Workspace: My Workspace (tea-dbjt81flk1mc73a82rg0).
- Frontend folktribunalen, service srv-dblpumgm7kps73bv55e0: static site, branch main, auto-deploy yes, not_suspended, URL https://folktribunalen.onrender.com. Senaste Live deployment dep-dbt4qddg1s2s738p7bmg, commit a43f1579058824a36ccad6245d4616551505431e, 16 november 2026. Events-listan gav tom lista.
- Backend folktribunalen-editorial, service srv-dblq2r0n74is73cchqh0: web service, branch main, auto-deploy yes, not_suspended, URL https://folktribunalen-editorial.onrender.com. Senaste Live deployment dep-dblq3nafngtc73c0l87g, commit 6a835783553565f239864a9da7160d9f79f692b2, 4 november 2026. Events-listan gav tom lista.
- Postgres folktribunalen-editorial-db, ID dpg-dcjj65l6e07s73d630eg-a: available, not_suspended, Free, Frankfurt, PostgreSQL 18, tom ipAllowList=[], utgång 19 januari 2027 01:44:54 UTC. Ingen anslutning, SQL-fråga, schemaändring, migrering eller miljövariabeländring.

### Publik route – direkta tester 1 januari
Curl mot startsidan, AI-artikelns hash-route och backend /api/health gav samtliga DNS-fel: Could not resolve host, curl exit 6 och HTTP 000. Ingen sidtext eller HTTP-status erhölls. Därmed kan rubrik, ingress och fulltext inte LIVE-kontrolleras. Render-tjänsternas not_suspended-status bevisar inte fungerande publika routes.

### Spärr och beslut
- PR #71 och #73 ska förbli Draft. Ingen Ready for review, merge, cherry-pick till main, deploy, databasändring, frontendändring eller publicering.
- Inget separat chefredaktörsgodkännande av aktuell artikelcommit finns.
- Huvudspår 2 är fortsatt enda aktiva huvudartikel; huvudspår 3 och övriga spår startas inte som parallella huvudartiklar.
- Efter separat godkännande av exakt artikelcommit får endast den godkända versionen gå via ansluten adminväg. Därefter krävs HTTP-status samt kontroll av rätt rubrik, ingress och fulltext före nästa huvudartikel.
- Återkommande hyllningar till Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski kvarstår. Levski-underlaget ska fortsatt bygga på National Museum Vasil Levski – Documentary Heritage och Bulgariens nationalbiblioteks material om Levski's Notebook; inga citat utan kontroll mot originaltext.


## Källprecisering – EuroHPC-bud 1 januari 2027

Reuters fulltext 30 december har kontrollerats på nytt: EU-kommissionens talesperson Thomas Regnier uppgav till Reuters att fem anbud inkommit från industrikonsortier i Tyskland, Italien, Spanien och Portugal. Separat uppger en anonym person med insyn att Domyn lämnat Italiens anbud. Reuters 28 december om TIM:s inställda styrelsemöte byggde på två källor och var en prognos om ett sannolikt uteblivet italienskt anbud; den prognosen är supersederad av Reuters 30 december. Detta bekräftar inte att TIM ingår i Domyns konsortium. Källor: https://www.reuters.com/legal/litigation/domyn-leads-italys-bid-host-eu-ai-gigafactory-2026-12-30/ och Reuters syndikering https://live.euronext.com/en/financial-news/domyn-leads-italys-bid-host-eu-ai-gigafactory .


## Arbetskontroll – 1 januari 2027, anbudsstängning Lot 2

- Aktiv huvudartikel är fortsatt Huvudspår 2 – Europas AI-infrastruktur, PR #71, Open / Draft.
- Artikeltexten kompletterades med daterad faktakontroll om Lot 2 efter sista anbudsdag 30 december 2026: fem anbud från Tyskland, Italien, Spanien och Portugal enligt EU-kommissionens talesperson återgiven av Reuters; Portugals inlämning är separat bekräftad av portugisiska regeringens pressmeddelande.
- Redaktionell distinktion: Lot 2 avser upp till tre stora konsortier; fem anbud innebär inte fem vinnare eller driftsatta anläggningar. Lot 1 är fortsatt separat med frist 4 februari 2027.
- Artikelcommit: e28364aae49d4754b03c00dd4bfbb4bfe82e1021. Evidensnotcommit: d32d071563ffb7551907ddd079bc81ca3b17f281.
- Fulltext och evidensnot har lästs tillbaka från GitHub-branchen. Inga reviews eller inline review threads har registrerats för PR #71 vid senaste kontrollen.
- PR #71 ska förbli Draft tills separat chefredaktörsgodkännande av exakt aktuell head. Ingen merge, deploy, adminpublicering, frontend-/backendändring eller LIVE-claim.
- Nästa faktakontroll: Lot 2:s officiella utvärderings-/tilldelningsmeddelanden och Lot 1:s process; kontrollera samtidigt den publika route-/backendkedjan före publicering.


## Aktuell arbetskontroll – 1 januari 2027, 08:41 EET

### Artikel 2 – GitHub-merge, inte LIVE
- PR #71 är **Closed / Merged**, inte längre Draft. GitHub visar merge commit `53461a463508a8ca4998f0a726287c66c9fff2f4` och PR-head `d32d071563ffb7551907ddd079bc81ca3b17f281`.
- GitHub PR-diskussionen innehåller versionsbundet redaktionellt godkännande av exakt head `d32d071563ffb7551907ddd079bc81ca3b17f281` (kommentar 8270680820, 1 januari 2027 02:01:31 UTC). Därför registreras denna merge som godkänd för den versionen. Detta var ett redaktionellt beslut i konversationen, inte en GitHub code review; review-listan är tom.
- Mergad artikel i main: `editorial/drafts/2026-11-13-europe-ai-infrastructure.md`; blob SHA enligt masterplanens mergekontroll `8838cca7bd52f17be4e99d8087559e5444611505`.
- Merge till GitHub är inte detsamma som LIVE-publicering. Ingen publik LIVE-verifiering har skett.

### Render och publiceringskedja – direkt kontrollerat 1 januari
- Frontend `folktribunalen`, service `srv-dblpumgm7kps73bv55e0`: static site, branch main, auto-deploy yes, not_suspended. Senaste Live deployment som Render returnerar: commit `a43f1579058824a36ccad6245d4616551505431e`, 16 november 2026. AI-infrastrukturdeploymenten `0df0bf37902287b6bab130d727ec1b862a7bb262` är deaktiverad.
- Backend `folktribunalen-editorial`, service `srv-dblq2r0n74is73cchqh0`: web service, branch main, auto-deploy yes, not_suspended. Senaste Live deployment: commit `6a835783553565f239864a9da7160d9f79f692b2`, 4 november 2026.
- Backendens miljövariabelinventering visar endast `NODE_ENV` och `SESSION_SECRET`; `DATABASE_URL` saknas. Ingen variabel har ändrats.
- Postgres `folktribunalen-editorial-db`, ID `dpg-dcjj65l6e07s73d630eg-a`: available, not_suspended, Free, PostgreSQL 18, Frankfurt, tom `ipAllowList=[]`, expiresAt `2027-01-19T01:44:54Z`. Ingen SQL-anslutning eller databasändring har gjorts.
- Direkta curl-tester 1 januari mot startsida, AI-artikelns hash-route och backend `/api/health` misslyckades alla med DNS `Could not resolve host`, exit 6 / HTTP 000. Ingen HTTP-status kunde erhållas.
- Tidigare källkodskontroll dokumenterar att publik frontend har hårdkodade artikelkort och artikeltexter i `src/app.js`; backendens `/api/articles` är autentiserad och inte publik. Enbart databasanslutning löser därför inte publiceringskedjan.

### EuroHPC – Lot 2 efter fristen
- Officiell EuroHPC-utlysning visar fortsatt statusfältet Open, men Lot 2:s anbudsfrist 30 december 2026 kl. 17.00 CET har passerat. Ingen officiell förlängning eller tilldelning har identifierats. Lot 1:s frist är 4 februari 2027 kl. 17.00 CET.
- Reuters 30 december återger EU-kommissionens talesperson: fem anbud från industrikonsortier i Tyskland, Italien, Spanien och Portugal. Reuters uppger separat, med anonym källa, att Domyn lämnade Italiens anbud. Detta bekräftar inte att TIM ingick i Domyns konsortium.
- Portugals regering bekräftade officiellt 30 december att Portugal lämnat en egen kandidatur; den går nu till europeisk utvärdering. Portugal och Spanien ska därför inte beskrivas som en gemensam slutlig kandidatur.
- Källor: EuroHPC `https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en`; Reuters `https://www.reuters.com/legal/litigation/domyn-leads-italys-bid-host-eu-ai-gigafactory-2026-12-30/`; Portugals regering `https://portugal.gov.pt/gc25/comunicacao/comunicados/portugal-submete-candidatura-a-gigafabrica-de-inteligencia-artificial`.

### Övrig bevakning
- IMO:s senast hittade bekräftade register anger 191 regionala incidenter och 33 dödsfall bland sjöfolk per 29 december; omfattningen är Mellanösternområdet, inte endast Hormuz. JMIC/UKMTO:s advisory 126 (27 december) anger 16 officiellt bekräftade fartygsträffar i sundet fram till rapportperioden och att iranska påståenden om minträffar inte var bekräftade av officiella/nationella myndigheter. Reuters 31 december återger iranska statliga mediers påstående om sju tankfartyg som träffat minor; Reuters kunde inte verifiera uppgiften. Håll detta som obekräftat parts-/statsmedieanspråk.
- Palantirs senaste identifierade redovisade kvartalsrapport är Q3 2026; Q4-guidance är prognos, inte redovisat resultat.
- 120:e kongressen tillträder 3 januari 2027 kl. 12.00 enligt senatens officiella kalender. C-SPAN:s sammanställning anger tillträdande majoriteter 260–175 i representanthuset och 56–44 i senaten.

### Redaktionell portfölj
1. Palantir och offentlig makt – tidigare huvudartikel dokumenterad; uppföljning återstår.
2. Europas AI-datacenter – artikel 2 mergad i GitHub med versionsbundet godkännande, men inte LIVE-verifierad; teknisk publiceringsspärr aktiv.
3. Synkronicitetsprotokollet – PR #38 parkerad.
4. Sofia – staden under staden – PR #77/#90, research.
5. Europas strategiska råvaror – PR #83/#65/#91, research.
6. NVIDIA och aktier som lånesäkerhet – PR #14/#23/#47; faktisk aktiepant är inte belagd, skilj från GPU-finansiering.
7. Libanons kristna historia – PR #82/#22/#39, research.
8. Kyrkorna som överlevde imperierna – Wiesbaden, Warszawa och Prag; komplett sammanhängande artikel återstår.
9. Fennoskandien – researchfragment; huvudartikel återstår.

Separata projekt: ODJURET UR DJUPET; Storsjö kapell/Cladonia; Skaga kapell (åtta delar); Böckernas väg till Athos; Från skrift till storebror. Storsjö kapell i Härjedalen hålls åtskilt från Storsjön vid Östersund/Frösön. Odjursparallellen är symbolisk, inte belagd historisk påverkan.

### Spärr och nästa steg
- PR #71 är historiskt korrekt registrerad som godkänd och mergad för exakt head `d32d071563ffb7551907ddd079bc81ca3b17f281`. Den får inte behandlas som LIVE.
- PR #73 förblir Open / Draft; denna statusuppdatering skrivs endast till dess dokumentationsgren.
- Ingen manuell deploy, databasändring, frontendändring eller alternativ publiceringsväg har utförts.
- För att återställa ordinarie publiceringskedja krävs: DNS-resolution; aktuell frontenddeployment från godkänd main-merge; backendkonfiguration med avsedd `DATABASE_URL` och säker DB-åtkomst; säker koppling mellan godkänd artikelversion och publik läsvy; därefter faktisk HTTP-kontroll av korrekt rubrik, ingress och fulltext.
- PR #38 och nästa huvudartikel förblir parkerade tills artikel 2 faktiskt är korrekt LIVE-verifierad.


## Källuppföljning – 1 januari 2027, 08:41 EET

- **Hormuz:** IMO:s senaste bekräftade register visar 191 regionala incidenter och 33 dödsfall per 29 december. JMIC/UKMTO Advisory 126 (27 december) redovisar 16 officiellt bekräftade fartygsträffar i själva sundet under den period rapporten täcker. Reuters 31 december återger iranska statliga mediers påstående om sju tankfartyg som träffat minor; Reuters kunde inte verifiera uppgiften. JMIC/UKMTO anger att påståenden om minträffar inte var bekräftade av officiella eller nationella myndigheter i rapportperioden. Håll påståendet om sju tankfartyg som obekräftat; blanda inte regional IMO-total med sundets incidentantal. Källor: https://www.imo.org/en/mediacentre/hottopics/pages/middle-east-highlighted-incidents.aspx ; https://www.ukmto.org/-/media/ukmto/products/jmic_advisory_update_126_27-dec.pdf ; https://www.reuters.com/world/middle-east/iran-says-seven-tankers-caught-fire-after-hitting-naval-mines-hormuz-2026-12-31/.
- **Portugal/Spanien:** Portugals regering bekräftade 30 december en portugisisk ansökan. Portugisisk press/Lusa rapporterar att den tidigare gemensamma iberiska ansökan inte blev av och att Spanien lämnade en separat ansökan. Reuters rapporterar fem anbud totalt från fyra länder. Håll regeringens portugisiska besked som primärkälla och uppgiften om Spaniens separata ansökan som sekundär tills spansk primärkälla har hämtats. Källor: https://portugal.gov.pt/gc25/comunicacao/comunicados/portugal-submete-candidatura-a-gigafabrica-de-inteligencia-artificial ; https://www.reuters.com/legal/litigation/domyn-leads-italys-bid-host-eu-ai-gigafactory-2026-12-30/ ; https://www.rtp.pt/noticias/economia/portugal-apresentou-uma-candidatura-individual-a-gigafabrica-de-ia_n1788603/.
- **USA:s kongress:** Senatens officiella kalender bekräftar att 120:e kongressen sammanträder 3 januari 2027 kl. 12.00; 119:e kongressen ajourneras sine die efter pro forma-sessionen kl. 11.45. Källor: https://www.dailypress.senate.gov/ ; tillträdande majoritetsöversikt: https://www.youtube.com/watch?v=gj9ma01bqX0.
- **Gripen över Polen:** Defence24 publicerade 31 december en intervju/återblick med Polens flygvapenchef Ireneusz Nowak om svensk Gripen-medverkan och beskriver den som en genomförd del av NATO:s luftförsvarsupplägg. Detta är sekundär rapportering; svensk regerings primärkälla 6 oktober bekräftar avsikten att från december bidra med luftförsvar, men inte alla operativa detaljer. Källor: https://defence24.pl/sily-zbrojne/gripeny-ze-szwecji-nad-polska-gen-nowak-ujawnil-co-zaproponowali-sojusznicy ; https://www.government.se/press-releases/2026/10/swedish-air-defence-unit-to-nato-operations-in-poland/.
- **Palantir:** Q3 2026 är fortfarande senaste identifierade redovisade kvartalsrapport; Q4 2026-guidance är prognos. Ingen Q4-resultatrapport identifierad i dagens sökning. Källa: https://investors.palantir.com/news-details/2026/Palantir-Reports-Q3-2026-U-S--Comm-Revenue-Growth.


---

## Aktuell arbetskontroll – 2 januari 2027, 08:24 EET

### Artikel 2 – aktiv kompletterings-PR
- PR #71 är Closed / Merged. Exakt head d32d071563ffb7551907ddd079bc81ca3b17f281 har versionsbundet chefredaktörsgodkännande i kommentar 8270680820; merge commit 53461a463508a8ca4998f0a726287c66c9fff2f4. GitHub-merge är inte LIVE-publicering.
- PR #92 är Open / Draft, inte mergad, head ad5056515981fe03d9fa2918a1aa3981d4133619, mergeable=true före dagens skrivning. PR #92 innehåller en komplettering av artikel 2 och ska förbli Draft tills separat chefredaktörsgodkännande av exakt aktuell head.
- Dagens artikelkomplettering och evidensnot ska läsas tillbaka och PR #92-metadata kontrolleras igen. Inget godkännande föreligger för dagens uppdaterade version.

### EuroHPC – 2 januari
- Lot 2:s frist passerade 30 december 2026 kl. 17.00 Luxemburg-tid. Reuters återger kommissionstalesperson Thomas Regniers uppgift om fem mottagna anbud: Tyskland två, Italien ett, Spanien ett, Portugal ett. Detta är inte en offentlig fullständig konsortielista eller tilldelning.
- EuroHPC:s officiella meddelande 21 december säger att alla tidigare utkast och inskickade anbud måste återskapas och skickas in via nya länkar efter tekniska problem. Giltig nyinlämning för varje enskilt anbud är inte offentligt bekräftad.
- HelloTender/TED-återgivning anger offentlig öppning 7 januari 2027 kl. 15.00. Detta är sekundär processuppgift; primärbekräftelse från Funding & Tenders/TED ska sökas före definitiv formulering.
- Lot 1: anbudsfrist 4 februari 2027 kl. 17.00; frågor senast 27 januari enligt EuroHPC Tender Specifications v3.
- Finland har villkorat åtagande upp till EUR 80m för köp av beräkningskapacitet, endast för vald fabrik i Finland och endast Phase 1. Sverige har separat åtagande upp till EUR 50m över fem år för compute access och en svensk nod kopplad till Finland. Dessa åtaganden är inte bevis på tilldelning eller färdig fabrik.

### Hormuz – nya officiella notiser
- IMO:s bekräftade regionala register uppdaterat 1 januari anger 192 incidenter och 33 dödsfall bland sjöfolk. Omfattningen är Persiska viken, Hormuzsundet och Omanbukten, inte enbart Hormuz.
- UKMTO Warning 002-27 (1 januari) rapporterar en tanker träffad av okänd projektil under passage genom Hormuz 31 december; besättningsstatus och skadebedömning var obekräftade i notisen.
- UKMTO Advisory 003-27 (2 januari) anger betydande militär aktivitet i sundet och risk för elektronisk störning, inklusive AIS. Det är en advisory, inte bekräftelse på fartygsattack 2 januari eller formell stängning.
- UKMTO Weekly VRA Overview med period till 1 januari anger 236 rapporterade händelser och 212 rapporter om fartygsskador YTD. Dessa mått får inte blandas ihop med IMO:s validerade regionala total.

### Övrig bevakning
- USA:s 120:e kongress sammanträder 3 januari kl. 12.00 enligt senatens officiella kalender. C-SPAN anger tillträdande majoriteter 260–175 i representanthuset och 56–44 i senaten; verifiera faktiska insvurningar och val av talman/majoritetsledare efter sammanträdet.
- Palantirs senaste identifierade redovisade resultat är Q3 2026: USD 2,313bn omsättning och +96% YoY. Q4 guidance är inte ett redovisat resultat.
- NVIDIA:s senaste identifierade officiella resultatreferens gäller Q3 FY2027, publicerad i november. Ingen ny Q4-resultatrapport identifierades i dagens sökning.
- Huvudspår 6 ska fortsätta skilja faktisk dokumenterad aktiepant från GPU-finansiering, leasing, kundförskott och andra låneformer.

### GitHub och Render
- PR #73 är Open / Draft, head före denna uppdatering 29e24e33d661fa4d085525554fd421b5930f9031, mergeable=false. Ingen rebase eller synk mot main.
- PR #92 är enda aktuella artikeländrings-PR för huvudartikel 2; den förblir Draft.
- Render frontend och backend är not_suspended, auto-deploy från main. Senaste frontend Live är 16 november 2026, commit a43f1579058824a36ccad6245d4616551505431e; backend Live är 4 november 2026, commit 6a835783553565f239864a9da7160d9f79f692b2.
- Postgres folktribunalen-editorial-db är available/not_suspended, PostgreSQL 18, Frankfurt, Free, ipAllowList=[], expiresAt 2027-01-19T01:44:54Z. Ingen SQL-anslutning eller skrivning.
- Direktöppning av frontend, AI-route och backend health via webbkällan misslyckades 2 januari; ingen aktuell HTTP-status. Senast dokumenterad direktkontroll i masterplanen 1 januari visade HTTP 200 på startsida/hash-route men fel H1/ingress (Meta/Ofcom över AI-text) och backend /api/health database:false. DATABASE_URL saknas i backendens miljövariabler.
- Källkoden på main har hårdkodade publika artikelkort/-texter i src/app.js; /api/articles är autentiserad. Enbart DB-anslutning räcker inte. Säker integration mellan godkänd artikelversion och publik läsvy återstår.
- Ingen deployment, miljövariabeländring, DB-/allowliständring, frontendändring eller publicering.

### Redaktionell portfölj
1. Palantir och offentlig makt – tidigare artikel dokumenterad; uppföljning återstår.
2. Europas AI-datacenter – artikel 2 mergad i GitHub med versionsbundet godkännande; PR #92 är Draft-komplettering; inte LIVE-verifierad.
3. Synkronicitetsprotokollet – PR #38 parkerad.
4. Sofia – staden under staden – PR #77/#90, research.
5. Europas strategiska råvaror – PR #83/#65/#91, research.
6. NVIDIA och aktier som lånesäkerhet – PR #14/#23/#47; faktisk aktiepant ej belagd.
7. Libanons kristna historia – PR #82/#22/#39, research.
8. Kyrkorna som överlevde imperierna – Wiesbaden, Warszawa och Prag; komplett sammanhängande artikel återstår.
9. Fennoskandien – researchfragment; komplett huvudartikel återstår.

Separata projekt: ODJURET UR DJUPET; Storsjö kapell/Cladonia; Skaga kapell (åtta delar); Böckernas väg till Athos; Från skrift till storebror. Storsjö kapell i Härjedalen hålls åtskilt från Storsjön vid Östersund/Frösön. Odjursparallellen är symbolisk, inte belagd historisk påverkan.

Återkommande hyllning i varje utgåva: Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (1837–1873). Levskis underlag ska bygga på National Museum Vasil Levski – Documentary Heritage och Bulgariens nationalbiblioteks Levski's Notebook; inga citat utan kontroll mot originaltext.

### Nästa arbetsordning
1. Kontrollera 7 januari kl. 15.00-uppgiften mot primärposten i TED/Funding & Tenders och följ öppnings-/utvärderingsmeddelanden.
2. Håll PR #92 Draft och invänta separat godkännande av exakt uppdaterad head.
3. Fortsätt teknisk felsökning av DNS, felmappad H1/ingress, saknad DATABASE_URL och publiceringsintegration; inga produktionsändringar före godkännande och säker plan.
4. Nästa huvudartikel får inte starta förrän artikel 2 faktiskt är korrekt LIVE-verifierad.
