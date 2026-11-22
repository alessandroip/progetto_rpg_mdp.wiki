Il giocatore può interrompere la partita e riprenderla in seguito. I dati vengono serializzati in **JSON** con la libreria **Jackson** e conservati nel file `save.json`, nella cartella di lavoro. Esiste un solo slot, sostituito a ogni salvataggio. Nel repository è incluso un `save.json` di esempio (Robin Hood con tre livelli completati) che si può caricare subito dal menu; un nuovo salvataggio lo sovrascrive.

Si può salvare soltanto nella fase `BETWEEN_ENCOUNTERS`, dopo la donazione e la scelta della ricompensa e prima dell'incontro successivo. Un combattimento in corso non viene salvato.

## Componenti

`GameSaveService` riceve nel costruttore repository, validatore, saver e loader e li coordina nell'ordine corretto.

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

Lo schema mostra responsabilità e collegamenti, non una sequenza temporale. `HeroSave` contiene una lista di `ItemSave` e `SaveManager` implementa l'interfaccia `SaveRepository`. Il percorso delle operazioni nel tempo è descritto nelle sezioni Salvataggio e Caricamento.

| Componente | Compito |
|---|---|
| `SaveData`, `HeroSave`, `ItemSave` | Contenitori dei dati serializzati in JSON. |
| `GameSaver` | Trasforma la `GameSession` nei contenitori di dati. |
| `SaveDataValidator` | Verifica le regole e la coerenza dei dati. |
| `SaveLoader` | Ricrea gli oggetti del gioco dai contenitori validati. |
| `SaveRepository` | Interfaccia con `save(SaveData)` e `load()`. |
| `SaveManager` | Implementa il repository con Jackson e accesso al file. |
| `GameSaveService` | Coordina le operazioni nel corretto ordine. |

## Formato dei dati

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

| Contenitore | Campi |
|---|---|
| `SaveData` | `version`, `hero`, `honor`, `completedLevel` |
| `HeroSave` | `heroType`, `lifePoints`, `attack`, `inventory` |
| `ItemSave` | `type`, `power` |

`completedLevel` è il livello appena completato: dopo il caricamento si avvia il successivo. `power` è la quantità di cura o il bonus di attacco dell'oggetto. I tipi riconosciuti sono `HEALING_POTION`, `STRENGTH_POTION`, `BLOWPIPE` e `WILD_HEALING_PLANT`. I contenitori sono classi semplici, modificabili, che Jackson legge e scrive tramite campi pubblici (`HeroSave`, `ItemSave`) o getter (`SaveData`): per questo vengono sempre validati prima dell'uso.

Abilità e difesa speciali non sono salvate, perché fisse per ogni eroe: vengono ricreate dal costruttore. I bonus di attacco già ottenuti sono inclusi nell'attacco salvato, e i manufatti consumati non sono più nell'inventario.

## Salvataggio

1. `GameController` chiama `GameSaveService.save()`.
2. `GameSaver` verifica `canSave()` ed estrae statistiche, inventario, onore e livello completato.
3. `SaveDataValidator` controlla i dati ottenuti.
4. `SaveManager` li scrive su `save.json`.

## Caricamento

1. `SaveManager` legge il file e Jackson ricostruisce i contenitori.
2. `SaveDataValidator` li controlla.
3. `SaveLoader` crea Robin Hood o Little John, ripristina PV e attacco e ricrea i manufatti.
4. Il loader costruisce una `GameSession` tra incontri con livello e onore salvati. Gli incontri già vinti non vengono rigiocati e le ricompense non vengono riassegnate. Il livello successivo parte con nuovi utilizzi di abilità e difesa.

## Controlli di validità

Prima di ricostruire la partita il validatore verifica che:

- la versione sia `1`;
- l'eroe sia riconosciuto e vivo, con PV non superiori al massimo;
- l'attacco non sia inferiore a quello iniziale dell'eroe;
- il livello completato vada da uno al penultimo e l'onore sia uguale al livello;
- l'inventario sia presente (può essere vuoto) e contenga solo oggetti riconosciuti, con potenza positiva.

`SaveManager` configura inoltre Jackson per rifiutare contenuto dopo il documento JSON, valori `null` nei campi numerici e decimali al posto degli interi.

## Errori e limiti

Un errore di accesso o di formato viene propagato come `IOException`; il servizio converte in `IOException`, conservandone la causa, anche gli errori di coerenza e di ricostruzione. Al caricamento `SceneManager` mostra un `Alert` e non apre una partita non valida; al salvataggio `GameController` mostra un `Alert` se l'operazione non è consentita, i dati non sono validi o la scrittura fallisce.

Limiti attuali:

- **Un solo slot** e percorso relativo alla cartella di lavoro.
- **Scrittura diretta** sul file, senza sostituzione atomica: un'interruzione durante la scrittura può danneggiare il salvataggio.
- **Nessuna compatibilità** con strutture JSON diverse dalla versione 1.
- **Validazione di coerenza**: non ricostruisce la storia delle azioni e non impedisce di modificare il file a mano con valori coerenti.
- **Tipi salvabili elencati in tre punti** (`GameSaver`, `SaveLoader`, `SaveDataValidator`): un nuovo manufatto o eroe richiede di aggiornarli tutti (vedi [Estendibilità](Estendibilità)).