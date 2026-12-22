# FOLKTRIBUNALEN – Daily Desk
## 20 december 2026, 08:38 EET

**Dokumentationsgren:** `editorial/masterplan-status-2026-11-18-draft-gate`  
**PR:** #73 – Open / Draft  
**Main:** oförändrad

## Dagens huvudbeslut
PR #71 – Europas AI-infrastruktur – förblir enda aktiva huvudartikel. Aktuell head är `98d8745890cd000430db212a88da405a14ed1c2e`. PR är Open/Draft, inte mergad, 97 commits, 11 filer, mergeable=true. Review submissions: 0; inline review threads: 0. Det tidigare versionsbundna ”Go” gäller endast `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93` och godkänner inte aktuell head.

PR #38 Synkronicitetsprotokollet är parkerad tills artikel 2 har separat godkännande av exakt aktuell commit, därefter publicering via ansluten adminväg och faktisk LIVE-kontroll av HTTP-status, rubrik, ingress och fulltext.

## Dagens nyhetskontroll

### Hormuz
- IMO:s senast tillgängliga officiella register anger 171 bekräftade incidenter och 27 dödsfall bland sjöfolk per 17 december 2026. Geografin är Hormuz och det bredare Mellanösternområdet; inte enbart sundet. https://www.imo.org/en/mediacentre/hottopics/pages/middle-east-highlighted-incidents.aspx
- UKMTO/JMIC Advisory Update 123 (17 december) redovisar separata incidenter 14–17 december. SS MERAK, OCEAN LOYALTY, LILAC och övriga tankers ska hållas som separata händelser och geografier. https://www.ukmto.org/-/media/ukmto/products/jmic_advisory_update_123_final_17-dec-2026.pdf
- Reuters 17 december återger IRGC:s påstående om två tankfartyg som träffat minor under ship-to-ship-överföring. Reuters kunde inte verifiera påståendet oberoende; CENTCOM uppgav att de primära farlederna var minröjda och säkra. Klassificera som omstritt parts-påstående. https://www.reuters.com/world/iran-says-two-tankers-hit-mines-during-oil-transfers-part-new-hormuz-management-2026-12-17/

### USA:s kongress
- AP: den 17 december åsidosatte senaten presidentens veto 98–1 och representanthuset 415–5 i Epstein-records-lagen. Detta var första veto-override under Trumps andra mandatperiod enligt AP. Rättsliga invändningar och implementering återstår; beskriv lagstiftningen och omröstningen, inte obestyrkta motiv. https://apnews.com/article/de06349c70ec020b657821abf48e9105
- Reuters beskriver bredare republikanska avståndstaganden samma dag, men veto-override bevisar inte att kongressen avvisar presidentens hela politiska program. https://www.reuters.com/legal/government/day-republican-defiance-exposes-limits-trumps-power-2026-12-17/
- AP 19 december återger Jeffries annonserade första-100-timmarsagenda för den tillträdande demokratiska majoriteten. Detta är ett partiprogram, inte antagen lag. https://apnews.com/article/d34e282bba04d5ba3f165959ab3c931a

### Europas AI-infrastruktur
- EuroHPC:s officiella utlysning är Open. Lot 2: 30 december 2026 kl. 17.00; Lot 1: 4 februari 2027 kl. 17.00 CET/Luxemburg. Ingen offentlig tilldelning/vinnare visas. https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
- EU:s datacenterkonsultation stängde 14 december; Q2 2027 är planerad period för ett förslag, inte gällande minimikrav.
- Lombardiets L.R. 34/2026 kräver officiell promulguerad BURL-fulltext och artikel 9-radkontroll innan juridiska slutsatser.
- ABB:s investering och energiprognos ska tillskrivas ABB/Reuters återgivning; komponenttillverkning är inte liktydigt med driftsatt datacenterkapacitet.

### Palantir
- Palantirs Agent SDK/Agent Manager blev enligt bolagets release notes allmänt tillgängliga 15 december; använd bolagets primärkälla för produktstatus.
- Foundry News 18 december uppger att FAA avser ingå ett sole-source Foundry-licensavtal och att State Department-option höjt en order till 2,29 miljoner USD. Sekundär källa; kontrollera FAA notice och USAspending/State Department primärposter innan publicering. https://foundrynews.org/fridays/2026-12-18

### Sverige och Polen
- Regeringskansliets 6 oktober-besked beskriver Gripen-bidraget till NATO Air Policing och Patriot-luftvärnsbidraget från december som skilda insatser. https://www.government.se/press-releases/2026/10/swedish-air-defence-unit-to-nato-operations-in-poland/
- Svensk Patriot-insats vid Rzeszów från 7 december får inte beskrivas som Gripen-insats.

## Render och publik åtkomst – direktkontrollerat
- Workspace: My Workspace.
- Frontend `folktribunalen`: `not_suspended`, static site, auto-deploy från `main`.
- Backend `folktribunalen-editorial`: `not_suspended`, web service, auto-deploy från `main`.
- Postgres som nu listas: `folktribunalen-editorial-db`, ID `dpg-dcjj65l6e07s73d630eg-a`, Frankfurt, PostgreSQL 18, Free, `available`, `not_suspended`, skapad 20 december 01:44:54 UTC, utgång 19 januari 01:44:54 UTC.
- Databasens relation till den tidigare saknade resursen är okänd. Schema, innehåll, migrering och dataåterställning är inte verifierade. `ipAllowList=[]`; ingen SQL-anslutning eller ändring har gjorts.
- Publik startsida och backend `/api/health` gick inte att öppna via webbkällkontrollen. Ingen HTTP-status kunde fastställas.
- Teknisk evidensnot från tidigare audit: `editorial/evidence-notes/2026-12-20-publishing-path-audit.md`; hårdkodade artikeldata, slug-/kortmismatch och avsaknad av commit-bunden publiceringskontroll kräver separat teknisk lösning och godkännande.

## PR-status
- PR #71: Open/Draft, head `98d8745890cd000430db212a88da405a14ed1c2e`.
- PR #73: Open/Draft. Dagens masterplancommit `2c366b54412d70b528804e296ca37173688fc324`.
- PR #84: Open/Draft, head `c7a2c1e39153bc9deefd9beb03c14fb08f5f663e`.
- PR #91: Open/Draft, head `bcb1d1fca30b3e43adfc656969d706cb7acaf962`.
- Öppna PR-listning returnerade 77 poster; samtliga hade `draft=true`, `merged=false` i den hämtade listningen.

## Huvudspår och separata projekt
1. Palantir/offentlig makt – tidigare publicerad enligt historisk dokumentation; Q3, FAA, State Department, NHS och agentplattform uppdateras som uppföljning.
2. Europas AI-datacenter – enda aktiva huvudartikel, PR #71.
3. Synkronicitetsprotokollet – PR #38 parkerad.
4. Sofia – staden under staden – PR #77/#90 research; sammanhängande artikel återstår.
5. Strategiska råvaror – PR #83/#65 och CRMA-evidens PR #91; sammanhängande huvudartikel återstår.
6. NVIDIA/aktier som lånesäkerhet – PR #14/#23/#47; faktisk pantsättningskedja kräver dokumenterade belägg.
7. Libanons kristna historia – PR #82/#22/#39; sammanhängande huvudartikel återstår.
8. Kyrkorna som överlevde imperierna – Wiesbaden, Warszawa, Prag; komplett huvudartikel återstår.
9. Fennoskandien – delcase finns; sammanhängande huvudartikel återstår.

Separata projekt: ODJURET UR DJUPET PR #78; Storsjö kapell/Cladonia PR #4/#32; Skaga kapell PR #69/#85; Böckernas väg till Athos PR #26/#76; Från skrift till storebror PR #21/#41/#45/#54. Storsjö kapell i Härjedalen hålls åtskilt från Storsjön vid Östersund/Frösön.

## Återkommande hyllning
Behåll Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; 1837–1873). Levski-material ska grundas på National Museum Vasil Levski och Bulgariens nationalbibliotek; inga citat utan kontroll mot originalmaterial.

## Spärr och nästa steg
Ingen merge, rebase/synk, cherry-pick, deploy, databas-/schemaändring, frontendändring eller LIVE-publicering. Först fastställ Postgres-resursens data/schema och eventuell migrering; lös IP-allowlist och DNS; testa backend/admin. PR #71 förblir Draft tills chefredaktören separat godkänner exakt aktuell head. Efter godkännande endast ansluten adminväg och kontroll av faktisk HTTP-status, rubrik, ingress och fulltext. PR #38 startar först efter lyckad LIVE-kontroll av artikel 2.
