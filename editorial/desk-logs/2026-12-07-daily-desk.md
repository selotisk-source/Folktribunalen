# FOLKTRIBUNALEN – Daily Desk, 7 december 2026

**Status:** Dokumentationskörning genomförd. PR #71 och #73 ska förbli Open / Draft. Ingen publicering eller driftändring.

## Aktiv huvudartikel

**Vem bygger Europas AI-infrastruktur – och vem betalar elräkningen?**  
PR #71: `editorial/europe-ai-infrastructure-review-2026-11-17`  
Aktuell head efter dagens rättelse: `cf40048e1d2b42220d6ab8c379545f5c06efbb4b`  
Artikeltextcommit: `b135c7a673d5ff0e37000154f80273846ad07e88`  
Dossiercommit: `cf40048e1d2b42220d6ab8c379545f5c06efbb4b`

Dagens redaktionella ändring: tog bort en dubblerad mening i EuroHPC-avsnittet om att äldre eSubmission-utkast/inlämningar måste återskapas. Faktakontrolldatum uppdaterat till 7 december. Ingen materiell sakuppgift har ändrats genom rättelsen.

### EuroHPC – datum som måste hållas isär

Tender Specifications v3 (24 november 2026) anger sista datum för frågor om förtydliganden: Lot 2 den 9 december 2026 och Lot 1 den 27 januari 2027. Anbudsfristerna är Lot 2 den 30 december 2026 kl. 17.00 och Lot 1 den 4 februari 2027 kl. 17.00. Officiell utlysningssida visar Open. Gamla utkast och redan inlämnade anbud i gamla eSubmission-systemet måste återskapas via de nya länkarna. Ingen tilldelning identifierad.

Källa: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en

### Hormuz – UKMTO:s incidentregister 7 december

- #229, 2 december: LNG-tanker träffad av okänt projektilföremål under utgående passage i Hormuz; besättning säker, skada/miljö okänd.
- #230, 4 december: tankerbrand 9 NM öster om Fujairah, senare omklassificerad till Attack efter verifierad uppgift om okänt projektilföremål; några besättningsmedlemmar skadade.
- #231, 5 december: tanker träffad 18 NM öster om Fujairah, brand släckt, besättning säker.
- #232, 5 december: tanker träffad vid ankare 15 NM öster om Dibba; besättningens status och skador okända i notisen.
- #233, 5 december: tankerincident vid ankare 10 NM öster om Fujairah, omklassificerad till Attack; tre besättningsmedlemmar evakuerade till sjukhus.
- #234, 6 december: tanker träffad vid ankare 13 NM öster om Khor Fakkan; besättning säker, ingen miljöpåverkan rapporterad.

UKMTO-notiserna fastställer inte ansvarig aktör. Varje incident hålls separat.  
Källa: https://www.ukmto.org/recent-incidents

### Gripen och Polen – rätt åtskillnad

Svenska regeringens beslut 30 september avser Gripen i NATO Air Policing från oktober. Regeringens besked 6 oktober avser dessutom en svensk luftvärnsenhet/Patriot från december för skydd av NATO:s logistikhub i Polen. Det är två skilda bidrag.  
Källor: https://www.government.se/press-releases/2026/09/sweden-to-provide-combat-aircraft-for-nato-operation-in-poland/ och https://www.government.se/press-releases/2026/10/swedish-air-defence-unit-to-nato-operations-in-poland/

## Render – faktiskt kontrollerat

Workspace: My Workspace. Frontend `folktribunalen` och backend `folktribunalen-editorial` är ej suspenderade och auto-deploy är konfigurerad från main. Postgres `folktribunalen-db` är däremot `suspended`, suspender `billing`, plan Free, tom IP-allowlist, utgångstid 4 december 2026 21:18:55 UTC. Kontots billing måste återställas av kontoägaren i Render Dashboard innan databasen kan återställas.

- Postgres ID: `dpg-dblq2fqfngtc73c0h9gg-a`
- Dashboard: https://dashboard.render.com/d/dpg-dblq2fqfngtc73c0h9gg-a
- Frontend service: `srv-dblpumgm7kps73bv55e0`
- Backend service: `srv-dblq2r0n74is73cchqh0`
- Publik startsida och backend `/api/health` gick inte att öppna i webbläsarkontrollen 7 december. Ingen aktuell HTTP-status. Senaste dokumenterade curl 7 december 02:58 EET gav DNS exit 6 / HTTP 000 för startsida, AI-route och backend health.

Ingen resume-åtgärd gjordes: Render anger billing som suspenderare, och en vanlig resume löser inte det. Ingen SQL, billing-, plan-, IP-allowlist-, DNS-, deploy- eller frontendändring.

## Portföljstatus

1. Palantir och offentlig makt – tidigare huvudartikel LIVE enligt historisk route-kontroll; Polen/Q3 kompletterande research.
2. Europas AI-datacenter – enda aktiva huvudartikel, PR #71 Draft.
3. Synkronicitetsprotokollet – PR #38 parkerad.
4. Sofia – staden under staden – PR #77 research/delunderlag.
5. Strategiska råvaror – PR #83 och delcase research.
6. NVIDIA/aktiepant – PR #14, #23, #47; dokumenterad aktiepantkedja saknas.
7. Libanons kristna historia – PR #82 och äldre delutkast; huvudartikel återstår.
8. Kyrkorna som överlevde imperierna – huvudartikel återstår.
9. Fennoskandien – PR #61 och delcase; sammanhållen huvudartikel återstår.

Separata projekt: ODJURET UR DJUPET PR #78; Cladonia/Storsjö kapell PR #4/#32; Skaga kapell PR #69/#85; Böckernas väg till Athos PR #26/#76; Från skrift till storebror PR #21/#41/#45/#54. Storsjö kapell i Härjedalen hålls åtskilt från Storsjön vid Östersund/Frösön.

## PR- och publiceringsspärr

PR #71 och #73 är Open / Draft. För båda finns inga review submissions eller inline review threads. PR #71 har endast äldre versionsbundet godkännande för commit `d7a9d7e907f6e3bccfb2a6e212402ca297d06b7a`; aktuell version saknar godkännande. Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller LIVE-publicering. Nästa huvudartikel får inte starta förrän artikel 2 har separat godkännande av exakt aktuell commit, publicerats via ansluten adminväg och kontrollerats LIVE med korrekt HTTP-status, rubrik, ingress och fulltext.

## Återkommande hyllning

Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; 1837–1873). Levski-underlaget ska grundas på National Museum Vasil Levski och Bulgariens nationalbibliotek; inga citat tillskrivs utan kontroll mot originalmaterial.
