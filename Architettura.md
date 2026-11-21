# Architettura

## Organizzazione del codice

| Parte | Responsabilità |
|---|---|
| `Main` | Avvia JavaFX e costruisce le dipendenze. |
| `model` | Dati e operazioni comuni dei personaggi. |
| `model.heroes` | Eroe astratto e configurazione dei due protagonisti. |
| `model.enemies` | Nemici, protezioni e colpi annunciati. |
| `abilities`, `abilities.defenses` | Comportamenti offensivi e difensivi sostituibili. |
| `items` | Effetti dei manufatti e gestione dell'inventario personale. |
| `game` | Singolo combattimento, creazione degli incontri, fasi della partita e ricompense. |
| `game.enumerators` | Fasi della sessione e del combattimento. |
| `persistence` | Contenitori dei dati, conversione, validazione, accesso JSON e coordinamento. |
| `ui` | Caricamento delle scene e navigazione. |
| `ui.controllers` | Gestione degli eventi e aggiornamento della presentazione. |
| `src/main/resources/fxml` | Struttura delle schermate. |
| `src/main/resources/images/heroes` | Immagini statiche dei protagonisti. |

Il prefisso comune è `it.unicam.cs.mpgc.rpg130540`. I sottopackage organizzano le responsabilità e non introducono ereditarietà: questa è dichiarata dalle singole classi con `extends`.

## Coordinamento e modello

`GameSession` è il coordinatore della partita e mantiene un solo eroe, il livello e l'incontro corrente. Non deve conoscere Label o Button. `Fight` gestisce le azioni del singolo scontro; `Rewards` conserva onore e monete; `EncounterFactory` crea il nemico richiesto.

`Entity` contiene le caratteristiche comuni. `Hero` aggiunge inventario e accesso alle capacità speciali. `Enemy` definisce la ricezione dei colpi e la preparazione della risposta. Le sottoclassi concrete configurano o specializzano questi comportamenti.

## Due insiemi di fasi

`Phase` descrive la partita, mentre `TurnPhase` descrive un combattimento. Durante `Phase.FIGHTING`, il turno può essere `HERO_ACTION`, `HERO_DEFENSE` oppure, al termine dello scontro, `ENDED`.

| Phase | Azioni e passaggi |
|---|---|
| `FIGHTING` | Le azioni vengono delegate a Fight. La vittoria porta a DONATION_PENDING, la sconfitta a RETRY_PENDING. |
| `DONATION_PENDING` | Il bottino deve essere donato. |
| `REWARD_PENDING` | Nei livelli non finali deve essere scelta una ricompensa. |
| `BETWEEN_ENCOUNTERS` | Si può usare un manufatto, salvare o avanzare. |
| `RETRY_PENDING` | La GUI mostra Game Over. Il nome deriva dalla progettazione iniziale; non esiste un ripristino dello stesso incontro. |
| `COMPLETED` | L'ultimo incontro è vinto e il bottino finale è stato donato. |

Le chiamate non consentite vengono generalmente ignorate o restituiscono false; gli argomenti che violano i vincoli dei costruttori producono eccezioni. L'abilitazione dei pulsanti è una comodità della GUI: i controlli di fase esistono anche nella logica.

## Liste e collezioni

`InventoryManager` usa `List<Artifact>` e `ArrayList` per gli oggetti posseduti. `GameSession` conserva una lista delle ricompense temporaneamente selezionabili, non una lista di tutti i nemici. `Rewards` crea nuove opzioni a ogni richiesta. La persistenza usa `List<ItemSave>` per descrivere l'inventario.

`getItemNames()` crea una lista di stringhe. `copyItems()` copia il contenitore, mantenendo gli stessi riferimenti ai manufatti: non è una copia profonda. I vecchi prototipi usavano una lista di Encounter; la versione corrente usa una factory per livello.

## Separazione fra GUI e regole

Gli FXML contengono disposizione e stile. I controller leggono gli indici selezionati, chiamano la sessione e aggiornano la schermata. Il calcolo dei danni non è duplicato nei controller.

Le callback `Runnable` consentono di richiedere una navigazione senza far dipendere i controller direttamente da SceneManager. `Consumer<Hero>` comunica l'eroe selezionato. Chiamare `run()` o `accept()` esegue un'azione: non avvia automaticamente un thread.

## Dipendenze della persistenza

`GameSaveService` riceve repository, validatore, saver e loader nel costruttore. Usa `SaveRepository` come contratto; `SaveManager` ne realizza l'accesso JSON. `GameSaver` prepara i dati e `SaveLoader` ricrea la sessione: non leggono direttamente i file.

## Evoluzione del progetto

Lo sviluppo è passato da una simulazione automatica in console a una partita controllata dal giocatore. Sono stati introdotti combattimento a due fasi, sottoclassi degli eroi e dei nemici, inventario, ricompense e persistenza. La grafica costruita in Java è stata trasferita in FXML con controller e SceneManager.

`Main` ha incorporato il precedente avvio in `GameApplication`. `HeroSpriteFactory` è stata rimossa: nella selezione le immagini sono riferimenti FXML, mentre durante la partita il controller sceglie il PNG statico dell'eroe.

Questa è una descrizione dell'evoluzione del lavoro, non l'affermazione che ogni prototipo sia stato pubblicato in un commit distinto. La cronologia effettiva è consultabile nei [commit](https://github.com/alessandroip/progetto_rpg_mdp/commits/main/).
