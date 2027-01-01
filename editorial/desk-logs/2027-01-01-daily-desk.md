# FOLKTRIBUNALEN – Daily Desk 1 januari 2027

**Kontrolltid:** 08:41 EET
**Aktuell huvudartikel:** Artikel 2 – Europas AI-infrastruktur
**GitHub:** PR #71 merged; PR #73 Open / Draft

## Artikel 2 – versionsbundet godkännande och merge

GitHub visar PR #71 som Closed / Merged. Exakt head godkändes i redaktörens konversation och registrerades i PR-kommentar 8270680820: `d32d071563ffb7551907ddd079bc81ca3b17f281`. Merge commit: `53461a463508a8ca4998f0a726287c66c9fff2f4`. Detta är ett versionsbundet redaktionellt godkännande, inte en GitHub code review; review-listan är tom. Merge i GitHub bevisar inte LIVE-publicering.

## Render – 1 januari

- Frontend `folktribunalen`: senaste Live deploy är fortfarande 16 november, commit `a43f1579058824a36ccad6245d4616551505431e`. AI-infrastrukturdeploymenten `0df0bf37902287b6bab130d727ec1b862a7bb262` är deaktiverad.
- Backend `folktribunalen-editorial`: senaste Live deploy 4 november, commit `6a835783553565f239864a9da7160d9f79f692b2`.
- Backendens miljövariabler är endast `NODE_ENV` och `SESSION_SECRET`; `DATABASE_URL` saknas.
- Postgres `folktribunalen-editorial-db`: available, not_suspended, PostgreSQL 18, Frankfurt, Free, tom IP-allowlist, utgång 19 januari 2027 01:44:54 UTC.
- Direkt curl 1 januari mot startsida, AI-route och backend health: DNS exit 6 / HTTP 000 för samtliga.
- Källkodens publika artikeldata ligger i hårdkodade arrayer i `src/app.js`; backendens `/api/articles` är autentiserad. Enbart DATABASE_URL räcker inte för korrekt publicering.

## EuroHPC

Lot 2:s frist 30 december kl. 17.00 CET har passerat; officiella sidan visar fortfarande status Open men ingen förlängning/tilldelning har identifierats. Lot 1 stänger 4 februari 2027. Reuters rapporterar fem anbud från Tyskland, Italien, Spanien och Portugal; Portugal har officiellt bekräftat egen kandidatur. Domyns italienska roll bygger på separat Reuters-uppgift från anonym källa.

Källor: EuroHPC https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en ; Reuters https://www.reuters.com/legal/litigation/domyn-leads-italys-bid-host-eu-ai-gigafactory-2026-12-30/ ; Portugals regering https://portugal.gov.pt/gc25/comunicacao/comunicados/portugal-submete-candidatura-a-gigafabrica-de-inteligencia-artificial .

## Hormuz

IMO:s senaste bekräftade register anger 191 regionala incidenter och 33 dödsfall per 29 december. JMIC/UKMTO advisory 126 anger 16 officiellt bekräftade fartygsträffar i sundet fram till rapportperioden. Iranska statliga mediers påstående 31 december om sju tankfartyg träffade av minor är inte oberoende verifierat av Reuters; håll det obekräftat.

## Övrigt

Palantirs Q3 2026 är senaste identifierade redovisade kvartalsrapport; Q4-guidance är prognos. 120:e kongressen tillträder 3 januari 2027 kl. 12.00 enligt senatens kalender; C-SPAN anger kommande majoriteter D 260–175 i representanthuset och D 56–44 i senaten.

## Portföljstatus

1. Palantir och offentlig makt – tidigare artikel dokumenterad; uppföljning återstår.
2. Europas AI-datacenter – artikel 2 mergad i GitHub, inte LIVE-verifierad; teknisk publiceringsspärr aktiv.
3. Synkronicitetsprotokollet – PR #38 parkerad.
4. Sofia – staden under staden – PR #77/#90, research.
5. Strategiska råvaror – PR #83/#65/#91, research.
6. NVIDIA och aktier som lånesäkerhet – PR #14/#23/#47; faktisk aktiepant ej belagd, skilj från GPU-finansiering.
7. Libanons kristna historia – PR #82/#22/#39, research.
8. Kyrkorna som överlevde imperierna – sammanhängande artikel återstår.
9. Fennoskandien – researchfragment.

Separata projekt: ODJURET UR DJUPET; Storsjö kapell/Cladonia; Skaga kapell (åtta delar); Böckernas väg till Athos; Från skrift till storebror. Storsjö kapell i Härjedalen hålls åtskilt från Storsjön vid Östersund/Frösön. Odjursparallellen är symbolisk, inte belagd historisk påverkan.

## Publiceringsspärr

PR #73 förblir Open / Draft. Ingen deploy, databasändring eller frontendändring har utförts. För LIVE krävs DNS, aktuell frontenddeployment från godkänd main-merge, backendens avsedda DATABASE_URL/säkra DB-åtkomst samt säker koppling mellan godkänd artikelversion och publik läsvy. Nästa huvudartikel får inte starta förrän artikel 2 har verifierats LIVE med korrekt HTTP-status, rubrik, ingress och fulltext.


## Källuppföljning 1 januari 2027, 08:41 EET

- IMO: 191 regionalt bekräftade incidenter och 33 dödsfall per 29 december. JMIC/UKMTO Advisory 126 anger 16 officiellt bekräftade fartygsträffar i sundet under rapportperioden. Iranska statliga mediers påstående 31 december om sju tankfartyg som träffat minor är obekräftat enligt Reuters; JMIC/UKMTO säger att minpåståenden inte bekräftats av officiella/nationella myndigheter.
- Portugal bekräftade officiellt egen EuroHPC-ansökan 30 december. Portugisisk press/Lusa rapporterar att Spanien också lämnade separat ansökan efter att en gemensam iberisk ansökan inte blev av. Reuters rapporterar fem anbud från Tyskland, Italien, Spanien och Portugal.
- Senatens officiella kalender: 120:e kongressen tillträder 3 januari kl. 12.00; 119:e kongressen avslutas efter pro forma kl. 11.45.
- Defence24 31 december återger Polens flygvapenchef om svensk Gripen-medverkan över Polen. Regeringens svenska besked 6 oktober bekräftar avsikten om luftförsvarsbidrag från december.
- Palantirs Q3 2026 är fortfarande senaste identifierade rapport; Q4-guidance är prognos.

Källor: https://www.imo.org/en/mediacentre/hottopics/pages/middle-east-highlighted-incidents.aspx ; https://www.ukmto.org/-/media/ukmto/products/jmic_advisory_update_126_27-dec.pdf ; https://www.reuters.com/world/middle-east/iran-says-seven-tankers-caught-fire-after-hitting-naval-mines-hormuz-2026-12-31/ ; https://portugal.gov.pt/gc25/comunicacao/comunicados/portugal-submete-candidatura-a-gigafabrica-de-inteligencia-artificial ; https://www.dailypress.senate.gov/ ; https://defence24.pl/sily-zbrojne/gripeny-ze-szwecji-nad-polska-gen-nowak-ujawnil-co-zaproponowali-sojusznicy ; https://investors.palantir.com/news-details/2026/Palantir-Reports-Q3-2026-U-S--Comm-Revenue-Growth.
