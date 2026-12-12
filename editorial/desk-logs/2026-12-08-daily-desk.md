# FOLKTRIBUNALEN – Daily Desk, 8 december 2026

**Arbetskontroll:** 8 december 2026, 08:16 EET. Dokumentation sparas endast i PR #73:s Draft-gren. Ingen ändring på main, ingen publicering och ingen driftändring.

## Viktig rättelse i publiceringshistoriken

Main-versionen av `REDAKTIONELL_MASTERPLAN.md` anger att basversionen av huvudspår 2 uttryckligen godkändes 15 november 2026 (PR-kommentar 6898229000) och att PR #64 mergades 15 november kl. 22:57:44 UTC, merge-commit `45a9b8c2cc295b708afddcb739eb180318fd3052`. Artikelns huvudfil på main bär samma godkännandemarkering. Därför ska tidigare desk-formuleringar som antyder att ingen version av artikel 2 någonsin godkänts rättas: **basversionen godkändes och mergades**. Däremot är dess publika route inte LIVE-verifierad och har en dokumenterad kort-/slug-mismatch (Meta/Ofcom-rubrik och ingress över AI-textens kropp). Den senare, materiellt uppdaterade versionen i PR #71 är en separat revision och saknar eget versionsbundet godkännande. Historisk merge får inte användas som tillstånd för nya deployer eller för att publicera PR #71.

## GitHub – kontrollerat 8 december

- PR #71: Open, Draft=true, inte mergad, head branch `editorial/europe-ai-infrastructure-review-2026-11-17`, head `cf40048e1d2b42220d6ab8c379545f5c06efbb4b`, 73 commits, 2 ändrade filer, mergeable=true enligt GitHub.
- PR #71 reviews: 0; inline review threads: 0.
- PR #73: Open, Draft=true, head branch `editorial/masterplan-status-2026-11-18-draft-gate`, head före denna logg `49fea3ccc3acfb1671bda0e891fa4965674c0828`.
- PR #73 reviews: 0; inline review threads: 0.
- PR #71:s body har en äldre versionsstatus 5 december och behöver uppdateras efter denna kontroll, men PR-statusen är fortsatt Draft. Ingen review-status har ändrats.

## EuroHPC – frister som gäller

EuroHPC:s officiella call-sida visar Open. Tender Specifications v3 anger:
- Frågor Lot 2: 9 december 2026.
- Frågor Lot 1: 27 januari 2027.
- Anbud Lot 2: 30 december 2026 kl. 17.00, Luxemburg.
- Anbud Lot 1: 4 februari 2027 kl. 17.00, Luxemburg.
Gamla eSubmission-utkast/inlämningar måste återskapas via de nya länkarna. Ingen tilldelning har identifierats.

Källor:
- https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
- https://ec.europa.eu/info/funding-tenders/opportunities/portal/screen/opportunities/tender-details/docs/bc712395-692d-41ab-aa25-8e254ae86eb2-CN/CfT%20AIGF%20-%20Tender%20Specifications%20v3_V2.pdf

## Hormuz – UKMTO:s nya poster 7 december

UKMTO:s officiella register visar två nya separata poster:
- #236, 7 december: tanker i Hormuz rapporterad träffad av okänt projektilföremål; ingen rapporterad skada eller miljöpåverkan vid noteringstillfället; besättningen säker.
- #237, 7 december: utgående LNG-tanker 9 NM nordost om Khasab träffad av okänt projektilföremål; brand ombord ännu inte helt släckt vid noteringstillfället; besättningen rapporterad säker; ingen miljöpåverkan rapporterad.
- #235, 6 december: separat advisory om LPG-tanker och militära styrkor; inga rapporterade personskador, skade- och miljöbedömning okända.

UKMTO fastställer inte ansvarig aktör i dessa notiser. Händelserna får inte slås samman med #234 eller tidigare incidenter.

Källor:
- https://www.ukmto.org/recent-incidents
- https://www.ukmto.org/-/media/ukmto/products/20261207-ukmto_warning_236_26.pdf?rev=f370d8a7622743068723932ec1a9bda1

## Palantir, kongressen och Gripen

- Palantirs newsroom listar Q3 2026-resultatet 2 november som senaste kvartalsrapport; FIS-samarbetet 1 december är ett separat pressmeddelande. SEC:s Q3-material är primärkälla för siffrorna. https://www.palantir.com/newsroom/press-releases/ ; https://www.sec.gov/Archives/edgar/data/1321655/000132165526000045/a2026q3ex991pressrelease.htm
- NPR/AP:s resultattavla uppdaterad 7 december 22:16 visar 260 demokrater och 173 republikaner i representanthuset, två ännu ej avgjorda; senaten 54 demokrater, två oberoende som grupperar sig med demokraterna och 44 republikaner. Detta gäller tillträdande kongress; maktskifte 3 januari 2027. https://apps.npr.org/2026-election-results/
- Försvarsmaktens 20 november-besked beskriver Gripen-insatsen med polska F-16 och nederländskt tankflyg efter upptäckt av oidentifierade objekt. Regeringens 6 oktober-besked om Patriot från december är ett separat bidrag. https://www.forsvarsmakten.se/en/contact/press-and-media/swedish-jas-gripen-in-allied-air-defence-oper/ ; https://www.government.se/press-releases/2026/10/swedish-air-defence-unit-to-nato-operations-in-poland/

## Portfölj – aktuell ordning

1. Palantir/offentlig makt – basartikel publicerad/mergad historiskt; route-status historiskt HTTP 200 den 13 november. Polen- och Q3-tillägg är kompletterande research.
2. Europas AI-datacenter – enda aktiva huvudartikel. Basversion PR #64 godkänd/mergad; senare revision PR #71 Open/Draft, ej separat godkänd, route-mismatch ej löst.
3. Synkronicitetsprotokollet – PR #38 parkerad.
4. Sofia – staden under staden – PR #77, research.
5. Strategiska råvaror – PR #83 och delcase, research.
6. NVIDIA/aktiepant – PR #14/#23/#47; dokumenterad pantkedja saknas.
7. Libanons kristna historia – PR #82 och äldre delutkast; sammanhållen huvudartikel återstår.
8. Kyrkorna som överlevde imperierna – sammanhållen huvudartikel återstår.
9. Fennoskandien – PR #61 och delcase; sammanhållen huvudartikel återstår.

Separata projekt: ODJURET UR DJUPET PR #78; Cladonia/Storsjö kapell PR #4/#32; Skaga PR #69/#85; Böckernas väg till Athos PR #26/#76; Från skrift till storebror PR #21/#41/#45/#54. Storsjö kapell i Härjedalen hålls geografiskt åtskilt från Storsjön vid Östersund/Frösön.

## Render och publik route

Senaste lästa Render-status i masterplanen (8 december 03:21 EET):
- Frontend och redaktionell backend: `not_suspended`, auto-deploy från `main`.
- Frontend senaste Live: 16 november, commit `a43f1579058824a36ccad6245d4616551505431e`.
- Backend senaste Live: 4 november, commit `6a835783553565f239864a9da7160d9f79f692b2`.
- Postgres: `suspended`, suspender `billing`, Free, `ipAllowList=[]`, utgång 4 december 2026 21:18:55 UTC. Kontoägaren måste åtgärda billing i Render Dashboard. Ingen databasanslutning eller skrivning har gjorts.
- Curl 8 december: startsida, AI-route och backend `/api/health` gav DNS-fel, HTTP 000 / exit 6. Ingen aktuell HTTP-status eller LIVE-kontroll.

## Nästa steg och spärr

1. Kontoägaren återställer Render billing; därefter återställ Postgres och testa anslutning/health.
2. Hämta slutlig Lombardiet-lagtext och BURL-publicering; den nuvarande artikeln får inte ange en slutlig procentsats eller ikraftträdandedag utan detta.
3. Följ EuroHPC Q&A-fristen för Lot 2 den 9 december och kontrollera om konsortiet faktiskt lämnat in anbud; avsiktsförklaring är inte inlämningsbevis.
4. PR #71 förblir Draft. Invänta separat chefredaktörsgodkännande av exakt head `cf40048e1d2b42220d6ab8c379545f5c06efbb4b`.
5. Efter godkännande får endast den godkända versionen gå via ansluten adminväg. Kontrollera faktisk HTTP-status, korrekt rubrik, ingress och fulltext på publik route.
6. Starta inte PR #38 eller nästa huvudartikel förrän artikel 2:s godkända revision är publicerad och faktiskt LIVE-kontrollerad.

Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering har genomförts i denna desk-körning.

## Återkommande hyllning

Varje utgåva behåller Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; 1837–1873). Levski-uppgifter ska grundas på National Museum Vasil Levski och Bulgariens nationalbibliotek; inga citat tillskrivs utan kontroll mot originalmaterial:
- https://vlevskimuseum-bg.org/en/documentary-heritage/
- https://www.nationallibrary.bg/levski/
