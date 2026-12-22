# FOLKTRIBUNALEN – Daily Desk 16 december 2026

## Aktiv huvudartikel
Europas AI-infrastruktur – PR #71, Open/Draft. Dagens head efter artikel- och evidensuppdatering: `ea32484cb55f7f749d19b799de4ab80b98e377be`. Ingen exakt aktuell versionsapproval; äldre ”Go” gäller endast 3fd648ab3ff197eb7099ff8b9149fdd70a79fa93.

## Dagens leverans
- Artikeltext uppdaterad med EuroHPC-status, ABB:s 15 december-investering och EU-konsultationens avslut.
- Evidensnot skapad: `editorial/evidence-notes/2026-12-16-eurohpc-abb-eu-lombardy.md`.
- Masterplanen uppdaterad på PR #73 Draft-grenen.

## Källstatus
- EuroHPC officiell utlysning Open; Lot 2 anbud 30 december 2026 kl. 17.00 Luxemburg; Lot 1 4 februari 2027 kl. 17.00 Luxemburg. Ingen tilldelning angiven.
- ABB:s 15 december-meddelande: USD 200m i europeisk produktionskapacitet; 110m Frosinone, återstående 90m över sju länder utan landsspecifik fördelning. Reuters återger bolagsledningens 300/90 TWh uppskattning; märk som bolagsuppskattning.
- EU-datacenterkonsultationen stängde 14 december; inga verifierade svarstal/resultat.
- Lombardiets slutliga lagtext/BURL/ikraftträdande ej fastställda.

## Teknik och route
- Frontend och backend Render-tjänster är not_suspended; senaste Live commits 16 nov respektive 4 nov.
- Postgres billing-suspenderad, IP-allowlist tom.
- Tre curl-test 16 december: startsida, AI-route och backend health – DNS exit 6 / HTTP 000 för samtliga.

## Beslut/spärr
PR #71 och #73 förblir Draft. Ingen merge, deploy, databasändring, frontendändring eller publicering. PR #38 förblir parkerad. Nästa huvudartikel får inte starta före exakt versionsbundet godkännande, ansluten adminpublicering och LIVE-kontroll av HTTP-status, rubrik, ingress och fulltext.


---

## Komplettering – 16 december 2026, 08:28 EET

### Föregående sidospår och dagens rotation
Föregående desk avancerade Fennoskandien/markrätt i PR #61. Dagens sidospår är strategiska råvaror, i enlighet med masterplanens huvudspår 5 och den minst nyligen avancerade delen av den etablerade portföljen.

### Dagens leverans – CRMA:s projekt utanför EU
- Ny separat Draft-PR #91: https://github.com/selotisk-source/Folktribunalen/pull/91
- Head: `bcb1d1fca30b3e43adfc656969d706cb7acaf962`; 1 fil, 1 commit, ej mergad.
- Fil: `editorial/evidence-notes/2026-12-16-crma-19-third-country-strategic-projects.md`.
- Kommissionens genomförandebeslut C(2026) 9950, daterat 8 december, erkänner 19 nya strategiska projekt i tredjeländer/OCT. Kommissionen anger 68 fullständiga ansökningar bedömda och fördelningen 7 utvinning, 4 bearbetning, 1 återvinning och 7 integrerade projekt.
- Strategisk projektstatus får inte beskrivas som stängd finansiering, beviljade nationella tillstånd, byggstart, produktion eller bindande leveransavtal.
- PR #65:s kazakstanska tungstenutkast och PR #83:s Skyline/CRMN-separationsnot är separata fall; de har inte slagits samman med C(2026) 9950.
- Källor:
  - https://ec.europa.eu/commission/presscorner/api/files/document/print/en/ip_26_2712/IP_26_2712_EN.pdf
  - https://single-market-economy.ec.europa.eu/document/download/89eadffe-5a18-4923-85ec-95e829a0ad65_en?filename=C_2026_9950_1_EN_ACT_part1_v2.pdf
  - https://single-market-economy.ec.europa.eu/sectors/raw-materials/areas-specific-interest/critical-raw-materials/strategic-projects-under-crma/selected-projects_en
  - https://eur-lex.europa.eu/eli/reg/2024/1252/oj
- Nästa bevissteg: kontrollera bilagorna projekt för projekt; identifiera ägare, råvara, plats, värdekedjesteg, nationella tillstånd, finansiering, planerad kapacitet och offtake-avtal.

### Hormuz – supplemental
- UKMTO Warning 242-26: tidsfördröjd rapport om tankerincident under inbound passage i Hormuz, incident 13 december 19:50 UTC; inga rapporterade personskador eller miljöpåverkan vid varningen. https://www.ukmto.org/-/media/ukmto/products/20261214-ukmto_warning_attack_242-26.pdf
- Reuters 15 december rapporterade att AL KHARSAAH skadades 14 december; Nakilat bekräftade skadan och att besättningen var oskadd. Separata iranska uppgifter om två minträffade tankfartyg är inte oberoende bekräftade. https://www.reuters.com/world/middle-east/lng-tanker-hit-strait-hormuz-iran-says-two-tankers-struck-naval-mines-2026-12-15/
- IMO:s regionala lista anger 163 bekräftade incidenter och 27 dödsfall bland sjöfolk per 15 december; inte en Hormuz-exklusiv totalsiffra. https://www.imo.org/en/mediacentre/hottopics/pages/middle-east-highlighted-incidents.aspx
- UKMTO #242 ska hållas som separat daterad evidens och inte blandas ihop med #241/#240.
- Klassificering: supplemental uppdatering; huvudkö och rotation oförändrade.

### Aktuell kö och projektkontinuitet
- Aktiv huvudartikel: PR #71, Europas AI-infrastruktur, Open/Draft. GitHub-metadata vid 08:28 visar head `8ba87d34d2f8a8ad414517fc50d6701902e30b36`, 7 filer, mergeable=true. Review submissions 0, review threads 0. Ingen exakt aktuell versionsapproval.
- Nästa huvudartikel: PR #38, Synkronicitetsprotokollet, fortsatt parkerad.
- Pågående spår bevaras: Palantir/offentlig makt; AI-infrastruktur; Synkronicitetsprotokollet; Sofia/Serdica; strategiska råvaror/Urbergsskölden; NVIDIA/aktiepant; Libanon; kyrkorna som överlevde imperierna; Fennoskandien; Skaga; Storsjö kapell/Cladonia; Frölunda; Cypern; Varna/Svarta havet; ODJURET UR DJUPET; Böckernas väg till Athos; Från skrift till storebror; Religion, Folket och Tradition.
- Nästa sidospår: Frölunda. Återuppta enbart från dokumenterat ortnamnsbrief; gissa inte vinkeln.

### PR- och driftspärr
- PR #91 Open/Draft, ej mergad; GitHub anger mergeable=false vid skapandet. Ingen rebase eller mergeförberedelse.
- PR #65 och #83 Open/Draft.
- PR #71 Open/Draft; aktuell head saknar separat versionsbundet godkännande.
- PR #73 dokumentationsgren Open/Draft.
- Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering.
- Render Postgres enligt masterplanens kontroll 16 december 08:06: billing-suspenderad, tom IP-allowlist. Frontend/backend not_suspended; senaste registrerade curl-test av startsida, AI-route och backend health gav DNS exit 6 / HTTP 000. Detta är status från tidigare kontroll, inte ett nytt test i denna desk-körning.
- Hermes: ingen tjänst med det namnet i senast inventerade Railway-produktion; extern/separat drift okänd. Ingen ny tillgänglighetskontroll.
- Ingen publik route kontrollerad i denna körning.

### Återkommande hyllningar
Varje utgåva omfattar Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; Vasil Ivanov Kunchev, 1837–1873). Källor:
- https://vlevskimuseum-bg.org/en/documentary-heritage/
- https://www.nationallibrary.bg/levski/
Arkivbelagda uppgifter skiljs från hyllning/tolkning; inga citat utan kontroll mot originaltext.


## Slutkontroll – 16 december 2026, 08:32 EET
- PR #91: GitHub uppdaterad metadata visar Open/Draft, head `bcb1d1fca30b3e43adfc656969d706cb7acaf962`, 1 fil, 1 commit, mergeable=true, merged=false. Evidensfilen hämtades tillbaka och innehållet kontrollerades.
- PR #84: ny UKMTO #242-not skapad och hämtad tillbaka. Head `fc80f8dca27d3b48f4a46c586b11c0b3eea23a8c`, 9 filer, 9 commits, Open/Draft, merged=false. GitHub anger mergeable=false; orsak ej fastställd. Ingen rebase eller konfliktlösning.
- PR #71: Open/Draft, aktuell head `8ba87d34d2f8a8ad414517fc50d6701902e30b36`, 89 commits, 7 filer, mergeable=true. Review submissions 0 och review threads 0. Aktuell head saknar separat versionsbundet chefredaktörsgodkännande.
- PR #73: Open/Draft, aktuell head efter dagens desk-logg `70d3c75a44cdbd1526819716f3b714bca8f43573`, mergeable=false. Ingen rebase eller mergeförberedelse.
- UKMTO #242 original-PDF identifierad: https://www.ukmto.org/-/media/ukmto/products/20261214-ukmto_warning_attack_242-26.pdf. Händelsen är daterad 13 december 19:50 UTC och gäller inbound tankerincident i Hormuz; inga rapporterade personskador eller miljöpåverkan vid varningen. Fartygsidentitet och orsak saknas.
- IMO:s sida vid denna körnings webbsökning visade 163 bekräftade regionala incidenter och 27 dödsfall bland sjöfolk per 15 december; den är regional och får inte beskrivas som Hormuz-exklusiv.
- Nya sökresultat om UKMTO #246 gäller en illegal boarding i Internationally Recommended Transit Corridor söder om Jemen, inte Hormuz; hålls utanför Hormuz-bevakningen. Sekundär tidslinje listar #245 och #247 den 15 december men originalvarningarna har inte hämtats i denna körning; ingen evidensnot skapad utan primärkälla.
- Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering. Ingen publik route eller HTTP-status testades i denna körning.
