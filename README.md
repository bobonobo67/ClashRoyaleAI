# ClashRoyaleAI 1.0 — progetto Android iniziale

Progetto Android nativo in Kotlin e Jetpack Compose.

## Contenuto effettivo
- Interfaccia Android con Home, Assistente, Simulatore e Impostazioni.
- Motore tattico euristico locale iniziale.
- Simulatore astratto locale dimostrativo.
- Nessuna connessione ai server di Clash Royale.
- Nessuna acquisizione dello schermo o automazione del gioco.
- Nessun modello neurale addestrato incluso.

Questa consegna è uno starter project, non ancora l'app completa con AI addestrate. L'analisi automatica delle partite richiederà acquisizione schermo esplicitamente autorizzata, riconoscimento visivo on-device e test. L'AI autonoma richiederà un simulatore più fedele e un processo di training.

## Requisiti
- Android Studio recente
- JDK 17
- Android SDK 35
- Connessione internet per il primo Gradle Sync

## Generare l'APK
1. Aprire la cartella del progetto in Android Studio.
2. Attendere Gradle Sync.
3. Selezionare **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. L'APK debug sarà in `app/build/outputs/apk/debug/app-debug.apk`.
5. Trasferire il file sul telefono e installarlo autorizzando la sorgente, se Android lo richiede.

## Passi successivi
1. Realizzare un simulatore con carte, costi, ciclo, corsie, torri e regole più fedeli.
2. Creare dataset e valutare le decisioni.
3. Integrare riconoscimento visivo on-device.
4. Addestrare/esportare un modello compatibile con Android, misurando latenza e memoria sul dispositivo.

## Fair play
L'app è progettata come assistente informativo e ambiente di simulazione. Non deve pilotare il client online né automatizzare input nelle partite online.
