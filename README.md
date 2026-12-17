# NetZeker ESS Configurator

Standalone web-app voor de NetZeker ESS-configuratie (Victron MultiPlus-II GX + Pylontech US5000). Gegevens blijven lokaal in de browser (localStorage).

## Billit-koppeling (rechtstreeks vanuit de browser)

1. Bewaar in **Proton Pass** een item met als URL `https://ztephanez-dev.github.io` en als wachtwoordveld de **Billit API-sleutel**.
2. Open de app, sectie **⚙ Billit-verbinding**: klik in het sleutelveld en vul in via de Proton Pass-extensie (PartyID staat vooringevuld). Vink eventueel "bewaar in deze browser" af om de sleutel enkel in de sessie te houden.
3. Klik **Test verbinding**: dit toont meteen of de browser api.billit.be rechtstreeks mag aanroepen (CORS) en of de sleutel geldig is.
4. Knop **⚡ Klant rechtstreeks in Billit aanmaken** (sectie 1) en **⚡ Offerte rechtstreeks in Billit klaarzetten** (sectie 5) werken dan zonder copy&paste. Offertes worden als concept aangemaakt en nooit automatisch verstuurd.

De sleutel staat nooit in dit repository en wordt nooit ergens anders naartoe gestuurd dan naar api.billit.be zelf.
