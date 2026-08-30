# 🤖 Dichiarazione uso di AI

Per lo sviluppo del progetto è stato usato un assistente AI (Gemini) come aiuto nella realizzazione dello stesso.
L'obiettivo dell'integrazione dell'AI è stato principalmente supporto nella scrittura di codice ripetitivo, brainstorming, refactoring, debugging e comprensione della libreria JavaFX. Ogni proposta dell'assistente è stata compresa, interpretata e adattata ai requisiti del progetto.


## Ambiti di Applicazione dell'AI nel Progetto
L'assistente AI è stato consultato specificamente nelle seguenti aree:

### 🏢 Architettura del Software e Design Pattern
* Valutazione dell'applicazione dello **Strategy Pattern** per i comportamenti dei nemici (`EnemyMovementStrategy` e `AttackStrategy`).
* Brainstorming per l'applicazione del **Factory Pattern** (`EntityViewFactory`) per l'istanziazione centralizzata delle view e delle ombre.
* Implementazione dell'**Observer / Listener Pattern** (`CombatListener`, `XpListener`) per disaccoppiare gli eventi di gioco dalla grafica.
* Aiuto nel refactoring nella divisione della view dal model

### 🖼️ Interfaccia Grafica e Libreria JavaFX
* Approfondimento delle API grafiche di JavaFX (`AnimationTimer`, `Canvas`, `ImageView`, `Viewport`).
* Utilizzo avanzato del **JavaFX Property Binding** per agganciare dinamicamente la posizione e le ombre ai nodi `ImageView`.
* Configurazione delle animazioni temporizzate (`Timeline`, `ParallelTransition`, `FadeTransition`, `TranslateTransition`).
* Gestione dei filtri di eventi per la modalità a schermo intero (<kbd>F11</kbd>) e per il menu di pausa (<kbd>ESC</kbd>).

### ⚔️ Logiche di Gameplay e Geometria
* Implementazione dell'algoritmo di **Knockback**: avanzamento a passi di 1 pixel con controllo preventivo delle collisioni per evitare la compenetrazione all'interno dei muri.
* Calcolo delle hitbox.
* Aiuto nella logica del Game Loop
* Supporto nella logica di rimbalzo dello Slime e nella traiettoria dei proiettili d'osso.

### 💾 Persistenza e Gestione Dati
* Strutturazione dei **DTO** (`GameSaveData`, `PlayerSaveData`, `EnemySaveData`) per consentire la serializzazione/deserializzazione pulita tramite **Google Gson**

### ✍️ Revisione e miglioramento della documentazione
---
L'intelligenza artificiale è stata impiegata come **supporto ausiliario** e non come sostituto del lavoro progettuale. Ogni proposta o suggerimento generato è stato **compreso, revisionato, adattato e validato manualmente** per i requisiti di qualità del progetto.