# GymLog

Applicazione web statica per registrare gli allenamenti A-D, consultare lo storico e gestire backup JSON/CSV.

## Versione 1.1

- Timer di recupero ancorato all'orologio reale, con beep ad app aperta
- Data locale Europe/Rome
- Importazione backup con validazione, anteprima e conferma
- Valori precedenti precompilati, ma salvati solo per gli esercizi modificati

## Caratteristiche

- HTML, CSS e JavaScript in un unico `index.html`
- Dati salvati localmente nel browser con IndexedDB
- Esportazione e ripristino tramite backup JSON
- Esportazione CSV
- Manifest e service worker per l'uso da schermata Home e offline
- Nessun backend e nessun database remoto

## Pubblicazione

Il repository può essere pubblicato con GitHub Pages dal branch `main`, cartella root.

## Dati personali

I backup e i CSV personali non vanno committati: sono esclusi tramite `.gitignore`. Per popolare una nuova installazione, aprire **Backup / Export** e usare **Ripristina Backup (JSON)**.

## Uso su iPhone

1. Aprire l'indirizzo GitHub Pages in Safari.
2. Toccare **Condividi**.
3. Scegliere **Aggiungi a Home**.
4. Aprire GymLog dall'icona creata.
