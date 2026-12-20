# Evidensnot – nordisk datacenterkapacitet och Render-åtkomst
**Datum:** 20 december 2026  
**Gäller:** Draft-gren för PR #73. `main` är oförändrad.

## 1. Nordisk nätkapacitet och datacenter

Le Monde rapporterade den 13 december 2026 att nordiska länder skärper eller överväger begränsningar för datacenteranslutningar på grund av elnätskapacitet och konkurrens om elen. Artikeln uppger bland annat att Svenska kraftnät pausat nya anslutningstillstånd för datacenterprojekt över 50 MW till juni 2027 och att svenska ansökningar motsvarar 8,2 GW. Norge uppges ha 18 GW ansökningar. Dessa siffror är journalistiskt återgivna uppgifter och ska kontrolleras mot respektive nätoperatörs primärdata innan de används som definitiva nationella totalsiffror.

Källa: https://www.lemonde.fr/en/economy/article/2026/12/13/northern-europe-puts-the-brakes-on-data-centers_6802832_19.html

Redaktionell distinktion:
- Ansökt effekt är inte beviljad nätkapacitet.
- Beviljad nätkapacitet är inte installerad kapacitet.
- Installerad kapacitet är inte samma sak som driftsatt eller faktiskt förbrukad effekt.
- Lokala ekonomiska effekter, spillvärme, skatteintäkter och arbetstillfällen måste beläggas separat.

## 2. Europeiska offentliga AI-investeringar

EuroHPC:s officiella utlysning anger fortsatt upphandlingsfrister för AI Gigafactories: Lot 2 den 30 december 2026 kl. 17.00 och Lot 1 den 4 februari 2027 kl. 17.00, Luxemburgstid. Utlysningen är en upphandling; den innebär inte att vinnare redan valts.

Källa: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en

EuroHPC:s primärkällor visar dessutom:
- Mimer AI Factory i Linköping: kontrakt med Bull, 21 april 2026. https://www.eurohpc-ju.europa.eu/eurohpc-ju-signs-contract-deploy-new-ai-optimised-supercomputer-sweden-2026-04-21_en
- LUMI-AI i Kajaani: kontrakt med Bull, 31 augusti 2026; systemet planeras bli tillgängligt 2027. https://www.eurohpc-ju.europa.eu/eurohpc-ju-signs-contract-deploy-lumi-ai-supercomputer-2026-08-31_en

## 3. Render-databas – direkt anslutningstest

Render listar Postgres-resursen:
- Namn: `folktribunalen-editorial-db`
- ID: `dpg-dcjj65l6e07s73d630eg-a`
- Status: `available`, `not_suspended`
- Plan: Free
- Region: Frankfurt
- IP-allowlist: tom

Ett read-only SQL-anslutningsförsök den 20 december misslyckades. Render svarade att externa anslutningar blockeras eftersom databasens IP-allowlist är tom och angav följande MCP-egress-IP-adresser:
- `216.24.60.108/32`
- `216.24.60.109/32`
- `216.24.60.110/32`

Ingen allowliständring har gjorts. Detta är en säkerhetsrelevant nätverksändring och kräver kontoägarens uttryckliga beslut i Render Dashboard. Efter eventuell godkänd allowliständring ska endast read-only kontroll av databasnamn, schema, tabeller och befintligt innehåll göras. Ingen migrering, INSERT, UPDATE, DELETE eller schemaändring får ske i detta skede.

Backendtjänsten `folktribunalen-editorial` listas separat som `not_suspended` och dess tjänstkonfiguration har `0.0.0.0/0`; detta ändrar inte databasens egen tomma allowlist.

## 4. Publiceringsspärr

PR #71 – Europas AI-infrastruktur – förblir enda aktiva huvudartikel. Inget separat godkännande av aktuell PR-head har identifierats. Tidigare versionsbundet godkännande gäller endast den exakta äldre commit som finns dokumenterad i masterplanen.

Ingen PR-statusändring, merge, cherry-pick, deploy, databasändring, frontendändring eller LIVE-publicering har genomförts.

Nästa steg:
1. Kontoägaren granskar och beslutar om Render-egress-IP:erna ska tillåtas.
2. Efter beslut görs read-only kontroll av databasens schema och data.
3. Fortsatt artikelkontroll av PR #71.
4. Exakt versionsbundet chefredaktörsgodkännande krävs före publicering.
