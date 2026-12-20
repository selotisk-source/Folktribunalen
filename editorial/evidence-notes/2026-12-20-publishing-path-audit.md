# Teknisk evidensnot – publiceringskedjan, 20 december 2026

**Projekt:** FOLKTRIBUNALEN  
**Syfte:** Dokumentera aktuell GitHub-/Render-/DNS-kontroll och källkodens publiceringsflöde.  
**Status:** Läs- och verifieringsnot; ingen produktionsändring.

## 1. GitHub – aktiv artikel och masterplan

- PR #71, Europas AI-infrastruktur: Open / Draft, inte mergad. Head efter faktakontrollen 20 december: `98d8745890cd000430db212a88da405a14ed1c2e`; 97 commits, 11 ändrade filer. GitHub anger `mergeable=false`; jämförelsen mot `main` visar att grenen ligger en commit bakom. Ingen synk/rebase har gjorts.
- Det tidigare dokumenterade versionsbundna ”Go” avser endast commit `3fd648ab3ff197eb7099ff8b9149fdd70a79fa93`. Det godkänner inte den nuvarande headen.
- PR #73, masterplanens dokumentationsgren: Open / Draft, inte mergad. Head före denna notuppdatering: `014cbac2f55affe18b38b69e6ebb16b34fb917f5`; 184 commits och 30 ändrade filer. Jämförelsen visar 184 commits före och 1 bakom `main`; GitHub metadata anger mergeable=true.
- `REDAKTIONELL_MASTERPLAN.md` på `main` är fortfarande daterad 18 november 2026. Den nyare redaktionella statusen finns på PR #73:s Draft-gren. Denna not och statusuppdateringen hålls där; `main` ändras inte.

## 2. Render – aktuell resursinventering i My Workspace

- Statisk webbplats `folktribunalen` (`srv-dblpumgm7kps73bv55e0`): `not_suspended`, auto-deploy från `main`. Senaste Live-deploy i listan: `dep-dbt4qddg1s2s738p7bmg`, commit `a43f1579058824a36ccad6245d4616551505431e`, 16 november 2026. Den tidigare AI-infrastrukturdeployen `dep-dbt4nouc6qcc73anq15g`, commit `0df0bf37902287b6bab130d727ec1b862a7bb262`, är `deactivated`.
- Redaktionell backend `folktribunalen-editorial` (`srv-dblq2r0n74is73cchqh0`): `not_suspended`, auto-deploy från `main`. Senaste Live-deploy i listan: `dep-dblq3nafngtc73c0l87g`, commit `6a835783553565f239864a9da7160d9f79f692b2`, 4 november 2026.
- Postgres-inventeringen i samma workspace returnerade **No Postgres instances found**. Hämtning av den tidigare dokumenterade databas-ID:n returnerade 404 not found. Därför är den tidigare uppgiften om en aktivt billing-suspenderad databas inte aktuell verifierad status. Det går inte från dessa resultat att avgöra om databasen har tagits bort, flyttats eller om den tidigare ID:n är inaktuell. Ingen ny databas har skapats och ingen databasåtgärd har gjorts.

## 3. Publik DNS/HTTP

Den 20 december kördes direkta curl-kontroller mot:
- `https://folktribunalen.onrender.com/`
- `https://folktribunalen.onrender.com/#/artikel/europas-ai-infrastruktur`
- `https://folktribunalen-editorial.onrender.com/api/health`

Samtliga misslyckades med DNS-fel `Could not resolve host`, curl exit 6 och HTTP 000. Ingen HTTP-status, sidtext, API-health eller LIVE-innehåll kunde kontrolleras.

## 4. Källkodsgranskning av publiceringskedjan

Granskade filer på `main`: `src/app.js`, `admin.js`, `admin.html`, `server.js`, `package.json`.

- Den publika startsidans artikelkort och artikelkroppar ligger i hårdkodade arrayer/objekt i `src/app.js`; de hämtas inte från redaktionella API:t.
- Kortet med sluggen `europas-ai-infrastruktur` har Meta/Ofcom-rubrik och ingress. Samma slug används för AI-infrastrukturartikeln. Det ger en konkret kort-/artikelmismatch.
- `admin.js` anropar relativa `/api`-vägar. På den statiska webbplatsens origin finns ingen Express-API-server. `server.js` på backend-origin serverar däremot statiska filer och API på samma origin. Den redaktionella klienten måste därför nå backendens origin, inte den statiska origin.
- Backendens seed skapar endast grundläggande artikelmetadata; den fyller inte artikelns fulltext eller källförteckning från PR #71.
- Databasmodellen i `server.js` har inte fält som binder en artikelpost till exakt GitHub-commit, separat chefredaktörsgodkännande eller publiceringsbeslut för den committen.
- API:t har en statuskontroll för `PUBLICERAD` med bekräftelsefras, men den nuvarande modellen säkerställer inte att det publicerade innehållet är samma exakta GitHub-version som godkänts.

## 5. Kvarstående tekniska åtgärder

1. Fastställ Postgres-resursens faktiska status och återställ/återskapa databas endast efter att lagringshistorik, kostnad och eventuell dataförlust har klarlagts.
2. Åtgärda DNS-/domänåtkomst för både statisk webbplats och backend; kontrollera därefter faktiska HTTP-statusar och API-health.
3. Bygg en redaktionell publiceringskedja där admin-klienten använder backend-origin, hela artikeltexten och källorna importeras, och varje publicerad post binds till exakt godkänd GitHub-commit.
4. Separera artikelgodkännande från LIVE-publiceringsbeslut och logga ansvarig, commit-SHA, tidpunkt och faktisk publicerad version.
5. Ersätt den hårdkodade publika artikelkällan med en versionsbunden, kontrollerad publiceringskälla och rätta kort-/slug-mismatchen.

**Spärr:** Ingen merge, deploy, databasändring, frontendändring eller LIVE-publicering har gjorts. PR #71 och PR #73 förblir Draft. Ingen ny huvudartikel startas före artikel 2:s separata versionsbundna godkännande och faktiska LIVE-kontroll.
