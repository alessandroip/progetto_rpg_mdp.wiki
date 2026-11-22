# Classi e responsabilità

Questa pagina descrive, package per package, il compito di ogni classe e interfaccia. I valori numerici di eroi e nemici sono in [Funzionalità](Funzionalità), le fasi della partita in [Architettura](Architettura) e il formato del salvataggio in [Persistenza](Persistenza). Parametri, risultati ed eccezioni di ogni metodo sono documentati nella Javadoc dei sorgenti.

Tutti i package si trovano sotto `it.unicam.cs.mpgc.rpg130540`.

## Modello (`model`)

| Classe | Responsabilità |
|---|---|
| `Entity` (astratta) | Stato comune a eroi e nemici: nome, PV attuali e massimi, attacco. Il costruttore rifiuta nomi vuoti e statistiche non positive. `takeDamage()` non porta i PV sotto zero e rifiuta danni negativi; `heal()` cura fino al massimo e non agisce su un personaggio sconfitto. Non esiste un campo di "vita" separato: `isAlive()` è vero se i PV sono maggiori di zero. |
| `Hero` (astratta) | Aggiunge l'inventario personale e richiede `getSpecialAbility()` e `getSpecialDefense()`. `increaseAttack()` applica bonus permanenti con somma controllata (`Math.addExact`); `restoreCombatStats()` reimposta PV e attacco al caricamento, senza conoscere JSON o file. |
| `RobinHood`, `LittleJohn` | Configurano statistiche iniziali e associano abilità e difesa. Non decidono quando usarle: la disponibilità è controllata da `Fight`. |
| `Enemy` (astratta) | `receiveHit()` applica le protezioni del nemico prima di sottrarre i PV; `prepareAttack()` restituisce il colpo che il nemico annuncia. Le versioni di base non hanno protezioni e usano un attacco semplice. |
| `EnemyAttack` | Nome e danno di un colpo annunciato. Lo stesso oggetto viene mostrato al giocatore e poi risolto, senza prepararne un secondo durante la scelta della difesa. |
| `SimpleGuard`, `StrongGuard`, `Bodyguard`, `Mage`, `King` | Specializzano `prepareAttack()` e, tranne la guardia semplice, `receiveHit()`, ciascuna con il proprio stato (alternanza degli attacchi, contatore dei colpi, barriera o scudi). Le sequenze avanzano quando un attacco viene preparato: un'azione stordente la salta. I colpi da zero non consumano barriere o scudi. |

`Fight` chiama `receiveHit()` sul tipo `Enemy` senza distinguere le sottoclassi: il comportamento specifico è scelto dal polimorfismo.

Limite noto: i campi di `Entity` sono `protected`, quindi le sottoclassi devono rispettare da sole i vincoli sui valori.

## Abilità e difese (`abilities`, `abilities.defenses`)

| Tipo | Responsabilità |
|---|---|
| `Ability` (interfaccia) | Nome, calcolo del danno a partire dall'attacco corrente e indicazione se la risposta nemica viene saltata. Implementazioni: `PreciseShot` (attacco +3) e `StunningBlow` (stesso danno, risposta saltata anche se il danno è annullato). |
| `Defense` (interfaccia) | Nome e calcolo del danno residuo di un colpo annunciato. Implementazioni: `Dodge` (annulla il danno) e `Parry` (riduce di due, minimo zero). |

Queste classi calcolano soltanto il valore: non sottraggono PV e non contano gli utilizzi. Entrambi sono compito di `Fight`.

## Combattimento e progressione (`game`)

| Classe | Responsabilità |
|---|---|
| `Encounter` | Associa un nemico al bottino previsto. Ottenere un incontro non assegna il bottino. |
| `EncounterFactory` | `createEncounter(livello)` crea un nuovo nemico per i livelli da uno a cinque con un bottino di dieci monete e rifiuta gli altri livelli. `getLastLevel()` restituisce l'ultimo livello. |
| `Fight` | Gestisce un solo scontro: fase del turno (`TurnPhase`), utilizzi speciali già consumati e colpo annunciato. |
| `Rewards` | Conserva onore e monete da donare (`registerVictory()`, `donateLoot()`, `restoreHonor()`) e crea le quattro opzioni di ricompensa (`createRewardOptions()`). |
| `GameSession` | Coordina la partita: tiene lo stesso eroe per tutti gli incontri, il livello corrente, il `Fight` attivo e la fase complessiva (`Phase`). |
| `Phase`, `TurnPhase` | Fasi della partita e del singolo combattimento (vedi [Architettura](Architettura)). |

**`Fight`.** L'eroe agisce con `attack()`, `useSpecialAbility()` o `useArtifact()`. Se il nemico sopravvive e l'azione non lo stordisce, `Fight` prepara il colpo e passa alla fase di difesa; il giocatore sceglie tra `receiveAttack()` e `useSpecialDefense()`. L'azione conclude lo scontro, salta la risposta oppure passa il turno. Le chiamate fuori fase vengono ignorate e i metodi `canUse...()` indicano alla GUI cosa è disponibile.

**`GameSession`.** Ha due costruttori: uno per una nuova partita e uno per il caricamento, che ricrea il livello già completato con un nemico sconfitto e riparte da `BETWEEN_ENCOUNTERS` senza riassegnare ricompense. Ogni operazione controlla la fase, delega a `Fight` o a `Rewards` e aggiorna l'esito. I getter di sola lettura servono a GUI e salvataggio. La sessione non conosce JavaFX e non apre finestre.

## Inventario e manufatti (`items`)

| Tipo | Responsabilità |
|---|---|
| `Artifact` (interfaccia) | `getName()` e `use(Hero)`, che restituisce `true` solo se l'effetto è stato applicato. Un manufatto non si rimuove da solo e non decide la fase del combattimento. |
| `InventoryManager` | Lista dei manufatti di un singolo eroe. `use(indice, eroe)` rimuove l'oggetto solo se l'uso riesce; `getItemNames()` e `copyItems()` restituiscono nuove liste (la seconda è una copia superficiale). |
| `HealingArtifact` (astratta) | Cura fino ai PV massimi. Se l'eroe è sconfitto o a vita piena l'uso fallisce e l'oggetto resta nell'inventario. |
| `HealingPotion`, `WildHealingPlant` | Sottoclassi di `HealingArtifact`: definiscono solo il nome mostrato al giocatore. |
| `AttackBoostArtifact` (astratta) | Aumenta permanentemente l'attacco di un eroe vivo. |
| `StrengthPotion`, `Blowpipe` | Sottoclassi di `AttackBoostArtifact`: definiscono solo il nome mostrato al giocatore. |

La logica di cura e di potenziamento è condivisa nelle due classi astratte, quindi un nuovo oggetto dello stesso tipo richiede solo una sottoclasse con il nome. Non esiste un catalogo dei manufatti: le opzioni sono dichiarate in `Rewards` e i tipi salvabili sono riconosciuti nella persistenza.

## Persistenza (`persistence`)

| Tipo | Responsabilità |
|---|---|
| `SaveData`, `HeroSave`, `ItemSave` | Contenitori dei dati serializzati in JSON. |
| `GameSaver` | Estrae i dati dalla `GameSession`. |
| `SaveDataValidator` | Controlla coerenza e regole dei dati. |
| `SaveLoader` | Ricostruisce eroe, inventario e sessione dai dati validati. |
| `SaveRepository` (interfaccia) | Contratto `save(SaveData)` / `load()`. |
| `SaveManager` | Implementa il repository con Jackson sul file `save.json`. |
| `GameSaveService` | Coordina le operazioni nell'ordine corretto. |

## Interfaccia grafica (`ui`, `ui.controllers`)

L'interfaccia usa JavaFX con FXML, costruiti con Scene Builder. Gli FXML descrivono disposizione e stile, i controller gestiscono gli eventi e aggiornano la schermata. Le regole di gioco non vengono ricalcolate nella GUI.

| FXML | Controller | Schermata |
|---|---|---|
| `MainMenu.fxml` | `MainMenuController` | Nuova partita, caricamento, uscita. |
| `HeroSelection.fxml` | `HeroSelectionController` | Confronto dei due eroi e scelta. |
| `Game.fxml` | `GameController` | Combattimento, inventario, ricompense, salvataggio, abbandono. |
| `GameOver.fxml` | `GameOverController` | Nuova selezione, menu, uscita. |
| `Victory.fxml` | `VictoryController` | Menu e uscita dopo la donazione finale. |

| Classe | Responsabilità |
|---|---|
| `Main` | Estende `Application`: crea factory e componenti di persistenza, istanzia `SceneManager` e mostra il menu. |
| `SceneManager` | Mantiene un unico `Stage` e ne cambia la scena. Collega le azioni dei controller alla creazione della partita, al caricamento (con un `Alert` in caso di `IOException`) e alle schermate finali. |
| `MainMenu`, `HeroSelection`, `GameWindow` | Caricano il rispettivo FXML, recuperano il controller, lo configurano con le azioni ricevute e restituiscono la `Scene`. `GameWindow` non crea una finestra: la scena va nello `Stage` principale. |
| `GameController` | Ogni azione chiama la sessione e poi `refresh()`, che legge lo stato e abilita solo i comandi consentiti. Rileva sconfitta e vittoria e richiede una sola volta la schermata finale (`endingShown`). Gestisce salvataggio e abbandono con conferma. |

I controller ricevono `Runnable` o `Consumer<Hero>` e non dipendono da `SceneManager`. Il `GameController` legge la sessione in `configure()` e non in `initialize()`, perché durante il caricamento dell'FXML la sessione non è ancora disponibile.

Flusso tipico: `Main` → `SceneManager` → classe di caricamento → controller → callback di navigazione → `SceneManager`.

## Immagini

`robin-hood.png` e `little-john.png` sono in `src/main/resources/images/heroes`; non ci sono animazioni. Derivano dal pacchetto [robinHood_ di Kevin's Mom's House](https://kevins-moms-house.itch.io/robinhood), indicato come CC0. Sono asset esterni e non creati dall'autore del progetto.