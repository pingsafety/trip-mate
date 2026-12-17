# Trip-Mate · Protetto da Crittografia Client-Side

Questa repository ospita la versione web protetta dell'applicazione di viaggio pubblicata su GitHub Pages (`https://pingsafety.github.io/trip-mate/`).

## Sicurezza & Privacy
- **Crittografia reale lato client**: l'intero contenuto applicativo (HTML, CSS e dati) è cifrato con **AES-256-GCM** e chiave derivata tramite **PBKDF2-HMAC-SHA256** (600.000 iterazioni) via Web Crypto API.
- **Zero testo in chiaro nel repository pubblico**: nessun itinerario, nota o dato personale è leggibile nel file `index.html` pubblicato senza decifrazione locale nel browser.
- **Cassaforte Locale**: eventuali codici di prenotazione (PNR, numeri ordine, nominativi) restano comunque esclusi dal pacchetto e gestibili solo nel `localStorage` locale del proprio dispositivo.
