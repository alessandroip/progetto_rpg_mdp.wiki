## Correzione del messaggio di un commit già pubblicato

Il messaggio originale citava `Enemy` e `Hero`, mentre il commit
conteneva modifiche a `Enemy.java` ed `Entity.java`.

Ho corretto il messaggio con `git commit --amend --only -m`,
mantenendo gli stessi file e le stesse modifiche. Git ha quindi
assegnato un nuovo identificativo al commit. Ho verificato il
messaggio e i file inclusi con `git show`.

Poiché il commit era già stato pubblicato, ho aggiornato `main`
su GitHub con `git push --force-with-lease origin main`. Questo
comando rifiuta l'aggiornamento se il ramo remoto è cambiato
rispetto alla versione attesa dal mio repository locale.

[Aggiorna le classi Enemy ed Entity](https://github.com/alessandroip/progetto_rpg_mdp/commit/81dc8701deb25c2cf714b1d875ce3b6349446893)