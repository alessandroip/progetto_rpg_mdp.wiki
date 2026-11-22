Il progetto è organizzato in modo da poter aggiungere nuovi contenuti e nuove interfacce senza riscrivere il nucleo del gioco. Non tutte le estensioni sono però gratuite: questa pagina indica come aggiungere ogni elemento e quali parti del codice vanno aggiornate, compresi i punti in cui il progetto è ancora poco flessibile.

## Come aggiungere nuovi elementi

| Estensione | Cosa creare | Cosa aggiornare |
|---|---|---|
| **Nuovo nemico** | Sottoclasse di `Enemy` che ridefinisce `prepareAttack()` e, se ha protezioni, `receiveHit()`. | `EncounterFactory`: il livello corrispondente e `LAST_LEVEL`. `Fight`, `GameSession` e GUI non cambiano. |
| **Nuovo manufatto di cura o di potenziamento** | Sottoclasse di `HealingArtifact` o `AttackBoostArtifact` con il solo nome. | `Rewards` (offerta di ricompense) e, per il salvataggio, `GameSaver`, `SaveLoader` e `SaveDataValidator`. Nessuna modifica a GUI e inventario. |
| **Manufatto con un effetto diverso** | Classe che implementa direttamente `Artifact`. | Come sopra. |
| **Nuova abilità o difesa speciale** | Classe che implementa `Ability` o `Defense`. | La sottoclasse di `Hero` che la restituisce. `Fight` non cambia. |
| **Nuovo formato o luogo di salvataggio** | Classe che implementa `SaveRepository` (altro file, più slot, database, servizio remoto). | Solo il punto in cui viene costruito `GameSaveService`, in `Main`. |

## Più dispositivi

Modello, regole di gioco e persistenza non dipendono da JavaFX. Un'altra interfaccia (web, mobile o console) può riutilizzarli sostituendo il package `ui`: crea una `GameSession` con un eroe, chiama le sue operazioni (`attack()`, `receiveAttack()`, `chooseReward()`, ecc.), legge lo stato dai getter e salva tramite `GameSaveService`. Se il dispositivo non ha accesso al file system locale, basta fornire un'altra implementazione di `SaveRepository`.

Due limiti: `GameSession` è una classe concreta e non un'interfaccia, e la creazione dei due eroi avviene nel controller di selezione, quindi un nuovo front-end deve istanziarli a sua volta.

## Principi SOLID

I principi SOLID sono stati usati come criteri per distribuire responsabilità e dipendenze. La tabella riporta come sono applicati e dove il progetto ha limiti noti.

| Principio | Come è applicato |
|---|---|
| **S** (responsabilità singola) | `Entity` protegge lo stato del personaggio, `Fight` coordina un incontro, `GameSession` la progressione, `InventoryManager` gli oggetti. Saver, loader, validatore e repository separano conversione, controllo e accesso ai dati. FXML descrivono la presentazione, i controller gli eventi. |
| **O** (aperto/chiuso) | `Fight` usa `Ability` e `Defense`, `InventoryManager` usa `Artifact`. Le protezioni dei nemici sono ridefinizioni di `receiveHit()`: il combattimento non ha rami per ogni nemico. I manufatti simili condividono la logica in `HealingArtifact` e `AttackBoostArtifact`. |
| **L** (sostituzione di Liskov) | `RobinHood` e `LittleJohn` si usano come `Hero`, i nemici concreti come `Enemy`, con gli stessi contratti (danno ricevuto, colpo annunciato) e regole diverse. La Javadoc specifica valori ammessi ed effetti. |
| **I** (segregazione delle interfacce) | `Ability`, `Defense`, `Artifact` e `SaveRepository` sono interfacce piccole: una difesa non deve calcolare attacchi, un manufatto non conosce file o navigazione. |
| **D** (inversione delle dipendenze) | `GameSaveService` dipende da `SaveRepository` e non da Jackson. `Fight` e l'inventario dipendono da interfacce. Le dipendenze arrivano dai costruttori o dalla configurazione dei controller. |

## Possibili sviluppi futuri

Quelli che seguono non sono funzionalità implementate ma idee che si potrebbero prendere in considerazione per un'estendibilità futura:

- Una registrazione dei livelli e dei manufatti (ad esempio una mappa) per eliminare gli elenchi ripetuti in factory e persistenza.
- Ricompense differenziate per livello e revisione del bilanciamento.
- Abilità con durata, attacchi diversi o effetti combinati, ridefinendo il contratto di `Ability`.
- Ripristino dello stesso incontro tramite checkpoint, con ripristino dell'inventario iniziale.
- Più slot di salvataggio e scrittura con sostituzione atomica del file.