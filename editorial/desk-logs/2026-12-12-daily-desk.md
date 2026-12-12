# FOLKTRIBUNALEN Daily Desk – 12 december 2026
**Kontrolltid:** 08:22 EET  
**Leverans:** Hormuz/IMO/UKMTO uppdatering, Palantir/NHS kostnadsuppgift, Lombardiet primärkälla och uppdaterad huvudkö.  
**Arbetsgren:** `editorial/masterplan-status-2026-11-18-draft-gate`  
**Status:** Endast research/dokumentation i Draft.

## Huvudartikelkö
- **Aktiv huvudartikel:** PR #71 – *Europas AI-infrastruktur – faktakontrollerad version 11 december 2026*. Open/Draft. GitHub API vid kontroll 12 december visar head `1713a8f8d7d3096c026566e41f28c6d13ab7b551`; 76 commits och två ändrade filer. Den senaste filen i PR-grenen innehåller ANCI Lombardia cirkulär 692/26 från 3 december som kompletterande evidens. Review submissions: 0. Denna aktuella head saknar separat chefredaktörsgodkännande.
- **Nästa huvudartikel:** PR #38 – Synkronicitetsprotokollet. Open/Draft och parkerad tills PR #71 är separat godkänd, publicerad via ansluten adminväg och faktisk LIVE-kontroll har gjorts.
- **PR #71 artikelstruktur:** rubrik, ingress, komplett fulltext, primärkällor, oberoende källor, bildförslag, faktakontroll, öppna frågor och Draft-status finns i artikelmanus.
- **PR #73:** Open/Draft. Dokumentationsgrenen för dagens masterplan och desk-logg. Inga ändringar på main.

## Ny evidens – 12 december
- **Hormuz:** UKMTO:s veckosammanställning med veckoslut 11 december redovisar 197 totala regionala händelser, 162 fartygsskaderapporter och 14 near misses under perioden 28 februari–9 december; 123 skadade/dödade sjöfolk. IMO:s separata lista anger 157 bekräftade incidenter och 27 dödsfall per 11 december. Dessa mått och geografiska avgränsningar är inte identiska och får inte adderas.
- **11 december tankerincident:** försenad rapport om okänd projektil mot tanker på utgående passage cirka 15 NM nordost om Khasab, Oman, kl. 15:35 GMT. Besättningen säker; ingen miljöpåverkan rapporterad. Fartygsnamn och projektilens ursprung ej offentliggjorda i tillgänglig rapportering.
- **Palantir/NHS:** The Guardian rapporterade 11 december, med hänvisning till NAO, att NHS FDP-avtalets uppskattade kostnad stigit till £570m från £163m ursprungligen. Till mars 2026: £245m förväntade nyttor mot £241m kostnad enligt NAO. Detta kräver NAO-originalrapport och NHS business case innan slutlig granskning. Nytt spår till huvudartikel 1; ändrar inte aktiv huvudartikel.
- **Lombardiet:** ANCI Lombardia cirkulär 692/26 bekräftar regionfullmäktiges beslut 30 november men säger att ANCI 3 december ännu inte fått ändringstexten och därför avstår från juridisk bedömning. Det är inte bevis för att BURL-publicering saknas.
- **EuroHPC:** Lot 2 frågefrist passerad 9 december; anbudsfrist 30 december kl. 17.00. Lot 1 anbudsfrist 4 februari 2027 kl. 17.00.
- **EU-datacenterstandarder:** konsultationen stänger 14 december kl. 23.59 CET; förslag planeras Q2 2027. Ej gällande standard.
- **Gripen/Polen:** Försvarsmaktens 20 november-redogörelse avser en konkret nattlig insats efter oidentifierade objekt; håll åtskild från regeringens planbesked i september/oktober.

## Levande statuslista – huvudspår
1. Palantir och offentlig makt – tidigare huvudartikel PR #55 publicerad enligt historisk dokumentation; uppföljningsspår om NHS £570m/NAO ny research 12 december. Äldre LIVE-status behöver inte beskrivas som nykontrollerad.
2. Europas AI-infrastruktur – aktiv huvudartikel PR #71 Draft; aktuell head `1713a8f8d7d3096c026566e41f28c6d13ab7b551`; ej godkänd för denna version.
3. Synkronicitetsprotokollet – PR #38 Draft, parkerad.
4. Sofia – staden under staden – PR #77 researchpaket; sammanhängande artikel återstår.
5. Strategiska råvaror – PR #83 och PR #65 samt kompletterande underlag; huvudartikel återstår.
6. NVIDIA/aktier som lånesäkerhet – PR #14/#23/#47; faktisk aktiepantsättning behöver särskilda belägg.
7. Libanons kristna historia – PR #82/#22/#39; sammanhängande huvudartikel återstår.
8. Kyrkorna som överlevde imperierna – Wiesbaden, Warszawa och Prag; komplett huvudartikel återstår.
9. Fennoskandien – flera delcase; sammanhängande huvudartikel återstår.

## Separata projekt och serier
- ODJURET UR DJUPET: PR #78 Draft; symbolisk parallell, ingen obelagd historisk påverkan.
- Storsjö kapell/Cladonia: PR #4 och #32 Draft; fastighetsgränser, fornlämningar och lokala rättigheter återstår. Håll Storsjö kapell i Härjedalen åtskilt från Storsjön vid Östersund/Frösön.
- Skaga kapell: PR #69/#85 Draft; åttadelat program, fortsätt i befintliga researchpaket.
- Böckernas väg till Athos: PR #26/#76 Draft.
- Från skrift till storebror: PR #21/#41/#45/#54 Draft.

## Nyhetsbevakning
Hormuz/IMO/UKMTO har fått dagens evidensnot. USA:s kongress, Palantir Q3 och Gripen över Polen ligger kvar i separata researchspår. Dagens nya Palantir/NHS-uppgift hör till uppföljningen av huvudspår 1 och får inte startas som ytterligare aktiv huvudartikel.

## Publiceringsspärr och teknik
- Öppna PR-listan 12 december: alla granskade PR:er är Open/Draft, inklusive #71, #73 och #89. Inga review submissions på PR #71 och #73.
- PR #71 får inte mergas, cherry-pickas, deployas eller publiceras före separat uttryckligt godkännande av exakt aktuell head.
- Render-läget enligt dagens dokumenterade kontroll i PR #73: frontend och backend ej suspenderade, auto-deploy från main; Postgres billing-suspenderad, `ipAllowList=[]`, utgång 4 december 2026 21:18:55 UTC. Kontoägaren måste återställa billing i Render Dashboard.
- Faktiskt curl-test 12 december: startsida, AI-route och backend `/api/health` gav DNS `Could not resolve host`, exit 6 / HTTP 000. Ingen LIVE-kontroll.
- Ingen merge, deploy, databasändring, frontendändring eller publicering har gjorts i denna körning.

## Återkommande hyllning
Gutenberg, Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski kvarstår som standard. Levskis historiska uppgifter ska grundas på National Museum Vasil Levski – Documentary Heritage och Bulgariens nationalbibliotek; inga citat utan kontroll mot originalkällorna.

## Nästa ordning
1. Fortsätt endast PR #71 som aktiv huvudartikel.
2. Slutför faktakontroll och bildrättigheter; bevaka konsultationens sista dag 14 december.
3. Invänta separat godkännande av exakt PR #71-head.
4. Kontoägaren återställer Render billing; därefter testa Postgres, admin och DNS/HTTP.
5. Publicera godkänd version endast via ansluten adminväg och kontrollera HTTP-status, rubrik, ingress och fulltext.
6. Starta PR #38 först efter lyckad LIVE-kontroll.
