# FOLKTRIBUNALEN – Daily Editorial Desk

**Datum:** 8 december 2026, 08:14 EET  
**Status:** Researchleverans / Draft  
**Avancerat portföljspår:** Frölunda  
**Arbetsgren:** `research/2026-11-19-frolunda-source-chain-run4`

## 1. Masterplan och huvudartikelkö

- Läste först `REDAKTIONELL_MASTERPLAN.md` på `main` (version 18 november 2026), därefter Draft-versionen i PR #73.
- PR #73:s senaste arbetskontroll är 8 december 2026, 03:21 EET. Den anger PR #71 som enda aktiva huvudartikel, Open/Draft, head `cf40048e1d2b42220d6ab8c379545f5c06efbb4b`.
- PR #71:s aktuella head saknar separat artikelbundet chefredaktörsgodkännande. Endast äldre commit `d7a9d7e907f6e3bccfb2a6e212402ca297d06b7a` har dokumenterat godkännande.
- Nästa huvudartikel är PR #38, Synkronicitetsprotokollet, fortsatt parkerad tills PR #71 har godkänts för exakt aktuell version, publicerats via ansluten adminväg och kontrollerats på publik route.
- Föregående portföljleverans var Cypern, PR #87, 7 december. Föregående leverans angav Frölunda som nästa sidospår. PR #74 återanvänds; ingen ny vinkel eller omstart.

## 2. Dagens leverans – Frölunda

**Rubrik:** Två Frölunda, två kyrklandskap – vad byggnadsregistren kan och inte kan visa

**Ingress:** Riksantikvarieämbetets byggnadsregister ger en mer detaljerad bild av de två Frölundas kyrkplatser. Västra Frölundas nuvarande kyrka ligger på en annan plats än den äldre sockenkyrkan, medan Östra Frölundas kyrka från 1826 står kvar på den medeltida kyrkplatsen. Uppgifterna tillför byggnadshistorisk kontext, men inga nya medeltida ortnamnsbelägg.

Ny evidensnot:
`editorial/evidence-notes/2026-12-08-frolunda-ra-behr-two-church-landscapes.md`

**Klassificering:** Kandidat för senare artikel / kontextuell komplettering till befintligt Frölunda-underlag. Inte nytt ortnamnsbelägg och inte ändring av huvudtesen.

### Källresultat

1. Riksantikvarieämbetets BeBR identifierar Västra Frölunda kyrka på Järnbrott 166:10 i Göteborg. Kringla beskriver den äldre kyrkplatsen omkring en kilometer öster om dagens kyrka, en byggnadsfas färdig 1622 och rivning 1866–1873.
2. BeBR identifierar Östra Frölunda kyrka på Frölunda 1:72 i Svenljunga. Den medeltida kyrkogården/kyrkplatsen ligger vid Ätrans västra strand; nuvarande kyrka uppfördes 1826 på den äldre platsen.
3. Svenska kyrkans lokala sidor bekräftar huvuddragen men är institutionshistoriska sammanfattningar.

Källor:
- https://bebyggelseregistret.raa.se/bbr2/anlaggning/visaHistorik.raa?anlaggningId=21300000002656&page=historik&visaHistorik=true
- https://www.kringla.nu/kringla/objekt?referens=raa%2Fbbr%2F21300000002656
- https://www.kringla.nu/kringla/objekt?referens=raa%2Fbbr%2F21400000217781
- https://bebyggelseregistret.raa.se/bbr2/anlaggning/visaVardering.raa?anlaggningId=21300000018088&page=vardering&varderingParent=ANLAGGNING
- https://www.svenskakyrkan.se/vastra-frolunda-pastorat/vastra-frolunda-kyrka
- https://www.svenskakyrkan.se/kind/ostra-frolunda-kyrka

### Källkritisk gräns

Materialet bevisar inte Frølanda 1436, Frølvnda songh 1402 eller någon av 1313-hänvisningarna. Den dokumenterade ortnamnsbriefen ligger fast:
- Västra: Frølanda 1436 enligt Isof.
- Östra: Frølvnda songh 1402 enligt Isof.
- Två skilda 1313-spår, ej originalkontrollerade.
- Isofs 1886-datering behålls.
- Ingen gudanamnstolkning utan originalstöd.

## 3. Portföljens kontinuitet

Övriga projekt fortsätter enligt masterplanen: Skaga, Storsjö/Cladonia, Cypern, Varna/Svarta havet, Athos/MOmA, Sofia, strategiska råvaror, finans, Libanon, kyrkserien, ODJURET UR DJUPET och Från skrift till storebror. Frölunda behandlas som ett eget ämne enligt den befintliga briefen.

## 4. Hormuz

Ingen ny separat Hormuz-evidensnot skapades i denna körning. Befintliga incidenter hålls åtskilda. Hormuz har inte påverkat portföljvalet.

## 5. Återkommande hyllning

Varje utgåva ska ge plats åt Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; Vasil Ivanov Kunchev, 1837–1873).

Levski-källor:
- https://vlevskimuseum-bg.org/en/documentary-heritage/
- https://www.nationallibrary.bg/levski/

Arkivuppgifter skiljs från hyllning och tolkning. Inga citat tillskrivs utan originalkontroll.

## 6. PR- och driftspärr

- PR #74 var Open/Draft före dagens skrivning; 0 review submissions och 0 inline review threads.
- Dagens evidensnot och logg läggs på samma befintliga Draft-gren.
- PR ska förbli Open/Draft.
- Ingen Ready for review, merge, cherry-pick, main-ändring, deploy, databasändring, frontendändring eller publicering.
- PR #71 och #73 förblir Draft.
- Render Postgres är billing-suspenderad enligt PR #73; kontoägarens billingåtgärd krävs.
- Publik route gav DNS-fel/HTTP 000 i den senaste dokumenterade kontrollen 8 december 03:21 EET.
- Hermes är inte identifierad i senaste dokumenterade inventering.
- Redaktionell adminväg är inte verifierad end-to-end.

## 7. Nästa rotation

Nästa sidospår väljs efter faktisk senaste aktivitet och masterplanens ordning. Storsjö/Cladonia, Athos och övriga kulturarvsspår jämförs mot senaste branch-heads innan nästa val. Huvudartikel #71 förblir ensam aktiv; #38 parkerad.
