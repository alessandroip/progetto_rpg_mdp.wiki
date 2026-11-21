## Strumenti e modalità di utilizzo

Durante la realizzazione di Robin Hood RPG ho utilizzato strumenti di intelligenza artificiale come supporto allo studio, al confronto delle soluzioni e allo sviluppo del progetto. E' sa specificare che l'utilizzo dell'AI è servito esclusivamente come supporto e non come sostituto.

Prima di iniziare ho impiegato **Gemini** per ripassare alcuni concetti teorici e gli strumenti necessari. Durante lo sviluppo ho utilizzato **ChatGPT** per chiarimenti, confronto sulle scelte progettuali, risoluzione degli errori e supporto alla scrittura e alla documentazione del codice.

L’ambientazione, la scelta dei protagonisti, le regole e l’esperienza di gioco desiderata sono state definite da me. Ho guidato lo sviluppo attraverso richieste specifiche, valutando le alternative e modificando o rifiutando le proposte che non corrispondevano agli obiettivi del progetto o agli strumenti che intendevo utilizzare.

Il supporto dell’AI ha incluso spiegazioni, esempi, proposte di implementazione e bozze di documentazione. L'ideazione, la scrittura effettiva e il confronto delle soluzioni ideate da me e da quelle proposte dall'AI, la loro integrazione nel progetto e le verifiche locali sono rimaste sotto la mia responsabilità.

## Scopo e ambiti di utilizzo

| Ambito | Scopo del supporto AI | Attività e decisioni dell’autore | Esempio nel progetto |
|---|---|---|---|
| **Concetti teorici** | Chiarire ereditarietà, classi astratte, interfacce, enumerazioni, collezioni e principi SOLID. | Studiare i concetti e valutarne l’applicazione alle esigenze del gioco. | Approfondimento della relazione tra `Entity`, `Hero` e i personaggi concreti, e della differenza tra inventario e catalogo. |
| **Progettazione** | Confrontare possibili organizzazioni del codice e discutere responsabilità e dipendenze. | Definire le regole, scegliere le soluzioni da mantenere e richiedere modifiche alle proposte. | Separazione tra combattimento e progressione; scelta di distinguere preparazione del salvataggio e ricostruzione della partita. |
| **Implementazione e revisione** | Fornire esempi e porzioni di codice, spiegare il loro funzionamento e proporre correzioni. | Integrare il codice, esaminarlo attraverso spiegazioni dei metodi, adattarlo e verificarlo localmente. | Sviluppo del combattimento con attacco annunciato e successiva scelta della difesa. |
| **Persistenza JSON** | Chiarire il funzionamento di Jackson e la conversione tra dati salvati e oggetti del gioco. | Scegliere l’organizzazione della persistenza e verificare i valori dopo salvataggio e caricamento. | Adozione di `SaveData`, `HeroSave` e `ItemSave`, con saver e loader distinti. |
| **Interfaccia grafica** | Spiegare i collegamenti tra FXML, controller e navigazione e fornire indicazioni sull’uso di Scene Builder. | Costruire e modificare le schermate, decidere disposizione, colori e testi e provare i pulsanti. | Allineamento delle statistiche, disposizione dei gruppi di comandi e introduzione del pulsante Abbandona. |
| **Errori e strumenti** | Interpretare messaggi di compilazione ed esecuzione e chiarire l’utilizzo di Gradle e Git. | Eseguire i comandi, applicare le correzioni e controllarne il risultato. | Risoluzione degli errori di caricamento FXML e verifica dei file selezionati prima dei commit. |
| **Documentazione** | Supportare la stesura, il completamento e la revisione di JavaDoc e Wiki. | Scrivere e rivedere i contenuti, confrontarli con il codice e scegliere il testo da pubblicare. | Completamento dei JavaDoc e aggiornamento della descrizione delle funzionalità effettivamente implementate. |

## Valutazione delle proposte

Le risposte dell’AI non sono state considerate automaticamente corrette. Durante il lavoro ho richiesto spiegazioni delle classi e dei metodi che avevo implementato per avere un confronto sull'implementazione più efficiente. Ho segnalato incongruenze e discusso alternative più semplici quando le soluzioni proposte risultavano eccessivamente complesse.

Ho verificato localmente e personalmente compilazione, avvio, interazioni della GUI e funzionamento del salvataggio e del caricamento.

## Responsabilità sul progetto

L’AI è stata uno strumento di supporto all’interno di un percorso di sviluppo guidato e progettato dall’autore, non un soggetto autonomo incaricato di realizzare e consegnare l’applicazione.

Le decisioni finali della progettazione e dell'implementazione, l’integrazione delle modifiche, la gestione della repository e la responsabilità del codice e della documentazione pubblicati restano dell’autore.
