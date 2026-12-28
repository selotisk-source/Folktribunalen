# Daily Desk – 28 december 2026, 08:47 EET

## Aktiv huvudartikel 2 – Europas AI-infrastruktur

- PR #71 direktkontrollerad via GitHub: Open / Draft, merged=false. Head efter dagens evidensnot: `356a4119c55623eabbdf9a4545ee503d3974fa32`; 109 commits; 13 ändrade filer; mergeable=false.
- Ny evidensnot `editorial/evidence-notes/2026-12-28-eurohpc-ai-factories-vs-gigafactories.md` skapad och återläst. Commit `356a4119c55623eabbdf9a4545ee503d3974fa32`; blob `0bad74d5696cb485d177fdcffd2d18d170197d9c`.
- EU-kommissionens AI Factories-sida (uppdaterad 25 november) anger 19 AI Factories och 13 Antennas. Dessa hör till AI Factory-programmet och ska inte blandas ihop med den separata 2026-upphandlingen om upp till sju AI Gigafactories.
- EuroHPC:s officiella utlysning är fortsatt Open. Lot 2: 30 december 2026 kl. 17.00 Europe/Luxembourg. Lot 1: 4 februari 2027 kl. 17.00. Ingen tilldelning visas. Anbud hanteras konfidentiellt; Open-status visar inte vilka konsortier som lämnat in anbud.
- Primärkällor: https://digital-strategy.ec.europa.eu/en/policies/ai-factories ; https://www.eurohpc-ju.europa.eu/ai-factories_en ; https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en ; Tender Specifications v3 https://ec.europa.eu/info/funding-tenders/opportunities/portal/screen/opportunities/tender-details/docs/bc712395-692d-41ab-aa25-8e254ae86eb2-CN/CfT%20AIGF%20-%20Tender%20Specifications%20v3_V2.pdf .
- Oberoende kontext: Reuters 31 augusti 2026 om LUMI-AI/Bull: https://www.reuters.com/world/europe/europe-expands-ai-computing-network-with-390-million-order-frances-bull-2026-08-31/ ; Agence Europe 27 november om Lot 2-fristens förlängning: https://agenceurope.eu/en/bulletin/article/13991/24/ai-gigafactories-eurohpc-postpones-tender-submission-deadline-to-30-december .
- Artikelns fulltext på PR-grenen hämtades och omfattar artikeltyp, rubrik, ingress, komplett huvudtext, källor, faktakontroll, öppna frågor och bildförslag. Dagens evidensnot kompletterar källunderlaget; den innebär inte chefredaktörsgodkännande.
- Ingen separat chefredaktörsapproval för aktuell head. PR #71 ska förbli Draft.

## Masterplan PR #73

- Direktkontrollerad: Open / Draft, merged=false, head före dagens logg `1ee6efde0a9c238b685e3fffcdcedd59091c37f6`; 224 commits; 41 ändrade filer; mergeable=false.
- Dagens logg läggs till på befintlig Draft-gren. Ingen rebase, synkronisering eller konfliktlösning.

## Render och publik route

- Render frontend `folktribunalen` och backend `folktribunalen-editorial` hämtades via anslutet Render-konto; båda `not_suspended`, auto-deploy från `main`.
- Direkt curl 28 december: startsida, AI-route och backend `/api/health` gav DNS exit 6 / HTTP 000. Ingen aktuell HTTP-status eller sidtext kan verifieras.
- Senaste tidigare lyckade HTTP-kontroll 25 december: startsida 200; AI-route 200 men fel H1 (Meta/Ofcom) över AI-ingress/brödtext; backend health 503.
- Postgres senaste dokumenterade status: available, tom `ipAllowList`; ingen SQL-anslutning eller DB-ändring i denna körning.

## Redaktionell ordning

- Huvudspår 2 är fortsatt enda aktiva huvudartikel. Huvudspår 3 – Synkronicitetsprotokollet – förblir parkerat.
- Övriga huvudspår 1–9 och separata serier behåller ordningen i masterplanen. Inga parallella huvudartiklar startas.
- Storsjö kapell i Härjedalen hålls åtskilt från Storsjön vid Östersund/Frösön. ODJURET UR DJUPET behandlar en symbolisk parallell, inte belagd historisk påverkan.
- Återkommande hyllning kvarstår till Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski. Levski-underlag ska grundas på National Museum Vasil Levski och Bulgariens nationalbibliotek; inga obekräftade citat.

## Spärr och nästa kontrollpunkt

- PR #71 och #73 förblir Draft. Ingen merge, rebase, cherry-pick, deploy, databasändring, frontendändring eller LIVE-publicering.
- Följ TIM:s rapporterade styrelsebehandling 29 december och EuroHPC Lot 2-fristen 30 december. Kontrollera efter fristen endast offentliga officiella besked; bidderidentiteter och innehåll är konfidentiella enligt upphandlingsvillkoren.
- Efter separat uttryckligt godkännande av exakt aktuell artikelcommit: endast ansluten adminväg, följt av faktisk HTTP-status och kontroll av korrekt rubrik, ingress och fulltext. Först därefter får nästa huvudartikel starta.
