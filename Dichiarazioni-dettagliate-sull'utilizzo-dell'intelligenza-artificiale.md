## Strumenti e modalità di utilizzo

Durante la realizzazione di Robin Hood RPG ho utilizzato tre strumenti di intelligenza artificiale, in momenti diversi:

- **Gemini**, prima di iniziare, per ripassare alcuni concetti teorici e gli strumenti necessari.
- **ChatGPT**, durante lo sviluppo, per chiarimenti, confronto sulle scelte progettuali, interpretazione degli errori e supporto alla scrittura di JavaDoc e documentazione.
- **Claude**, nella fase finale, per una revisione complessiva di codice e Wiki prima della consegna.

L'ambientazione, la scelta dei protagonisti, le regole e l'esperienza di gioco sono state definite da me. Ho guidato il lavoro con richieste specifiche, valutando le alternative e modificando o rifiutando le proposte che non corrispondevano agli obiettivi del progetto o agli strumenti che intendevo utilizzare.

Il supporto dell'AI ha incluso spiegazioni, esempi, alternative e correzioni a porzioni di codice scritte da me, proposte di implementazione e bozze di documentazione.

## Scopo e ambiti di utilizzo

| Ambito | Strumento | Scopo del supporto AI | Attività e decisioni dell'autore | Esempio nel progetto |
|---|---|---|---|---|
| **Concetti teorici** | Gemini, ChatGPT | Chiarire ereditarietà, classi astratte, interfacce, enumerazioni, collezioni e principi SOLID. | Ripassare i concetti e valutarne l'applicazione alle esigenze del gioco. | Approfondimento della relazione tra `Entity`, `Hero` e i personaggi concreti, e della differenza tra inventario e catalogo. |
| **Progettazione** | ChatGPT | Confrontare possibili organizzazioni del codice e discutere responsabilità e dipendenze. | Definire le regole, scegliere le soluzioni da mantenere e richiedere modifiche alle proposte. | Separazione tra combattimento e progressione; distinzione tra preparazione del salvataggio e ricostruzione della partita. |
| **Implementazione** | ChatGPT | Fornire esempi, alternative e correzioni a porzioni di codice scritte da me e spiegarne il funzionamento. | Integrare il codice, adattarlo, verificarlo localmente e chiedere spiegazioni dei metodi per confrontare le implementazioni. | Sviluppo del combattimento con attacco annunciato e successiva scelta della difesa. |
| **Persistenza JSON** | ChatGPT | Chiarire il funzionamento di Jackson e la conversione tra dati salvati e oggetti del gioco. | Scegliere l'organizzazione della persistenza e verificare i valori dopo salvataggio e caricamento. | Adozione di `SaveData`, `HeroSave` e `ItemSave`, con saver e loader distinti. |
| **Interfaccia grafica** | ChatGPT | Spiegare i collegamenti tra FXML, controller e navigazione e fornire indicazioni sull'uso di Scene Builder. | Costruire e modificare le schermate, decidere disposizione, colori e testi e provare i pulsanti. | Allineamento delle statistiche, disposizione dei gruppi di comandi e introduzione del pulsante Abbandona. |
| **Errori e strumenti** | ChatGPT | Interpretare messaggi di compilazione ed esecuzione e chiarire l'utilizzo di Gradle e Git. | Eseguire i comandi, applicare le correzioni e controllarne il risultato. | Risoluzione degli errori di caricamento FXML e verifica dei file selezionati prima dei commit. |
| **Revisione finale del codice** | Claude | Leggere il progetto, segnalare difetti e proposte di miglioramento. | Valutare ogni proposta, decidere cosa adottare, scrivere il codice delle correzioni scelte, inserire le modifiche nel progetto e provarle. | Classi base `HealingArtifact` e `AttackBoostArtifact` per eliminare la duplicazione tra i manufatti; controlli sui parametri nel costruttore di `Fight`; costante per il bottino; correzione di refusi e Javadoc generiche. |
| **Documentazione** | ChatGPT, Claude | Supportare la stesura e la revisione di JavaDoc. Correzione di ripetizioni e ridondanze all'interno della Wiki. | Confrontare i testi con il codice, decidere come strutturare la Wiki, organizzare e scrivere il contenuto delle pagine della Wiki. | JavaDoc completate; correzioni e miglioramenti nella presentazione della Wiki.

## Valutazione delle proposte

Le risposte dell'AI non sono state considerate automaticamente corrette. Ho richiesto spiegazioni delle classi e dei metodi che avevo implementato per avere un confronto sull'implementazione più efficiente, ho segnalato incongruenze e ho discusso alternative più semplici quando le soluzioni proposte risultavano eccessivamente complesse.

## Verifiche e limiti dell'uso dell'AI

Ho verificato localmente e personalmente compilazione, avvio, interazioni della GUI e funzionamento del salvataggio e del caricamento. Non sono presenti test automatici.

ChatGPT e Claude non hanno compilato né eseguito il progetto: le loro proposte sono state controllate da me nel mio ambiente. Le immagini dei personaggi non sono state create con l'AI: provengono da un pacchetto esterno con licenza CC0, indicato nel README.

## Responsabilità sul progetto

L'AI è stata uno strumento di supporto all'interno di un percorso di sviluppo guidato e progettato da me, non un soggetto autonomo incaricato di realizzare e consegnare l'applicazione. Le decisioni finali di progettazione e implementazione, l'integrazione delle modifiche, la gestione del repository e la responsabilità del codice e della documentazione pubblicati restano mie.