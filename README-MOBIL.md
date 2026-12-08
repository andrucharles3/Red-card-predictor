# Red Card Predictor PRO LIVE – mobilversion

PWA til Android/iPhone med to tilstande:
- Kommende kampe: historiske CSV-data fra Open Matchday.
- Live Scanner: igangværende kampe, stilling, kampur og tilgængelige kortbegivenheder fra ESPN's offentlige scoreboard/summary-endpoints.

## Installation på GitHub Pages
Upload filerne i denne mappe direkte til repository'ets rod (ikke en undermappe), og commit. GitHub Pages skal være sat til `main` / `/(root)`.

## Data og begrænsninger
- Ingen Betano-login, API-nøgle eller betalt statistikabonnement kræves.
- Live-data hentes fra ESPN's offentlige, uofficielle JSON-feed. Det er ikke et officielt garanteret API, dækningen er kun udvalgte konkurrencer, og ESPN kan ændre eller begrænse feedet.
- Liveopdatering sker som standard hvert 45. sekund. Data kan være forsinkede eller mangle.
- Liveprocenten er en eksperimentel heuristik for sandsynligheden for mindst ét yderligere rødt kort fra det aktuelle tidspunkt til slutfløjt. Den bruger resterende spilletid, gule kort, scoreforskel og tilgængelige frispark. Den er ikke historisk kalibreret og må ikke opfattes som en sikker bettingprognose.
- Kommende kampe anvender Open Matchday-data. Den upstream-kilde har ujævn liga-dækning og opdateres ikke live.
- Kildernes vilkår og attribution skal overholdes. Ingen tilknytning til ESPN, Betano eller Opta.

## PWA
GitHub Pages skal bruge HTTPS. Android: Chrome → ⋮ → Installer app / Føj til startskærm. iPhone: Safari → Del → Føj til hjemmeskærm.
