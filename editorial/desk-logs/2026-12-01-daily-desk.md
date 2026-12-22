# FOLKTRIBUNALEN – daglig desklogg 1 december 2026

**Kontrolltid:** 1 december 2026, 08:15 Sofia-tid  
**Aktiv huvudartikel:** PR #71 – Europas AI-infrastruktur  
**Nästa huvudartikel:** PR #38 – Synkronicitetsprotokollet, parkerad  
**Masterplan-/evidensgren:** PR #73, Open/Draft

## Huvudspår – aktuell arbetsstatus

| Nr | Spår | PR / leverans | Status |
|---:|---|---|---|
| 1 | Palantir och offentlig makt | Publicerad huvudartikel PR #55; ny Polen-evidensnot i PR #73 | Befintlig artikel LIVE, ny dokumentgranskning pågår |
| 2 | Europas AI-datacenter | PR #71, head d4dc58abe332c25c7f5435ee5dc09940ab6f5886 | Komplett utkast och dossier; Draft; ny versionsbunden godkännandebegäran krävs; LIVE-route har innehållsmismatch |
| 3 | Synkronicitetsprotokollet | PR #38, head 2bfba56e9cad9e14d80654c6af5c16d15922fa45 | Draft; parkerad tills spår 2 är godkänt och korrekt LIVE-verifierat |
| 4 | Sofia – staden under staden | PR #77, head 14cc26a6f8412a5826b063ea61778177c2ef7415 | Researchpaket och evidensnoter, Draft; komplett huvudartikel återstår |
| 5 | Europas strategiska råvaror | PR #83, head 563f49a71c3670a4e5f447a7a9a25ca7978b7f7e | Researchnoter, Draft; huvudartikel återstår |
| 6 | NVIDIA och aktier som säkerhet | PR #14, #23, #47 enligt masterplan | Draft/research; belägg för faktisk aktiepant saknas, skilj från GPU-finansiering |
| 7 | Libanons kristna historia | PR #82, head 8b99e0bfb5b3346837f3ec722586a2103d4dd8b4, samt äldre delutkast | Research om UNIFIL-övergång, Draft; huvudartikel om Geagea/Gemayel/Syrien/kyrkan återstår |
| 8 | Kyrkorna som överlevde imperierna | Ingen komplett huvudartikel-PR | Research återstår för Wiesbaden, Warszawa, Prag; Sofia/Varna som möjliga fortsättningar |
| 9 | Fennoskandien – urberg, skog och häst | PR #61 separat markrättsgranskning och flera delcase | Draft/research; sammanhållen huvudartikel återstår |

## Separata projekt och serier

| Projekt | Aktuell PR | Status |
|---|---:|---|
| ODJURET UR DJUPET | #78 | Draft; symbolisk parallell, ingen obelagd historisk påverkan |
| Storsjö kapell / Cladonia i Härjedalen | #4, #32 | Draft; fastighets- och rättighetsunderlag återstår; håll isär från Storsjön vid Östersund/Frösön |
| Skaga kapell, åtta delar | #69, #85 | Draft; dendrokronologi, rivningsår och återuppbyggnad har separata källkonflikter |
| Böckernas väg till Athos | #76 | Draft; MOmA/katalogstatus och arkivbelägg |
| Från skrift till storebror | #21, #41, #45, #54 | Delutkast Draft; sammanhängande huvudartikel återstår |
| Hormuz / sjöfarten | #84 | Supplemental Draft; UKMTO/JMIC-händelser hålls åtskilda per fartyg, plats och datum |
| Cypern / Larnaca | #87 | Research Draft |
| Frölunda | #74 | Research Draft; Västra och Östra Frölunda hålls åtskilda |
| Varna / Svarta havet | #80 | Research Draft |

## Nytt – Palantir och Polen

Ny evidensnot: editorial/evidence-notes/2026-12-01-palantir-poland-contract-timeline.md.

- MON:s svar till RPO, daterat 25 november, säger att inget bindande avtal med Palantir Technologies Inc. då hade undertecknats. Det beskriver memorandum 2024, avsiktsförklaring 2025 och workshops med demonstrationsprodukt/fiktiva och offentliga data.
- MON meddelade 27 november att ett avtal med Palantir Technologies Poland undertecknats.
- Reuters rapporterar cirka 300 miljoner USD över fem år enligt försvarsministern.
- Tids- och bolagsskillnaden måste redas ut; ingen motsägelse eller rättslig slutsats fastställs utan avtalsdokument.
- Källor: RPO/MON-brev 25 nov; MON 27 nov; Reuters 27 nov; Defense News 30 nov.

## Nytt – faktisk routekontroll

Ny evidensnot: editorial/evidence-notes/2026-12-01-public-route-mismatch-and-backend-503.md.

- Startsida: HTTP 200.
- Palantir/NHS-artikelroute: HTTP 200; korrekt rubrik och ingress synliga, publicerad 13 november.
- AI-infrastruktur-route: HTTP 200, men Meta/Ofcom-rubrik och underrubrik med AI-infrastruktur-ingress/brödtext.
- Meta/Ofcom-route: HTTP 200 och korrekt Meta/Ofcom-innehåll.
- Redaktionell backend /api/health: HTTP 503 Service Unavailable / Application loading.
- Därför är PR #71 inte LIVE-verifierad. HTTP 200 ensamt räcker inte när rubrik, ingress och text inte matchar.

## Aktuella nyhetsspår

- **EuroHPC:** officiell upphandlingssida visar Open; Lot 2 30 december 2026 kl. 17.00, Lot 1 4 februari 2027 kl. 17.00; frågor om Lot 2 senast 9 december. Ingen tilldelning eller inlämning bekräftas av tidsfristerna.
- **Lombardiet:** regionfullmäktige godkände regeländringar 30 november. ANSA och Reuters rapporterar 60-procentskrav för förnybar energi och vatteneffektiv kylning; slutlig lagtext och BURL-ikraftträdande saknas.
- **Hormuz:** PR #84:s senaste evidens avser JMIC/UKMTO-noter 25–30 november; ingen nyare verifierad UKMTO-händelse hittades i dagens sökning. Irans minepåståenden ska attribueras som partsuppgifter.
- **USA:s kongress:** inget nytt primärdokument om den tidigare noterade maktförskjutningen eller BAAJA-status hittades i dagens sökning; senaste status i masterplanen är en daterad ögonblicksbild och behöver ny kontroll före publicering.
- **Gripen över Polen:** Försvarsmakten bekräftar insatsen natten till 20 november med svenska Gripen, polska F-16 och nederländskt tankflyg. Ingen ny operation identifierades i dagens sökning.

## PR- och publiceringskontroll

- PR #71: Open/Draft, head d4dc58abe332c25c7f5435ee5dc09940ab6f5886; 0 review submissions, 0 inline review threads.
- PR #73: Open/Draft, head 042373e348c1d5573644c53d89f868d98900e970; dokumentationsgren.
- PR #38, #77, #83, #82, #84, #85, #87, #32, #4, #69, #76, #21, #41, #45, #54, #10 och #7 kontrollerade som Open/Draft.
- Sökning efter öppna PR:er som inte är Draft returnerade inga resultat.
- Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller LIVE-publicering.

## Återkommande hyllning

Varje utgåva ska fortsätta hylla Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; 1837–1873). Levskis arkivuppgifter ska grundas på National Museum Vasil Levski och Bulgariens nationalbibliotek: https://vlevskimuseum-bg.org/en/documentary-heritage/ och https://www.nationallibrary.bg/levski/. Inga citat utan kontroll mot original.

## Nästa steg

1. Hämta avtal eller officiellt klargörande från MON om Palantir Technologies Poland kontra Palantir Technologies Inc. och om dokumentet 27 november är bindande leveransavtal.
2. Färdigställ sista faktakontrollen av PR #71:s källkedja; behåll Draft tills exakt version godkänns.
3. Åtgärda felaktig artikelmetadata-/slugkoppling och backend 503 först efter relevant artikelgodkännande och via ansluten adminväg.
4. Efter korrekt LIVE-verifiering av artikel 2: aktivera PR #38 som nästa huvudartikel.

**Status:** PR #71 är enda aktiva huvudartikel. PR #73 bär dagens masterplan-/evidensuppdateringar. Samtliga publiceringsspärrar gäller.