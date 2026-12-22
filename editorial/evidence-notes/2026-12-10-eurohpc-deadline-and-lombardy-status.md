# Evidensnot – EuroHPC Lot 2-frist och statuskontroll, 10 december 2026

**Kontrolldatum:** 10 december 2026, 03:14 EET  
**Aktiv artikel:** PR #71 – Europas AI-infrastruktur  
**PR-head:** `cf40048e1d2b42220d6ab8c379545f5c06efbb4b`  
**Status:** Researchnotering för Draft. Inte ett artikelgodkännande.

## EuroHPC – primärkällor

EuroHPC JU:s officiella utlysningssida för EUROHPC-2026-CEI-AIGF-01 visar status **Open**. Sidan anger:
- Lot 2: sista dag för frågor om förtydliganden **9 december 2026** – passerad vid denna kontroll.
- Lot 2: anbudsfrist **30 december 2026 kl. 17.00, Europe/Luxembourg**.
- Lot 1: anbudsfrist **4 februari 2027 kl. 17.00, Europe/Luxembourg**.

Tender Specifications v3 (Ares(2026)10962059, 24 november 2026), sida 65, anger samma frågefrist för Lot 2 och separata anbudsfrister. Lot 2:s frågefrist får inte beskrivas som anbudsfrist. Att frågefristen har passerat bevisar inte att ett anbud har lämnats, att ett konsortium kvalificerat sig eller att tilldelning skett.

**Primärkällor**
- EuroHPC JU, officiell utlysningssida: https://www.eurohpc-ju.europa.eu/call-tenders-selection-artificial-intelligence-gigafactory-consortia-and-establishment-ai_en
- Tender Specifications v3, s. 65: https://ec.europa.eu/info/funding-tenders/opportunities/portal/screen/opportunities/tender-details/docs/bc712395-692d-41ab-aa25-8e254ae86eb2-CN/CfT%20AIGF%20-%20Tender%20Specifications%20v3_V2.pdf#page=65

**Oberoende rapportering**
- Agence Europe, 27 november 2026: https://agenceurope.eu/en/bulletin/article/13991/24/ai-gigafactories-eurohpc-postpones-tender-submission-deadline-to-30-december

## Lombardiet – rättslig status

Sökning 10 december återfann Regione Lombardias översikt över L.R. 11/2026 och tidigare genomförandebeslut, men ingen slutlig text som säkert kan identifieras som den fullständiga ändring som rapporterades efter regionfullmäktiges behandling 30 november. BURL-publicering, exakt lydelse, övergångsregler och ikraftträdandedag för ändringen förblir **obekräftade**. ANSA/Reuters sammanfattningar ska inte användas som ersättning för den slutliga rättsakten.

- Officiell bakgrundssida: https://www.regione.lombardia.it/ambiente-e-territorio/autorizzazione-ambientali/autorizzazione-integrata-ambientale-aia/procedimento-unico-centri-dati

## GitHub-version och PR-spärr

- PR #71: Open / Draft, aktuell head `cf40048e1d2b42220d6ab8c379545f5c06efbb4b`.
- Aktuell head har inget separat chefredaktörsgodkännande. Äldre godkännanden gäller endast de uttryckligen angivna äldre commits.
- Ingen merge, cherry-pick, deploy, databasändring, frontendändring eller publicering.

## Route-test

Direkt curl 10 december 2026 kl. 03:14 EET mot startsida, AI-artikelns hash-route och backend `/api/health` gav för samtliga DNS-fel `Could not resolve host`, exit 6 och HTTP 000. Ingen LIVE-kontroll kunde genomföras.

## Redaktionell åtgärd

Ingen artikeltextändring motiveras enbart av att Lot 2:s frågefrist passerat: den aktuella artikeln anger redan 9 december som frågefrist och 30 december som separat anbudsfrist. Kontrollpunkten har dokumenterats i masterplanen. Nästa faktakontroll bör söka efter publicerade Q&A/tillägg efter 9 december och kontrollera om EuroHPC publicerar någon formell upphandlingsuppdatering före anbudsfristen.

