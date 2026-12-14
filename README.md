# Polar live ECG – cardiale revalidatie

Webpagina die live een 1-afleidings-ECG (Polar H10) of hartfrequentie en RR-intervallen (Polar H9) toont via **Web Bluetooth**, met automatische beoordeling van de signaalkwaliteit.

**Gebruik:** open de GitHub Pages-link in **Chrome** of **Edge** (laptop of Android-tablet) en tik op *+ Sensor verbinden*.

## Veiligheid en privacy
- Eén statisch bestand (`index.html`). Er is niets te installeren en er worden geen externe bibliotheken geladen.
- De Content-Security-Policy `default-src 'none'; connect-src 'none'` zorgt ervoor dat de browser elk netwerkverkeer vanuit de pagina blokkeert.
- Er wordt niets opgeslagen: geen cookies, geen localStorage, geen bestanden. Er worden geen patiëntgegevens verwerkt.
- De data gaat via Bluetooth van de sensor naar de browser en verlaat het toestel niet.

## Beperkingen
- Dit is **geen medisch hulpmiddel**. De pagina is bedoeld voor monitoring tijdens de training en vervangt geen 12-afleidingen-ECG of gecertificeerde telemetrie.
- De Polar H9 levert geen ECG-golfvorm, alleen hartfrequentie en RR-intervallen.
