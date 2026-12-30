# FOLKTRIBUNALEN – Daily Desk 30 december 2026

**Kontrolltid:** 08:29 EET  
**Aktiv huvudartikel:** PR #71 – Europas AI-infrastruktur  
**Dokumentationsgren:** PR #73 – Open / Draft

## Dagens viktigaste redaktionella uppdatering

EuroHPC:s officiella utlysning EUROHPC-2026-CEI-AIGF-01 visar fortfarande status Open. Lot 2 stänger i dag, 30 december 2026 kl. 17.00 Europe/Luxembourg. Lot 1 stänger 4 februari 2027 kl. 17.00. Den offentliga sidan visar inget tilldelningsbeslut och bekräftar inte vilka konsortier som lämnat in anbud. Primärkälla: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en

Finlands statsråd publicerade 16 december ett villkorat åtagande om köp av beräkningskapacitet upp till 80 miljoner euro. Åtagandet gäller endast Phase 1 och förutsätter bland annat att fabriken placeras i Finland. Regeringen betonar att det inte garanterar att en fabrik etableras där; urval och avtal återstår, preliminärt tidigast våren 2027. Primärkälla: https://valtioneuvosto.fi/en/-/10623/investments-in-european-ai-gigafactories-move-forward?languageId=en_US

Sveriges separata åtagande är upp till 50 miljoner euro under fem år, enligt regeringens besked 22 oktober och riksdagens beslut 21 oktober. Beloppen ska inte jämföras som identiska bidrag: redovisa villkor, fas och finansieringsmekanism var för sig. Källor: https://www.regeringen.se/pressmeddelanden/2026/10/nasta-steg-i-satsningen-pa-europeiska-ai-gigafabriker och https://www.riksdagen.se/sv/webb-tv/video/beslut/teckensprakstolkat-beslut-regeringen-ska-kunna_hec5xgwhndewgocucazbtt/

Reuters rapporterade 28 december, med hänvisning till två personer med insyn, att TIM ställt in ett planerat styrelsemöte om Italiens kandidatur. Detta gör anbud mindre sannolikt enligt Reuters men är inte ett formellt tillbakadragande. Källa: https://www.reuters.com/world/tim-drops-board-review-italys-bid-eu-backed-ai-gigafactory-sources-say-2026-12-28/

## GitHub – kontrollerat 30 december

- PR #71: Open / Draft, merged=false, mergeable=true, aktuell head före dagens skrivning `6da068bed16b83a2181e3c6127b944c63d36e643`, 114 commits, 15 ändrade filer. Ingen aktuell versionsbunden chefredaktörsapproval. Dagens artikeltext- och evidensuppdatering görs på samma Draft-branch.
- PR #73: Open / Draft, merged=false, mergeable=false, head före dagens logg `69fb8c657eb4c65cb77f0e5cd9464ede077e2251`, 232 commits, 43 ändrade filer. Ingen rebase eller konfliktlösning.
- PR #38: parkerad. Nästa huvudartikel får inte starta förrän artikel 2 har godkänts, publicerats via adminvägen och verifierats LIVE.

## Render och databas

Render-kontot listar fyra tjänster: `folktribunalen` (static_site), `folktribunalen-editorial` (web_service), `mindcloud-frontend` och `mindcloud-backend`. Frontend och redaktionell backend är `not_suspended`, båda auto-deploy från `main`. Deras tjänstedomäner är folktribunalen.onrender.com respektive folktribunalen-editorial.onrender.com.

En separat Render-kontroll via `list_postgres_instances` bekräftar att `folktribunalen-editorial-db` finns och är `available` / `not_suspended`, PostgreSQL 18, Frankfurt, Free, ID `dpg-dcjj65l6e07s73d630eg-a`, utgång 19 januari 2027. `ipAllowList=[]`. Tjänsten saknas i den vanliga `list_services`-listan eftersom databaser hämtas via separat Postgres-endpoint; den är inte raderad. Ingen databasändring eller SQL-fråga har gjorts.

Ingen direkt HTTP-kontroll har utförts i denna körning. Senaste dokumenterade route-test i masterplanen är 28 december: startsida, AI-route och backend health gav DNS exit 6 / HTTP 000. Detta är historisk testinformation, inte en ny kontroll 30 december.

## Huvudspår – levande portföljstatus

1. Palantir och offentlig makt – tidigare huvudartikel dokumenterad; uppföljning kräver separat research.
2. Europas AI-datacenter – **enda aktiva huvudartikel, PR #71**.
3. Synkronicitetsprotokollet – PR #38 parkerad.
4. Sofia – staden under staden – PR #77/#90, research.
5. Europas strategiska råvaror – PR #83/#65/#91, research.
6. NVIDIA och aktier som lånesäkerhet – PR #14/#23/#47; faktisk aktiepant är inte belagd, skilj från GPU-finansiering.
7. Libanons kristna historia – PR #82/#22/#39, research.
8. Kyrkorna som överlevde imperierna – Wiesbaden, Warszawa och Prag; sammanhängande huvudartikel återstår.
9. Fennoskandien – researchfragment; huvudartikel återstår.

Separata projekt: ODJURET UR DJUPET; Storsjö kapell/Cladonia; Skaga kapell (åtta delar); Böckernas väg till Athos; Från skrift till storebror. Storsjö kapell i Härjedalen hålls åtskilt från Storsjön vid Östersund/Frösön. ODJURET UR DJUPET använder symbolisk parallell, inte påstående om historisk påverkan.

## Återkommande hyllning

Varje utgåva ska uppmärksamma Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; 1837–1873). Levskis dokumenterade arv ska grundas på National Museum Vasil Levski och Bulgariens nationalbibliotek; inga citat utan kontroll mot original.

## Publiceringsspärr

PR #71 och PR #73 ska förbli Draft. Ingen Ready for review, merge, cherry-pick till main, deploy, databasändring, frontendändring eller LIVE-publicering före separat uttryckligt chefredaktörsgodkännande av exakt aktuell artikelcommit. Efter godkännande används endast ansluten redaktionell adminväg och faktisk kontroll av HTTP-status, rubrik, ingress och fulltext. Först efter korrekt LIVE-kontroll får nästa huvudartikel starta.

## Nästa steg

1. Kontrollera EuroHPC/Funding & Tenders Portal efter Lot 2-fristen 17.00 Luxemburg-tid.
2. Följ upp officiellt besked från Italien; Reutersuppgiften är inte ett formellt tillbakadragande.
3. Kontrollera om den saknade Postgres-resursen kan återfinnas i Render-kontot via projekt-/databaslistning.
4. Fortsätt artikel 2:s faktakontroll och håll aktuell PR Draft.
