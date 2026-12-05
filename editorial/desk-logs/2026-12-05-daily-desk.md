# Daily Desk – 5 december 2026

**Leverans:** Varna/Svarta havet – undervattenskulturarv, digital dokumentation och regionala risker.  
**Arbetsstatus:** Draft only. Inga merge-, deploy-, DB-, frontend- eller publiceringsåtgärder.

## Kontinuitet och huvudkö
- Masterplan på `main` lästes först: version 18 november 2026. Senaste kompletterade arbetsversion finns i PR #73, Draft, head `d9ee975803e0b61c0e0a428468c5d043bd9a7df7`, daterad 5 december 03:10 EET.
- Aktiv huvudartikel: PR #71, Europas AI-infrastruktur, Open/Draft. Aktuell head `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93`. Endast äldre commit `d7a9d7e907f6e3bccfb2a6e212402ca297d06b7a` har dokumenterat versionsbundet godkännande.
- Nästa huvudartikel: PR #38, Synkronicitetsprotokollet, fortsatt parkerad.
- Föregående dags leverans: Skaga kapell, PR #69, evidensnot om Johanneshuvudet/Wilskman och källkritik, 4 december. Den leveransen bevaras.
- Dagens sidospår: Varna/Svarta havet, befintlig PR #80. Senaste tidigare konkreta leverans var 24 november; därmed ett av de minst nyligen avancerade geografiska spåren.

## Dagens arbete
1. Skapade en separat provenance-länkad evidensnot om konferensen Widening the Big Blue Horizon 3–4 december, Prahovs attribuerade riskuttalanden och NAIM-BAS utställningen.
2. Skapade denna desk-logg.
3. Uppdaterade PR #80:s beskrivning med dagens leverans och bevisluckor.
4. PR #80 förblev Open/Draft. Ingen ny artikel-PR skapades.

## Klassificering
- BCThubs konferens 3–4 december: daterad uppdatering till befintligt Varna-research.
- Prahovs uttalanden om trålning, stormar, krig, minor och drönare: kandidat för senare artikel; attribuerat expertuttalande, konkreta incidenter/platser ej verifierade.
- NAIM-BAS-utställningen: kandidat för senare artikel om publik förmedling av arkeologisk forskning; utställning i Sofia, inte Varna.
- BTA 30 november: förhandsrapport om samma konferens, deduplicerad mot evenemanget; ingen separat händelsenot.

## Källor
- https://bcthubs.eu/conference2026/
- https://www.bta.bg/bg/news/lik/1257836-mezhdunarodna-konferentsiya-za-opazvane-na-podvodnoto-kulturno-nasledstvo-shte-s
- https://www.maritime.bg/159082/
- https://naim.bg/en/content/news/600/857/1615/

## Ongoing portfolio
- Huvudartikel 2: Europas AI-infrastruktur, PR #71.
- Nästa huvudartikel: Synkronicitetsprotokollet, PR #38.
- Skaga: PR #69/#75; senaste leverans 4 december.
- Frölunda: PR #74; Västra Frølanda 1436 och Östra Frølvnda songh 1402 hålls åtskilda.
- Cypern: PR #72/#81/#87; Palaipafos, Geroskipou, Nea Pafos, Kungagravarna, Commandaria och Larnaca.
- Varna/Svarta havet: PR #80; Karon Limen, Shabla, Odessos, Djanavara, BETUL 8 och WFP-noten hålls åtskilda.
- Athos: PR #76 och #26; MOmA och SI.M.ON.A är separata projekt.
- Finans: PR #49, RWE–KKR/Vanguard.
- Strategiska råvaror: PR #34/#51/#65.
- Storsjö/Cladonia: PR #4/#32, fastighets- och rättighetsgranskning.
- Sofia: PR #8/#77.
- Libanon: PR #22/#39/#82.
- ODJURET UR DJUPET: PR #28/#78.
- Från skrift till storebror: PR #21/#41/#45/#54.
- Kyrkorna som överlevde imperierna, Religion/Folket/Tradition och övriga kulturspår fortsätter i researchbanken.

## Hormuz
Ingen ny Hormuz-not skapades i dagens körning. Befintlig bevakning i PR #84/#79/#53 är separat från Svartahavsnoterna och har inte påverkat rotationsbeslutet.

## Återkommande hyllning
Varje utgåva ska ge plats åt Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; Vasil Ivanov Kunchev, 1837–1873). Levski-underlag:
- https://vlevskimuseum-bg.org/en/documentary-heritage/
- https://www.nationallibrary.bg/levski/
Arkivbelagda uppgifter skiljs från hyllning och tolkning; inga citat utan originalkontroll.

## Tekniska beroenden
- GitHub åtkomligt; dagens filer ska läsas tillbaka efter skrivning.
- Hermes: ingen bekräftad tjänst i senaste dokumenterade inventering.
- Render: frontend/backend tidigare listade aktiva; ny status ej kontrollerad i denna körning.
- Postgres: PR #71/73:s senaste status 5 december anger suspenderad av billing och tom IP-allowlist. Ingen databasanslutning eller skrivning.
- Publika routes: senaste kontroll 5 december gav DNS-fel/HTTP 000 för startsida, AI-route och backend health.
- Redaktionell admin: ingen verifierad commit-bunden import/publicering.
- Ingen publicering får påstås utan ny HTTP-kontroll av publik artikelroute.

## PR-spärr
PR #80 ska förbli Draft. Ingen Ready for review, merge, cherry-pick, deploy, DB-ändring, frontendändring eller publicering. PR #71 och #73 förblir Draft. Öppna PR-listan kontrolleras för Draft-status; eventuella PR utanför Draft ska återställas och dokumenteras.
