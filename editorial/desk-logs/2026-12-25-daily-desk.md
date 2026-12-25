# FOLKTRIBUNALEN – Daily Desk

**Datum:** 25 december 2026, 08:49 EET  
**Status:** Research-/dokumentationsuppdatering. Ingen publicering.

## Huvudartikel 2 – Europas AI-infrastruktur

**GitHub PR #71:** Open / Draft; inte mergad; mergeable=true. Aktuell head: `e228dbb79123c4d7e47960ef66e63024f780454d`. 103 commits, 11 filer. Review submissions: 0. Inline review comments: 0. Den aktuella versionen saknar separat versionsbundet chefredaktörsgodkännande.

Artikelutkastet innehåller redan en daterad not från 25 december om Reuters rapportering 22 december av finansiell osäkerhet kring Italiens möjliga AI-gigafactory-kandidatur. Uppgifterna om TIM och Poste Italiane är Reuters-uppgifter från anonyma källor, inte officiellt tillbakadragande. Ingen ny artikeltextändring behövdes i denna körning.

EuroHPC:s officiella utlysning är fortsatt Open. Lot 2 stänger 30 december 2026 kl. 17.00 Luxemburg-tid; Lot 1 stänger 4 februari 2027 kl. 17.00. Ingen tilldelning visas.

## Masterplan

**GitHub PR #73:** Open / Draft; inte mergad; mergeable=false. Head före dagens dokumentationscommit: `01cdf5a65a20ad0aefa259ea9fa876cbdc4a1d51`. 210 commits, 39 filer. PR-grenen är divergerad från main. Ingen rebase eller synkronisering har gjorts.

Masterplanen har kompletterats med dagens kontroll och nästa bevakningsdatum. Dagens masterplancommit: `d05579513008b284694803508703ddb3503dd0f9`.

## Teknisk status

Senaste dokumenterade Render-kontroll är 23 december: frontend och backend not_suspended; Postgres available men tom IP-allowlist. Ingen ny HTTP- eller Render-kontroll gjordes i denna körning. Senaste dokumenterade publika route-test gav DNS-fel/HTTP 000 den 24 december. Detta är inte en ny kontroll idag.

## Redaktionell ordning

PR #71 är fortsatt enda aktiva huvudartikel. Synkronicitetsprotokollet (PR #38) är parkerad. Övriga huvudspår och serier behåller ordningen i masterplanen. Inga parallella huvudartiklar startas.

## Publiceringsspärr

PR #71 och #73 förblir Draft. Ingen merge, cherry-pick, rebase, deploy, databasändring, frontendändring eller LIVE-publicering. Nästa huvudartikel får inte startas förrän artikel 2 har godkänts för exakt aktuell commit, publicerats via ansluten adminväg och LIVE-kontrollerats med HTTP-status, rubrik, ingress och fulltext.

## Källor

- EuroHPC JU, utlysning EUROHPC-2026-CEI-AIGF-01: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
- Reuters, 22 december 2026: https://www.reuters.com/world/europe/italys-bid-eu-backed-ai-gigafactory-risk-state-backed-firms-balk-sources-say-2026-12-22/



## Nyhetsbevakning – kontroll 25 december 2026, 08:55 EET

### Hormuz och Oman

- IMO:s sida över bekräftade regionala incidenter anger per 23 december 2026 totalt 180 bekräftade incidenter och 30 bekräftade dödsfall bland sjöfolk. Detta är Mellanösternregionens sammanställning, inte enbart Hormuzsundet. IMO:s lista inkluderar bland annat tre fartygsskador 22 december (AL SHAMAL, CHARLOTTE MAERSK och GASLOG GREECE), två separata skador 20 december och en incident 21 december. Källa: https://www.imo.org/en/mediacentre/hottopics/pages/middle-east-highlighted-incidents.aspx
- UKMTO-269, 24 december: rapport om incident ombord på tanker 19 NM nordost om Khasab under utgående passage; besättningen säker, ingen miljöpåverkan rapporterad i notisen. Källa/återgivning: https://hormuz.stevenstills.com/ (UKMTO-notis återgiven där).
- UKMTO-268, 24 december: myndigheter rapporterade att tanker för ankar cirka 22 NM norr om Sohar träffats av okänd projektil; flera personskador rapporterades. Indiska myndighetsuppgifter publicerade 25 december anger tre skadade indiska besättningsmedlemmar och två saknade. Den uppgiften är separat från UKMTO:s korta incidentnotis och ska attribueras till indiska myndigheter/medier. Källa: https://timesofindia.indiatimes.com/india/oil-tanker-hit-by-projectile-off-oman-coast-2-indian-seafarers-missing-mea-condemns-attack/articleshow/137016832.cms
- UKMTO-267, 24 december: senare uppdatering anger att tankern inte träffades; påverkan gällde en bogserbåt kopplad till fartyget. Korrigera rubriker eller sammanställningar som felaktigt räknar tankern som träffad. Källa: https://hormuz.stevenstills.com/
- Händelserna 24 december ska hållas som tre separata UKMTO-notiser, inte summeras till tre bekräftade träffar på tankfartyg. Ansvarig aktör är inte fastställd i de nämnda notiserna.

### USA:s kongress

- Office of the Clerk visar att 119:e kongressen fortfarande är den sittande kongressen. Representanthuset ajournerade 24 december och nästa session är planerad till 28 december 2026 kl. 10.30. House at a Glance 24 december: Republikaner 218, Demokrater 213, en oberoende ledamot och tre vakanta platser. Källa: https://clerk.house.gov/
- Den nya 120:e kongressen väntas tillträda 3 januari 2027. C-SPAN:s sammanställning 22 december anger demokratisk majoritet 260–175 i representanthuset och 56–44 i senaten. Dessa siffror avser den tillträdande kongressen, inte den ännu sittande 119:e. Källa: https://www.c-span.org/ (120th Congress briefing, 22 december 2026).

### Palantir

SEC-arkiverade Q3 2026-resultat 2 november är fortfarande den senaste identifierade kvartalsrapporten. Bolaget rapporterade 96 procent intäktstillväxt år över år och höjde helårsprognosen för 2026. Detta är bolagets Q3-rapport och guidance, inte ett Q4-utfall eller en decemberrapport. Källa: https://www.sec.gov/Archives/edgar/data/1321655/000132165526000045/a2026q3ex991pressrelease.htm

### Svenska Gripen över Polen

Regeringens pressmeddelande 6 oktober säger att Sverige avser att från december bidra med en luftförsvarsenhet till skyddet av NATO:s logistikhubb i Polen och beskriver Gripen som tidigare svensk insats för samma uppgift. Denna källa styrker avsikten och den övergripande uppgiften, men inte en specifik flygning eller sortie den 25 december. Källa: https://www.government.se/press-releases/2026/10/swedish-air-defence-unit-to-nato-operations-in-poland/
