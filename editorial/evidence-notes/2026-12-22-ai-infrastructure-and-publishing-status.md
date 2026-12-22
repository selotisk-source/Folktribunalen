# Evidensnot – 22 december 2026 – AI-infrastruktur och publiceringsstatus

## Offentliga källor kontrollerade 22 december

- **EuroHPC JU:** utlysning EUROHPC-2026-CEI-AIGF-01 fortsatt Open. Lot 2: 30 december 2026 kl. 17.00; Lot 1: 4 februari 2027 kl. 17.00, Luxemburg-tid. Ingen tilldelning/vinnare visas. https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
- **EU-kommissionen:** datacenterkonsultationen stängde 14 december 2026. Förslag om minimiprestanda planeras Q2 2027; ännu inte gällande minimikrav. https://energy.ec.europa.eu/news/minimum-performance-standards-data-centres-europe-public-consultation-launched-2026-09-21_en ; https://energy.ec.europa.eu/topics/energy-efficiency/energy-efficiency-targets-directive-and-rules/energy-efficiency-directive/energy-performance-data-centres_en
- **Svenska kraftnät:** förtydligandet 15 december preciserar att restriktionen gäller vissa besked och väsentliga avtalsändringar för enskilda elanvändare med minst 50 MW till 30 juni 2027. Utredningar fortsätter, signerade avtal påverkas inte, ny elproduktion omfattas inte och myndigheten säger att den inte prioriterar branscher. Detta är inte ett generellt anslutningsstopp. https://www.svk.se/press-och-nyheter/nyheter/elmarknad-allmant/2026/fortydliganden-om-vad-beslutet-om-restriktiv-hanteringen-av-stora-elanslutningar-innebar
- **Vasil Levski:** National Museum Vasil Levski redovisar färre än 200 dokumentenheter skrivna eller undertecknade av Levski; Nationalbibliotekets digitala projekt presenterar hans anteckningsbok. Arkivfakta hålls åtskilda från hyllning; inga citat tillskrivs utan kontroll mot originaltext. https://vlevskimuseum-bg.org/en/documentary-heritage/ ; https://www.nationallibrary.bg/levski/

## GitHub-status

- **PR #71:** Open / Draft, inte mergad; aktuell head efter 22 december-uppdateringen `eb66f9b92709079bf64c4270b0da25f5ae47ce21`, 99 commits, 11 filer, mergeable=false vid senaste hämtning. Äldre versionsbundet godkännande gäller endast `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93`. Ny artikelnot införd i befintligt komplett utkast; inga review submissions eller inline review threads har påvisats. Ingen merge, rebase, deploy eller publicering.
- **PR #73:** Open / Draft, inte mergad; före denna dokumentationsuppdatering head `9ee6056899e5df2cd49cd983e9d929173ba7989f`, 198 commits, 37 filer, mergeable=true. Denna evidensnot och masterplanstillägg ligger endast i Draft-grenen.
- **main:** ingen ändring utförd i denna körning.

## Render och route

- Frontend `folktribunalen` är `not_suspended`; senaste Live-deploy i aktuell lista är 16 november 2026, commit `a43f1579058824a36ccad6245d4616551505431e`, med meddelandet “Set Meta Ofcom as current lead story”. AI-infrastrukturdeployen `0df0bf37902287b6bab130d727ec1b862a7bb262` är deaktiverad.
- Backend `folktribunalen-editorial` är `not_suspended`; senaste Live-deploy är 4 november 2026, commit `6a835783553565f239864a9da7160d9f79f692b2`.
- Ny Postgres `folktribunalen-editorial-db`, ID `dpg-dcjj65l6e07s73d630eg-a`, är `available`, Free, Frankfurt, PostgreSQL 18; registrerat utgångsdatum 19 januari 2027. Databasens IP-allowlist är tom. Ingen allowlist-, miljövariabel-, schema- eller databasändring har gjorts.
- Direkt curl 22 december mot `https://folktribunalen.onrender.com/`, `https://folktribunalen.onrender.com/#/artikel/europas-ai-infrastruktur` och `https://folktribunalen-editorial.onrender.com/api/health` gav DNS-fel, curl exit 6 och HTTP 000. Ingen route eller sidtext kunde kontrolleras LIVE.
- Publiceringsvägens kända kodproblem kvarstår: statisk hårdkodad artikeldata, adminens relativa API-anrop mot fel origin och avsaknad av bindning mellan exakt godkänd GitHub-commit och publicerad artikelversion. Ingen kodändring har gjorts.

## Redaktionell spärr

Huvudspår 2 – Europas AI-infrastruktur – är fortsatt enda aktiva huvudartikel. PR #38 Synkronicitetsprotokollet är parkerad. Ingen huvudartikel startas därefter förrän exakt aktuell PR #71-version godkänts separat av chefredaktören, förts via ansluten adminväg och den publika route:n kontrollerats med HTTP-status, korrekt rubrik, ingress och fulltext.