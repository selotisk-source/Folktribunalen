# FOLKTRIBUNALEN Daily Desk – 3 december 2026

**Kontrolltid:** 08:25 Europe/Sofia  
**Primär leverans:** Finans / RWE–KKR Vanguard, befintlig PR #49  
**Status:** Allt nytt material Draft. Ingen artikel godkänd, mergad, driftsatt eller publicerad.

## 1. Masterplan och kö
- Läste först `REDAKTIONELL_MASTERPLAN.md` på `main`; den filen anger fortfarande versionsdatum 18 november 2026.
- Läste därefter den nyare arbetsversionen i PR #73, vars beskrivning och desk-logg är uppdaterade 3 december 08:23 EET. PR #73 är Open/Draft och ersätter inte main-versionen.
- Aktiv huvudartikel: PR #71, Europas AI-infrastruktur. PR #71 är Open/Draft, head enligt senaste fetch `e08fd4dca2e1874b27eac20450554d3a9c82d02c` i PR #73:s 08:23-status. Endast äldre commit `d7a9d7e907f6e3bccfb2a6e212402ca297d06b7a` har dokumenterat versionsbundet godkännande.
- Nästa huvudartikel: PR #38, Synkronicitetsprotokollet. Parkerad tills PR #71 har separat godkännande av exakt aktuell version, adminpublicering och faktisk route-/innehållskontroll.
- Föregående rotationsleverans: PR #76, Athos/MOmA, 2 december. Dagens val: Finans, befintlig PR #49, som hade den äldsta dokumenterade konkreta aktiviteten bland de relevanta portföljspåren.

## 2. Dagens leverans – RWE/KKR Vanguard
Ny separat evidensnot skapad:
`editorial/evidence-notes/2026-12-03-rwe-kkr-nwf-financing-breakdown.md`

Commit: `a81dca30505c2c6f3180d6f0f4b3cd4658ed8629`

**Klassificering:** Daterad uppdatering till befintligt artikelutkast PR #49.

National Wealth Funds publicering 11 november preciserar två åtaganden om £500m, ett för vart och ett av Vanguard West och Vanguard East. Totalen £1md ingår i ett paket på £12,8md från 35 internationella långivare. NWF anger cirka 2 300 jobb per år under byggfasen och över 100 permanenta driftjobb; 2 300-siffran bygger på preliminär Baringa-bedömning av utgifter för brittiska varor/tjänster.

RWE:s officiella HTML samma dag specificerar £11,1md cash facilities plus £1,7md ancillary facilities = £12,8md. RWE beskriver finansieringen som non-recourse. NWF och RWE:s totaler stämmer. Regeringens separata formulering om mer än 2 400 jobb har annan beskrivning och ska inte adderas eller likställas med NWF:s mått.

**Viktig avgränsning:** Financial close visar att finansieringen säkrats/stängts, inte att samtliga faciliteter är utbetalda. Utan låne- och garantihandlingar är säkerhetspaket, regressrätt, carve-outs, sponsorgarantier och slutliga NWF-villkor inte fastställda. Regeringens formulering “final investment commitment” ersätter inte ett separat protokollfört FID-beslut.

## 3. Källor
- National Wealth Fund, 11 november 2026: https://www.nationalwealthfund.org.uk/news-and-publications/news/national-wealth-fund-accelerates-offshore-wind-rollout-with-1-billion-backing-for-28gw-of-new-offshore-wind-capacity/
- RWE, 11 november 2026: https://www.rwe.com/en/investor-relations/financial-calendar-and-publications/news-and-ad-hoc-announcements/news/news-2026-11-11_a/
- UK Government, 11 november 2026: https://www.gov.uk/government/news/prime-minister-hails-major-investment-in-uk-renewables
- Reuters, 11 november 2026: https://www.reuters.com/business/energy/rwe-kkr-finalise-16-billion-investment-uk-renewables-2026-11-11/

## 4. Öppna bevisluckor
1. Låneavtal eller offentlig sammanfattning: projektbolagens låntagarroll, säkerheter och regressundantag.
2. NWF:s två facility agreements och villkor.
3. Euler Hermes/EIFO: täckningsgrad, avgifter, undantag och regress.
4. Separata slutliga FID-beslut för projektbolagen.
5. Status för CfD-enheterna 90/75 MW per projekt och deras relation till aktuell 2,8 GW byggplan.

## 5. Övrig portfölj och Hormuz
- Skaga, Frölunda, Cypern, Varna/Svarta havet, Storsjö/Cladonia, Libanon, Sofia, Athos, strategiska råvaror, kyrkor och AI-infrastruktur kvarstår i sina befintliga projekt/PR:er; inga parkerade utkast aktiverades.
- Hormuz gav ingen ny separat evidensnot i denna körning. Befintlig bevakning i PR #84 kvarstår och har inte påverkat rotationsbeslutet.
- Nästa rotationskontroll ska jämföra senast avancerade status för Skaga/heritage, Frölunda, Cypern och Varna mot masterplanens ordning.

## 6. PR- och publiceringsspärr
- PR #49 är Open/Draft, head efter dagens evidensnot `a81dca30505c2c6f3180d6f0f4b3cd4658ed8629`.
- PR #49 review submissions: 0; inline review threads: 0.
- PR #71 och #73: Open/Draft enligt senaste kontrollerade metadata; review submissions och threads för båda var tomma.
- Ingen PR har gjorts Ready for review.
- Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering har genomförts.
- PR #71:s aktuella version har inte godkänts. PR #38 förblir parkerad.

## 7. Tekniska beroenden
Enligt PR #73:s senaste dokumenterade kontroll 3 december 08:23:
- Hermes: ingen bekräftad tjänst i inventeringen.
- Render: tjänster aktiva och auto-deploy från main; senast dokumenterad statisk LIVE-deploy 16 november, backend 4 november.
- Postgres: status available, men tom IP-allowlist; read-only SELECT 1 nekades. Registrerad utgång 4 december 21:18:55 UTC.
- Publik route: 3 december 03:06 EET gav DNS exit 6 för startsida, AI-route och backend health. Tidigare HTTP 1 december: startsida 200, AI-route 200 med felaktig rubrik/ingress-koppling, backend health 503.
- Redaktionell adminväg: import av PR-fulltext och exakt commit-bindning ej verifierad.

Ingen ny Render-, Postgres- eller publik route-kontroll genomfördes i denna leverans.
