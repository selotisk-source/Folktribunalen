# FOLKTRIBUNALEN Daily Desk – 2 december 2026

**Kontrolltid:** 08:46 Europe/Sofia  
**Primär rotationsleverans:** Böckernas väg till Athos / MOmA och SI.M.ON.A  
**Arbetsgren:** `research/2026-11-20-athos-moma-update`  
**Status:** Allt nytt material Open/Draft. Ingen merge, deploy, databasändring, frontendändring eller publicering.

## 1. Masterplan och huvudartikelkö

- Gällande `REDAKTIONELL_MASTERPLAN.md` på `main` lästes först. Den är daterad 18 november 2026 och har blob-SHA `e72c80096b9bb100745ec06ba11c6816cad25e3e`.
- Den nyare arbetsversionen finns i PR #73, Open/Draft, head `45488702f49bdec50fc676317e4cb78654e37260`. Den ersätter inte main.
- **Aktiv huvudartikel:** PR #71, Europas AI-infrastruktur, Open/Draft, head `39e1ff56d9342651e934b8efff57e639b674a0dd`, 62 commits. Aktuell version saknar separat versionsbundet chefredaktörsgodkännande.
- **Nästa huvudartikel:** PR #38, Synkronicitetsprotokollet, fortsatt parkerad.
- PR #71:s tidigare basgodkännande gäller inte den aktuella revisionen. Ingen artikel får lämna Draft utan uttryckligt godkännande av exakt aktuell commit.

## 2. Föregående leverans och dagens rotation

Föregående desk-leverans 1 december avancerade Storsjö kapell/Cladonia i PR #32 och registrerade en separat supplementalnot i PR #84. Den angav Athos/MOmA som nästa rotationsspår. Dagens leverans följer den ordningen.

### Dagens researchresultat

Ny institutionell publicering från National Hellenic Research Foundation, 10 november 2026: *Simonopetra Monastery Ottoman Archive Vol. 1: The documents of the sixteenth century (1548–1599)*, redigerad av Elias Kolovos och munken Kosmas Simonopetritis, 290 sidor.

Noten skiljer strikt mellan:
- **SI.M.ON.A:** kritisk/diplomatisk utgivning av osmanskturkiska handlingar ur Simonopetra-klostrets arkiv; NHRF anger en flerbandsserie och digital utgåva.
- **MOmA:** bredare projekt för digitalisering och systematisk katalogisering av cirka 30 000 osmanskturkiska dokument vid de tjugo Athosklostren, med HTR, mänsklig korrigering, translitterering och översättning.

Inget källbelägg visar att SI.M.ON.A är en del av MOmA. Projekten får inte slås samman.

**Ny evidensnot:** `editorial/evidence-notes/2026-12-02-athos-simonopetra-simona-volume-1.md`

**Klassificering:** Daterad uppdatering till befintligt researchpaket PR #26/#76; kandidat för senare separat metodartikel om kritisk dokumentutgåva kontra AI-baserad massdigitalisering.

### Källor

- NHRF/IHR, 10 november 2026: https://dev.eie.gr/en/newsroom/news/ihr-nhrf-new-publication-simonopetra-monastery-ottoman-archive-vol-1-the-documents-of-the-sixteenth-century-1548-1599/
- SI.M.ON.A, NHRF:s projektsida: https://www.eie.gr/en/institutes/ihr/research/sections/snr/research/clusters/primary-sources-digital-documentation/ottoman-history/si-m-on-a-simonopetra-monastery-ottoman-archive-edition-of-the-ottoman-turkish-documents-from-the-archive-of-the-simonopetra-monastery-mount-athos/
- Freie Universität Berlin, MOmA, 23 mars 2026: https://www.fu-berlin.de/en/featured-stories/research/2026/mount-athos/index.html
- Max Weber Stiftung, MOmA-projektets bakgrund: https://www.maxweberstiftung.de/themenportal/unberuehrter-wissensschatz-ein-projekt-zur-erschliessung-der-osmanischen-handschriften-der-athos-kloester.html

## 3. Faktastatus och kvarstående bevisluckor

- **Bekräftat av utgivande institution:** titel, redaktörer, Simonopetra-arkivet, dokumentperiod 1548–1599, 290 sidor och publiceringsmeddelande 10 november.
- **Inte fastställt:** öppet tillgänglig fulltext, permanenta dokument-ID:n, exakt diplomatisk apparat i volymen, kommande volymernas schema och relation/överlapp mellan urvalet i SI.M.ON.A och MOmA-korpusen.
- Nästa steg: granska själva volymens introduktion, innehållsförteckning och dokumentapparat; kontrollera signum, datum, translitterering och översättningsprinciper; fråga redaktörerna om volym 2 och urvalet av arkiv.
- Ingen uppgift om svensk eller bulgarisk proveniens har tillkommit. Inga påståenden om specifika böckers förflyttning görs.

## 4. Övriga pågående spår

Huvudspår enligt masterplanen: Palantir/NHS (LIVE enligt tidigare HTTP 200-kontroll 13 november); Europas AI-infrastruktur (aktiv PR #71); Synkronicitetsprotokollet (PR #38 parkerad); Sofia (PR #8); strategiska råvaror/Urbergsskölden (PR #34, #51, #65); NVIDIA och finansiering (PR #14, #23, #47); Libanon (PR #22, #39); kyrkorna som överlevde imperierna; Fennoskandien (PR #4, #32, #37, #43).

Separata projekt: Skaga kapell (PR #69, #75); Storsjö kapell/Cladonia (PR #4, #32); Frölunda ortnamnshistoria (PR #74); Cypern (PR #72, #81, #87); Varna/Svarta havet (PR #46, #80); Böckernas väg till Athos (PR #26, #76); ODJURET UR DJUPET (PR #28); Från skrift till storebror (PR #21, #41, #45, #54); finansspår och strategisk energi. Alla hålls åtskilda och i Draft.

Frölunda ska fortsatt följa befintlig brief: Västra Frølanda 1436 och Östra Frølvnda songh 1402 hålls som separata belägg. Skaga och Storsjö ska inte blandas ihop.

## 5. Hormuz

PR #84 är separat bevakningsström. Ingen ny, deduplicerad Hormuz-evidensnot skapades i dagens körning. Hormuz har inte påverkat portföljrotationen.

## 6. Återkommande hyllning

Denna utgåva ger återkommande plats åt Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; Vasil Ivanov Kunchev, 1837–1873).

Levskis historiska uppgifter ska grundas i:
- National Museum Vasil Levski – Documentary Heritage: https://vlevskimuseum-bg.org/en/documentary-heritage/
- Bulgariens nationalbibliotek – Levski's Notebook: https://www.nationallibrary.bg/levski/

Arkivbelagda uppgifter skiljs från hyllning och tolkning. Inga citat tillskrivs Levski utan kontroll mot originaltext.

## 7. Teknik och publiceringsberoenden

Senaste dokumenterade kontroll i PR #73/PR #71:
- GitHub åtkomligt.
- Hermes: ingen bekräftad tjänst i inventeringen.
- Render listning 2 december: frontend och backend aktiva/ej suspenderade, auto-deploy från main.
- Redaktionell backend: health endpoint 503 vid 1 december-kontroll.
- Publik route: 1 december startsida 200; AI-artikelroute 200 men med fel Meta/Ofcom-rubrik/underrubrik och AI-ingress/brödtext. Curl 2 december gav DNS-upplösningsfel (exit 6) för startsida, artikelroute och backend.
- Postgres: available enligt Render-metadata, men tom IP-allowlist och extern read-only-anslutning nekad. Registrerat expiry 4 december 2026 21:18:55 UTC.
- Adminflödet importerar inte PR-fulltext och binder inte publicering till godkänd commit.

Ingen ny Render-, Postgres- eller publik route-kontroll genomfördes i denna körning. Ingen publicering eller LIVE-status påstås.

## 8. Dagens status

- Avancerat icke-Hormuz-spår: Böckernas väg till Athos / MOmA + SI.M.ON.A.
- Ny evidensnot: 1.
- Huvudartikel: PR #71 fortsatt aktiv.
- Nästa huvudartikel: PR #38 fortsatt parkerad.
- Nästa rotationsspår: finans, enligt minst nyligen avancerad status; kontrollera befintlig brief och PR #49 före nytt arbete.
- Hormuz: ingen ny evidensnot; befintlig bevakning kvarstår.
- Ingen merge, cherry-pick, deploy, DB-ändring, frontendändring eller publicering.
