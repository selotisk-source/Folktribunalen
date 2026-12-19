# Daglig redaktionskontroll – 3 december 2026, 08:23 EET

## Leverans
Masterplanen uppdaterades i PR #73 med commit `a1d09bf38e40674937a9683986a5a62c2aec4f2e`. PR #73 är fortsatt Open/Draft. Ingen ändring på main.

## Ny primärkontroll: EuroHPC
EuroHPC:s officiella utlysningssida öppnades direkt 3 december och visar status Open. Uppdateringen 25 november anger:
- Lot 2: 30 december 2026 kl. 17.00 Europe/Luxembourg.
- Lot 1: 4 februari 2027 kl. 17.00 Europe/Luxembourg.
- Frågor om Lot 2 senast 9 december.
- Tidigare draft och inlämnade anbud i gamla systemet ska återskapas via nya länkar.
Ingen tilldelning/vald konsortiegrupp anges. Tidigare 3 december-deadline för Lot 2 är supersederad.
Primärkälla: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
Oberoende bekräftelse: Agence Europe 27 november https://agenceurope.eu/en/bulletin/article/13991/24/ai-gigafactories-eurohpc-postpones-tender-submission-deadline-to-30-december

## Nyhetsbevakning
- Polen/Palantir: polska försvarsministeriet bekräftar avtal med Palantir Technologies Poland undertecknat 27 november. Reuters anger ca 300 miljoner USD över fem år enligt försvarsministern. Ekonomiska villkor attribueras; tekniska åtkomst- och exitvillkor återstår. Primärkälla: https://www.gov.pl/web/obrona-narodowa/wojsko-polskie-siega-po-nowoczesne-i-sprawdzone-technologie-wykorzystujace-sztuczna-inteligencje ; Reuters: https://www.reuters.com/technology/poland-signs-contract-with-palantir-worth-300-mln-over-5-years-2026-11-27/
- Hormuz: Reuters 2 december återger iranska myndigheters påståenden om tankfartyg som träffats av minor; incidentöverlappning och fartygsidentiteter är oklara. Behandla som partsuppgifter tills UKMTO/JMIC/IMO och fartygsdata matchats. https://www.reuters.com/world/middle-east/iran-says-tanker-catches-fire-after-hitting-sea-mine-strait-hormuz-2026-12-02/
- Financial Times 3 december rapporterar dubbla ship-to-ship-överföringar och återger Braemar-uppskattningar; attribuera till källan och använd inte som officiell trafikstatistik. https://www.ft.com/content/cf799476-1678-4af3-a8a5-6c8cedb4cf0a

## PR-status
- #71 AI-infrastruktur: Open/Draft, head `e08fd4dca2e1874b27eac20450554d3a9c82d02c`, 66 commits. Artikeltext `bdd6453514d0fdb2fb263493b851a3e74b0565d6`. Endast tidigare godkänd commit `d7a9d7e907f6e3bccfb2a6e212402ca297d06b7a`; aktuell head kräver separat godkännande.
- #73 masterplan: Open/Draft; dagens masterplancommit `a1d09bf38e40674937a9683986a5a62c2aec4f2e`.
- #38 Synkronicitetsprotokollet: Open/Draft, parkerad.
- Review submissions och inline review threads för #71 och #73: tomma listor i kontrollen.
- Övriga research-PR: #74, #76, #77, #78, #80, #81, #82, #83, #84, #85, #87 kvar som sidospår/Draft.

## Artikel 2
Artikeltexten i PR #71 innehåller redan korrekt EuroHPC-tidsplan från 25 november. Dossiern har också notering om 30 december/4 februari och en ny kontrollrad daterad 3 december. Ingen ytterligare ändring av artikeltext behövdes i denna körning. Öppen faktapunkt: hämta slutlig antagen Lombardiet-lagtext och BURL-publicering; kommissionsredogörelsen PDL 219 är inte slutlig lag.

## Teknik
Senaste route-test 3 december 03:06 EET gav DNS exit 6 för startsida, AI-route och backend health. Tidigare HTTP 1 december: startsida 200, AI-route 200 med felaktig Meta/Ofcom-rubrik kopplad till AI-ingress/brödtext, backend health 503. Render metadata 3 december: frontend/backend aktiva, auto-deploy från main; Postgres available men `ipAllowList=[]`, SELECT 1 nekades; registrerad utgång 4 december 2026 21:18:55 UTC. Frontend använder statiska arrayer i `src/app.js`; adminimport med commitbunden publicering är inte påvisad.

## Arbetsordning
1. Slutför Lombardiets slutliga lagtext/BURL-kontroll och dossierns sista källjämförelse.
2. Lägg aktuell PR #71-head i chefredaktörens godkännandekö och behåll Draft.
3. Återställ DNS/backend och Postgres-åtkomst samt hantera databasens utgång.
4. Efter separat godkännande av exakt commit: använd redaktionens adminväg och kontrollera HTTP-status, rubrik, ingress och fulltext.
5. Först därefter startas PR #38.

## Återkommande hyllning
Gutenberg, Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (1837–1873). Levski-källor: https://vlevskimuseum-bg.org/en/documentary-heritage/ och https://www.nationallibrary.bg/levski/.
