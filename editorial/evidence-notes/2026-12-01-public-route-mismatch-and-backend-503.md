# Publik route och backend – livekontroll 1 december 2026

**Kontrolltid:** 1 december 2026, cirka 08:15 Sofia-tid  
**Typ:** Teknisk evidensnot för publiceringsspärren  
**Status:** Delvis nåbar frontend; artikelroute har innehållsmismatch; backend health returnerar 503.

## Resultat från färska livehämtningar

| URL | HTTP | Observerat resultat |
|---|---:|---|
| https://folktribunalen.onrender.com/ | 200 | Startsidan svarar. |
| https://folktribunalen.onrender.com/#/artikel/europas-ai-infrastruktur | 200 | Sidan svarar, men rubrik/route/ingress är inte konsekventa. |
| https://folktribunalen-editorial.onrender.com/api/health | 503 | Render returnerar Service Unavailable / Application loading. |

## Konkret innehållsmismatch

På startsidan visas huvudrubriken **Vem bygger Europas AI-infrastruktur – och vem betalar elräkningen?** med en beskrivning av datacenter, elnät, offentliga garantier och finansieringsrisker. Länkmålet som exponeras för den rubriken är dock sluggen meta-ofcom-whatsapp-business.

Vid direkt hämtning av AI-infrastruktur-sluggen visas:
- Huvudrubrik: **Meta lämnade fel WhatsApp Business-data till Ofcom**.
- Underrubrik: fem överträdelser av informationskraven och £450 000 i sanktion.
- Ingress och brödtext: börjar med Europas AI-infrastruktur och fortsätter med AI-datacenterartikeln.

Detta är en faktisk innehålls-/routingmismatch: rubrik och underrubrik tillhör Meta/Ofcom, medan ingress och brödtext tillhör AI-infrastruktur. HTTP 200 får därför inte beskrivas som lyckad artikelverifiering.

## Redaktionell konsekvens

- PR #71 är fortsatt Open/Draft och saknar separat godkännande av aktuell head.
- Den publika sidan visar redan en AI-infrastrukturtext i felaktigt sammansatt route, men detta bevisar inte att den aktuella PR-versionen eller en godkänd version publicerats.
- Ingen frontendändring får göras före artikelbundet godkännande.
- Backendens /api/health 503 innebär att den anslutna redaktionella adminvägen inte är tillgänglig i denna kontroll.
- Nästa huvudartikel, PR #38, förblir parkerad.

## Åtgärd som krävs efter godkännande

1. Åtgärda route-/slug-/artikelmetadata-kopplingen via den anslutna redaktionella publiceringsvägen.
2. Säkerställ att exakt godkänd commit importeras.
3. Kontrollera HTTP-status och att rubrik, ingress och hela brödtexten hör till samma artikel.
4. Kontrollera både startsidans länk och direkt route.
5. Först därefter markeras artikeln som LIVE-verifierad och nästa huvudartikel får aktiveras.

## Begränsning

Denna kontroll använde färska externa hämtningar av de tre angivna URL:erna. Den bekräftar HTTP-status och synlig hämtad text, men inte databasens interna innehåll, Render-loggar, cacheinvalidering eller vilken commit som producerade den nuvarande statiska sidan.

## PR-spärr

Dokumentationsnot i PR #73. PR:n ska förbli Open/Draft. Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller LIVE-publicering utfördes.