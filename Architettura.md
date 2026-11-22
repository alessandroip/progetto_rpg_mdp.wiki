# Architettura

Il progetto separa il modello e le regole del gioco dall'interfaccia grafica e dalla persistenza. Questa pagina descrive l'organizzazione dei package, il coordinamento della partita e le fasi che ne regolano lo svolgimento. Il dettaglio delle singole classi è in [Classi e responsabilità](Classi-e-responsabilità).

## Organizzazione del codice

Il prefisso comune dei package è `it.unicam.cs.mpgc.rpg130540`.

| Parte | Responsabilità |
|---|---|
| `Main` | Avvia JavaFX e costruisce le dipendenze. |
| `model`, `model.heroes`, `model.enemies` | Personaggi: stato comune, eroi, nemici con le loro protezioni e i colpi annunciati. |
| `abilities`, `abilities.defenses` | Comportamenti offensivi e difensivi sostituibili. |
| `items` | Manufatti e inventario personale dell'eroe. |
| `game`, `game.enumerators` | Singolo combattimento, creazione degli incontri, ricompense e fasi della partita. |
| `persistence` | Contenitori dei dati, conversione, validazione e accesso al file JSON. |
| `ui`, `ui.controllers` | Caricamento delle scene, navigazione e gestione degli eventi. |
| `resources/fxml`, `resources/images/heroes` | Struttura delle schermate e immagini statiche degli eroi. |

Modello e regole di gioco non importano JavaFX. GUI e persistenza dipendono dalla partita (`GameSession`) e non il contrario.

## Coordinamento della partita

`GameSession` coordina la progressione: mantiene lo stesso eroe per tutta la partita, il livello e l'incontro corrente, e delega il combattimento a `Fight` e ricompense e onore a `Rewards`. `EncounterFactory` crea il nemico di ogni livello. La sessione non conosce controlli grafici come `Label` o `Button`.

## Fasi della partita e del combattimento

Due enumerazioni descrivono lo stato. `Phase` riguarda la partita nel suo complesso; `TurnPhase` riguarda soltanto il singolo scontro e ha significato mentre la partita è in `Phase.FIGHTING`.

### Phase (partita)

| Phase | Azioni e passaggi |
|---|---|
| `FIGHTING` | Le azioni vengono delegate a `Fight`. La vittoria porta a `DONATION_PENDING`, la sconfitta a `RETRY_PENDING`. |
| `DONATION_PENDING` | Il bottino deve essere donato. |
| `REWARD_PENDING` | Nei livelli non finali va scelta una ricompensa. |
| `BETWEEN_ENCOUNTERS` | Si può usare un manufatto, salvare o avanzare. |
| `RETRY_PENDING` | La GUI mostra Game Over. Il nome deriva dalla progettazione iniziale: lo stesso incontro non può essere ripetuto. |
| `COMPLETED` | L'ultimo incontro è vinto e il bottino finale è stato donato. |

### TurnPhase (singolo combattimento)

| TurnPhase | Cosa attende | Azioni e passaggi |
|---|---|---|
| `HERO_ACTION` | Un'azione dell'eroe. | L'eroe può attaccare, usare l'abilità speciale (se non già usata) o usare un manufatto. Se il nemico sopravvive e l'azione non lo stordisce, `Fight` prepara il colpo e passa a `HERO_DEFENSE`. Con il colpo stordente il turno resta `HERO_ACTION`. Se un partecipante è sconfitto, passa a `ENDED`. |
| `HERO_DEFENSE` | La scelta difensiva. | Il colpo annunciato viene incassato per intero o ridotto dalla difesa speciale (se non già usata). Poi il turno torna a `HERO_ACTION`, oppure passa a `ENDED` se l'eroe è sconfitto. |
| `ENDED` | Nulla. | Almeno un partecipante è sconfitto: lo scontro è concluso e `GameSession` passa a `DONATION_PENDING` o `RETRY_PENDING`. Un `Fight` creato con un partecipante già sconfitto parte da questa fase. |

Esempio di un turno: `HERO_ACTION` (l'eroe attacca) → `HERO_DEFENSE` (il nemico ha annunciato un colpo, l'eroe lo para) → `HERO_ACTION` (nuovo turno) → … → `ENDED`.

Le chiamate non consentite dalla fase corrente vengono ignorate oppure restituiscono `false`; gli argomenti che violano i vincoli dei costruttori producono eccezioni. La GUI disabilita i pulsanti non utilizzabili per comodità, ma i controlli di fase sono presenti anche nella logica.

## Separazione fra GUI e regole

Gli FXML contengono disposizione e stile; i controller leggono le selezioni, chiamano la sessione e aggiornano la schermata. Il calcolo di danni, cure e ricompense avviene solo nel modello.

Per la navigazione, i controller ricevono `Runnable` (azione senza parametri) e `Consumer<Hero>` (eroe scelto) invece di dipendere da `SceneManager`. In questo modo ogni controller sa solo quale azione richiedere, non come viene eseguita.

## Persistenza

`GameSaveService` coordina saver, validatore, loader e repository, che riceve dal costruttore. L'accesso al file sta dietro l'interfaccia `SaveRepository`, realizzata da `SaveManager` con Jackson. Funzionamento e formato dei dati sono in [Persistenza](Persistenza).

## Più dispositivi

Un'interfaccia diversa (web o mobile) può riutilizzare modello, regole e persistenza sostituendo `ui` e, se necessario, l'implementazione di `SaveRepository`. Le indicazioni per le estensioni sono in [Estendibilità](Estendibilità).

## Evoluzione del progetto

Il progetto è nato come simulazione automatica in console ed è diventato una partita controllata dal giocatore. Le tappe principali:

- **Combattimento.** Il primo prototipo risolveva lo scontro in automatico. Oggi il nemico annuncia il colpo e il giocatore sceglie come rispondere, in due fasi (`HERO_ACTION` e `HERO_DEFENSE`).
- **Personaggi e oggetti.** Sono state introdotte le sottoclassi di eroi e nemici, l'inventario e le ricompense. Una lista di `Encounter` precreati ha lasciato il posto a `EncounterFactory`, che crea il nemico del livello richiesto.
- **Interfaccia.** La grafica, costruita inizialmente nel codice Java, è stata trasferita in FXML (con Scene Builder), controller e `SceneManager`. `GameApplication` è stata incorporata in `Main`. `HeroSpriteFactory` è stata rimossa: le immagini sono PNG statici, riferiti dall'FXML nella selezione e caricati dal controller durante la partita.
- **Persistenza.** Conversione del formato e accesso al disco erano separati e sono stati riuniti in `SaveManager`, per rendere più semplice il percorso di salvataggio. La conversione tra partita e dati (`GameStateMapper`) è stata divisa in `GameSaver` e `SaveLoader`. La prima implementazione scriveva tramite un file temporaneo; la versione attuale scrive direttamente su `save.json`.

Non tutte le tappe corrispondono a un commit distinto: la cronologia effettiva è nei [commit](https://github.com/alessandroip/progetto_rpg_mdp/commits/main/) del repository.