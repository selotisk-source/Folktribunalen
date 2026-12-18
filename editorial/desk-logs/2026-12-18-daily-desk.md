# FOLKTRIBUNALEN Daily Desk – 18 december 2026

## Aktiv huvudartikel
Vem bygger Europas AI-infrastruktur – och vem betalar elräkningen? PR #71 remains Open / Draft. Current head after today's article and evidence updates: fd6cdf9e33addbdb1934f99c68aaa94f72dfac23. Only the older commit 3fd648ab3ff197eb7099ff8b9149fdd70a79fa93 has a documented version-specific editorial “Go”; today's head is not approved.

## Public-source updates
- EuroHPC call remains Open. Lot 2 tender deadline: 30 December 2026, 17:00 Europe/Luxembourg. Lot 2 clarification deadline passed 9 December. Lot 1 tender deadline: 4 February 2027, 17:00 Europe/Luxembourg. No award/winner shown on the official call page.
- EU data-centre minimum-performance consultation closed 14 December 2026. A legislative proposal is planned for Q2 2027; no adopted minimum standard or verified response count/result has been established.
- Lombardy: Consiglio regionale's official site lists Legge Regionale 14 dicembre 2026, n. 34. A legal secondary source reports BURL Supplement publication on 16 December and entry into force on 17 December. PDL 219 article 9 provides the regional legislative text on renewable procurement, water/cooling and grid connection, but the final promulgated text has not yet been compared line by line with the PDL version. Do not treat every PDL clause as conclusively verified final wording.
- Sources: EuroHPC official call; DG Energy consultation; Consiglio regionale della Lombardia; Legislazione Tecnica; regional PDL 219 article 9.

## GitHub
- Article PR #71: Open / Draft, not merged; head fd6cdf9e33addbdb1934f99c68aaa94f72dfac23; 93 commits, 9 files, mergeable=true. No exact-head approval.
- Article text commit: 74d0907e5f9d3a177c1cfe24d288d75419a5b325.
- Evidence note: editorial/evidence-notes/2026-12-18-eurohpc-eu-datacenter-lombardy-law34.md, commit fd6cdf9e33addbdb1934f99c68aaa94f72dfac23.
- Masterplan updated only in existing PR #73 Draft branch; main unchanged. Final GitHub refresh: PR #73 remains Open / Draft and mergeable=false; the exact head/commit count is read from live PR metadata because this log itself is also committed to that branch. Conflict reason not determined.

## Render and routes
- Frontend and editorial backend are not suspended and auto-deploy from main. Latest Live frontend remains 16 November commit a43f1579058824a36ccad6245d4616551505431e; backend remains 4 November commit 6a835783553565f239864a9da7160d9f79f692b2.
- Postgres remains suspended for billing; empty IP allowlist. No DB access/write.
- Direct curl tests on homepage, article route and backend /api/health all failed DNS resolution, curl exit 6 / HTTP 000. No LIVE content check.

## Queue and controls
- PR #38 Synchronicity Protocol remains parked.
- No parallel main article started.
- Recurring tributes remain required: Gutenberg, Linnaeus, Voltaire, Saint Paraskevi, Saint Charbel and Vasil Levski, with the two specified Bulgarian archival sources.
- No merge, cherry-pick, deploy, DB change, frontend change or publication.


---

## Daily Desk – 18 december 2026, 08:11 EET

### Portföljspår som avancerade
**Varna/Svarta havet** har avancerats i befintlig PR #89, efter Frölunda 17 december och enligt den tidigare rotationsanvisningen. Ny evidensnot:
`editorial/evidence-notes/2026-12-18-varna-naim-exhibition-museum-reopening.md`
Commit: `3a0a147db3a45b253ea17bbe761629777315c338`.

NAIM–BAS meddelade att den 23 affischer omfattande utställningen *Prehistoric Archaeology in Bulgaria: Perspectives of a New Millennium* öppnade 26 november 2026 i National Archaeological Museum i Sofia och visas till 14 mars 2027. Den omfattar förhistorisk forskning från äldre paleolitikum till äldre bronsålder, med tyngdpunkt på neolitikum/kopparstenålder; Varna-nekropolen och den nedsänkta bosättningen i Sozopol nämns uttryckligen. Detta är en forskningsöversikt, inte ett nytt fynd. Utställningsplatsen Sofia hålls åtskild från fyndplatsen Varna.
Källa: https://naim.bg/en/content/news/600/857/1615/

Varna Regional Museum of History meddelade 10 december att Archaeological Museum är stängt 15–18 december för planerat reparationsarbete och enligt meddelandet återöppnar följande dag med 10.00–17.00. Detta dokumenterar planerad återöppning 19 december, inte en egen kontroll av faktisk öppning.
Källa: https://www.museumvarna.com/15-18-dekemvri-nepaboten-za-arheologi/

### Hormuz – supplemental, inte rotationsstyrande
Två separata evidensnoter skapades i befintlig PR #84:
- UKMTO Warning 254-26, incident 17 december 09:11 UTC: befälhavaren på en tanker rapporterade träff av okänd projektil på styrbordssidan i Hormuz; ingen miljöpåverkan rapporterad. Fartygsidentitet, besättningsstatus och ansvarig aktör anges inte i varningstexten. Fil: `editorial/evidence-notes/2026-12-18-hormuz-ukmto-254-tanker-strike.md`, commit `e94c6b998e2bea736dd5ea5094ce09f850e807e0`. Källa: https://www.ukmto.org/-/media/ukmto/products/20261217-ukmto_warning_254_26.pdf
- Reuters 17 december återger Irans revolutionsgardes påstående om två tankfartyg som träffat minor öster om sundet under ship-to-ship-överföring. Reuters kunde inte verifiera uppgifterna oberoende; CENTCOM:s motstående uppgift hålls separat. Fil: `editorial/evidence-notes/2026-12-18-hormuz-iran-two-tankers-mine-claim.md`, commit `f522b8bc87fe7d6ec5becc6c88feb766dbdb20de`. Källa: https://www.reuters.com/world/iran-says-two-tankers-hit-mines-during-oil-transfers-part-new-hormuz-management-2026-12-17/
- Händelserna har inte slagits samman. Ingen ny huvudartikel och ingen ändring av rotationsordningen.

### Huvudartikelkö
- Aktiv huvudartikel: PR #71, Europas AI-infrastruktur, Open/Draft, head `fd6cdf9e33addbdb1934f99c68aaa94f72dfac23`. Endast äldre commit `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93` har versionsbundet ”Go”; aktuell head saknar sådant godkännande.
- Nästa huvudartikel: PR #38, Synkronicitetsprotokollet, fortsatt parkerad tills PR #71 har separat godkännande av exakt aktuell version, ansluten adminpublicering och LIVE-kontroll.
- Övriga etablerade spår och serier ligger kvar enligt masterplanen: Palantir/offentlig makt; Sofia; strategiska råvaror; NVIDIA/aktiepant; Libanon; kyrkorna som överlevde imperierna; Fennoskandien; Skaga; Storsjö/Cladonia; Frölunda; Cypern; Varna/Svarta havet; ODJURET UR DJUPET; Böckernas väg till Athos; Från skrift till storebror; Religion, Folket och Tradition.

### PR- och teknikkontroll
- PR #89: Open/Draft, inte mergad; ny head `3a0a147db3a45b253ea17bbe761629777315c338`; GitHub anger mergeable=false efter dagens commit, konfliktorsak ej fastställd. Review submissions 0, review threads 0.
- PR #84: Open/Draft, inte mergad; ny head `f522b8bc87fe7d6ec5becc6c88feb766dbdb20de`; GitHub anger mergeable=false efter dagens commits. Ingen konfliktlösning eller rebase har gjorts. 
- PR #71: Open/Draft, inte mergad; aktuell head `fd6cdf9e33addbdb1934f99c68aaa94f72dfac23`; review submissions 0, review threads 0.
- PR #73: Open/Draft, inte mergad. Dagens masterplan och logg skrivs endast i denna befintliga Draft-gren.
- Railway-produktionen har tjänsterna browser-chromium, browser-use-runner, mindcloud-osiris, Cognee Memory och Osiris-mindcloud-ui. Ingen tjänst heter Hermes; separat/extern Hermes-drift är inte kontrollerad.
- Render My Workspace: frontend och redaktionell backend listas; Postgres folktribunalen-db är fortsatt suspended av billing, Free-plan, tom IP-allowlist. Ingen databasanslutning eller skrivning.
- Senaste direkta routekontroll som finns i masterplanen är 18 december: startsida, AI-route och backend health gav DNS-fel, curl exit 6 / HTTP 000. Ingen LIVE-kontroll.
- Inga merges, cherry-picks, deployer, databasändringar, frontendändringar eller publiceringar har utförts.

### Nästa rotation
Nästa sidospår efter Varna är **Skaga kapell**, fortsatt i befintligt PR #69 och dess ursprungliga åttadelade projektbrief. Huvudartikelordningen ändras inte.

### Återkommande hyllning
Bevara plats för Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; Vasil Ivanov Kunchev, 1837–1873). Levski-källor: https://vlevskimuseum-bg.org/en/documentary-heritage/ och https://www.nationallibrary.bg/levski/. Inga citat utan kontroll mot originaltext.
