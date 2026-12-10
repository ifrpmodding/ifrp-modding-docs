# Gameplay

### Come si scassina un veicolo

* Avvicinati al veicolo chiuso, entro 3 metri.
* Usa il Grimaldello Avanzato dall'inventario.
* Parte un minigioco con i tasti W, A, S e D.
* Se il minigioco riesce, parte una barra di progresso di circa 7,5 secondi.

Al termine le portiere si sbloccano e l'allarme suona.

### Esito riuscito

* Le portiere si sbloccano.
* Il giocatore riceve la chiave del veicolo.
* Il grimaldello viene consumato, se `Config.ConsumeOnSuccess` è `true`.
* Il veicolo risulta rubato: va nel garage `RUBATO` e non è più disponibile nel garage normale.
* La polizia riceve la segnalazione tramite lb-tablet.

### Esito fallito

Compare la notifica "Hai fallito lo scasso!". Il grimaldello può rompersi, con probabilità `Config.BreakChance`.

### Annullato

Se annulli la barra di progresso, compare la notifica "Azione annullata.".

### Quando non puoi scassinare

* Non ci sono veicoli vicini entro 3 metri.
* Il veicolo è già aperto.
* Non hai il grimaldello nell'inventario.
* Un tentativo è già in corso.

### Veicolo rubato

Un veicolo scassinato con successo va nel garage `RUBATO` e non può essere ritirato dal garage normale. Dopo un riavvio del server torna nel garage indicato in `Config.DefaultGarageName`, se `Config.BlockImpound` è `true`.
