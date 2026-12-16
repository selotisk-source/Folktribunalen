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
