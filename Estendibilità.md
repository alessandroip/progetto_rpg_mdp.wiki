## SOLID ed estendibilità

I principi SOLID sono stati usati come criteri di distribuzione delle responsabilità e delle dipendenze. Il progetto non pretende che qualsiasi estensione sia realizzabile senza modificare alcun file: i limiti attuali sono espliciti.

## S — Single Responsibility Principle

Entity protegge lo stato di base del personaggio; Fight coordina un incontro; GameSession coordina la progressione; InventoryManager gestisce gli oggetti posseduti. Saver, loader, validatore e repository separano conversione, controllo e accesso ai dati. Gli FXML descrivono la presentazione e i controller gli eventi.

Un metodo con più istruzioni non ha automaticamente più responsabilità. Anche un coordinatore può richiamare più componenti mantenendo il compito di governare un singolo flusso.

Limite attuale: Rewards conserva onore e bottino e costruisce anche l'elenco concreto delle ricompense. Separare la configurazione dell'offerta diventerebbe utile con più regole di distribuzione.

## O — Open/Closed Principle

Fight usa Ability e Defense per ottenere il comportamento dell'eroe. InventoryManager usa Artifact per applicare gli effetti. Le difese dei nemici sono ridefinizioni di `receiveHit()`: il combattimento non contiene un ramo specifico per ogni classe nemica.

Limiti attuali: EncounterFactory elenca cinque livelli; Rewards elenca quattro manufatti; GameSaver, SaveLoader e SaveDataValidator riconoscono esplicitamente i tipi. Aggiungere un manufatto non richiede modifiche alla GUI o al consumo dell'inventario, ma richiede aggiornare creazione e persistenza.

## L — Liskov Substitution Principle

RobinHood e LittleJohn possono essere passati come Hero ai medesimi combattimenti e sessioni. I nemici concreti vengono usati come Enemy e mantengono le operazioni di ricezione del danno e preparazione dei colpi, variandone le regole.

La sostituibilità richiede contratti coerenti, non soltanto l'uso di extends. I JavaDoc specificano valori ammessi, effetti e condizioni di utilizzo. Le capacità offensive ricevono l'attacco positivo dell'eroe; le difese rifiutano danni negativi; l'inventario interpreta true come effetto applicato e conseguente consumo.

## I — Interface Segregation Principle

Ability, Defense, Artifact e SaveRepository sono interfacce piccole. Le difese non devono implementare il calcolo offensivo e i manufatti non devono implementare metodi di file o navigazione.

Il contratto Ability riguarda gli effetti offensivi attuali. Non è già un sistema universale per cure, effetti di durata arbitraria e cambi di equipaggiamento. Questi casi richiederebbero progettazione ulteriore.

## D — Dependency Inversion Principle

GameSaveService dipende da SaveRepository anziché direttamente da ObjectMapper. Fight usa interfacce per i comportamenti dell'eroe e il consumo dell'inventario usa Artifact. Le dipendenze principali sono ricevute dai costruttori o dalla configurazione dei controller.

Limite attuale: non tutte le dipendenze sono astratte. GameSession usa EncounterFactory concreta e il servizio usa saver, loader e validatore concreti. Non sono state create interfacce prive di una necessità concreta solo per aumentare l'astrazione.

## Estensioni possibili

- Nuovi nemici e varianti coerenti con i livelli, aggiornando la factory o introducendo una registrazione dei livelli.
- Un nuovo oggetto di cura o di potenziamento richiede una sottoclasse di `HealingArtifact` o `AttackBoostArtifact` con 
il solo nome; vanno poi aggiunti all'offerta di `Rewards` e riconosciuti da saver, loader e validatore. Un oggetto 
con un effetto diverso implementa direttamente `Artifact`.
- Un catalogo condiviso dei manufatti e dei relativi convertitori per evitare elenchi ripetuti nella persistenza.
- Identificativi degli eroi indipendenti dai nomi visualizzati.
- Ricompense differenziate per livello e revisione del bilanciamento delle varianti meno potenti.
- Nuove abilità con durata, attacchi diversi o effetti combinati, ridefinendo il contratto dove necessario.
- Ripristino dello stesso incontro tramite checkpoint e ripristino dell'inventario iniziale.
- Più slot e scrittura del salvataggio tramite sostituzione atomica.

Queste possibilità non sono descritte come funzionalità già implementate.