# Installazione

### Requisiti

* Server FiveM con OneSync
* ESX (`es_extended`)
* `ox_lib`
* `ox_inventory`
* `oxmysql`
* `lb-tablet`, solo se usi la segnalazione con lb-tablet
* Tabella dei veicoli compatibile (per impostazione predefinita `owned_vehicles`)

### Passaggi

#### 1. Copia la risorsa

Copia la cartella `IFRP_grimaldelloavanzato` nella cartella resources del server.

#### 2. Avvia la risorsa

Aggiungi questa riga in `server.cfg`, dopo le dipendenze:

`ensure IFRP_grimaldelloavanzato`

#### 3. Aggiungi l'oggetto in `ox_inventory`

Apri `ox_inventory/data/items.lua` e aggiungi questa voce:

```lua
['grimaldello_avanzato'] = {
    label = 'Grimaldello Avanzato',
    weight = 100,
    stack = true,
    close = true,
    description = 'Strumento di alta precisione per bypassare e scassinare le serrature dei veicoli privati.',
    client = {
        export = 'IFRP_grimaldelloavanzato.useLockpick'
    }
},
```

#### 4. Controlla la configurazione

Apri `config.lua` e verifica almeno `VehicleTable`, `StateColumn`, `GarageColumn` e `DefaultGarageName`. Vedi [Configurazione](configurazione.md) per tutti i valori.

#### 5. Riavvia il server

Riavvia il server o fai restart `IFRP_grimaldelloavanzato`. Controlla la console: non devono comparire errori all'avvio.

### Se qualcosa non funziona

* Controlla che `es_extended`, `ox_lib`, `ox_inventory`, `oxmysql` e `lb-tablet` siano avviati prima della risorsa.
* Controlla che l'oggetto `grimaldello_avanzato` sia presente in `items.lua`.
* Se il veicolo non viene riconosciuto, controlla `VehicleTable`, `StateColumn` e `GarageColumn` in `config.lua`.
