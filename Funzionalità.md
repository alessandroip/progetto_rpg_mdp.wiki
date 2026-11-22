## Ambientazione e obiettivo

Gli abitanti del regno vivono in povertà a causa delle alte tasse imposte dal re. Robin Hood e Little John recuperano le ricchezze affrontando i suoi servitori e donano il bottino al villaggio.

Il giocatore sceglie un eroe e deve superare cinque incontri. La partita è vinta dopo la sconfitta del re e la donazione dell'ultimo bottino.

## Menu e scelta del personaggio

Il menu offre 
- Nuova partita
- Carica partita
- Esci

La selezione presenta immagini statiche, punti vita, attacco, abilità e difesa dei due eroi. Il pulsante Torna al menu permette di annullare la selezione e, per esempio, scegliere il caricamento di una partita salvata.

| Eroe | PV iniziali e massimi | Attacco iniziale | Abilità | Difesa |
|---|---:|---:|---|---|
| Robin Hood | 12 | 5 | Tiro di precisione: attacco corrente +3 | Schivata: danno ricevuto 0 |
| Little John | 18 | 3 | Colpo stordente: danno pari all'attacco e risposta nemica saltata | Parata: danno ricevuto ridotto di 2, minimo 0 |

Lo stesso eroe viene mantenuto per l'intera sessione. Abilità e difesa speciali sono disponibili una volta ciascuna per incontro e tornano disponibili con un nuovo combattimento.

## Cinque incontri

| Livello | Nemico | PV | Attacchi annunciati | Protezione |
|---:|---|---:|---|---|
| 1 | Guardia semplice | 10 | Fendente: 4 | Nessuna |
| 2 | Guardia forte | 12 | Alterna 4 e 6 | Riduce ogni colpo ricevuto di 1 |
| 3 | Guardia del corpo | 16 | Alterna 5 e 7 | Riduce di 2 ogni secondo colpo positivo ricevuto |
| 4 | Mago | 14 | Alterna 3 e 9 | Annulla il primo colpo positivo |
| 5 | Re | 20 | 7; ogni terzo attacco preparato infligge 10 | Riduce di 3 i primi due colpi positivi |

La difficoltà dipende da statistiche, difese e sequenze di attacco. I PV dei nemici non devono essere necessariamente crescenti a ogni livello.

## Turno di combattimento

L'eroe agisce per primo e può attaccare, usare la propria abilità speciale oppure utilizzare un manufatto dell'inventario. Se un oggetto non è utilizzabile, non viene consumato e l'azione non avanza.

Se il nemico è sconfitto, non contrattacca. Se sopravvive e l'azione non lo stordisce, prepara e annuncia nome e danno del prossimo colpo. Il giocatore sceglie se incassarlo integralmente oppure usare la difesa speciale, se disponibile.

Usare un manufatto durante il combattimento consuma l'azione dell'eroe: non permette un attacco gratuito aggiuntivo prima della risposta nemica. Il colpo stordente salta la risposta anche quando una barriera annulla il danno. I punti vita non scendono sotto zero.

## Vittoria, bottino e donazione

Ogni incontro vinto assegna un punto onore e dieci monete. L'onore registra le vittorie; l'avanzamento è governato anche dal livello e dalle fasi della sessione. Non si spende onore per acquistare oggetti.

Prima di avanzare è necessario donare tutto il bottino. Nei primi quattro livelli il villaggio offre quattro manufatti e il giocatore ne sceglie uno. La selezione aggiunge l'oggetto all'inventario senza applicarne automaticamente l'effetto. L'ultima donazione conclude direttamente la partita.

La fase cambia dopo ogni operazione riuscita, impedendo di registrare nuovamente la stessa vittoria o ricevere più ricompense attraverso gli stessi pulsanti.

## Inventario

| Manufatto | Effetto della ricompensa corrente |
|---|---|
| Pozione di forza | Attacco +2 permanente |
| Cerbottana | Attacco +1 permanente |
| Pozione curativa | Recupera fino a 12 PV |
| Pianta selvatica | Recupera fino a 3 PV |

Tutti i manufatti attuali sono consumabili. La cerbottana non è un'arma equipaggiata: viene rimossa dopo aver applicato il bonus. Le cure rispettano i PV massimi e non funzionano su un eroe sconfitto o a vita piena. In questi casi l'oggetto resta nell'inventario.

I bonus all'attacco durano per il resto della sessione e vengono mantenuti nei salvataggi. Tra incontri, dopo la scelta della ricompensa, è possibile utilizzare manufatti senza risposta nemica.

## Continuità fra incontri

L'eroe conserva PV rimasti, attacco e inventario. Non è prevista una cura automatica al cambio di livello. Il nuovo nemico parte invece con il proprio stato iniziale e il nuovo combattimento ripristina la disponibilità delle capacità speciali.

## Sconfitta, vittoria e abbandono

La sconfitta apre la finestra Game Over, con
- Ricomincia: riapre la scelta dell'eroe e non ripristina l'incontro perso. 
- Torna al menu
- Esci.
Il salvataggio precedente non viene cancellato.

La vittoria finale apre una schermata con
- Torna al menu
- Esci

Questo soltanto dopo l'ultima donazione.

Durante la partita, Abbandona chiede conferma prima di tornare al menu. Annullare mantiene la sessione corrente. La conferma non salva automaticamente: il file già esistente resta invariato.

## Salvataggio e caricamento

È disponibile un solo slot, `save.json`, nella cartella di lavoro. Si salva soltanto tra incontri, dopo aver scelto la ricompensa. Il caricamento ricostruisce eroe, PV, attacco, inventario, onore e livello completato, senza rigiocare i livelli precedenti né assegnare nuovamente le ricompense.

Non si salva prima del primo incontro, durante uno scontro, prima della scelta della ricompensa o dopo la conclusione della partita.
