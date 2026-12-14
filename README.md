# GymLog

Applicazione web statica per registrare gli allenamenti A-D, consultare lo storico e gestire backup JSON/CSV.

## Versione 1.3

- Pulsante **Copia analisi AI** in Export: prepara un testo pronto da incollare in una chat AI con la settimana selezionata, confronto con fino a 4 settimane precedenti, contesto facoltativo e richiesta di feedback per giornata, valutazione settimanale e proposte per la settimana successiva
- Nessun invio automatico dei dati: il testo viene solo copiato negli appunti

## Versione 1.2

- Più schede salvate, ciascuna con 2-6 giornate (per esempio A-B-C oppure A-B-C-D)
- Editor per creare, duplicare, modificare, archiviare e attivare schede
- Esercizi con obiettivo serie/reps e recupero modificabile
- Settimane indipendenti per ogni scheda e storico separato per scheda
- Recap PDF settimanale, mensile e annuale con riepilogo, progressi e dettaglio sessioni
- Backup JSON con schede e allenamenti; importazione compatibile con i backup precedenti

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
