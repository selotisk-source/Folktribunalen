# FOLKTRIBUNALEN – Daily Desk
## 5 december 2026, 08:55 EET

### Aktiv huvudartikel
**Vem bygger Europas AI-infrastruktur – och vem betalar elräkningen?**
- PR #71: Open / Draft.
- Aktuell head: `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93`.
- 70 commits, 2 filer, mergeable=true.
- Komplett utkast och dossier finns; aktuell version saknar separat chefredaktörsgodkännande.
- Endast äldre commit `d7a9d7e907f6e3bccfb2a6e212402ca297d06b7a` har dokumenterat godkännande.

### Officiell upphandling
EuroHPC-sidan kontrollerad 5 december: status Open. Lot 2: 30 december 2026 kl. 17.00; frågor senast 9 december; Lot 1: 4 februari 2027 kl. 17.00. Inga tilldelningar identifierade.
https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en

### Hormuz / sjöfart
- UKMTO #230, 4 december: tankerbrand i maskinrummet 9 NM öster om Fujairah; orsak obekräftad; några besättningsmedlemmar skadade; ingen miljöpåverkan rapporterad vid publicering.
- UKMTO #229, 2 december: separat verifierad rapport om LNG-tanker träffad av okänt projektilföremål under utgående passage genom Hormuz; besättningen säker; skade- och miljöbedömning okända.
- AIS-aggregatorn hormuz.now visar 0 AIS-synliga kommersiella passager hittills 5 december 00:24 UTC; dagen ofullständig, AIS mörkläggning kan ge underskattning. Skriv inte att sundet är stängt.
Källor: https://www.ukmto.org/recent-incidents · https://www.ukmto.org/-/media/ukmto/products/20261202-ukmto_warning_229-26.pdf · https://hormuz.now/traffic/2026-12-05

### Palantir
Palantirs newsroom visar Q3 2026-resultatet 2 november som senaste kvartalsresultat. 1 december-pressmeddelandet gäller FIS-samarbete, inte ett nytt kvartal.
https://www.palantir.com/newsroom/press-releases

### Gripen över Polen
Försvarsmaktens 20 november-redogörelse: svenska Gripen, polska F-16 och nederländskt tankflyg deltog efter upptäckt av oidentifierade objekt. Misstänkta luftrumskränkningar ska inte beskrivas som identifierade fientliga flygplan.
https://www.mynewsdesk.com/forsvarsmakten/pressreleases/swedish-jas-gripen-in-allied-air-defence-operations-over-poland-3479554

### Render – blockerare
- Postgres `folktribunalen-db` är suspended av `billing`, free-plan, expiresAt 4 december 2026 21:18:55 UTC, IP allowlist tom.
- Databasen kan inte återupptas via resume-åtgärd när suspender är billing; kontots billing/plan måste rättas i Render Dashboard.
- Frontend och backend är ej suspenderade och auto-deployar från main.
- Senaste statiska Live-deploy 16 november, commit `a43f1579058824a36ccad6245d4616551505431e`; backend Live 4 november, commit `6a835783553565f239864a9da7160d9f79f692b2`.
- Curl 5 december 03:09 EET: DNS exit 6 / HTTP 000 för startsida, AI-route och backend health.
- Ingen SQL, DB-write, merge, deploy, frontendändring eller publicering.

### Portfölj
1. Palantir/offentlig makt – LIVE-huvudartikel; Polen-granskning separat tillägg.
2. Europas AI-datacenter – aktiv huvudartikel, PR #71.
3. Synkronicitetsprotokollet – PR #38 parkerad.
4. Sofia – staden under staden – PR #77 research.
5. Strategiska råvaror – PR #83 research.
6. NVIDIA/aktiepant – PR #14, #23, #47 research.
7. Libanons kristna historia – PR #82 och äldre delutkast.
8. Kyrkorna som överlevde imperierna – huvudartikel återstår.
9. Fennoskandien – PR #61 och delcase.

Separata projekt: ODJURET UR DJUPET (#78), Cladonia/Storsjö kapell (#4, #32), Skaga kapell (#69, #85), Böckernas väg till Athos (#26, #76), Från skrift till storebror (#21, #41, #45, #54), Hormuz (#84), Cypern/Larnaca (#87), Frölunda (#74), Varna/Svarta havet (#80).

### Återkommande hyllning
Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; 1837–1873). Levski-underlag: https://vlevskimuseum-bg.org/en/documentary-heritage/ och https://www.nationallibrary.bg/levski/. Inga citat utan kontroll mot original.

### PR-spärr
PR #71 och #73 förblir Open / Draft. Inga review submissions för #71/#73. Ingen artikel får mergas, deployas eller publiceras före separat godkännande av exakt commit. Nästa huvudartikel får inte starta förrän artikel 2 är godkänd, publicerad via admin och kontrollerad LIVE med korrekt HTTP-status, rubrik, ingress och fulltext.
