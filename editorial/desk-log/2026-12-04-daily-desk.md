# FOLKTRIBUNALEN Daily Desk – 4 december 2026

**Kontrolltid:** 08:53 EET  
**Arbetsgren:** `research/2026-11-17-skaga-daily-desk`  
**Leverans:** komplettering av befintligt Skaga kapell-paket, PR #69  
**Publiceringsstatus:** Draft. Ingen merge, deploy, databasändring eller publicering.

## Masterplan och huvudkö

- Aktuell `REDAKTIONELL_MASTERPLAN.md` på `main` har lästs.
- PR #73 är den nyare arbetsversionen, Open/Draft, head `c94705de619d66a97313b5058d956e26bc12fdcb`. Den har inte ersatt masterplanen på main.
- Aktiv huvudartikel är PR #71, Europas AI-infrastruktur, Open/Draft. Aktuell head `69aa097e38f29a4c3b797b56c6b1d9f451bb570e`. Endast äldre commit `d7a9d7e907f6e3bccfb2a6e212402ca297d06b7a` har dokumenterat versionsbundet godkännande.
- Nästa huvudartikel är Synkronicitetsprotokollet, PR #38. Fortsatt parkerad tills PR #71 har separat godkännande av exakt aktuell version, ansluten publiceringsväg och faktisk LIVE-route-kontroll.
- Föregående leverans var finansspåret RWE–KKR/Vanguard i PR #49 den 3 december. Den leveransen bevaras; inget finansmaterial har skrivits över.

## Dagens avancerade spår – Skaga kapell

Skaga var nästa prioriterade sidospår efter finansleveransen enligt föregående desk. PR #69 är Open/Draft och dess head vid kontrollens början var `204082ce22d8eedf8fafd1470fefb8904ac24cfc`.

En ny separat evidensnot har lagts till:
`editorial/evidence-notes/2026-12-04-skaga-johannes-head-wilskman-source-criticism.md`

### Nytt forskningsresultat

Terese Zachrissons doktorsavhandling från Göteborgs universitet (2017), s. 121–123, ger en mer precis källkritisk behandling av Skagas offerpraktik:
- Wilskmans samling från mitten av 1700-talet återger en träskulptur som uppfattades som Johannes Döparens huvud och tillskrevs mirakulös verkan.
- Kläder och skinn ska enligt uppteckningen ha lämnats kvar för att multna.
- Exakt tidsperiod för bruket är oklar.
- Uppgiften om förbud av biskop Haquin Spegel kan inte kontrolleras mot bevarade visitationsprotokoll från hans biskopstid.
- Detta är en akademisk analys av en historisk uppteckning, inte ett direkt arkeologiskt belägg för ett identifierat föremål.

Källa: https://gupea.ub.gu.se/server/api/core/bitstreams/e80593e0-0cd5-4a40-a0b3-6478bc462cb5/content

### Klassificering

**Daterad komplettering till befintligt Skaga del 1-paket.** Inte ny historisk händelse, inte ny artikel och inte skäl till full omskrivning.

### Öppna bevisluckor

1. Hämta originalet SSLB Wilskman Nr 4:613.
2. Kontrollera visitations- och sockenhandlingar.
3. Sök efter inventarieförteckning/auktion som kan identifiera träskulpturen.
4. Håll förhistorisk offerkälla åtskild från dokumenterad efterreformatorisk offerpraktik.
5. Behåll rivningskonflikten 1825/1826 tills originalhandling avgör den.

## Portfölj och kontinuitet

- Skaga: avancerat idag.
- Finans RWE–KKR: föregående leverans 3 december, kvar i PR #49.
- Frölunda, Cypern, Varna/Svarta havet, Storsjö/Cladonia, Athos, Sofia, strategiska råvaror, Libanon, kyrkserien, ODJURET UR DJUPET och Från skrift till storebror ligger kvar i sina befintliga projekt.
- Frölunda ska fortsatt följa briefen om Västra Frølanda 1436 och Östra Frølvnda songh 1402; inga nya vinklar hittas på.
- Hormuz behandlas endast som separat bevakningsström. Ingen ny Hormuz-not skapades i denna körning; PR #73 innehåller redan daterad evidensnot 4 december om UKMTO #229, #228, kongress och EuroHPC. Dagens research gav ingen ny deduplicerad signal som motiverar ytterligare not.

## PR- och publiceringsspärr

- PR #69 är Open/Draft; dagens ändring görs på dess befintliga researchgren.
- PR #71 och PR #73 är Open/Draft.
- Sökning efter öppna PR utanför Draft gav inga träffar.
- Ingen review, merge, cherry-pick, deploy, databasändring, frontendändring eller LIVE-publicering har utförts.
- Ingen publik artikelroute har kontrollerats i denna körning.

## Beroenden

- GitHub: åtkomligt; masterplan, PR-metadata, PR #69:s tidigare filer och dagens källor lästa.
- Webbkällor: Göteborgs universitets avhandling, Riksantikvarieämbetets register och Karlsborgs pastorat nåbara.
- Hermes: ingen Hermes-tjänst identifierad i den senaste dokumenterade Railway-inventeringen.
- Render/backend/Postgres: senaste dokumenterade kontroll i PR #73 (4 december 08:05 EET) anger tjänster aktiva/ej suspenderade, Postgres available men tom IP-allowlist och nekad extern read-only-anslutning. Databasens registrerade utgångstid 4 december 21:18:55 UTC. Ingen ny anslutning gjord.
- Publik route: senaste dokumenterade kontroll gav DNS-fel/HTTP 000; ingen ny route-kontroll gjord.
- Redaktionell adminväg: import av PR-fulltext och versionsbunden publicering är inte verifierad.

**Resultat:** Ett Skaga-spår har avancerats med en provenance-länkad akademisk källkritisk precisering. Huvudartikelordningen är oförändrad.
