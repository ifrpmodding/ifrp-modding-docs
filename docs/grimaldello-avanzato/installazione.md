# Installazione

### Requisiti

* Server FiveM con OneSync
* `ox_lib`
* `ox_inventory`
* `oxmysql`
* Tabella dei veicoli compatibile (per impostazione predefinita `owned_vehicles`)
* `lb-tablet`, solo se vuoi la segnalazione alla polizia

### Passaggi

#### 1. Copia la risorsa

Copia la cartella `IFRP_grimaldelloavanzato` nella cartella resources del server.

#### 2. Avvia la risorsa

Aggiungi questa riga in `server.cfg`:

`ensure IFRP_grimaldelloavanzato`

#### 3. Aggiungi l'oggetto in `ox_inventory`

Apri `ox_inventory/data/items.lua` e aggiungi questa voce:

```lua
['grimaldello_avanzato'] = {
    label = 'Grimaldello Avanzato',
    weight = 100,
    stack = true,
    close = true,
    description = 'Strumento per scassinare le serrature dei veicoli privati.',
    client = {
        export = 'IFRP_grimaldelloavanzato.useLockpick'
    }
},
```

#### 4. Controlla la configurazione

Apri `config.lua` e verifica almeno:

`Config.Database`: nome della tabella e delle colonne dei veicoli

`Config.Keys`: come viene creata la chiave dopo lo scasso

`Config.Dispatch`: segnalazione alla polizia, oppure disattivata

Vedi [Configurazione](configurazione.md) per tutti i valori.

#### 5. Riavvia il server

Riavvia il server o fai restart `IFRP_grimaldelloavanzato`. Controlla la console: non devono comparire errori all'avvio.

### Se qualcosa non funziona

* Controlla che `ox_lib`, `ox_inventory` e `oxmysql` siano avviati prima della risorsa.
* Controlla che l'oggetto `grimaldello_avanzato` sia presente in `items.lua`.
* Se il veicolo non viene riconosciuto, controlla i nomi di tabella e colonne in `Config.Database`.
