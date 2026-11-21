# Modello e personaggi

## Entity

`Entity` è astratta e conserva nome, PV attuali, PV massimi e attacco. Il costruttore richiede nome valido e statistiche positive, inizializzando la vita al massimo. I campi sono protected: le sottoclassi possono accedervi, ma devono preservare i vincoli.

| Metodo | Responsabilità |
|---|---|
| `isAlive()` | Deriva lo stato di vita dai PV maggiori di zero. |
| `takeDamage(damage)` | Rifiuta danni negativi e limita i PV a zero. |
| `heal(amount)` | Rifiuta quantità negative e personaggi sconfitti; cura fino al massimo. |
| `getLifePoints()`, `getLifePointsMax()` | Consultano vita attuale e massima. |
| `getAttack()`, `getName()` | Consultano attacco attuale e nome. |

Non esiste un booleano di vita separato dai PV. `takeDamage()` applica il danno già determinato; le protezioni nemiche vengono elaborate prima, in `receiveHit()`.

## Hero e protagonisti

`Hero` estende Entity, contiene un InventoryManager personale e richiede `getSpecialAbility()` e `getSpecialDefense()`. `increaseAttack()` applica bonus positivi permanenti con `Math.addExact()`: un superamento del limite di int produce ArithmeticException. `restoreCombatStats()` ripristina PV e attacco validi, senza toccare gli altri componenti.

| Classe | Costruzione | Comportamenti associati |
|---|---|---|
| `RobinHood` | Nome Robin Hood, vita 12, attacco 5 | PreciseShot e Dodge |
| `LittleJohn` | Nome Little John, vita 18, attacco 3 | StunningBlow e Parry |

I getter restituiscono i comportamenti associati, mentre Fight ne controlla la disponibilità. Le capacità non conservano direttamente il numero di utilizzi. Ripristinare statistiche è un'operazione del modello: Hero non conosce JSON, percorsi o Jackson.

## Enemy ed EnemyAttack

Enemy estende Entity e fornisce `receiveHit()` senza riduzioni e `prepareAttack()` con un colpo base. Le sottoclassi possono mantenere questi comportamenti o specializzarli.

EnemyAttack conserva nome e danno finali. Il costruttore richiede nome valido e danno non negativo. `getName()` e `getDamage()` permettono di presentare e poi risolvere il medesimo colpo, senza prepararne un altro durante la scelta difensiva.

## Nemici concreti

| Classe | Stato aggiuntivo | Regole specifiche |
|---|---|---|
| `SimpleGuard` | Nessuno | Fendente da 4, nessuna riduzione del danno. |
| `StrongGuard` | `heavyAttackNext` | Alternanza 4/6 e riduzione di un punto per colpo. |
| `Bodyguard` | `heavyAttackNext`, `receivedHits` | Alternanza 5/7; ogni secondo colpo positivo è ridotto di due. |
| `Mage` | `powerfulSpellNext`, `barrierUsed` | Alternanza 3/9; barriera contro il primo colpo positivo. |
| `King` | `preparedAttacks`, `shieldUses` | Ogni terzo attacco è potenziato; due scudi iniziali riducono tre danni ciascuno. |

Le sequenze avanzano quando viene preparato un attacco. Un'azione stordente salta quella preparazione. I colpi da zero non consumano barriera o scudi e non incrementano il contatore difensivo della guardia del corpo. Le riduzioni non producono danni negativi.

L'override di `receiveHit()` permette a Fight di applicare tutte le difese chiamando lo stesso metodo sul tipo Enemy. La ricezione controllata del danno è quindi comune come operazione, con comportamento specializzato.

Per campi, parametri, risultati ed eccezioni di ogni dichiarazione vedere il [riferimento del codice](Riferimento-classi-e-metodi).


# Combattimento e progressione

## Encounter e creazione per livello

Encounter associa un nemico al bottino previsto. I getter espongono il nemico reale e le monete; ottenere un Encounter non assegna ancora il bottino.

EncounterFactory centralizza la scelta del nemico. `createEncounter(level)` costruisce una nuova istanza del tipo corrispondente e un Encounter da dieci monete; rifiuta livelli non previsti. `getLastLevel()` restituisce la costante LAST_LEVEL, attualmente cinque. La factory evita di precreare una sequenza di nemici e non esegue i combattimenti.

## Fight

Fight conserva i due partecipanti, la fase del turno, i due utilizzi speciali e l'attacco pendente. Il costruttore parte da HERO_ACTION, oppure ENDED se un partecipante è già sconfitto. I partecipanti devono essere non nulli.

| Metodo | Effetto |
|---|---|
| `attack()` | Applica l'attacco ordinario tramite le protezioni del nemico. |
| `useSpecialAbility()` | Calcola il danno attraverso Ability e consuma l'utilizzo. |
| `useArtifact(index)` | Usa l'inventario e consuma l'azione soltanto se l'effetto riesce. |
| `finishHeroAction(...)` | Termina lo scontro, salta la risposta oppure prepara il colpo nemico. |
| `receiveAttack()` | Applica integralmente il colpo annunciato. |
| `useSpecialDefense()` | Calcola il danno residuo tramite Defense e consuma l'utilizzo. |
| `resolveEnemyAttack(damage)` | Applica il danno, cancella il colpo e aggiorna la fase. |
| `isEnded()` | Controlla se un partecipante è sconfitto. |
| Getter e metodi `canUse...()` | Espongono fase, attacco pendente e disponibilità delle capacità. |

Il metodo `attack()` non applica immediatamente un contrattacco: prepara la scelta difensiva del giocatore. La documentazione è stata aggiornata rispetto al prototipo automatico.

## Abilità e difese

Ability offre nome, calcolo del danno e indicazione sull'impedimento del contrattacco. PreciseShot aggiunge tre all'attacco corrente; StunningBlow mantiene il danno e salta la risposta, anche se il danno viene annullato dalle protezioni.

Defense offre nome e calcolo del danno residuo. Dodge annulla il danno senza probabilità; Parry lo riduce di due. Entrambe rifiutano valori negativi. Nessuna di queste classi sottrae direttamente PV: lo fa Fight tramite il modello.

## GameSession

La sessione conserva lo stesso eroe, livello corrente, factory, incontro, nemico, Fight, Rewards, fase e opzioni temporanee di ricompensa.

Il costruttore di nuova partita avvia il primo incontro con l'eroe ricevuto. Quello di caricamento richiede eroe vivo e progressione coerente, ricrea il livello completato con un nemico già sconfitto e parte da BETWEEN_ENCOUNTERS. Non ripete i combattimenti precedenti.

| Operazione | Controllo e coordinamento |
|---|---|
| Attacco, abilità, ricezione e difesa | Richiedono FIGHTING, delegano a Fight e controllano l'esito. |
| `updateFightOutcome()` | Registra vittoria e bottino oppure sconfitta. |
| `donateLoot()` | Richiede DONATION_PENDING e conduce alla scelta della ricompensa o alla conclusione finale. |
| `chooseReward(index)` | Richiede REWARD_PENDING e indice valido; assegna un solo oggetto. |
| `startNextEncounter()` | Richiede BETWEEN_ENCOUNTERS; incrementa il livello e crea un nuovo Fight. |
| `useArtifact(index)` | Distingue uso in combattimento e uso fra incontri. |
| `canSave()` | Consente il salvataggio solo dopo la ricompensa, tra incontri. |

I getter della sessione presentano lo stato alla GUI e al saver senza richiedere accesso diretto a tutti gli oggetti interni. Le liste di nomi sono nuove liste; gli oggetti restituiti da `getInventoryItems()` restano gli stessi riferimenti ai manufatti posseduti.

## Esiti e navigazione

GameSession determina le fasi, ma non apre finestre. GameController rileva RETRY_PENDING o COMPLETED e chiama le callback fornite da SceneManager. In questo modo il combattimento è indipendente da JavaFX.

Il nome RETRY_PENDING è mantenuto dalla fase iniziale dello sviluppo. Nella versione corrente la sconfitta conduce al menu finale, dal quale si può iniziare una nuova partita o tornare al menu e caricare un file esistente.


# Inventario e ricompense

## Inventario personale

Ogni Hero possiede un InventoryManager. La lista `List<Artifact> items = new ArrayList<>()` conserva gli oggetti ricevuti e non ancora consumati. Non è una lista di tutti i tipi esistenti nel gioco.

| Metodo | Contratto |
|---|---|
| `add(artifact)` | Rifiuta null e aggiunge il manufatto. |
| `use(index, hero)` | Rifiuta indici non validi restituendo false; rimuove l'oggetto soltanto quando `use(hero)` riesce. |
| `getItemNames()` | Costruisce una nuova lista dei nomi per la presentazione. |
| `copyItems()` | Copia la lista, senza duplicare i singoli manufatti. |

Indice e ordine permettono alla selezione della ListView di corrispondere all'oggetto su cui operare. Il controller aggiorna la lista dopo ogni azione e conserva, quando possibile, una posizione selezionata valida.

## Contratto Artifact

Artifact definisce `getName()` e `use(Hero)`. Le implementazioni non rimuovono se stesse dall'inventario e non decidono la fase del combattimento. Il risultato booleano distingue utilizzo riuscito da condizioni non ammesse.

| Classe | Campo | Costruzione ed effetto |
|---|---|---|
| HealingPotion | healingPoints | Cura positiva; non agisce su eroe sconfitto o a vita piena. |
| WildHealingPlant | healingPoints | Stesse regole di cura, con identità e quantità di ricompensa diverse. |
| StrengthPotion | bonus | Aumento positivo permanente dell'attacco di un eroe vivo. |
| Blowpipe | bonus | Potenziamento consumabile permanente; non è un oggetto equipaggiato. |

I getter delle potenze sono usati anche da GameSaver. I costruttori richiedono quantità positive; le cure delegano al limite massimo di Entity e i bonus alla somma controllata di Hero.

## Assegnazione e donazione

Rewards conserva `honor` e `pendingCoins`. `registerVictory(coins)` richiede monete positive e assenza di bottino precedente non donato; incrementa l'onore. `donateLoot()` azzera il bottino. `restoreHonor()` ripristina l'onore e azzera le monete durante il caricamento.

`createRewardOptions()` costruisce nuove istanze di quattro oggetti: forza +2, cerbottana +1, cura 12 e pianta 3. GameSession mantiene queste opzioni solo fino alla scelta e trasferisce esclusivamente l'oggetto selezionato all'eroe.

Non esiste attualmente una classe di catalogo separata. Le opzioni sono dichiarate in Rewards, mentre i tipi salvabili sono riconosciuti nelle classi di persistenza. Questo è un limite di estendibilità esplicito, non una funzionalità automatica già realizzata.

## Utilizzo e continuità

In HERO_ACTION un uso riuscito consuma l'azione e permette la risposta del nemico. Tra incontri non produce risposte nemiche. Una cura non utilizzabile non viene consumata. Bonus, PV e oggetti rimasti continuano negli incontri successivi.

Le ricompense non hanno ancora una distribuzione per rarità o livello: l'elenco è lo stesso nei primi quattro incontri. Pianta e cerbottana sono varianti meno potenti delle rispettive pozioni; un diverso bilanciamento costituisce un miglioramento futuro.


# Interfaccia grafica

## JavaFX, FXML e Scene Builder

L'interfaccia usa JavaFX con i moduli controls e fxml. I file grafici sono stati costruiti e modificati con Scene Builder. FXML descrive contenitori, controlli, stile e collegamenti agli eventi; i controller Java ricevono gli eventi e aggiornano lo stato visibile.

La logica del gioco non importa JavaFX. Il trasferimento della grafica da codice Java a FXML non cambia le regole di combattimento o il formato del salvataggio.

## Schermate

| FXML | Controller | Comportamento |
|---|---|---|
| MainMenu.fxml | MainMenuController | Nuova partita, caricamento, uscita. |
| HeroSelection.fxml | HeroSelectionController | Confronto dei due eroi, scelta, ritorno al menu. |
| Game.fxml | GameController | Combattimento, inventario, ricompense, salvataggio e abbandono. |
| GameOver.fxml | GameOverController | Nuova selezione, menu, uscita. |
| Victory.fxml | VictoryController | Menu e uscita dopo la donazione finale. |

## Avvio e navigazione

Main estende Application. `main()` avvia JavaFX; `start(Stage)` costruisce factory e componenti di persistenza, prepara SceneManager, mostra il menu e rende visibile la finestra. Il precedente GameApplication è stato incorporato in Main.

SceneManager conserva lo Stage e cambia Scene senza creare una finestra diversa per ogni schermata. MainMenu, HeroSelection e GameWindow caricano gli FXML e configurano i controller. Game Over e Vittoria vengono caricati direttamente dal manager.

`FXMLLoader.load()` crea interfaccia e controller; soltanto dopo `getController()` permette di configurarli. Il GameController legge la sessione in `configure()`, non in `initialize()`, perché la sessione non è disponibile durante il caricamento iniziale.

## Callback

Runnable rappresenta azioni di navigazione senza parametri. Consumer di Hero comunica il personaggio selezionato. Il controller non deve conoscere l'intero SceneManager: esegue le azioni ricevute.

La sconfitta e la vittoria restano fasi della sessione. GameController le rileva e richiede la schermata finale una sola volta tramite `endingShown`.

## Schermata di gioco

Il ritratto statico è a sinistra. La zona superiore presenta livello e colonne Eroe e Nemico; le due etichette con nome e PV condividono una riga della GridPane. Il messaggio dell'azione corrente è centrato e in grassetto sopra l'inventario. Il livello è evidenziato in verde.

In basso sei gruppi dispongono attacco, difesa, donazione, ricompensa, inventario/avanzamento e salvataggio. La GridPane usa colonne percentuali per dividere uniformemente lo spazio. Il riquadro del salvataggio ha uno stile distinto e il pulsante Abbandona, rosso chiaro, è collocato sotto i gruppi.

Gli fx:id sono conservati durante le modifiche grafiche: i controller continuano a ricevere gli stessi controlli. I titoli fissi Eroe e Nemico non richiedono campi Java.

## Aggiornamento e azioni

Ogni azione passa alla sessione e poi richiama `refresh()`. L'aggiornamento legge statistiche e disponibilità, popola inventario e ricompense, abilita i comandi consentiti e mostra il colpo annunciato durante la difesa. Le regole non vengono ricalcolate nella GUI.

Salva è disponibile solo tra incontri. L'abilità e la difesa sono disabilitate dopo l'utilizzo o nella fase sbagliata. Le liste conservano, quando possibile, un indice valido dopo un aggiornamento.

## Abbandono

Abbandona rimane disponibile nella schermata di gioco e presenta una richiesta di conferma. Confermare richiama la callback di ritorno al menu senza salvare automaticamente o cancellare il file esistente; annullare o chiudere la richiesta conserva la partita corrente.

## Immagini e crediti

Le risorse `robin-hood.png` e `little-john.png` si trovano in `src/main/resources/images/heroes`. Nella selezione sono riferimenti relativi nell'FXML; durante il gioco il controller carica il PNG in base all'eroe. Non vengono eseguite animazioni.

Le immagini derivano dal pacchetto [robinHood_ di Kevin's Mom's House](https://kevins-moms-house.itch.io/robinhood). La pagina dell'autore indica CC0. Gli asset grafici sono esterni e non sono stati creati dall'autore del codice del gioco.

## Versioni degli strumenti

Il progetto configura JavaFX 25. Scene Builder ha generato alcuni FXML con namespace riferito a JavaFX 26; i controlli utilizzati sono comuni, ma l'avviso di versione non equivale a un aggiornamento delle dipendenze Gradle. In caso di nuove funzionalità grafiche va verificata la compatibilità con la versione configurata.
