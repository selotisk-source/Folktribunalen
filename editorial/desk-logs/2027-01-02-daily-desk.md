# FOLKTRIBUNALEN – Daily Desk 2 januari 2027

**Kontrolltid:** 08:24 EET  
**Aktiv huvudartikel:** Artikel 2 – Europas AI-infrastruktur  
**GitHub:** PR #71 merged för godkänd head; PR #92 Open / Draft; PR #73 Open / Draft.

## Nytt i dagens kontroll

### EuroHPC
- Lot 2 stängde 30 december 2026 kl. 17.00 Luxemburg-tid.
- Reuters återger kommissionstalespersonens uppgift om fem mottagna anbud: Tyskland två, Italien ett, Spanien ett, Portugal ett.
- EuroHPC:s 21 december-notis kräver att tidigare utkast/inlämnade anbud återskapas och skickas in via nya länkar. Giltig nyinlämning för vart och ett av de fem anbuden är inte offentligt bekräftad.
- HelloTender/TED-återgivning anger offentlig öppning 7 januari 2027 kl. 15.00. Detta är sekundär upphandlingsinformation och ska primärbekräftas.
- Lot 1: anbud senast 4 februari 2027 kl. 17.00; frågor senast 27 januari enligt Tender Specifications v3.

### Hormuz
- IMO:s bekräftade regionala register: 192 incidenter och 33 dödsfall bland sjöfolk per 1 januari. Regionalt mått, inte enbart Hormuz.
- UKMTO Warning 002-27 (1 januari): tanker träffad av okänd projektil under passage genom Hormuz 31 december; besättning och skador ännu obekräftade.
- UKMTO Advisory 003-27 (2 januari): betydande militär aktivitet i sundet och möjlig elektronisk störning, inklusive AIS. Detta är inte en fartygsattack eller formell stängning.
- UKMTO Weekly VRA Overview: 236 rapporterade händelser och 212 rapporter om fartygsskador YTD till 1 januari. Separat mått från IMO.

### USA, Palantir, NVIDIA
- 120:e kongressen sammanträder 3 januari kl. 12.00; tillträdande majoriteter enligt C-SPAN D 260–175 i House och D 56–44 i Senate.
- Palantirs senaste identifierade redovisade rapport är Q3 2026: USD 2,313bn omsättning, +96% YoY. Q4 guidance är prognos.
- NVIDIA: senaste identifierade officiella resultatkalender avser Q3 FY2027; ingen ny Q4-rapport identifierad i dagens sökning.
- NVIDIA-spåret ska fortsatt kräva dokumentation av faktisk aktiepant; GPU-finansiering är inte samma sak.

## GitHub
- PR #71 merged: godkänd head d32d071563ffb7551907ddd079bc81ca3b17f281; merge commit 53461a463508a8ca4998f0a726287c66c9fff2f4. Godkännande finns i kommentar 8270680820.
- PR #92: Open / Draft; head före dagens skrivning ad5056515981fe03d9fa2918a1aa3981d4133619; inga kommentarer eller review submissions. Dagens komplettering ska förbli Draft tills exakt ny head godkänts.
- PR #73: Open / Draft; head före dagens skrivning 29e24e33d661fa4d085525554fd421b5930f9031; mergeable=false. Ingen rebase/synk.

## Render och publicering
- Frontend senaste Live: 16 november 2026, commit a43f1579058824a36ccad6245d4616551505431e; AI-infrastrukturdeployment deactivated.
- Backend senaste Live: 4 november 2026, commit 6a835783553565f239864a9da7160d9f79f692b2.
- Postgres available/not_suspended, ipAllowList=[], expires 19 januari 2027 01:44:54 UTC.
- Backend saknar DATABASE_URL; publika artikeldata är hårdkodade i src/app.js; /api/articles är autentiserad.
- Webbkällans öppningar av startsida, AI-route och backend health misslyckades i dagens kontroll. Ingen HTTP-status.
- Ingen deploy, DB-/env-/frontendändring eller LIVE-publicering.

## Portfölj
1. Palantir och offentlig makt – tidigare artikel dokumenterad; uppföljning.
2. Europas AI-datacenter – GitHub-merge genomförd för godkänd version; PR #92 Draft-komplettering; inte LIVE-verifierad.
3. Synkronicitetsprotokollet – PR #38 parkerad.
4. Sofia – staden under staden – PR #77/#90, research.
5. Europas strategiska råvaror – PR #83/#65/#91, research.
6. NVIDIA och aktier som lånesäkerhet – PR #14/#23/#47; faktisk aktiepant ej belagd.
7. Libanons kristna historia – PR #82/#22/#39, research.
8. Kyrkorna som överlevde imperierna – Wiesbaden, Warszawa, Prag; komplett artikel återstår.
9. Fennoskandien – researchfragment.

Separata projekt: ODJURET UR DJUPET; Storsjö kapell/Cladonia; Skaga kapell (åtta delar); Böckernas väg till Athos; Från skrift till storebror. Storsjö kapell i Härjedalen hålls åtskilt från Storsjön vid Östersund/Frösön; odjursparallellen är symbolisk, inte historisk påverkan.

Återkommande hyllning: Gutenberg, Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski. Levski-underlag från National Museum Vasil Levski och Bulgariens nationalbibliotek; inga obekräftade citat.

## Nästa kontroll
1. Primärbekräfta öppningsdatum/tid 7 januari i TED/Funding & Tenders.
2. Håll PR #92 Draft tills exakt aktuell version godkänts.
3. Fortsätt teknisk felsökning utan produktionsändringar.
4. Starta inte nästa huvudartikel före korrekt LIVE-verifiering av artikel 2.
