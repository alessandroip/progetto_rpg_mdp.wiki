## Organizzazione del codice

| Parte | Responsabilità |
|---|---|
| `model` | `Entity` raccoglie i dati e le operazioni comuni. `Hero` rappresenta il personaggio giocante e `Enemy` rappresenta l'avversario. |
| `game` | `Fight` esegue un turno. `Encounter` descrive il nemico e il bottino di un incontro. `GameSession` gestisce le fasi, l'onore, la donazione e l'avanzamento. |
| `Main` | Avvia l'applicazione. Durante lo sviluppo prepara una simulazione in console per verificare la logica di gioco. |

I package previsti per i prossimi passi sono `items` per inventario e
manufatti, `ui` per l'interfaccia grafica e `persistence` per il
salvataggio e il caricamento.

## Come `GameSession` conserva gli incontri

`GameSession` usa `List<Encounter>` per rappresentare gli incontri
nell'ordine in cui vanno affrontati. L'interfaccia `List` mette a
disposizione le operazioni che servono alla sessione, come `get()` per
leggere l'incontro corrente e `size()` per individuare l'ultimo.

Nel costruttore, la sessione crea la propria lista con
`this.encounters = new ArrayList<>(encounters)`. `ArrayList` è la classe
concreta che realizza `List`. La copia conserva gli stessi oggetti
`Encounter` nello stesso ordine. Se chi ha passato la lista originale
aggiunge o rimuove un incontro, la scaletta della sessione resta quella
ricevuta all'avvio.

Gli import `java.util.List` e `java.util.ArrayList` permettono di usare
i nomi brevi dei due tipi nel codice. Il campo è dichiarato
`private final List<Encounter> encounters`. `final` impedisce di
riassegnare il campo, mentre la lista creata con `ArrayList` rimane
modificabile. In questa versione `GameSession` la usa per consultare
la scaletta degli incontri.

## Perché `GameSession` usa l'enum `Phase`

La sessione si trova in una sola fase alla volta. L'enum definisce
l'insieme delle fasi possibili e permette a `GameSession` di controllare
quali azioni sono disponibili. Per esempio, `attack()` opera durante
`FIGHTING` e `donateLoot()` opera durante `DONATION_PENDING`. Quando
la vittoria cambia la fase, un altro tentativo di attacco viene ignorato
e il punto onore viene assegnato una sola volta.

| Fase | Significato |
|---|---|
| `FIGHTING` | Lo scontro è in corso. La vittoria assegna onore e bottino e porta a `DONATION_PENDING`. La sconfitta porta a `RETRY_PENDING`. |
| `DONATION_PENDING` | Il bottino è pronto da donare. La donazione porta a `BETWEEN_ENCOUNTERS` se rimangono incontri, oppure a `COMPLETED` dopo l'ultimo. |
| `RETRY_PENDING` | L'eroe è stato sconfitto. La fase registra la sconfitta e ferma gli attacchi. L'azione per riprovare è prevista nel passaggio successivo. |
| `BETWEEN_ENCOUNTERS` | La donazione è conclusa e si può avviare l'incontro successivo. |
| `COMPLETED` | L'eroe ha vinto l'ultimo incontro e ha donato il bottino finale. Nella prova in console l'ultimo incontro era il secondo, mentre nella partita completa sarà il quinto. |

### Evoluzione nei commit

La prima versione di `GameSession` usava `FIGHTING`,
`DONATION_PENDING` e `RETRY_PENDING` per distinguere lo scontro in
corso dalla vittoria e dalla sconfitta. Con la donazione e la lista
degli incontri, `BETWEEN_ENCOUNTERS` ha reso esplicito il momento in cui
si può avanzare, mentre `COMPLETED` ha rappresentato la fine della
partita dopo la donazione finale.

- [Introduzione della classe astratta Entity](https://github.com/alessandroip/progetto_rpg_mdp/commit/718efe7d1ca6a2a303164b952e009c469aaae0e5)
- [Creazione delle classi Hero ed Enemy](https://github.com/alessandroip/progetto_rpg_mdp/commit/3bb94bae3570d596718bab529789f7b28e1ab8a8)