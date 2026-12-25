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
