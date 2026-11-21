# Persistenza

Il sistema di persistenza permette al giocatore di interrompere la partita in un momento consentito e riprenderla successivamente. I dati vengono serializzati in formato **JSON** tramite la libreria **Jackson** e conservati nel file `save.json`.

Il salvataggio è disponibile nella fase `BETWEEN_ENCOUNTERS`, dopo la donazione e la scelta della ricompensa, prima dell'incontro successivo. Non viene salvato un combattimento in corso.
## Organizzazione della persistenza

`GameSaveService` coordina i componenti rappresentati nello schema:

```text
GameSaveService
│
├──→ GameSaver                         prepara i dati della partita
│      │
│      └──→ SaveData                    contiene i dati del salvataggio
│              │
│              └──→ HeroSave            contiene i dati dell’eroe
│                       │
│                       └──→ ItemSave   descrive ogni oggetto dell’inventario
│
├──→ SaveDataValidator                 verifica la coerenza dei dati
│
├──→ SaveLoader                        ricostruisce la partita
│
└──→ SaveRepository                    definisce lettura e scrittura
         │
         └──→ SaveManager              implementa il contratto con Jackson
                  │
                  ▼
              save.json
```

Lo schema rappresenta responsabilità e collegamenti, non una sequenza temporale. In particolare, `HeroSave` contiene una lista di `ItemSave`, mentre `SaveManager` implementa l’interfaccia `SaveRepository`.

Durante il **salvataggio**, il servizio usa `GameSaver` per preparare i dati, li controlla con `SaveDataValidator` e li passa al repository per scriverli nel file.

Durante il **caricamento**, il servizio recupera i dati tramite il repository, li valida e usa `SaveLoader` per ricostruire una nuova `GameSession`.

## Scopo e momento consentito

La persistenza permette di riprendere una partita tra incontri. È consentita soltanto dopo la donazione e la scelta della ricompensa, prima dell'avvio del livello successivo. Il file è `save.json` nella cartella di lavoro e rappresenta un solo slot, sostituito a ogni salvataggio.

Il file è un documento di dati: non è una classe Java e non esegue operazioni. Nel repository viene mantenuto un salvataggio di esempio, che può cambiare quando vengono eseguite prove locali.

## Struttura dei dati

```json
{
  "version": 1,
  "hero": {
    "heroType": "LITTLE_JOHN",
    "lifePoints": 12,
    "attack": 3,
    "inventory": [
      { "type": "STRENGTH_POTION", "power": 2 }
    ]
  },
  "honor": 1,
  "completedLevel": 1
}
```

È un esempio di struttura, non una partita generata automaticamente all'avvio. La versione identifica il formato, non Java o Jackson. Il livello salvato è quello completato: dopo il caricamento si può avviare il successivo.

| Contenitore | Informazioni |
|---|---|
| ItemSave | `type`, `power` |
| HeroSave | `heroType`, `lifePoints`, `attack`, `inventory` |
| SaveData | `version`, `hero`, `honor`, `completedLevel` |

HeroSave e ItemSave hanno campi pubblici e costruttore implicito vuoto. SaveData ha costruttore vuoto, costruttore di preparazione e getter. Il formato usa le convenzioni di accesso di Jackson senza JsonCreator e JsonProperty. I contenitori sono modificabili e vengono validati prima dell'uso.

## Responsabilità delle classi

| Componente | Compito |
|---|---|
| GameSaver | Trasforma GameSession nei contenitori di dati. |
| SaveLoader | Ricrea gli oggetti del gioco dai contenitori validati. |
| SaveDataValidator | Verifica le regole e la coerenza dei dati. |
| SaveRepository | Definisce `save(SaveData)` e `load()`. |
| SaveManager | Implementa il repository con Jackson e accesso al file. |
| GameSaveService | Coordina le operazioni nel corretto ordine. |

## Salvataggio

GameController chiama il servizio. GameSaver controlla `canSave()`, prepara HeroSave, converte ogni oggetto in ItemSave e crea SaveData con progressione e onore. Il validatore controlla il risultato e il repository lo scrive.

`toSavedItem()` riconosce HEALING_POTION, STRENGTH_POTION, BLOWPIPE e WILD_HEALING_PLANT. La potenza salva la cura o il bonus configurato dell'oggetto. I bonus già usati sono invece incorporati nell'attacco corrente dell'eroe, mentre il consumabile non è più nell'inventario.

## Caricamento

SaveManager legge il file e Jackson ricostruisce i contenitori. Il servizio li valida e passa a SaveLoader, che crea Robin Hood o Little John, ripristina PV e attacco e ricrea i manufatti. Infine costruisce GameSession tra incontri con il livello e l'onore salvati.

Abilità e difesa sono fisse per eroe e vengono ricreate dal costruttore. Il nuovo incontro avrà nuovi utilizzi speciali. Il caricamento non rigioca gli incontri precedenti né riassegna bottino o manufatti già ricevuti.

## Controlli

Sono richiesti formato versione uno, eroe riconosciuto e vivo, PV non superiori al massimo, attacco almeno pari a quello iniziale, livello completato da uno al penultimo, onore uguale al livello, inventario presente e oggetti riconosciuti con potenza positiva.

SaveManager, nella versione del codice analizzata, configura Jackson per rifiutare contenuti aggiuntivi dopo il documento, null per primitivi e conversione di decimali in interi. I controlli sintattici non sostituiscono quelli delle regole del gioco.

Un inventario vuoto è valido; null non lo è. La validazione non ricostruisce l'intera storia delle azioni e non è un meccanismo contro la modifica manuale dei file.

## Gestione degli errori e limiti

Gli errori di accesso o formato vengono propagati come IOException. Il servizio converte anche gli errori di coerenza o ricostruzione in IOException, conservandone la causa. La GUI mostra un Alert e non apre una partita non valida.

La scrittura attuale è diretta sul file: non usa più il file temporaneo della prima implementazione. Non garantisce quindi una sostituzione atomica in caso di interruzione durante la scrittura. Non è previsto il caricamento di precedenti strutture JSON incompatibili.

## Evoluzione

Durante lo sviluppo conversione del formato e accesso al disco erano distinti; sono stati poi riuniti in SaveManager per rendere più semplice il percorso di persistenza. La conversione bidirezionale di GameStateMapper è stata separata in GameSaver e SaveLoader. La versione corrente mantiene l'interfaccia SaveRepository e il validatore dedicato.

Nuovi manufatti richiedono l'aggiornamento di saver, loader e validatore, oltre all'offerta di ricompense. Un registro condiviso è un miglioramento futuro, non un componente presente.