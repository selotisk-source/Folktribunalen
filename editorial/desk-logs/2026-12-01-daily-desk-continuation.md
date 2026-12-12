# FOLKTRIBUNALEN – Daily Desk 1 december 2026 (fortsättning)

**Kontrolltid:** 1 december 2026, 08:23 EET  
**Masterplan på main:** senast daterad 18 november 2026.  
**Nyare arbetsstatus:** PR #73, Open/Draft, kontrollerad 1 december 2026. PR #73 är ännu inte mergad och är därför en arbetsversion, inte main.

## Huvudartikelkö

- **Aktiv huvudartikel:** PR #71, Europas AI-infrastruktur. Open/Draft; aktuell head vid kontrollen d4dc58abe332c25c7f5435ee5dc09940ab6f5886. Ingen separat versionsbunden chefredaktörsapproval för denna version.
- **Nästa huvudartikel:** PR #38, Synkronicitetsprotokollet. Parkerad tills PR #71 är versionsgodkänd, publicerad via ansluten adminväg och korrekt LIVE-kontrollerad.
- **Senaste föregående sidospår:** Frölunda, PR #74, senast dokumenterad 30 november.
- **Dagens avancerade sidospår:** Storsjö kapell/Cladonia, PR #4 och #32. Dagens nya not har lagts till i PR #32.

## Dagens Storsjö-leverans

Ny provenance-länkad evidensnot:

editorial/evidence-notes/2026-12-01-storsjo-two-permits-and-cadastral-case-z26371.md

Commit i PR #32-grenen:
4baad639fe5fc6e58233c66d40d04b0c96f18a2a

Nytt offentligt källspår: Martin Stensös YouTube-community-inlägg uppger att Länsstyrelsens diarier 5617-2026 och 5618-2026 innehåller två köpekontrakt undertecknade 4 augusti 2026 och två beslut 7 september. Inlägget anger 14 504 ha/235 mkr för Berg Storsjö 12:9 och delar av 14 fastigheter samt 302,9 ha/5 mkr för 18:3 och 18:5. Det uppger också att förrättning Z26371 avslutades 3 augusti 2026.

**Källstatus:** uppgifterna är tills vidare sekundärt återgivna av skribenten; FOLKTRIBUNALEN har inte läst de två myndighetsakterna eller förrättningsakten. Noten förbjuder därför att arealer, belopp, fastighetslista eller datum presenteras som direkt verifierade. Fastighetsvärldens rapport 19 oktober och SVT:s rapportering jämförs separat. Ingen summering till 15 300 ha görs.

Nästa bevissteg:
1. Begär Länsstyrelsens akter 5617-2026 och 5618-2026 med köpekontrakt, bilagor, beslut och kartor.
2. Begär Lantmäteriets förrättningsakt Z26371 och kontrollera åtgärdstyp, datum och fastighetsförteckning.
3. Hämta prioriterade registerutdrag och jämför därefter fastighetsgeometri med Fornsök, naturvärden, rättigheter och Härjedalsdomens fastighetsomfattning.
4. Håll mineralspåret separat. SGU:s 1976-rapport om Sölvbackstjärn visar historisk prospekteringsgeologi, inte en modern ekonomisk fyndighet eller överlapp med Cladonias fastigheter.

Källor:
- https://www.youtube.com/@martinstensoofficiell
- https://www.fastighetsvarlden.se/notiser/palantirs-vd-kopt-ytterligare-i-harjedalen/
- https://www.svt.se/nyheter/lokalt/jamtland/techmiljardar-koper-skog-i-storsjo-kapell-i-bergs-kommun
- https://oberoendenyheter.se/nyheter/alex-karps-skogskop-for-240-miljoner-vacker-oro-i-harjedalen
- https://www.lantmateriet.se/fastighetsutdrag
- https://www.herjedalen.se/bygga-bo-och-miljo/detaljplaner-och-oversiktsplan/oversiktsplaner/oversiktsplan/hansyn/riksintressen.html
- https://resource.sgu.se/dokument/geodigitalia/rapporter/brap_00031.pdf

## Portföljstatus

- Palantir/offentlig makt: Polen-noten 1 december i PR #73; två avtals-/bolagsspår ska hållas isär.
- Europas AI-infrastruktur: PR #71 uppdaterad med Lombardiet/EuroHPC och route-/backendproblem.
- Skaga kapell: PR #69/#85, åtta delar, fortsatt research.
- Frölunda: PR #74, 30 november leverans; Västra och Östra Frölunda hålls åtskilda.
- Cypern: PR #87, Larnaca/Kition; originalutlysningens 403-källa kvarstår som blockerad.
- Varna/Svarta havet: PR #80, BETUL 8 och regionalt kulturarv.
- Strategiska råvaror: PR #83 och relaterade utkast.
- Finans/NVIDIA: PR #14/#23/#47; faktisk aktiepant är fortfarande obelagd.
- Libanon: PR #82 och äldre delutkast.
- Sofia, kyrkserien, ODJURET UR DJUPET, Athos/bokserien och Från skrift till storebror fortsätter enligt masterplanen.
- Hormuz: en separat supplementalnot har lagts till i PR #84 om ett amerikanskt påstående att en iransk obemannad ytfarkost förstördes 29 november innan minläggning. Källan är sekundärrapportering som tillskriver CENTCOM; originalkommuniké/video saknas i denna kontroll. Noten skiljer händelsen från UKMTO 220 och 222–223. Ingen huvudartikel eller portföljrotation ändras.

## PR- och driftsäkerhet

PR #32 och PR #71 kontrollerades som Open/Draft. PR #32 hade 0 review submissions och 0 review threads; PR #71 hade 0 review submissions och 0 review threads. PR #73 är också Open/Draft. Inga av dessa har godkännande av aktuell commit.

Dagens skrivning gjordes endast på PR #32:s befintliga researchgren. Ingen ändring på main, ingen Ready for review, merge, cherry-pick, deploy, databasändring, frontendändring eller publicering.

Tekniska beroenden enligt den senaste dokumenterade kontrollen i PR #73:
- Backend /api/health: HTTP 503.
- AI-artikelroute: HTTP 200 men rubrik/underrubrik är Meta/Ofcom medan ingress och brödtext gäller AI-infrastruktur.
- Postgres: metadata available, men tom IP-allowlist och tidigare nekad read-only anslutning.
- Adminväg för import och versionsbunden publicering: inte verifierad.
- Hermes: ingen bekräftad tjänst i senaste dokumenterade inventering.

Ingen ny Render-, databas- eller publik route-kontroll har gjorts i denna desk-körning.

## Återkommande hyllning

Varje utgåva ger återkommande plats åt Johannes Gutenberg, Carl von Linné, Voltaire, Sankta Paraskevi, Sankt Charbel och Vasil Levski (Васил Левски; Vasil Ivanov Kunchev, 1837–1873).

Levskis dokumenterade arv ska grundas i:
- https://vlevskimuseum-bg.org/en/documentary-heritage/
- https://www.nationallibrary.bg/levski/

Arkivbelagda uppgifter, tolkning och hyllning hålls åtskilda. Inga citat tillskrivs Levski utan kontroll mot originaltext.

## Nästa rotation

Nästa icke-Hormuz-spår: Böckernas väg till Athos, PR #76 (senast uppdaterad 20 november), eftersom det är det minst nyligen avancerade av de pågående kultur-/regionala sidospåren efter jämförelse av PR #26/#76, Sofia #77 (21 nov), Varna #80 (24 nov), Skaga #85 (28 nov), Cypern #87 (29 nov) och Frölunda #74 (30 nov). Återuppta MOmA:s digitalisering av osmanska dokument, katalogstatus, HTR-metod och proveniensspåret. Ingen ny bokförflyttning eller svensk/bulgarisk koppling får påstås utan dokumenterad proveniens.

Aktiv huvudartikel förblir PR #71. Ingen ändring av huvudartikelordningen.
