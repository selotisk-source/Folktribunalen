# FOLKTRIBUNALEN – Daily Desk-logg, 9 december 2026

**Status:** DRAFT / intern redaktionell logg  
**Basgren:** `main` @ `60cc7b9634ccab0f54f7d8526553bf66426a986e`  
**Leveransgren:** `research/2026-12-09-frolunda-and-hormuz-desk`  
**Ingen merge, deploy, databasändring, frontendändring eller publicering har utförts.**

## 1. Masterplan, aktiv huvudartikel och godkännandekö

Masterplanen `REDAKTIONELL_MASTERPLAN.md` hämtades från aktuell standardgren. Filens översta arbetskontroll är daterad 18 november och är därför äldre än de senare versionsnoteringarna på PR #71. Den har inte ändrats eller behandlats som en aktuell statuskälla utan jämförelse mot GitHub.

- **Aktiv huvudartikel:** huvudspår 2 – *Europas AI-infrastruktur*, PR #71.
- **PR-status kontrollerad mot GitHub:** Open / Draft; inte mergad.
- **Versionsbundet godkännande:** PR-historiken dokumenterar chefredaktörens ”Go” för exakt head `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93`. GitHubs aktuella API-head är `cf40048e1d2b42220d6ab8c379545f5c06efbb4b`. Den aktuella headen är alltså senare än den uttryckligen godkända versionen och omfattas inte av det godkännandet. PR #71 ska förbli Draft.
- **Nästa huvudartikel:** huvudspår 3 – *Synkronicitetsprotokollet*, PR #38. Fortsatt parkerad tills artikel 2 har hanterats via redaktionens adminväg och den publika route:n kontrollerats med rätt rubrik, ingress och fulltext.
- **Föregående sidospårsarbete:** 6 december Sofia/Samuil; 7 december Cypern, inklusive Hala Sultan Tekke och Larnaca. PR #87 är den senaste identifierade Cypernleveransen. PR #81:s dokumenterade rotationsnot pekar därefter ut Frölunda.

## 2. Dagens primära rotation – Frölunda

**Spår avancerat:** Frölunda – ortnamnshistoria.

Leveransen är ett kompletterande researchpaket, inte en ny huvudartikel. Det återanvänder inte 16 november-notens slutsatser som om de vore nya. Nytt material:
- OGB III (1932), s. 32: den utökade beläggserien för Västra Frölunda, inklusive 1496 och 1500-talets alternativa former.
- OGB:s uttryckliga reservation kring 1313-formen: ”trol. detta; avskr.”
- OGB:s äldre diskussion av -landa/-lunda och de två möjliga förlederna, jämförd med Isofs nuvarande standardtolkning.
- OGB:s uppgift om Kungl. brev 17 april 1885 och namnbruk från 1886.
- Isofs metodbeskrivning av belägg, uttalsuppteckningar och litteraturhänvisningar.

**Leverans:** `editorial/research/2026-12-09-frolunda-name-evidence.md`  
**Separat evidensnot:** `editorial/evidence-notes/2026-12-09-hormuz-ukmto-236-237-imo-155.md`

## 3. Rotation och portfölj

- **Frölunda** valdes eftersom det är det minst nyligen avancerade spåret i den dokumenterade geografiska sidospårsrotationen efter Cypernleveransen 7 december.
- **Nästa sidospår i rotationen:** Varna/Svarta havet, därefter Skaga/övrigt kulturarv enligt faktisk senaste leveransstatus.
- **Huvudartikelordningen ändras inte.** PR #38 aktiveras inte.
- **Hormuz:** endast en supplemental evidensnot har skapats. Den innehåller UKMTO 236-26, 237-26 och IMO:s registeruppgift per 8 december. Den påverkar inte rotationen. UKMTO 238-26 gäller Jemen och klassas inte som Hormuz.
- Övriga etablerade spår – Skaga, AI/infrastruktur, Frölunda, Cypern, Varna/Svarta havet, strategiska råvaror, finans, kyrkor, Libanon, Sofia och Athos-serien – hålls separata.

## 4. Återkommande hyllning i varje utgåva

Kommande utgåvor ska fortsätta ge återkommande plats åt Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och **Vasil Levski (Васил Левски; Vasil Ivanov Kunchev, 1837–1873)**. Levski-delen ska grunda sig i:
- National Museum Vasil Levski – Documentary Heritage: https://vlevskimuseum-bg.org/en/documentary-heritage/
- Bulgariens nationalbibliotek, Levski's Notebook: https://www.nationallibrary.bg/levski/

Arkivbelagda uppgifter ska skiljas från hyllning och tolkning. Inga citat tillskrivs Levski utan kontroll mot originaltext.

## 5. Källor och faktastatus

**Frölunda**
- **Primär/auktoritativ referens:** Isof, *Ortnamnen i Göteborgs och Bohus län*, III (1932), s. 27 och 32: https://isof.diva-portal.org/smash/get/diva2%3A1091314/FULLTEXT02.pdf
- **Auktoritativ metodkälla:** Isof, Ortnamnssamlingar: https://www.isof.se/namn/ortnamn/vara-ortnamnssamlingar/ortnamnssamlingar
- **Auktoritativ metodkälla:** Isof, vägledning Gamla ortnamnsregistret: https://www.isof.se/namn/ortnamn/vara-ortnamnssamlingar/ortnamnsregistret/vagledning-gamla-ortnamnsregistret
- **Modern standardtolkning:** Isofs *Svenskt ortnamnslexikon*, Västra Frölunda och Fagered–Förslöv: https://www.isof.se/namn/ortnamn/sol/ortnamnslexikon/vad-vaxjo och https://www.isof.se/namn/ortnamn/sol/ortnamnslexikon/fagered-forslov
- **Sekundär kulturhistorisk källa:** Göteborgs Stadsmuseum, Rapport 13 (1999): https://carlotta.goteborgsstadsmuseum.se/carlotta/web/image/blob/1154083/Kyrkog%C3%A5rdsrapport%2B13.pdf

**Hormuz**
- **UKMTO:** https://www.ukmto.org/recent-incidents
- **IMO:** https://www.imo.org/en/mediacentre/hottopics/pages/middle-east-highlighted-incidents.aspx

## 6. Tekniska och redaktionella beroenden

- **GitHub:** åtkomst fungerade. `main`-head kontrollerad till `60cc7b9634ccab0f54f7d8526553bf66426a986e`. Dagens research ligger på separat branch och Draft-PR.
- **PR-spärr:** ny PR skapas direkt som Draft. Ingen Ready for review-status, merge, cherry-pick, deploy, DB-ändring eller frontendändring.
- **Hermes:** ingen Hermes-funktion eller åtkomst användes i denna körning; tillgängligheten är inte testad.
- **Render/admin/backend/Postgres:** ingen ny åtkomstkontroll gjordes i denna körning. Senast dokumenterade status i PR #71:s historik är Postgres billing-suspenderad, tom IP-allowlist och misslyckad DNS/HTTP 000-kontroll 7 december. Detta är historik, inte en ny teknisk kontroll.
- **Publik route:** inte kontrollerad i denna körning. Ingen artikel får beskrivas som LIVE på grundval av GitHub-merge eller PR-status.

## 7. Nästa konkreta bevissteg

1. Hämta originaldiplomet bakom SD 3,146 och kontrollera 1313-formens identitet.
2. Kontrollera Styffe, *Unionsurkunder* III, s. 142, för 1436 och 1496.
3. Hämta Kungl. brevet 17 april 1885.
4. Fortsätt nästa geografiska sidospår med Varna/Svarta havet utan att slå ihop dess undervattensarkeologi med sjöfartssäkerhetsbevakningen.
5. Håll PR #71 Draft och avvakta separat godkännande av exakt aktuell head samt fungerande admin-/route-kontroll.
