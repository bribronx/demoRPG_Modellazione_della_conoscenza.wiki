# 🏢Architettura e Responabilità
In questa pagina sono documentate in dettaglio le scelte architetturali prese e le responsabilità assegnate alle classi rispettando i principi SOLID

## Pattern MVC
Il gioco è stato sviluppato adottando il pattern architetturale **MVC (Model-View-Controller)** con l'aggiunta di un layer **Service** e un layer **Strategy**


## Design Pattern Applicati
| Design Pattern | Ruolo nel Progetto | Classi Chiave Coinvolte |
| :--- | :--- | :--- |
| **Model-View-Controller (MVC)** | Separa nettamente i dati di dominio (`model`), l'interfaccia grafica (`view` + FXML) e i coordinatori degli eventi (`controller`). | `Model`, `View`, `Controller` |
| **Strategy Pattern** | Consente di variare e scambiare a runtime i comportamenti di movimento e di attacco dei nemici senza modificare le classi concrete delle entità. | `EnemyMovementStrategy`, `AttackStrategy` e implementazioni |
| **Factory Method Pattern** | Centralizza la creazione delle viste grafiche, la configurazione iniziale dei viewport delle sprite e l'aggancio delle ombre dinamiche. | `EntityViewFactory` |
| **Observer / Listener Pattern** | Disaccoppia i servizi di gioco dalla UI inviando notifiche su eventi chiave (danno inflitto, morte di entità, guadagno XP, level-up). | `CombatListener`, `XpListener` |
| **DTO (Data Transfer Object)** | Struttura i dati da persistere su disco in classi serializzabili isolate dai nodi grafici della scena JavaFX. | `GameSaveData`, `PlayerSaveData`, `EnemySaveData` |
---
### ⚔️Combattimento e strategy
Il comportamento dei nemici è interamente delegato a strategie specializzate:
#### Strategie di Movimento (`EnemyMovementStrategy`):
- **`ZombieMovementStrategy`**: Quando il giocatore entra nell'`aggroRange`, calcola il vettore direzione normalizzato verso il bersaglio e si muove a velocità costante, orientando lo stato in `CHASING`.
- **`SlimeMovementStrategy`**: Movimento a carica intermittente. Alterna pause (`IDLE`) a balzi veloci verso il player (`MOVING`).
- **`SkeletonMovementStrategy`**: Movimento con un blocco nel caso stia attaccando
#### Strategie di Attacco (`AttackStrategy`):
- **`MeleeAttackStrategy`**: Rileva le entità all'interno del raggio di attacco in mischia e restituisce i bersagli validi.
- **`SlimeAttackStrategy`**: Causa danno da contatto esclusivamente se lo slime si trova nello stato di movimento/carica.
- **`SkeletonAttackStrategy`**: Non infligge danno corpo a corpo immediato; delega a `CombatService` lo spawn di un proiettile d'osso(`BoneProjectile`).
#### Meccaniche di Risoluzione del Combattimento (`CombatService`):
- **Knockback Integrato con la Mappa**: Al momento dell'impatto, il bersaglio subisce una spinta contraria alla direzione dell'attacco. Lo spostamento avviene a passi discreti verificando a ogni step che non si verifichino collisioni con tile solide.
- **Ciclo dei Proiettili**: I proiettili d'osso viaggiano lungo la direzione impostata; collidendo con un muro vengono distrutti, mentre collidendo con il player infliggono danno, applicano knockback e vengono rimossi.
- **Listener di Combattimento (`CombatListener`)**: Notifica asincrona di danno inflitto (per attivare l'effetto grafico di flash rosso) e di morte dell'entità (per avviare la dissolvenza, rimuovere i nodi dalla scena e assegnare XP).
---

### Service Layer
| Servizio | Responsabilità|
| :--- | :--- |
| `PlayerMovementService` | Elabora l'input da tastiera, applica il fattore diagonale $0.7\times$, aggiorna `Direction`/`EntityState` e separa i movimenti su $X$ e $Y$. |
| `EnemyMovementService` | Registro dei nemici attivi, delega dell'aggiornamento a `EnemyMovementStrategy` e verifica periodica dei tentativi di attacco. |
| `CombatService` | Risolve gli attacchi con calcolo prioritario della Difesa rispetto alla Salute, applica il knockback a passi discreti di 1 px e gestisce la fisica dei `BoneProjectile`. |
| `CollisionService` | Calcola le intersezioni tra `Hitbox` e mappa; identifica come solidi tutte le tile con $\text{ID} \ge 5$. |
| `XpService` | Applica la curva di XP esponenziale, notifica il Level Up e applica lo scaling incrementale ai nemici vivi. |
| `ItemService` | Gestisce posizionamento dell'item nella griglia, rileva la collisione con il player, ricarica la difesa e innesca l'animazione di pickup e rimozione nodi. |
| `MapBuilderService` | Legge il .txt contentente la mappa formata da una matrice di numeri ogni numero equivale ad una tile specifica, popola `collisionMap[][]` e disegna le tile grafiche sul `Canvas` JavaFX. |
| `PlayerCameraService` | Calcola la traslazione rispetto al player con zoom fisso a $6\times$, centrando lo schermo sul player e vincolando la vista ai confini della mappa (*clamping*). |
| `JsonSaveLoadService` | Implementa `SaveLoadService` serializzando/deserializzando lo stato completo su file JSON tramite **Google Gson**. |
| `AnimationService` | Controlla Timeline JavaFX per camminata, attacco e morte. |
| `LoadFramesService` | Classe utilitaria di caricamento sequenziale di array di `Image` dal classpath. |

---

### Model Layer
| Model | Caratteristiche |
| :--- | :--- |
| `Entity` *(abstract)* | Incapsula (x, y), dimensioni, bounding box, salute, difesa, danno, velocità, livello, XP, direzione e stato. Implementa la logica di danno in `takeDamage()`. |
| `Player` | Estende `Entity` impostando le statistiche iniziali. |
| `Slime`, `Zombie`, `Skeleton` | Sottoclassi concrete che configurano statistiche base, `aggroRange`, `attackRange` e associano le Strategy specifiche. |
| `Hitbox` | Record immutabile`(x, y, width, height)` con metodo matematico di intersezione `intersects(Hitbox other)`. |
| `BoneProjectile` | Modello fisico del proiettile: coordinate (x, y), velocità, danno e raggio massimo. |
| `Item`, `ShieldItem`, `SwordItem` | Modelli degli oggetti collezionabili a terra con coordinate e stato `collected`. |
| `GameSaveData`, `PlayerSaveData`, `EnemySaveData` | DTO per la serializzazione pulita priva di dipendenze da JavaFX. |

### Modello di Dominio ed Entità
Tutti i personaggi del gioco ereditano dalla classe astratta `Entity`, che implementa l'interfaccia `Targetable`:
- **Gestione Salute e Difesa**:
  Quando un'entità subisce danno (`takeDamage`), il valore viene prima assorbito dai punti scudo (`defense`). Solo l'eventuale danno residuo decrementa i punti vita (`health`).
- **Hitbox**:
  Ogni entità mantiene coordinate globali (X, Y), larghezza e altezza logica, oltre a offset e dimensioni della propria hitbox di collisione (`hitboxOffsetX`, `hitboxOffsetY`, `hitboxWidth`, `hitboxHeight`).
  Il metodo `getHitboxAt(deltaX, deltaY)` permette di calcolare in anticipo la hitbox traslata, rendendo possibile la validazione preventiva di ogni spostamento prima di applicarlo alle coordinate effettive.

---

### View Layer

| Componente View | Caratteristiche e Responsabilità |
| :--- | :--- |
| `EntityViewFactory` | Factory statica centralizzata per la creazione di `ImageView`, ritagli viewport e ombre collegate tramite property binding JavaFX. |
| `EntityView` | Wrapper visivo per entità (Player e Nemici): mantiene sprite e ombra, sincronizza le coordinate a schermo e gestisce il feedback visivo di hit. |
| `ItemView` *(abstract)* | Wrapper visivo per oggetti a terra: gestisce sprite, ombra e l'animazione di raccolta `playPickupAnimation()`. |
| `ShieldItemView` | Sottoclasse concreta di `ItemView` che visualizza lo scudo a terra caricando lo sprite dello scudo e la rispettiva ombra. |
| `SwordItemView` | Sottoclasse concreta di `ItemView` che visualizza la spada a terra caricando lo sprite della spada e la rispettiva ombra. |
| `EnemyAnimationRenderer` | Renderer e cache centralizzata delle animazioni dei nemici (`Skeleton`, `Slime`, `Zombie`): gestisce le `Timeline` e seleziona i frame in base a tipo, stato (`IDLE`, `MOVING`, `CHASING`) e direzione. |
| `BoneProjectileView` | Wrapper visivo del proiettile d'osso: sincronizza la posizione con il modello logico e cicla un'animazione dell'osso che rotea. |
---
### Controller Layer
| Controller | Caratteristiche e Responsabilità |
| :--- | :--- |
| `Launcher` | Entry point dell'applicazione JavaFX: inizializza lo `Stage` primario, carica `fxml/main-menu.fxml`, imposta la modalità a schermo intero e gestisce il toggle Fullscreen tramite tasto <kbd>F11</kbd>. |
| `MainMenuController` | Gestisce le interazioni del menu di avvio (Nuova Partita, Continua, Esci), verifica l'esistenza del file `saves/savegame.json` prima del caricamento e riproduce l'animazione di anteprima del player tramite un `AnimationTimer` dedicato. |
| `GameController` | Orchestratore principale del mondo di gioco: inietta  servizi, gestisce lo spawn iniziale di entità/item, esegue il Game Loop(`AnimationTimer`), coordina salvataggio/caricamento rapido e ascolta gli eventi di danno e morte tramite `CombatListener`. |
| `PlayerController` | Gestisce l'interazione con il giocatore: intercetta gli input da tastiera (<kbd>WASD</kbd>, <kbd>SPAZIO</kbd>, <kbd>ESC</kbd>, <kbd>F5</kbd>, <kbd>F9</kbd>), aggiorna le barre dell'HUD (Salute, Difesa, XP), controlla i menu di Pausa, Game Over e Level Up e mostra le notifiche a schermo. |
---
