# FOLKTRIBUNALEN – Daily Desk, 6 December 2026

## Executive status

- Masterplan updated in PR #73 Draft; commit `3b30bc776ac450ddf5926d200606c7415b4e6d80`.
- PR #71 (Europe AI infrastructure) remains Open / Draft. Its current head recorded in the PR body is `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93`. Review submissions: 0; inline review threads: 0.
- PR #73 remains Open / Draft. Review submissions: 0; inline review threads: 0.
- Full article and dossier were fetched from the exact PR #71 head SHA. No article text was changed in this run.
- No merge, cherry-pick, deploy, database write, frontend change, or publication.

## Article 2 – editorial completeness

Title: **Vem bygger Europas AI-infrastruktur – och vem betalar elräkningen?**

The full draft contains headline, ingress, continuous body text, primary sources, independent reporting, image proposals, fact-check notes and open questions. The dossier is separate from the public article. Remaining checks: obtain final adopted Lombardy statute, BURL publication and entry-into-force provisions; then compare final article and dossier line-by-line. Do not state final legal effect or a definitive renewable-energy percentage until the final regional act is inspected.

Only the older commit `d7a9d7e907f6e3bccfb2a6e212402ca297d06b7a` has documented editor approval. That approval does not cover current PR #71 head `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93`.

## Fresh source checks – 6 December

### EuroHPC

Official tender remains Open. Lot 2 deadline: 30 December 2026, 17:00 Europe/Luxembourg; clarification questions for Lot 2: 9 December 2026. Lot 1 deadline: 4 February 2027, 17:00. Previous drafts/submissions in the old portal must be recreated and resubmitted through the new links. No winning consortium identified on the official notice.

Primary: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
Independent: Agence Europe, 27 November 2026: https://agenceurope.eu/en/bulletin/article/13991/24/ai-gigafactories-eurohpc-postpones-tender-submission-deadline-to-30-december

### EU data-centre performance standards

European Commission public consultation closes 14 December 2026. The Commission says responses will inform preparation of a legislative proposal planned for Q2 2027. This is a consultation, not a binding minimum standard in force.

Primary: https://energy.ec.europa.eu/news/minimum-performance-standards-data-centres-europe-public-consultation-launched-2026-09-21_en

### Hormuz

UKMTO incident register now classifies #230 (4 December, 9 NM east of Fujairah) as an Attack following a verified report that the tanker engine-room fire was caused by an unknown projectile. The responsible actor is not established by the notice. UKMTO #229 (2 December) is a separate incident involving an LNG tanker struck by an unknown projectile while outbound through Hormuz; crew reported safe.

Primary: https://www.ukmto.org/recent-incidents

### Gripen / Poland

Swedish Government release of 6 October says Sweden intended from December to provide an air-defence unit to protect NATO's logistics hub in Poland and describes Gripen as Sweden's second participation with fighter aircraft in support of NATO's Poland operation. This is distinct from the 20 November operational account.

Primary: https://www.government.se/press-releases/2026/10/swedish-air-defence-unit-to-nato-operations-in-poland/
Earlier primary announcement: https://www.government.se/press-releases/2026/09/sweden-to-provide-combat-aircraft-for-nato-operation-in-poland/

### Palantir Q3

SEC Form 10-Q for the quarter ended 30 September 2026 is the primary filing. Use its segment notes and financial statements rather than treating press summaries as a substitute.

Primary: https://www.sec.gov/Archives/edgar/data/1321655/000132165526000048/pltr-20260930.htm

### US Congress

Keep election outcomes and projections separate from the sitting Congress. The new Congress is due to take office 3 January 2027. No new BAAJA legislative-status change was verified in this run.

## Render – directly checked 6 December

- Postgres `folktribunalen-db`, ID `dpg-dblq2fqfngtc73c0h9gg-a`: `suspended`; suspender `billing`; free plan; expiresAt `2026-12-04T21:18:55.067Z`; IP allowlist empty. Render metadata confirms billing suspension. Workspace owner must restore billing/plan in Render Dashboard. Ordinary resume action cannot resolve a billing suspension. No database connection or write was made.
- Static site `folktribunalen`, ID `srv-dblpumgm7kps73bv55e0`: not suspended; auto-deploy from `main`; latest live deploy 16 November, commit `a43f1579058824a36ccad6245d4616551505431e`.
- Editorial backend `folktribunalen-editorial`, ID `srv-dblq2r0n74is73cchqh0`: not suspended; auto-deploy from `main`; latest live deploy 4 November, commit `6a835783553565f239864a9da7160d9f79f692b2`.
- Curl/DNS test at 03:06 EET for homepage, AI article route and backend health returned DNS resolution failure, curl exit 6 / HTTP 000. No current HTTP status or live content can be established.
- Because both web services auto-deploy from `main`, do not merge editorial or research changes into main.

## Portfolio status

1. Palantir/public power – previously published main article; Poland contract and Q3 are supplementary evidence tracks.
2. Europe AI infrastructure – only active main article; complete draft, PR #71 Draft; final Lombardy law/BURL check and editor approval remain.
3. Synchronicity Protocol – PR #38 Draft, parked until article 2 is approved, published through admin and checked LIVE.
4. Sofia – City Beneath the City – PR #77 research package; coherent main article remains.
5. Europe's strategic raw materials – PR #83 evidence note; main article remains.
6. NVIDIA shares as collateral – PR #14/#23/#47; proof of actual share pledging remains; distinguish share collateral from GPU/server finance.
7. Lebanon's Christian history – PR #82 and related research; main article remains.
8. Churches that survived empires – main article remains; primary material for Wiesbaden, Warsaw and Prague needed.
9. Fennoscandia – PR #61 case studies; integrated main article remains.

Separate projects: ODJURET UR DJUPET PR #78; Cladonia/Storsjö Chapel PR #4/#32; Skaga Chapel PR #69/#85; Books' Road to Athos PR #26/#76; From Script to Big Brother PR #21/#41/#45/#54; Hormuz PR #84; Cyprus/Larnaca PR #87; Frölunda PR #74; Varna/Black Sea PR #80. Keep Storsjö Chapel in Härjedalen distinct from Lake Storsjön near Östersund/Frösön. Treat the sea-beast/Swedish lake-monster parallel as symbolic, not proof of historical influence.

## Recurring tribute

Retain Johannes Gutenberg, Carl von Linné, Voltaire, Saint Paraskevi, Saint Charbel and Vasil Levski (Васил Левски; Vasil Ivanov Kunchev, 1837–1873). Levski material must be grounded in the National Museum Vasil Levski Documentary Heritage and the Bulgarian National Library's Levski Notebook collection. Separate archival facts from tribute and interpretation; do not attribute unverified quotations.

Museum: https://vlevskimuseum-bg.org/en/documentary-heritage/
National Library: https://www.nationallibrary.bg/levski/

## Next actions

1. Workspace owner restores Render billing/plan for Postgres; then confirm database is available and connectable.
2. Restore DNS/HTTP and test backend health/auth/article flow.
3. Continue only fact-checking and editing in PR #71 Draft.
4. Obtain final Lombardy act, BURL publication and commencement provisions before legal conclusions.
5. Obtain separate editor approval for exact PR #71 head. Only that approved version may proceed through the connected editorial admin path.
6. Verify actual HTTP status, correct headline, ingress and full text before PR #38 starts.

**No merge, cherry-pick, deploy, database change, frontend change or LIVE publication was performed.**
