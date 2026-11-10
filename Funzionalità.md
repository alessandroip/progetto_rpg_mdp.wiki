## Stato del progetto

La prova in console ha verificato il combattimento a turni, l'assegnazione
di onore e bottino, la donazione e il passaggio tra due incontri. La
partita completa prevede cinque incontri e un'interfaccia grafica.

## Ambientazione e obiettivo

Robin Hood e Little John arrivano in un villaggio impoverito dalle tasse
del re. Decidono di affrontare i suoi servitori e restituire agli abitanti
le ricchezze recuperate. L'obiettivo è sconfiggere il re e donare il
bottino finale.

## Scelta dell'eroe e sequenza degli incontri

All'inizio della partita il giocatore sceglie Robin Hood, che ha più
attacco, oppure Little John, che ha più punti vita. L'eroe scelto resta
lo stesso per tutta la partita.

1. Guardia semplice.
2. Guardia forte.
3. Guardia del corpo.
4. Mago.
5. Re.

## Combattimento a turni

Un incontro è uno scontro completo e comprende più turni. L'eroe agisce
per primo. Se il nemico sopravvive, esegue la sua azione. Lo scontro
termina quando uno dei due raggiunge zero punti vita.

Nella versione giocabile, il giocatore potrà scegliere se attaccare o
usare un manufatto. Entrambe le azioni consumano il turno.

## Vittoria, donazione e avanzamento

Ogni vittoria assegna un punto onore e un bottino in monete. L'eroe
conserva i punti vita rimasti. Per proseguire, il giocatore dona tutto il
bottino agli abitanti. La donazione si effettua una volta per vittoria.

Nella versione prevista, gli abitanti ricambieranno con un manufatto
che entrerà nell'inventario. Dopo la vittoria contro il re e l'ultima
donazione, la partita si conclude.

## Sconfitta e nuovo tentativo

La sconfitta porta la sessione nella fase di attesa di un nuovo tentativo.
L'azione «Riprova» ripristinerà lo stesso incontro e l'eroe ripartirà con
i punti vita e l'inventario che aveva all'inizio dello scontro. Anche
l'avversario ripartirà dalle sue condizioni iniziali. Le vittorie
precedenti e l'onore accumulato si conservano.

## Inventario e manufatti

I manufatti ricevuti vengono conservati nell'inventario fino al momento
dell'uso. La prima versione prevede pozioni curative e pozioni di forza.
La cura rispetta il limite dei punti vita massimi. Un oggetto consumabile
viene rimosso dopo l'uso.

## Interfaccia grafica e salvataggio

La finestra permetterà di scegliere l'eroe, leggere i punti vita,
attaccare, consultare l'inventario, usare manufatti, donare il bottino,
avanzare e riprovare dopo una sconfitta.

Il salvataggio tra gli incontri conserverà l'eroe scelto, i punti vita,
l'inventario e lo stato della progressione, comprese le donazioni già
completate.

## Decisioni aperte

- Statistiche e abilità dei nemici, quantità di monete e distribuzione dei manufatti.
- Effetto e durata delle pozioni di forza.
- Eventuale inventario iniziale, uso dei manufatti fuori dal combattimento e cure aggiuntive tra gli incontri.