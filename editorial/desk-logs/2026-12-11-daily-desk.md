# Daily Desk – 11 december 2026

**Status:** research- och dokumentationsleverans i befintliga Draft-grenar. Ingen ny huvudartikel startad.

## Aktiv huvudartikel: Europas AI-infrastruktur (PR #71)
Dagens uppdatering till artikeltext och dossier dokumenterar:
- EuroHPC-utlysningen är fortfarande Open.
- Lot 2:s frågefrist passerade 9 december 2026.
- Lot 2:s anbudsfrist kvarstår 30 december 2026 kl. 17.00 (Europe/Luxembourg).
- Lot 1:s anbudsfrist kvarstår 4 februari 2027 kl. 17.00.
- EU-kommissionens konsultation om minimiprestandastandarder för datacenter stänger 14 december 2026 kl. 23.59 CET; ett lagstiftningsförslag planeras till Q2 2027.
- Ingen offentlig tilldelning eller bekräftelse på inlämnat anbud från AI Gigafactory Northern identifierad.

Aktuell PR #71-head efter dagens uppdatering: `526309fafa032a0962c893b41e18e86625210754`. Den tidigare uttryckliga versionsbundna ”Go”-markeringen gäller endast `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93`. Dagens head är inte godkänd och ska förbli Draft.

## Nyhetsbevakning
### Hormuz och sjöfarten
IMO:s officiella register anger 156 bekräftade incidenter och 26 dödsfall bland sjöfolk per 10 december 2026. Listan omfattar flera händelser i Hormuzsundet och angränsande vatten i Omanbukten/Fujairah/Dibba. Håll geografin korrekt: inte alla registrerade incidenter är i själva sundet. UKMTO #231, #232 och #233 är separata händelser 5 december och får inte sammanblandas.

### USA:s kongress
NPR:s AP-resultattavla, uppdaterad 10 december, visar tillträdande representanthus 260 D / 173 R och senat 54 D plus två oberoende som grupperar sig med D / 44 R. Detta gäller 120:e kongressen från 3 januari 2027. Den sittande kongressen behåller republikanska majoriteter fram till dess. Reuters rapporterade 10 december en omröstning i representanthuset 213–208 om en resolution som söker avsluta Iran-kriget utan fortsatt kongressauktorisation; det är en händelse i den avgående kongressen.

### Palantir
Palantirs Q3 2026-resultatrapport anger 2,313 miljarder USD i kvartalsintäkter, 96 % tillväxt år över år. Separera bolagets GAAP-resultat från justerade mått och amerikansk kommersiell vägledning från offentlig sektor. Ingen ny verifierad uppgift om faktisk pantsättning av NVIDIA-aktier har identifierats.

### Gripen över Polen
Försvarsmaktens publicering 20 november beskriver en nattlig Gripen-insats efter upptäckt av oidentifierade objekt, flera följda mål och misstänkta luftrumskränkningar. Den fastställer inte att samtliga objekt var fientliga eller att någon nedskjutning skedde.

## Publiceringsspärr
Render kontrollerades 11 december i My Workspace: frontend `folktribunalen` och backend `folktribunalen-editorial` är `not_suspended` och auto-deploy från `main`; Postgres `folktribunalen-db` är `suspended` med `suspenders=[billing]`, tom IP-allowlist och utgångsmarkering 4 december 2026 21:18:55 UTC. Detta blockerar DB/admin-publiceringskedjan. Publik startsida och backend `/api/health` gick inte att öppna via webbkällkontrollen; ingen HTTP-status fastställd. Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller LIVE-publicering har utförts. PR #38 förblir parkerad tills PR #71 har separat godkännande av exakt aktuell commit, publicerats via ansluten adminväg och kontrollerats LIVE med korrekt HTTP-status, rubrik, ingress och fulltext.

## Källor
- EuroHPC JU: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
- EU-kommissionen: https://energy.ec.europa.eu/resources/consultations_en
- IMO: https://www.imo.org/en/mediacentre/hottopics/pages/middle-east-highlighted-incidents.aspx
- UKMTO: https://www.ukmto.org/recent-incidents
- Palantir IR: https://investors.palantir.com/news-details/2026/Palantir-Reports
- NPR/AP: https://apps.npr.org/2026-election-results/
- Reuters: https://www.reuters.com/world/us/us-house-backs-resolution-seeking-end-iran-war-2026-12-10/
- Försvarsmakten: https://www.forsvarsmakten.se/en/contact/press-and-media/swedish-jas-gripen-in-allied-air-defence-oper/
