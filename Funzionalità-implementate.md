# ⚔️ Funzionalità e Meccaniche di Gameplay

In questa pagina sono documentate in dettaglio tutte le **funzionalità di gameplay**, le **meccaniche di combattimento**, la **progressione**, l'**intelligenza artificiale dei nemici** e la **gestione dello stato di gioco** implementate nel gioco.

---
## 1. 🕹️ Sistema di Movimento del Giocatore
Il movimento del protagonista è gestito da `PlayerMovementService` ed eseguito a ogni iterazione del Game Loop:
* **Tasti di Controllo**: Supporto completo per <kbd>W</kbd>, <kbd>A</kbd>, <kbd>S</kbd>, <kbd>D</kbd> e per le frecce direzionali.
* **Normalizzazione del Movimento Diagonale**: Premendo contemporaneamente due direzioni ortogonali (es. <kbd>W</kbd> + <kbd>D</kbd>), il vettore $(\Delta x, \Delta y)$ viene moltiplicato per **`0.7`** per prevenire un aumento della velocità di movimento in diagonale.
* **Gestione degli Stati e dell'Orientamento**:
  * Se ci sono tasti premuti: lo stato dell'entità diventa `EntityState.MOVING` e la direzione (`Direction.UP`, `DOWN`, `LEFT`, `RIGHT`) viene allineata all'asse di spostamento principale.
  * In assenza di input: lo stato torna a `EntityState.IDLE`.
* **Animazioni Direzionali**: Durante il movimento, `AnimationService` cicla tra 6 frame per ciascuna delle quattro direzioni con un intervallo di 100 ms per frame.
---
## 2. ⚔️ Sistema di Combattimento
Il combattimento è coordinato centralmente da `CombatService` e implementa lo **Strategy Pattern** per l'attacco associato ad ogni oggetto di tipo `Enemy` per calcolare aree d'impatto, tempi di recupero e tipologie di danno.

* ### Attacco Melee del Giocatore (`MeleeAttackStrategy`)
  * **Tasto di Attacco**: <kbd>SPAZIO</kbd>.
  * **Cooldown di Sicurezza**: **0.5 secondi** per impedire un attacco continuo.
  * **Calcolo della direzione di attacco**: L'area di impatto dell'attacco viene calcolata dinamicamente nella direzione in cui si trova adesso il player
* ### Sistema di knockback
  * Quando un'entità (giocatore o nemico) viene colpita, subisce una spinta all'indietro di **16 pixel** calcolata a partire dal punto di impatto, il knockback è facilmente modificabile per personalizzare diverse entità con diversi knockback
  * Lo spostamento avviene a passi di 1 pixel con controllo preventivo delle collisioni, impedendo la compenetrazione all'interno dei muri dopo il colpo.
* ### Feedback visivo del danno
  * Ogni colpo andato a segno attiva `EntityView.playHitEffect()` che da un feedback visivo del danno avvenuto colorando l'entità di rosso

## 3. 🛡️ Meccanica Difesa e Punti Salute
La salute dell'entità è protetta da un valore di **Difesa** che agisce come scudo:
* **Meccanismo della salute**: La difesa è applicabile ad ogni entità, quando un'entità ha della difesa quando viene colpita viene prima scalata quest'ultima solo quando la difesa arriva a 0 allora il prossimo colpo ricevuto andrà a colpire i punti salute.
* **Comportamento della Difesa**: Non si rigenera autonomamente nel tempo, si ricarica raccogliendo gli scudi (`ShieldItem`) distribuiti nella mappa oppure salendo di livello e aumentando la statistica della difesa.
* **Morte del Player**:
  * Quando i Punti Salute scendono a 0:
    1. Il Game Loop si arresta immediatamente.
    2. Viene riprodotta l'animazione di morte del player.
    3. Viene mostrata a schermo la finestra di **Game Over** con il pulsante per ricaricare l'ultimo salvataggio o per uscire dal gioco.
---
## 4. 👾 Comportamenti dei Nemici
Ciascuna tipologia di nemico possiede logiche dedicate basate su strategie indipendenti:
| Nemico | Strategia di Movimento | Strategia di Attacco | Caratteristiche Principali |
| :--- | :--- | :--- | :--- |
| **🟢 Slime** | `SlimeMovementStrategy` | `SlimeAttackStrategy` | Movimento a balzi con cooldown tra un balzo e l'altro, danno da contatto durante il salto. |
| **🧟 Zombie** | `ZombieMovementStrategy` | `MeleeAttackStrategy` | Inseguimento costante a velocità ridotta, attacco corpo a corpo ravvicinato. |
| **💀 Scheletro** | `SkeletonMovementStrategy` | `SkeletonAttackStrategy` | Mantenendo la distanza scaglia proiettili d'osso a lungo raggio, si arresta durante il tiro. |

Il proiettile d'osso è un'entità a parte, nasce al lancio dello scheletro e si distrugge quando collide con una tile solida o contro il player.
Lo scheletro una volta eseguito l'attacco lancia il proiettile d'osso in una traiettoria lineare nella direzione dove punta nel momento dell'attacco.
Ogni nemico, compreso il proiettile d'osso, sono modificabili facilmente in ogni sfaccettatura per eventuali patch di bilanciamento.

---
## 5. ⭐ Progressione Esperienza e Level Up
Il sistema di crescita del Player è coordinato da `XpService`:
### A. Rilascio Punti Esperienza (XP)
All'eliminazione di un nemico il giocatore ottiene:
* **Slime**: +25 XP
* **Zombie**: +40 XP
* **Scheletro**: +60 XP
### B. Formula di Avanzamento Livello
La quantità di XP necessaria per passare dal livello $L$ al livello successivo $L+1$ segue la formula esponenziale:
* XPrichiesti (L) = $$50 \times 1.5^{L - 1}$$
> Dove 50 è `BASE_XP_REQUIRED` e 1.5 è `XP_GROWTH_FACTOR`

### C. Scheda di Potenziamento (Level Up Card)
Al raggiungimento della soglia di XP il gioco entra in pausa automaticamente e apre una finestra di scelta dell'attributo da potenziare:
* **Salute**: +15 di salute massima
* **Difesa**: +5 di difesa massima
* **Attacco**: +6 di danno
Alla scelta del potenziamento di salute o difesa vengono ripristinati totalmente la relativa scelta
Se i punti ottenuti superano più soglie contemporaneamente, la variabile `pendingLevelUps` mantiene aperta la card consentendo tutte le scelte accumulate.

### D. Scaling Dinamico dei Nemici
Ad ogni passaggio di livello del giocatore, tutti i nemici ancora vivi nella mappa incrementano le proprie statistiche tramite `scaleEnemiesStats()` compreso il guadagno di xp per il player

---

## 6. 🛡️ Oggetti e Sistema di Raccolta (Item System)
La gestione dei collezionabili a terra è affidata a `ItemService`, gli oggetti presenti sono:
* **Scudo**: Alla raccolta farà recuperare al player una piccola quantità di difesa(sono tutti settati a +20 di difesa ma sono modificabili)
* **Spada**: In un'implementazione futura dovrà dare un potenziamento all'attacco del player aggiungendo una barra della magia alla sua raccolta e permettendo il lancio di quest'ultima nella direzione di attacco in traiettoria lineare come incantesimo 
* **Animazione di Raccolta (`playPickupAnimation`)**: Quando collide con il player, l'ombra a terra viene eliminata e l'oggetto si solleva di $16\text{ px}$ dissolvendosi in $250\text{ ms}$ prima dell'eliminazione dalla scena.
---

## 7. 🎥 Telecamera con Zoom e Clamping
La telecamera in `PlayerCameraService` garantisce una visuale fluida e centrata:
* **Zoom**: Ingrandimento fisso a **$6\times$** applicato al nodo radice del mondo di gioco.
* **Inseguimento Dinamico**: Centra costantemente la schermata sulle coordinate $(\text{X}, \text{Y})$ del personaggio
* **Clamping)**: La visuale si arresta quando il campo visivo tocca i margini estremi della mappa, evitando la comparsa di aree vuote oltre i limiti del livello.
---

## 8. 🗺️ Griglia della Mappa e Motore di Collisione
* **Mappa da File Matrice**: `MapBuilderService` effettua il parsing di `world1.txt` e disegna i tile su un `Canvas` JavaFX.
* **Regola di Solidità**: Qualsiasi tile con **$\text{ID} \ge 5$** (Alberi, Muri in pietra, Acqua) è solido e invalicabile sia per le entità che per i proiettili.

---

## 9. 💾 Salvataggio e Caricamento Rapido (Quick Save / Load)
* **Salvataggio Rapido (<kbd>F5</kbd>)**: Serializza istantaneamente su `saves/savegame.json` coordinate, direzione, stato, statistiche complete del giocatore (HP, Difesa, Danno, XP, Livello) e posizioni/statistiche di tutti i nemici sopravvissuti.
* **Caricamento Rapido (<kbd>F9</kbd>)**: Ripristina completamente lo stato di gioco salvato, azzerando e ricreando le entità e aggiornando gli elementi dell'HUD.
* **Notifica a Schermo**: Conferma visiva a tempo in dissolvenza in alto a sinistra dopo ogni salvataggio o caricamento.

---

## 10. ⌨️ Tabella Riassuntiva dei Comandi di Gioco
| Comando / Tasto | Azione Eseguita | Dettagli |
| :--- | :--- | :--- |
| <kbd>W</kbd>, <kbd>A</kbd>, <kbd>S</kbd>, <kbd>D</kbd> / Frecce | **Movimento 4 Direzioni** | Camminata con normalizzazione diagonale a $0.7\times$ |
| <kbd>SPAZIO</kbd> | **Attacco Melee con Spada** | Fendente orientato con cooldown di 0.5s e knockback |
| <kbd>ESC</kbd> | **Menu di Pausa** | Mette in pausa il gioco e mostra il menu di opzioni |
| <kbd>F5</kbd> | **Salvataggio Rapido** | Scrittura istantanea su `saves/savegame.json` |
| <kbd>F9</kbd> | **Caricamento Rapido** | Ripristino istantaneo da `saves/savegame.json` |
| <kbd>F11</kbd> | **Schermo Intero** | Attiva o disattiva la modalità a schermo intero |