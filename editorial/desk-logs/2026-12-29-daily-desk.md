# Daily Desk – 29 december 2026, 08:52 EET

## Dagens viktigaste förändringar

### Europas AI-infrastruktur
- EuroHPC:s utlysning EUROHPC-2026-CEI-AIGF-01 är fortsatt Open.
- Lot 2 stänger 30 december 2026 kl. 17.00 Europe/Luxembourg; Lot 1 stänger 4 februari 2027 kl. 17.00.
- Reuters rapporterade 28 december att TIM ställt in planerat styrelsemöte om Italiens kandidatur. Uppgiften bygger på två källor; den är inte ett formellt italienskt tillbakadragande.
- Kommissionens programöversikt anger 19 AI Factories och 13 Antennas separat från upphandlingen om upp till sju AI Gigafactories.

### Hormuz
- IMO:s register visar 187 bekräftade incidenter och 32 bekräftade dödsfall bland sjöfolk per 28 december i Hormuz och det bredare Mellanösternområdet.
- OCEAN FREEDOM skadades i Hormuz 28 december; en sjöfarare skadades. SPM COLOSSUS skadades 26 december.
- Reuters 29 december återger UKMTO-uppgifter om två tankfartyg träffade av okända projektiler nära Oman 28 december; en besättningsmedlem skadades på det ena, det andra rapporterade säker besättning och ingen miljöpåverkan.
- Dubbelräkning mellan IMO/UKMTO/JMIC ska undvikas.

### USA:s kongress
- 120:e kongressen tillträder 3 januari 2027; C-SPAN anger D-majoriteter 260–175 i representanthuset och 56–44 i senaten.
- AP rapporterar att demokratiska ledare planerar hearings och krigsmakts-/finansieringsåtgärder efter Kuba-insatsen. Detta är en kommande konflikt, inte redan genomförd kongressåtgärd.

### Palantir och Gripen
- Senaste identifierade Palantir-kvartalsrapport är Q3 2026, publicerad 2 november. Q4-guidance är prognos.
- Regeringens 6 oktober-besked styrker planerat svenskt luftförsvarsbidrag till NATO:s logistikhubb i Polen från december; ingen ny flygning 29 december har verifierats.

## GitHub – faktisk kontroll
- PR #71: Open / Draft / merged=false; head 356a4119c55623eabbdf9a4545ee503d3974fa32; 109 commits; 13 ändrade filer; mergeable=true. Review submissions: 0. Inline review threads: 0.
- PR #73: Open / Draft / merged=false; head 4f1c044de17dc8b74a01c6cbb8a656d501e53da1; mergeable=false. Review submissions: 0. Inline review threads: 0.
- Ny artikelcommit och evidensnot läggs till på PR #71:s Draft-branch. Den aktuella versionen saknar separat chefredaktörsgodkännande.
- Masterplanens dokumentationsändring görs endast på PR #73:s Draft-branch.

## Render / publicering
- Frontend och backend är not_suspended, auto-deploy från main.
- Senaste Live frontend: 16 november 2026, commit a43f1579058824a36ccad6245d4616551505431e.
- Senaste Live backend: 4 november 2026, commit 6a835783553565f239864a9da7160d9f79f692b2.
- Postgres folktribunalen-editorial-db är Available, inte suspended, Free, Frankfurt, PostgreSQL 18, IP allowlist tom och angiven utgång 19 januari 2027. Ingen SQL-anslutning eller ändring utförd.
- Senaste direkta HTTP-test 29 december: startsida, AI-route och backend health misslyckades med DNS-resolution (curl exit 6 / HTTP 000). Ingen aktuell HTTP-status och ingen LIVE-kontroll.

## Redaktionell status
- Huvudspår 2 – Europas AI-infrastruktur – är enda aktiva huvudartikel.
- PR #71 ska förbli Draft tills chefredaktören separat godkänner exakt aktuell commit.
- PR #38 Synkronicitetsprotokollet är fortsatt parkerad.
- Huvudspår 1 har tidigare publicering dokumenterad; spår 3–9 och separata serier är research/planering enligt masterplanen.
- Storsjö kapell i Härjedalen ska hållas isär från Storsjön vid Östersund/Frösön.
- ODJURET UR DJUPET: symbolisk parallell, inte påstående om historisk påverkan.
- Återkommande hyllning: Gutenberg, Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski; Levski-underlag från museet och nationalbiblioteket, inga okontrollerade citat.

## Spärr
Ingen merge, rebase, cherry-pick till main, deploy, databasändring, frontendändring eller LIVE-publicering. Nästa huvudartikel får inte starta innan artikel 2:s exakt godkända version har publicerats via ansluten adminväg och kontrollerats LIVE med korrekt HTTP-status, rubrik, ingress och fulltext.
