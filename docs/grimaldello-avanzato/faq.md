# F.A.Q.

### Lo script è gratuito?

Sì, IFRP Modding by Fefeccio lo offre gratuitamente.

### Funziona con ESX o QBCore?

Funziona con ESX (`es_extended`). Richiede anche `ox_lib`, `ox_inventory`, `oxmysql` e `lb-tablet`. Prima di installarlo, controlla che la tabella dei veicoli corrisponda a `Config.VehicleTable`.

### Serve `lb-tablet`?

No, solo se usi la segnalazione con `lb-tablet`. Puoi usare un altro sistema di dispatch con `Config.Dispatch.mode` = `'event'`, oppure disattivarlo con `'none'`.

### Il grimaldello si rompe sempre?

No. La rottura dipende da `Config.BreakChance`.

### Un veicolo scassinato resta rubato?

Va nel garage `RUBATO`. Dopo un riavvio torna nel garage indicato in `Config.DefaultGarageName`.

### Posso modificare lo script?

Puoi modificare solo `config.lua`. Lo script è sotto escrow, quindi gli altri file non vanno modificati.

Gli script open source possono essere modificati, ma vale sempre la regola di chi ha creato il software. Gli script open source non sono rivendibili in nessun caso.
