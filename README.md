# CRM Vergelijker – hypotheek- en assurantieadviseurs

Standalone vergelijkingssite (één `index.html`, geen build-step, geen externe API's, geen localStorage) voor CRM/back-office-pakketten:
GetMore, Assu, SUPP (Suppsonic), Assistent, Online Pro, ePlus, eBlinqx, Accelerate, DossierData en Novulo.

## Functies
- Ranglijst met instelbare weging per onderdeel en doelgroepfilter
- Vergelijkingsmatrix (filter per onderdeel, zoeken, alleen verschillen) met toelichting per cel
- 2–3 pakketten naast elkaar
- Leverancierskaarten met sterke punten, aandachtspunten en bronnen
- Print/PDF via `window.open()` (werkt ook in een Google Sites-iframe)

## Gegevens bijwerken
Alle inhoud staat in het `DATA`-object bovenin het script in `index.html`.
Per criterium: `"ja"`, `"deels"`, `"nee"` of `"onb"` (ontbrekend = onbekend), met optionele toelichting in `notes`.

Peildatum gegevens: december 2026, uitsluitend openbare bronnen van leveranciers/partners.
